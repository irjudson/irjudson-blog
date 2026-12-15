---
title: "Port Sharing Across Worker Threads in Bun: Effects on Harper HTTP Throughput"
date: 2026-12-15
categories: [Software, Performance]
tags: ["harper", "bun", "nodejs", "performance", "benchmarking", "open-source"]
description: "Harper on Bun served HTTP from one of four worker threads. With reusePort honored by node:http and passed by Harper, read throughput rose from 13,430 to 43,872 ops/s. Method, results, and limitations."
---

**Summary.** [Harper](https://github.com/HarperFast/harper), a database, cache, and application server contained in a single process, was measured under Node.js and [Bun](https://bun.com). Under Bun, only one of four worker threads was found to accept HTTP connections. The limitation was traced to two causes: the `reusePort` option was not passed by Harper, and it was ignored by Bun's `node:http` implementation. The second cause has been corrected in Bun's pre-release (canary) build. When the first was corrected in Harper, read-only throughput on the same Bun build increased from 13,430 to 43,872 operations per second, a factor of 3.3. Failures already present in Harper's integration suite were not addressed by this work.

## Background

Harper distributes HTTP requests over a pool of worker threads. For a port to be shared by several threads on Linux, each listening socket must be opened with `SO_REUSEPORT`, after which incoming connections are distributed among the sockets by the kernel. In Node.js this behavior is requested through the `reusePort` option of `server.listen()`.

Under Bun, Harper's main HTTP port is served through Bun's `node:http` compatibility layer rather than through the native `Bun.serve` interface. This arrangement had already been documented by the Harper maintainers in [harper#2355](https://github.com/HarperFast/harper/issues/2355), in which measurements were invited as a condition for reopening the question of performance.

## Observed Behavior

In an initial comparison with four worker threads, 9,415 read operations per second were recorded under Bun 1.3.6, against 39,531 under Node.js 24.11.0.

The listening sockets were then examined with `ss`. Four listeners were present under Node.js; one was present under Bun. CPU time per thread was recorded during a separate 15-second load under Bun. A single HTTP thread consumed 14.65 CPU-seconds, while the remaining three consumed 0.37, 0.32, and 0.19.

The `reusePort` option was not passed in the portion of Harper that opens listeners under Bun. The port was therefore bound by the first worker to request it. The resulting `EADDRINUSE` errors in the other workers were treated as expected, and startup continued.

## Port Sharing in Bun

The behavior of Bun was isolated with a small program in which four threads listen on one port and 400 requests are counted by the thread that answers.

| Bun version | Interface | Requests answered, by thread |
|---|---|---|
| 1.4.5 (current release) | `node:http` | 400, 0, 0, 0 |
| 1.4.5 (current release) | `node:net` | 111, 93, 105, 91 |
| 1.5.0 canary | `node:http` | 98, 117, 98, 87 |

In version 1.4.5 the option is honored by `node:net` but ignored by `node:http`. The defect had been reported independently in [bun#43690](https://github.com/oven-sh/bun/issues/43690), and a correction was merged on December 4, 2026, in [bun#46528](https://github.com/oven-sh/bun/pull/46528).

## Modification to Harper

With the correction in Bun, a single additional option was required in Harper:

```ts
server.listen({
  port: portNum,
  host: rawHostname || (isMac ? '0.0.0.0' : '::'),
  reusePort: !isWindows && !isMac && !server.noReusePort && !server.dedicatedListener,
});
```

Four listeners were observed after the change on the canary build. On Bun 1.4.5, where the option is ignored, one listener was observed, as before.

## Experimental Method

Throughput was measured with the YCSB-style load generator included in the Harper repository. Operations were issued over Harper's REST interface in a closed loop on 64 connections. The data set consisted of 200,000 records of ten 100-byte fields, keys were drawn from a Zipfian distribution, and 300,000 operations were issued per workload. RocksDB was used for storage.

All measurements were made on one machine, an AMD Ryzen 9 5950X running Linux. Harper was restricted to CPUs 0–3 with four worker threads, and the load generator was restricted to CPUs 6–13. Harper was built from commit `a6de3e1b3`, and the Bun canary build was `1.5.0-canary.1+be938fd23`. Each configuration was run three times, and medians are reported with minima and maxima in parentheses.

Four workloads were used:

- **C:** reads only
- **B:** 95% reads and 5% updates
- **Chain-4:** four dependent reads per request
- **F:** 50% reads and 50% read-modify-write operations

## Results

Throughput in operations per second is given in Table 1. No request errors were recorded in any run.

**Table 1.** Median throughput of three runs, with range.

| Configuration | C | B | Chain-4 | F |
|---|---:|---:|---:|---:|
| Bun 1.3.6, unmodified Harper | 9,415 (9,374–9,679) | 8,035 (7,997–8,067) | 6,793 (6,761–6,906) | 4,125 (4,123–4,134) |
| Bun canary, unmodified Harper | 13,430 (13,304–13,448) | 11,877 (11,676–11,968) | 9,717 (9,307–9,799) | 6,310 (6,143–6,469) |
| **Bun canary, `reusePort`** | **43,872** (40,169–45,756) | **38,509** (38,276–40,227) | **30,764** (30,048–32,150) | **17,821** (16,915–18,301) |
| Node.js, `node:http` | 39,531 (38,666–40,544) | 34,945 (34,794–36,189) | 29,194 (29,164–29,300) | 16,508 (15,949–16,653) |
| Node.js, uWebSockets.js | 50,558 (47,123–51,043) | 42,651 (42,139–42,794) | 34,902 (34,739–36,061) | 19,222 (19,150–20,062) |

Two effects can be separated. The change from Bun 1.3.6 to the canary build, with Harper unmodified, accounted for a factor of 1.4 on workload C. The addition of `reusePort` on the canary build accounted for further factors of 3.3 on C, 3.2 on B, 3.2 on Chain-4, and 2.8 on F. On workload C, median read latency was reduced from 4.45 ms to 1.15 ms, and the 99th percentile from 10.68 ms to 6.44 ms.

### Comparison With `Bun.serve`

An alternative design, in which Harper's main port was moved to `Bun.serve`, was implemented first. Connections were accepted by all four workers, but on Bun 1.3.6 throughput on workload C fell from 9,415 to 6,259 operations per second. In the integration suite, 25 tests newly failed and 20 newly passed. The design was set aside.

It was measured again on the canary build in a second session, together with Bun 1.4.5. Other programs were active on the machine during that session, so the configurations were alternated within each repetition. The values in Table 2 should be compared only with one another.

**Table 2.** Median throughput of three alternating runs, with range.

| Configuration | C | B | Chain-4 | F |
|---|---:|---:|---:|---:|
| Bun 1.4.5, `reusePort` ignored | 11,757 (11,382–11,912) | 10,822 (7,976–10,982) | 8,625 (5,041–8,651) | 5,028 (4,039–5,655) |
| **Bun canary, `reusePort`** | **43,817** (43,677–44,175) | **38,194** (33,442–39,666) | **30,034** (19,826–30,831) | **17,695** (16,307–18,154) |
| Bun canary, `Bun.serve` | 38,213 (33,318–38,765) | 32,115 (31,397–32,649) | 26,861 (26,616–27,961) | 15,781 (12,460–16,209) |

The median for workload C under `reusePort` was reproduced to within 1%. The `Bun.serve` design was considerably faster on the canary build than on 1.3.6, but its medians remained below those of the `reusePort` modification on all four workloads.

## Effect on the Integration Suite

Harper's integration suite, comprising 3,494 tests, was run on the canary build with and without the modification. In both cases 3,423 tests passed, 12 did not, and 58 were skipped. **Tests that were already failing were not repaired as part of this work.** The two sets of 12 differ as follows:

- **Ten tests did not pass in either case.** Three of these failures were caused by another program on the test machine that occupied the MQTT port. The other seven were not diagnosed.
- **Two tests passed only with the modification.** More than one serving worker is required by both.
- **Two tests failed only with the modification.** Both assert that a single worker serves requests under Bun, which is no longer the case. They have not been updated.

## Limitations

- The canary build is a pre-release, and its performance may change before version 1.5 is released.
- A single machine was used, with the client and the server on the same host.
- The Node.js and Bun 1.3.6 rows of Table 1 were measured one day before the canary rows, with the same settings.
- On workload C in Table 1, the ranges for modified Harper on Bun and for Node.js with `node:http` overlap. No claim of superiority is made between them. The highest medians were obtained with Node.js and uWebSockets.js.
- The modification was not tested on macOS or Windows, where the option remains disabled.
- The integration suite was not run for the `Bun.serve` design on the canary build.

## Conclusion

The low throughput of Harper under Bun was explained largely by the use of one worker thread where four were available. Once port sharing was honored by Bun's `node:http` and requested by Harper, throughput comparable to that of Node.js with `node:http` was obtained. The benefit depends on a Bun version newer than 1.4.5.

## Availability

The modification, the test programs, the benchmark runner, and the raw results are available at [irjudson/harper-bun-reuseport](https://github.com/irjudson/harper-bun-reuseport). Whether a given Bun version honors the option can be determined by running `MODE=http bun probes/reuseport.ts`.

## Acknowledgments

The defect in Bun was reported by [rhwinter](https://github.com/rhwinter) and corrected by the Bun maintainers. The transport design of Harper was documented by its maintainers. [Claude Code](https://claude.com/claude-code) was used to run the experiments, to write the modification, and to prepare this article.
