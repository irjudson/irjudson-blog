---
title: "One Listen Option, Three Times the Throughput: Harper on Bun"
date: 2026-12-15
categories: [Software, Performance]
tags: ["harper", "bun", "nodejs", "performance", "benchmarking", "open-source"]
description: "Harper on Bun was serving HTTP from one worker thread out of four. One option on one listen call fixed it, once Bun fixed its side. Numbers, dead ends, and caveats."
---

[Harper](https://github.com/HarperFast/harper) is a database, cache, and application server in a single process. It runs on Node.js and on [Bun](https://bun.com). I wanted to know which one was faster, so I ran the same load against both. Bun came in at 9,415 reads per second. Node came in at 39,531.

A gap of four times is not a runtime being a bit slower. Something was wrong.

## One Worker Doing All the Work

I gave Harper four worker threads. Under Node, all four listen on the HTTP port and the kernel spreads connections across them. Under Bun, `ss` showed one listener. One thread used 14.65 CPU-seconds during a 15-second load. The other three used less than half a second each.

The reason is a small chain of events:

- Harper serves its main port through `node:http` under Bun. The Harper team had already written this up in [harper#2355](https://github.com/HarperFast/harper/issues/2355).
- To share a port between threads, each `listen()` call has to ask for it with `reusePort`. Harper's Bun path did not ask.
- So the first worker took the port, and the rest got `EADDRINUSE` and carried on without it.

## The Obvious Fix, and Why It Was the Wrong One

Bun has its own native server, `Bun.serve`, and it does share ports. So my first attempt moved Harper onto it: a WebSocket adapter, streaming responses, a new shutdown path.

It worked, in the sense that all four workers were serving. On Bun 1.3.6 it was also slower than the single worker it replaced, 6,259 reads per second against 9,415. In the integration suite 20 failing tests started passing, but 25 passing ones started failing. I committed it as evidence and stopped.

## The Fix Was Already on Its Way

The better question was why `node:http` could not share the port. I wrote a short probe: four threads, one port, 400 requests, count who answers. On Bun 1.4.5, the latest release, passing `reusePort` to `node:http` did nothing. The same option on `node:net` worked.

Someone had beaten me to it. [bun#43690](https://github.com/oven-sh/bun/issues/43690) describes exactly that, and the fix merged on December 4 in [bun#46528](https://github.com/oven-sh/bun/pull/46528). On the canary build, the same probe gives 98, 117, 98, and 87 requests per thread.

That left Harper's half, which is one option on one `listen()` call:

```ts
server.listen({
  port: portNum,
  host: rawHostname || (isMac ? '0.0.0.0' : '::'),
  reusePort: !isWindows && !isMac && !server.noReusePort && !server.dedicatedListener,
});
```

On Bun versions that ignore the option, nothing changes. One worker serves, as before.

## The Numbers

Operations per second, median of three runs:

| Setup | Reads only | 95% reads, 5% updates | Four chained reads | Half read-modify-write |
|---|---:|---:|---:|---:|
| Bun 1.3.6, Harper as is | 9,415 | 8,035 | 6,793 | 4,125 |
| Bun canary, Harper as is | 13,430 | 11,877 | 9,717 | 6,310 |
| **Bun canary, Harper + `reusePort`** | **43,872** | **38,509** | **30,764** | **17,821** |
| Node 24, `node:http` | 39,531 | 34,945 | 29,194 | 16,508 |
| Node 24, uWebSockets.js | 50,558 | 42,651 | 34,902 | 19,222 |

Two changes are stacked in there. Moving from Bun 1.3.6 to canary, with Harper untouched, is worth 1.4 times on reads. The one option on top of that is worth another 3.3 times on reads, and 2.8 times on the write-heavy mix.

I went back to check two more things in a second session: the current Bun release, and whether `Bun.serve` deserved another chance on canary. Other programs were using the machine by then, so I alternated the setups and compare them only with each other. The repo has the full table, Node included:

| Setup | Reads only | 95% reads, 5% updates | Four chained reads | Half read-modify-write |
|---|---:|---:|---:|---:|
| Bun 1.4.5, same patch, option ignored | 11,757 | 10,822 | 8,625 | 5,028 |
| **Bun canary, Harper + `reusePort`** | **43,817** | **38,194** | **30,034** | **17,695** |
| Bun canary, Harper on `Bun.serve` | 38,213 | 32,115 | 26,861 | 15,781 |

The fix repeated within 1% on reads. The current release still has one worker serving, and the numbers show it. `Bun.serve` surprised me: the same code that managed 6,259 reads per second on 1.3.6 now does far better. It is still behind the one-option fix.

Read these with some care:

- Canary is a pre-release build. The numbers may move before 1.5 ships.
- This is one machine, a Ryzen 9 5950X, with Harper held to four cores and the load generator running on others.
- On reads, the patched Bun runs overlap the `node:http` runs. I would call those two close, not call a winner. Node with uWebSockets.js is still the fastest way to run Harper here.

## What I Did Not Fix

Harper's integration suite has 3,494 tests. On Bun canary, 12 do not pass, **with or without this change**. I did not fix the tests that were already broken.

The totals match, but the lists differ slightly:

- **Ten do not pass either way.** Three of them fail because another program on my machine holds the MQTT port. I have not diagnosed the other seven.
- **Two now pass.** They need more than one worker serving.
- **Two now fail.** They assert that only one worker serves under Bun, which is the thing this change is meant to end. They need updating, and I have not done that.

I also have not tested this on macOS or Windows. The option stays off there.

## Where the Code Is

The patch, the probes, the benchmark runner, and the raw results behind every number are at [irjudson/harper-bun-reuseport](https://github.com/irjudson/harper-bun-reuseport). To check your own Bun, run `MODE=http bun probes/reuseport.ts` and see how many threads answer.

I worked through this with [Claude Code](https://claude.com/claude-code), which ran the benchmarks and wrote the patch. Its first fix was the wrong one. The benchmark and the full test suite caught that.

Thanks to the Bun team for the fix, to [rhwinter](https://github.com/rhwinter) for the clear bug report, and to the Harper team for writing down how their transport works. If you run Harper on Bun and can try this on your own hardware, I would like to see your numbers.
