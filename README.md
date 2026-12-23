# Yeshwanth Raj Selvaraj

**I maintain open-source tools for developers and build distributed systems.**

I work on the steps between cloning a project and running it reliably. My tools check setup instructions, serve mock APIs and help developers inspect logs locally. I studied computer science and engineering with a specialization in cybersecurity.

[Try eight browser demos](https://yeshwanthrajselvaraj.github.io/mockdock/labs/) · [Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/#projects) · [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) · [Credentials](https://www.credly.com/users/yeshwanth-raj-selvaraj)

## A contributor’s first five minutes

While checking my own projects, I found two READMEs whose clone commands pointed to the wrong repository. One pointed to a project I had already deleted. That’s the problem behind [**README Preflight**](https://github.com/YeshwanthRajSelvaraj/readme-preflight), my MIT-licensed Python CLI.

The checker reads the committed Git tree, so it catches missing files even when they exist on the author’s machine. It also flags filename case mismatches and checks simple GitHub clone commands against the expected repository. It runs offline without executing the commands it reads.

[Download v0.2.0](https://github.com/YeshwanthRajSelvaraj/readme-preflight/releases/tag/v0.2.0) · [Compare a broken example](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/examples/broken.md) [with the fix](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/examples/fixed.md) · [Read the tests](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/test_preflight.py)

**Want to contribute?** Version 0.2.0 added checks for clone options such as `--depth 1`. To help cover more Git syntax, try a failing example and a valid counterpart, then follow the [contribution guide](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/CONTRIBUTING.md). If a check misses a real problem, [share a minimal example](https://github.com/YeshwanthRajSelvaraj/readme-preflight/issues/new) with private details removed.

## Upstream testing and reviews

- [markdown-it-py · Reference rendering](https://github.com/executablebooks/markdown-it-py/pull/539#pullrequestreview-6486600604) — I compared 652 CommonMark examples before and after a proposed fix. The patch removed invalid tags in 77 cases. I reported a remaining whitespace difference in tight lists.
- [mdit-py-plugins · Word counts](https://github.com/executablebooks/mdit-py-plugins/pull/201#pullrequestreview-6486653870) — I tested a proposed counting rule in two fresh Sphinx builds. The MyST-Parser fixture changed from 57 words to 61. I identified the four tokens responsible and three snapshots affected.

Both reviews used AI assistance. The links include the test conditions and findings.

## Open-source developer tools

Start with [QueueLab](https://yeshwanthrajselvaraj.github.io/mockdock/queuelab/). Advance one tick during an outage, restore the workers and watch the delayed messages rejoin the queue.

Project names open the source. Each benchmark links to its methodology and raw results. Times are local medians across three runs for the Go tools and five for the others.

| Project | What it does | Benchmark | Try it |
| --- | --- | --- | --- |
| [**MockDock**](https://github.com/YeshwanthRajSelvaraj/mockdock)<br>Go · WebAssembly | Serve mock responses from OpenAPI examples. | [235 ns](https://github.com/YeshwanthRajSelvaraj/mockdock#benchmarks) for one lookup in a two-route table, excluding HTTP | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/archive/refs/tags/v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/v0.1.0) |
| [**LogLens**](https://github.com/YeshwanthRajSelvaraj/loglens)<br>Rust · WebAssembly | Search logs locally and compare error counts. | [43.1 ms](https://github.com/YeshwanthRajSelvaraj/loglens#benchmarks) for 200,000 in-memory lines with 50,000 matches | [Demo](https://yeshwanthrajselvaraj.github.io/loglens/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/loglens/archive/refs/tags/v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/loglens/releases/tag/v0.1.0) |
| [**EnvCheck**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/envcheck)<br>Go · WebAssembly | Catch missing or empty configuration keys before deployment. | [6.88 ms](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/envcheck#benchmarks) to parse and compare two 1,000-key inputs | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/envcheck/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/envcheck-v0.1.0/envcheck-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/envcheck-v0.1.0) |
| [**QueryScope**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/queryscope)<br>Python · React | Spot row-estimate errors in PostgreSQL execution plans. | [933 ms](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/queryscope#benchmarks) for 100 passes over a 1,000-node plan in Python | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/queryscope/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/queryscope-v0.1.0/queryscope-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/queryscope-v0.1.0) |
| [**FileTwin**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/filetwin)<br>Rust | Find byte-identical files without deleting anything. | [45.5 ms](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/filetwin#benchmarks) to scan 200 files and identify 100 duplicate pairs | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/filetwin/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/filetwin-v0.1.0/filetwin-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/filetwin-v0.1.0) |
| [**StatusLite**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/statuslite)<br>Go · SQLite | Monitor HTTP uptime across restarts. The demo simulates an outage. | [528 µs](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/statuslite#benchmarks) to summarize 100 in-memory SQLite records | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/statuslite/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/statuslite-v0.1.0/statuslite-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/statuslite-v0.1.0) |
| [**DataClean**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/dataclean)<br>Python · DuckDB | Validate CSV rows, trim spaces and remove duplicates. | [629 ms](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/dataclean#benchmarks) to read 100,000 rows and write 50,000 unique rows | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/dataclean/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/dataclean-v0.1.0/dataclean-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/dataclean-v0.1.0) |
| [**QueueLab**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/queuelab)<br>TypeScript | Simulate worker failures, retries and dead letters. | [45.9 ms](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/queuelab#benchmarks) to simulate 100,000 deliveries and 20,000 retries | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/queuelab/) · [ZIP](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/download/queuelab-v0.1.0/queuelab-v0.1.0.zip) · [Release](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/queuelab-v0.1.0) |

All eight tools are MIT licensed. ZIP links download the source for v0.1.0. EnvCheck through QueueLab each have a separate branch in the MockDock repository.

## Distributed systems, search and ML infrastructure

### Try a replica failure in 30 seconds

In [**ShardKV’s browser demo**](https://yeshwanthrajselvaraj.github.io/shardkv/), take one green replica offline. Change the value and press **PUT**. The other two replicas acknowledge the write. Bring the missing replica back and press **GET** to watch the read repair its stale copy.

[Read the Go implementation](https://github.com/YeshwanthRajSelvaraj/shardkv) · [Inspect the failure tests](https://github.com/YeshwanthRajSelvaraj/shardkv/blob/HEAD/smoke.py)

### Six systems and their local benchmarks

| Project | Try the demo | Measured result |
| --- | --- | --- |
| [**ShardKV**](https://github.com/YeshwanthRajSelvaraj/shardkv) · Go, gRPC | [Lose a replica](https://yeshwanthrajselvaraj.github.io/shardkv/) and test when writes can still succeed. | [7.87 µs per replicated write](https://github.com/YeshwanthRajSelvaraj/shardkv#benchmarks), median of three in-memory runs excluding network and disk. |
| [**StreamForge**](https://github.com/YeshwanthRajSelvaraj/streamforge) · Java, Kafka, Redis | [Replay a consumer crash](https://yeshwanthrajselvaraj.github.io/streamforge/) between a Redis update and a Kafka offset commit. | [1,000 updates from 1,008 deliveries](https://github.com/YeshwanthRajSelvaraj/streamforge#recovery-test-and-benchmark). The worker skipped all eight duplicates. |
| [**VectorCore**](https://github.com/YeshwanthRajSelvaraj/vectorcore) · Rust, WebAssembly | [Widen the search beam](https://yeshwanthrajselvaraj.github.io/vectorcore/) and see which neighbors the graph misses. | [94.5% recall@10](https://github.com/YeshwanthRajSelvaraj/vectorcore#measurements) across 200 queries on 10,000 synthetic vectors. Median search took 222 µs versus 672 µs for an exact scan. |
| [**Feed Ranker**](https://github.com/YeshwanthRajSelvaraj/feed-ranker) · Rust | [Change the ranking weights](https://yeshwanthrajselvaraj.github.io/feed-ranker/) and inspect why two posts swap places. | [183 ms median CLI runtime](https://github.com/YeshwanthRajSelvaraj/feed-ranker#benchmarks) over 30 runs, including generation of 50,000 posts and scoring of 23,344 candidates. |
| [**ModelServe**](https://github.com/YeshwanthRajSelvaraj/modelserve) · Python, FastAPI, ONNX | [Compare batch sizes](https://yeshwanthrajselvaraj.github.io/modelserve/) under steady and bursty traffic. | [962 vs. 504 requests/s](https://github.com/YeshwanthRajSelvaraj/modelserve#benchmark) with batch limits of four and one, respectively, in waves of eight. The ASGI test excludes network time. |
| [**EdgePilot**](https://github.com/YeshwanthRajSelvaraj/edgepilot) · Go, Python, Kubernetes | [Switch placement policies](https://yeshwanthrajselvaraj.github.io/edgepilot/) to compare cost and latency when a node goes offline. | [18.31 ms median planning time](https://github.com/YeshwanthRajSelvaraj/edgepilot#benchmark) for 1,000 synthetic jobs on 500 nodes, excluding snapshot parsing. |

### When does batching help?

In [ModelServe’s nine local experiments](https://github.com/YeshwanthRajSelvaraj/modelserve/blob/HEAD/docs/results.json), batching nearly doubled throughput for bursts of eight requests. With one request at a time, throughput fell from **666 to 63 requests/s** because the service waited for more inputs. That’s why I test both arrival patterns when choosing a batch size.

## More of my work

- [LexiCore](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) — Trace a program from parsing through optimization to assembly in a C++ compiler.
- [AgroVision AI](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) — Classify leaf images offline on Android across 39 crop and disease classes with TensorFlow Lite.
- [Cloud IAM Forensics](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) — Explore identities, permissions and activity timelines from cloud access logs.

I’m interested in backend, infrastructure and applied ML engineering roles. [Connect with me on LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248).
