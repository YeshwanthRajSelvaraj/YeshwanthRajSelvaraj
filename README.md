# Yeshwanth Raj Selvaraj

I build software that makes automated decisions easier to inspect, from ranking a social feed to tracing how a compiler transforms code. My background is in computer science and engineering with a specialization in cybersecurity. I'm interested in **software engineering, ML systems and cloud infrastructure**.

[Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/) &middot; [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) &middot; [Credentials](https://www.credly.com/users/yeshwanth-raj-selvaraj)

## Featured project &middot; Feed Ranker

**[Try the live demo](https://yeshwanthrajselvaraj.github.io/feed-ranker/)** &middot; [Rust source](https://github.com/YeshwanthRajSelvaraj/feed-ranker/tree/main/src) &middot; [Architecture and benchmarks](https://github.com/YeshwanthRajSelvaraj/feed-ranker#architecture)

What makes one post outrank another? I built a two-pass recommendation engine in Rust that retrieves candidates from a social graph, trending posts and shared interests. Each result shows how engagement, freshness, network distance and a low-dwell penalty affect its score.

- **Explore the tradeoff.** Raise the Active weight from 0.60 to 2.00. Post #443 moves ahead of #27. Expand both rows to see which signals changed the order.
- **Reproduce the benchmark.** With 50,000 synthetic posts, the engine scored 23,344 candidates. The complete CLI run took a median of **183 ms** across 30 local runs, including startup and data generation. [Benchmark script](https://github.com/YeshwanthRajSelvaraj/feed-ranker/blob/main/benchmark.py)

## Selected projects

| Project | Engineering focus | Explore |
| --- | --- | --- |
| [LexiCore](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) | A C++ compiler with a dashboard for following source code through parsing, type checking, optimization and assembly generation. | [Optimizer](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd/blob/HEAD/optimizer.cpp) |
| [AgroVision AI](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) | An Android app that classifies leaf images across 39 crop and disease classes using TensorFlow Lite. Inference runs offline on the device. | [App demo](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI/blob/HEAD/usage/usage.gif) |
| [Cloud IAM Forensics](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) | A Python framework that normalizes cloud access logs and visualizes identities, permissions and activity timelines for incident review. | [Analysis modules](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic/tree/HEAD/modules) |

## Get in touch

For software engineering, applied ML or cloud infrastructure opportunities, [connect with me on LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248).
