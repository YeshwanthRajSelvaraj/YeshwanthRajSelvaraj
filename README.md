# Yeshwanth Raj Selvaraj

I build distributed services, search engines and ML infrastructure in Rust, Go, Java and Python. My background is in computer science and engineering with a specialization in cybersecurity.

[Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/#projects) &middot; [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) &middot; [Credentials](https://www.credly.com/users/yeshwanth-raj-selvaraj)

## Six systems you can try

**Start with [ShardKV](https://yeshwanthrajselvaraj.github.io/shardkv/)** to see a stale replica recover after an outage, or [VectorCore](https://yeshwanthrajselvaraj.github.io/vectorcore/) to compare approximate search against an exact scan.

Each project name links to the source. The measurements below come from local experiments. Follow the benchmark links for workloads, limitations and reproduction steps.

| Project | What I measured | Explore |
| --- | --- | --- |
| [**Feed Ranker**](https://github.com/YeshwanthRajSelvaraj/feed-ranker)<br>Rust | **183 ms** &middot; Median CLI runtime over 30 runs, including data generation. The ranker scored 23,344 candidates from 50,000 synthetic posts. | [Demo](https://yeshwanthrajselvaraj.github.io/feed-ranker/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/feed-ranker#benchmarks) |
| [**ShardKV**](https://github.com/YeshwanthRajSelvaraj/shardkv)<br>Go / gRPC | **7.87 µs** &middot; Median replicated write across three in-memory benchmark runs. Network and disk time are excluded. | [Demo](https://yeshwanthrajselvaraj.github.io/shardkv/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/shardkv#benchmarks) |
| [**StreamForge**](https://github.com/YeshwanthRajSelvaraj/streamforge)<br>Java / Kafka / Redis | **8 replays skipped** &middot; After a consumer restart, Redis counted 1,000 updates from 1,008 deliveries. The median duplicate check took 586 µs over loopback. | [Demo](https://yeshwanthrajselvaraj.github.io/streamforge/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/streamforge#recovery-test-and-benchmark) |
| [**VectorCore**](https://github.com/YeshwanthRajSelvaraj/vectorcore)<br>Rust / WebAssembly | **94.5% recall@10** &middot; Across 200 queries on 10,000 synthetic vectors, median search time was 222 µs at beam width 80 versus 672 µs for an exact scan. | [Demo](https://yeshwanthrajselvaraj.github.io/vectorcore/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/vectorcore#measurements) |
| [**EdgePilot**](https://github.com/YeshwanthRajSelvaraj/edgepilot)<br>Go / Python / Kubernetes | **18.31 ms** &middot; Median planning time for 1,000 synthetic jobs on 500 nodes across three runs. Snapshot parsing is excluded. | [Demo](https://yeshwanthrajselvaraj.github.io/edgepilot/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/edgepilot#benchmark) |
| [**ModelServe**](https://github.com/YeshwanthRajSelvaraj/modelserve)<br>Python / FastAPI / ONNX | **961.6 requests/s** &middot; At eight requests per wave, a batch limit of four beat 504 requests/s for individual calls in a local ASGI test without network traffic. | [Demo](https://yeshwanthrajselvaraj.github.io/modelserve/) &middot; [Benchmark](https://github.com/YeshwanthRajSelvaraj/modelserve#benchmark) |

## More projects

| Project | Engineering focus | Explore |
| --- | --- | --- |
| [LexiCore](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) | A C++ compiler with a dashboard for following source code through parsing, type checking, optimization and assembly generation. | [Optimizer](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd/blob/HEAD/optimizer.cpp) |
| [AgroVision AI](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) | An Android app that classifies leaf images across 39 crop and disease classes using TensorFlow Lite. Inference runs offline on the device. | [App demo](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI/blob/HEAD/usage/usage.gif) |
| [Cloud IAM Forensics](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) | A Python framework that normalizes cloud access logs and visualizes identities, permissions and activity timelines for incident review. | [Analysis modules](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic/tree/HEAD/modules) |

## Get in touch

For software engineering, applied ML or cloud infrastructure opportunities, [connect with me on LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248).
