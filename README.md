# Yeshwanth Raj Selvaraj

**Software engineer focused on distributed systems, search and ML infrastructure.**

I build services in Go, Rust, Java and Python. My background is in computer science and engineering with a specialization in cybersecurity. I’m interested in how systems behave when a replica falls behind, a consumer restarts or traffic arrives in bursts.

[Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/#projects) · [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) · [Credentials](https://www.credly.com/users/yeshwanth-raj-selvaraj)

## Try a replica failure in 30 seconds

In [**ShardKV’s browser demo**](https://yeshwanthrajselvaraj.github.io/shardkv/), take one green replica offline. Change the value and press **PUT**. The other two replicas acknowledge the write. Bring the missing replica back and press **GET** to watch the read repair its stale copy.

[Read the Go implementation](https://github.com/YeshwanthRajSelvaraj/shardkv) · [Inspect the failure tests](https://github.com/YeshwanthRajSelvaraj/shardkv/blob/HEAD/smoke.py)

## Selected engineering projects

Each project links to its source. The results come from local experiments. Follow a result to see the workload and how to reproduce it.

| Project | Try the demo | Measured result |
| --- | --- | --- |
| [**ShardKV**](https://github.com/YeshwanthRajSelvaraj/shardkv) · Go, gRPC | [Lose a replica](https://yeshwanthrajselvaraj.github.io/shardkv/) and test when writes can still succeed. | [7.87 µs per replicated write](https://github.com/YeshwanthRajSelvaraj/shardkv#benchmarks), median of three in-memory runs excluding network and disk. |
| [**StreamForge**](https://github.com/YeshwanthRajSelvaraj/streamforge) · Java, Kafka, Redis | [Replay a consumer crash](https://yeshwanthrajselvaraj.github.io/streamforge/) between a Redis update and a Kafka offset commit. | [1,000 updates from 1,008 deliveries](https://github.com/YeshwanthRajSelvaraj/streamforge#recovery-test-and-benchmark). The worker skipped all eight duplicates. |
| [**VectorCore**](https://github.com/YeshwanthRajSelvaraj/vectorcore) · Rust, WebAssembly | [Widen the search beam](https://yeshwanthrajselvaraj.github.io/vectorcore/) and see which neighbors the graph misses. | [94.5% recall@10](https://github.com/YeshwanthRajSelvaraj/vectorcore#measurements) across 200 queries on 10,000 synthetic vectors. Median search took 222 µs versus 672 µs for an exact scan. |
| [**Feed Ranker**](https://github.com/YeshwanthRajSelvaraj/feed-ranker) · Rust | [Change the ranking weights](https://yeshwanthrajselvaraj.github.io/feed-ranker/) and inspect why two posts swap places. | [183 ms median CLI runtime](https://github.com/YeshwanthRajSelvaraj/feed-ranker#benchmarks) over 30 runs, including generation of 50,000 posts and scoring of 23,344 candidates. |
| [**ModelServe**](https://github.com/YeshwanthRajSelvaraj/modelserve) · Python, FastAPI, ONNX | [Compare batch sizes](https://yeshwanthrajselvaraj.github.io/modelserve/) under steady and bursty traffic. | [962 vs. 504 requests/s](https://github.com/YeshwanthRajSelvaraj/modelserve#benchmark) with batch limits of four and one, respectively, in waves of eight. The ASGI test excludes network time. |
| [**EdgePilot**](https://github.com/YeshwanthRajSelvaraj/edgepilot) · Go, Python, Kubernetes | [Switch placement policies](https://yeshwanthrajselvaraj.github.io/edgepilot/) to compare cost and latency when a node goes offline. | [18.31 ms median planning time](https://github.com/YeshwanthRajSelvaraj/edgepilot#benchmark) for 1,000 synthetic jobs on 500 nodes, excluding snapshot parsing. |

## When does batching help?

In [ModelServe’s nine local experiments](https://github.com/YeshwanthRajSelvaraj/modelserve/blob/HEAD/docs/results.json), batching nearly doubled throughput for bursts of eight requests. With one request at a time, throughput fell from **666 to 63 requests/s** because the service waited for more inputs. That’s why I test both arrival patterns when choosing a batch size.

## More of my work

- [LexiCore](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) — Trace a program from parsing through optimization to assembly in a C++ compiler.
- [AgroVision AI](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) — Classify leaf images offline on Android across 39 crop and disease classes with TensorFlow Lite.
- [Cloud IAM Forensics](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) — Explore identities, permissions and activity timelines from cloud access logs.

I’m interested in backend, infrastructure and applied ML engineering roles. [Connect with me on LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248).
