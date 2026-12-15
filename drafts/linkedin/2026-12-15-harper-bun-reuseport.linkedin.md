When Harper, a combined database, cache, and application server, was run under Bun with four worker threads, HTTP requests were found to be served by only one of them.

Two causes were identified. The reusePort option, by which a listening port is shared among threads, was not passed by Harper. It was also ignored by node:http in current Bun releases. The second cause has since been corrected by the Bun maintainers and is available in the pre-release build.

With the option passed by Harper on that build, the following median throughput was measured on a read-only YCSB workload:

→ Bun pre-release, Harper unmodified: 13,430 operations per second
→ Bun pre-release, reusePort enabled: 43,872
→ Node.js with node:http: 39,531
→ Node.js with uWebSockets.js: 50,558

An alternative design based on Bun.serve was also implemented and measured. It remained slower than the one-option modification on all four workloads tested.

Several limitations apply. One machine was used, and the Bun build is a pre-release. Tests that were already failing in Harper's integration suite were not repaired, and two further tests, which assume a single serving worker under Bun, now require revision.

The method, full results, and limitations are described in the article:
https://irjudson.org/software/performance/2026/12/15/harper-bun-reuseport.html

The modification, benchmark, and raw data are available at:
https://github.com/irjudson/harper-bun-reuseport

#Bun #NodeJS #Performance #Benchmarking #OpenSource
