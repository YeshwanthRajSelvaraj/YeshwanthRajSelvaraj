# Yeshwanth Raj Selvaraj

**Cloud Security Research Engineer · Distributed & ML Systems · Applied AI & DevSecOps**

I design and build fault-tolerant distributed systems, cloud security automation, and applied AI infrastructure across **Go, Rust, Python, Java, and Kotlin/Android**. Currently pursuing a B.Tech in Computer Science and Engineering (Cyber Security) at Amrita Vishwa Vidyapeetham, Chennai, with industry experience across cloud security engineering, AWS/EKS infrastructure, and full-stack development.

[Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/) &middot; [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) &middot; [Credly Badges](https://www.credly.com/users/yeshwanth-raj-selvaraj) &middot; [LeetCode](https://leetcode.com/u/YeshwanthRaj/) &middot; [Browser Labs](https://yeshwanthrajselvaraj.github.io/mockdock/labs/)

---

## About Me

- **Cloud Security Research Engineer @ Zepto** *(Jun 2026 – Nov 2026)* — Researched Zero Trust and defense-in-depth architectures across AWS & Kubernetes (EKS); enforced **5+ organization-level AWS Service Control Policies (SCPs)**; engineered SentinelOne + Slack hyperautomation for security alert triage; contributed to internal CloudTrail, SCP monitoring, and cloud cost dashboards.
- **AI & Cloud Services Intern @ VINSINFO** *(Feb 2026 – May 2026)* — Deployed containerized workloads on **AWS EKS & Docker**, enforced least-privilege IAM, security groups, and **AWS WAF**, and built serverless event-driven workflows on **AWS Lambda & API Gateway**.
- **Software Development Intern @ Goklyn Pvt. Ltd** *(Sep 2025 – Dec 2025)* — Built full-stack applications in **React.js, Node.js, and Python** with Figma-to-code fidelity and automated testing workflows.
- **IEEE Xplore Published Author** *(ICPC2T 2026, NIT Raipur)* — Engineered an explainable ensemble ML pipeline (**XGBoost + LightGBM + SHAP**) on 2,149 clinical records achieving **95.35% accuracy** and **0.948 ROC-AUC**.
- **Competitive & Community Impact** — **1st Prize Winner** at Infineon Technologies Hackathon (DSA Track, 40+ participants); **100+ LeetCode** problems solved; Club Coordinator for AMIGOS Game Development Club (2023–2025).

---

## Flagship Distributed & ML Systems

Every system includes reproducible benchmarks, failure-injection tests, and an interactive browser lab.

| System | Stack | Interactive Lab | Measured Benchmark |
|---|---|---|---|
| [**ShardKV**](https://github.com/YeshwanthRajSelvaraj/shardkv) | Go · gRPC · WebAssembly | [Replica Failure Lab](https://yeshwanthrajselvaraj.github.io/shardkv/) | **7.87 µs** median replicated write across three in-memory runs (excluding network/disk). |
| [**StreamForge**](https://github.com/YeshwanthRajSelvaraj/streamforge) | Java · Kafka · Redis | [Crash Recovery Lab](https://yeshwanthrajselvaraj.github.io/streamforge/) | **1,000 updates from 1,008 deliveries** — replay-safe Redis counters skipped all 8 duplicates. |
| [**VectorCore**](https://github.com/YeshwanthRajSelvaraj/vectorcore) | Rust · WebAssembly | [HNSW Beam Lab](https://yeshwanthrajselvaraj.github.io/vectorcore/) | **94.5% recall@10** across 200 queries on 10,000 vectors (**222 µs** vs 672 µs exact scan). |
| [**Feed Ranker**](https://github.com/YeshwanthRajSelvaraj/feed-ranker) | Rust | [Ranking Weights Lab](https://yeshwanthrajselvaraj.github.io/feed-ranker/) | **183 ms** median CLI runtime over 30 runs (50,000 synthetic posts, 23,344 scored candidates). |
| [**ModelServe**](https://github.com/YeshwanthRajSelvaraj/modelserve) | Python · FastAPI · ONNX | [Microbatching Lab](https://yeshwanthrajselvaraj.github.io/modelserve/) | **962 vs 504 req/s** with batch limits 4 vs 1 under burst waves (ASGI test, excluding network). |
| [**EdgePilot**](https://github.com/YeshwanthRajSelvaraj/edgepilot) | Go · Python · Kubernetes | [Placement Simulator](https://yeshwanthrajselvaraj.github.io/edgepilot/) | **18.31 ms** median planning time for 1,000 jobs across 500 nodes (43% modeled cost reduction). |

---

## Security, AI Research & Systems Engineering

- [**Cloud IAM Forensics Framework**](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) *(Python · Flask · NetworkX · Scikit-learn)* — Multi-cloud IAM threat detection and privilege-escalation graph analytics mapped to MITRE ATT&CK across AWS CloudTrail, Azure, and GCP audit logs.
- [**LexiCore Compiler**](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) *(C++ · Interactive Pipeline)* — End-to-end compiler dashboard visualizing lexical analysis, AST, TAC, optimization, assembly, and DFA/NFA transitions.
- [**AgroVision AI**](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) *(Android · TensorFlow Lite)* — Offline edge-AI crop disease classifier across 39 classes with confidence scoring and treatment guidance.
- [**VERITY Agentic Commerce**](https://github.com/YeshwanthRajSelvaraj/VERITY-Agentic-Commerce-Razorpay) — Bounded autonomous commerce workflow engineered on Razorpay rails.
- [**Automated Job Search AI Agent**](https://github.com/YeshwanthRajSelvaraj/Automated-Job-Search-AI-Agent) *(Python · Playwright · Streamlit)* — Automated resume parsing, role-suitability scoring, and job discovery pipeline.
- [**Virtual Interview Proctor**](https://github.com/YeshwanthRajSelvaraj/Virtual-Interview-Proctor) *(Python · Computer Vision)* — Privacy-preserving remote proctoring with behavioral anomaly detection and audit reporting.

---

## Open-Source Developer Tools & Upstream Reviews

| Tool | What it does | Benchmark / Scope | Links |
|---|---|---|---|
| [**README Preflight**](https://github.com/YeshwanthRajSelvaraj/readme-preflight) | Offline Python CLI checking README links, filename case, and clone commands against the committed Git tree. | Verified offline without executing shell commands. | [v0.2.0](https://github.com/YeshwanthRajSelvaraj/readme-preflight/releases/tag/v0.2.0) &middot; [Tests](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/test_preflight.py) |
| [**MockDock**](https://github.com/YeshwanthRajSelvaraj/mockdock) | Serve OpenAPI 3 mock responses with a Go WebAssembly request playground. | **235 ns** lookup in a two-route table (excluding HTTP). | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/) &middot; [v0.1.0](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/v0.1.0) |
| [**LogLens**](https://github.com/YeshwanthRajSelvaraj/loglens) | Local log search CLI and WebAssembly viewer in Rust. | **43.1 ms** across 200,000 in-memory lines (50,000 matches). | [Demo](https://yeshwanthrajselvaraj.github.io/loglens/) &middot; [v0.1.0](https://github.com/YeshwanthRajSelvaraj/loglens/releases/tag/v0.1.0) |
| [**EnvCheck**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/envcheck) | Validate required environment keys before deployment. | **6.88 ms** preflight configuration scan. | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/envcheck/) |

**Upstream Open-Source Reviews**
- [markdown-it-py · Reference rendering](https://github.com/executablebooks/markdown-it-py/pull/539#pullrequestreview-6486600604) — Diffed 652 CommonMark specs (77 fixed, 1 tight-list whitespace edge case flagged).
- [mdit-py-plugins · Word counts](https://github.com/executablebooks/mdit-py-plugins/pull/201#pullrequestreview-6486653870) — Verified Sphinx/MyST-Parser token deltas (57 → 61 words) across 3 snapshots.

---

## Technical Stack & Certifications

| Domain | Technologies & Credentials |
|---|---|
| **Languages** | Python, Go, Rust, Java, Kotlin, C++, JavaScript/TypeScript, SQL |
| **Cloud & DevSecOps** | AWS (IAM, SCPs, EKS, EC2, Lambda, API Gateway, VPC, WAF, CloudTrail), Docker, Kubernetes, Terraform, CI/CD, Zero Trust |
| **Security & Forensics** | VAPT, MITRE ATT&CK, eBPF, OWASP ZAP, Nuclei, Metasploit, Burp Suite, Wireshark, Gitleaks, Network & EXIF Forensics |
| **AI / ML & Data** | PyTorch, TensorFlow/TFLite, ONNX Runtime, XGBoost, LightGBM, SHAP, LangChain, FAISS, GNNs/HGT, Kafka, Redis, PostgreSQL |
| **Certifications** | **AWS Certified Cloud Practitioner (CLF-C02)** &middot; **eJPT (INE Security)** &middot; **OCI Architect Associate, Networking & GenAI Professional** &middot; **NPTEL Cloud Computing (Elite)** &middot; **Cisco & Palo Alto Security** |

---

Open to **Cloud Security, Backend/Distributed Systems, DevSecOps, and Applied AI Engineering** roles. [Connect on LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248).
