# Yeshwanth Raj Selvaraj

**Ex-Zepto Cloud Security Research Engineer · Distributed & ML Systems · Applied AI & AppSec**

I build fault-tolerant distributed systems, cloud security automation, and applied ML pipelines across **Go, Rust, Python, Java, C++, and Kotlin/Android**. Currently a final-year (8th semester) B.Tech CSE (Cyber Security) student at Amrita Vishwa Vidyapeetham, Chennai.

[Portfolio](https://yeshwanth-portfolio-nextjs.vercel.app/) &middot; [LinkedIn](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248) &middot; [Credly](https://www.credly.com/users/yeshwanth-raj-selvaraj) &middot; [LeetCode](https://leetcode.com/u/YeshwanthRaj/) &middot; [Interactive Browser Labs](https://yeshwanthrajselvaraj.github.io/mockdock/labs/)

---

## Experience & Research

- **Cloud Security Research Engineer, Zepto** *(Ex-Zepto · Jun 2026 – Nov 2026 · Bengaluru)*
  - Evaluated Zero Trust and defense-in-depth architectures across AWS, Kubernetes (EKS), IAM, VPC, and WAF controls.
  - Authored and enforced **5+ organization-level AWS Service Control Policies (SCPs)** to block high-risk API actions and establish preventive cloud guardrails.
  - Built **SentinelOne + Slack hyperautomation** bots for automated alert triage, false-positive reduction, and CloudTrail/SCP/cost posture telemetry.
- **AI & Cloud Services Intern, VINSINFO** *(Feb 2026 – May 2026 · Chennai)*
  - Deployed containerized workloads on **AWS EKS and Docker**, enforced least-privilege IAM, security groups, and **AWS WAF**, and implemented event-driven **AWS Lambda + API Gateway** pipelines.
- **Software Development Intern, Goklyn Pvt. Ltd** *(Sep 2025 – Dec 2025)*
  - Built full-stack applications in **React.js, Node.js, JavaScript, and Python** with Figma-to-code component fidelity and GitHub CI/CD workflows.
- **IEEE Xplore Publication** *(ICPC2T 2026, NIT Raipur)*
  - Designed an interpretable **XGBoost + LightGBM** ensemble on 2,149 clinical records (35 features), achieving **95.35% accuracy** and **0.948 ROC-AUC** with **SHAP** feature attribution (MMSE, ADL, Functional Assessment).

---

## Distributed & ML Systems (Live Browser Labs & Benchmarks)

| System | Stack | Architecture & Failure Model | Measured Benchmark |
|---|---|---|---|
| [**ShardKV**](https://github.com/YeshwanthRajSelvaraj/shardkv) | Go · gRPC · WebAssembly | Consistent hashing ring, gRPC replication, quorum reads/writes, and hinted handoff ([Lab](https://yeshwanthrajselvaraj.github.io/shardkv/)). | **7.87 µs** median replicated write (3 in-memory runs, excluding network/disk). |
| [**StreamForge**](https://github.com/YeshwanthRajSelvaraj/streamforge) | Java · Kafka · Redis | At-least-once Kafka consumer with idempotent Redis offset deduplication ([Lab](https://yeshwanthrajselvaraj.github.io/streamforge/)). | **1,000 state updates from 1,008 deliveries** (8 crash-replayed duplicates skipped). |
| [**VectorCore**](https://github.com/YeshwanthRajSelvaraj/vectorcore) | Rust · WebAssembly | Hierarchical Navigable Small World (HNSW) graph index vs exact brute-force oracle ([Lab](https://yeshwanthrajselvaraj.github.io/vectorcore/)). | **94.5% recall@10** on 10K vectors (**222 µs** median vs 672 µs exact scan). |
| [**Feed Ranker**](https://github.com/YeshwanthRajSelvaraj/feed-ranker) | Rust | Two-pass retrieval and configurable linear-weighted scoring pipeline ([Lab](https://yeshwanthrajselvaraj.github.io/feed-ranker/)). | **183 ms** median CLI runtime over 30 runs (50K posts, 23,344 scored candidates). |
| [**ModelServe**](https://github.com/YeshwanthRajSelvaraj/modelserve) | Python · FastAPI · ONNX | Dynamic microbatching scheduler with bounded queue backpressure ([Lab](https://yeshwanthrajselvaraj.github.io/modelserve/)). | **962 vs 504 req/s** (batch=4 vs batch=1 under 8-request bursts, ASGI test). |
| [**EdgePilot**](https://github.com/YeshwanthRajSelvaraj/edgepilot) | Go · Python · Kubernetes | Read-only K8s placement solver with latency constraints and cost modeling ([Lab](https://yeshwanthrajselvaraj.github.io/edgepilot/)). | **18.31 ms** median solve time for 1,000 jobs on 500 nodes (43% modeled cost drop). |

---

## Security, Forensics & Applied AI Systems

- [**Security Write-ups (Beyond Scope)**](https://github.com/YeshwanthRajSelvaraj/security-writeups) *(Markdown · GitHub Actions)*: Public showcase of vendor-neutral defensive security guides (multi-tenant auth, SSRF defense, internal gRPC, Android WebView hardening, evidence hygiene) and auto-indexed cleared disclosures.
- [**Autonomous VAPT Digital Twin**](https://github.com/YeshwanthRajSelvaraj/autonomous-vapt-digital-twin) *(Python · FastAPI · OWASP ZAP · Nuclei · Metasploit · DQN · K8s · ELK)*: Production-safe digital-twin VAPT platform using DQN reinforcement learning for multi-stage attack-path discovery and exploit validation.
- [**Cloud IAM Forensics Framework**](https://github.com/YeshwanthRajSelvaraj/cloud-iam-forensics-framework-cyberforensic) *(Python · Flask · NetworkX · Scikit-learn)*: Cross-cloud (AWS CloudTrail, Azure, GCP) identity graph analytics and ML threat classification mapped to MITRE ATT&CK.
- [**GIN-GCN-Transformer Malware Classifier**](https://github.com/YeshwanthRajSelvaraj/gin-gcn-transformer-malware-classifier) *(PyTorch · PyTorch Geometric · Speakeasy)*: Temporal API-call graph classification trained on a 58,000-sample Windows malware/benign dataset.
- [**LexiCore Compiler**](https://github.com/YeshwanthRajSelvaraj/lexicore-compiler-atcd) *(C++ · Interactive Dashboard)*: Full compilation pipeline visualizer from lexical tokens and DFA/NFA to AST, TAC, optimization, and assembly.
- [**AgroVision AI**](https://github.com/YeshwanthRajSelvaraj/AgroVision-AI) *(Android · TensorFlow Lite)*: On-device crop disease inference across 39 classes with confidence thresholding and scan history.
- [**Automated Job Search AI Agent**](https://github.com/YeshwanthRajSelvaraj/Automated-Job-Search-AI-Agent) *(Python · Playwright · LangChain · Streamlit)*: Automated resume parsing, skill matching, and portal scraping pipeline.

---

## Open-Source Developer Tools & Upstream Reviews

| Tool | Engineering Focus | Measured Metric | Links |
|---|---|---|---|
| [**Headroom**](https://github.com/YeshwanthRajSelvaraj/headroom) | Zero-dependency CPU, RAM, DNS, and storage optimizer CLI + standalone Windows executable. | Real-time working-set trim, High Performance plan, verified folder relocation. | [v0.2.1](https://github.com/YeshwanthRajSelvaraj/headroom/releases/tag/v0.2.1) &middot; [Tests](https://github.com/YeshwanthRajSelvaraj/headroom/blob/main/tests/test_headroom.py) |
| [**README Preflight**](https://github.com/YeshwanthRajSelvaraj/readme-preflight) | Offline Git-tree validator catching broken relative links, case mismatches, and invalid clone URLs. | Zero shell execution; inspects committed Git tree directly. | [v0.2.0](https://github.com/YeshwanthRajSelvaraj/readme-preflight/releases/tag/v0.2.0) &middot; [Tests](https://github.com/YeshwanthRajSelvaraj/readme-preflight/blob/main/test_preflight.py) |
| [**MockDock**](https://github.com/YeshwanthRajSelvaraj/mockdock) | OpenAPI 3 mock server with Go WebAssembly request playground. | **235 ns** route lookup (excluding HTTP). | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/) &middot; [v0.1.0](https://github.com/YeshwanthRajSelvaraj/mockdock/releases/tag/v0.1.0) |
| [**LogLens**](https://github.com/YeshwanthRajSelvaraj/loglens) | Streaming Rust log search CLI and WebAssembly viewer. | **43.1 ms** across 200K lines (50K matches). | [Demo](https://yeshwanthrajselvaraj.github.io/loglens/) &middot; [v0.1.0](https://github.com/YeshwanthRajSelvaraj/loglens/releases/tag/v0.1.0) |
| [**EnvCheck**](https://github.com/YeshwanthRajSelvaraj/mockdock/tree/envcheck) | Preflight environment key validator in Go/WASM. | **6.88 ms** configuration scan. | [Demo](https://yeshwanthrajselvaraj.github.io/mockdock/envcheck/) |

- **Upstream Reviews**: [markdown-it-py #539](https://github.com/executablebooks/markdown-it-py/pull/539#pullrequestreview-6486600604) (652 CommonMark specs diffed) &middot; [mdit-py-plugins #201](https://github.com/executablebooks/mdit-py-plugins/pull/201#pullrequestreview-6486653870) (Sphinx/MyST token audit).

---

## Technical Stack & Certifications

| Domain | Stack & Credentials |
|---|---|
| **Languages** | Python, Go, Rust, Java, Kotlin, C++, JavaScript/TypeScript, SQL |
| **Cloud & DevSecOps** | AWS (IAM, SCPs, EKS, EC2, Lambda, API Gateway, VPC, WAF, CloudTrail), Docker, Kubernetes, Terraform, CI/CD, Zero Trust |
| **Security & Forensics** | VAPT, MITRE ATT&CK, eBPF, OWASP ZAP, Nuclei, Metasploit, Burp Suite, Wireshark, Gitleaks, EXIF & Network Forensics |
| **AI / ML & Data** | PyTorch, TensorFlow/TFLite, ONNX Runtime, XGBoost, LightGBM, SHAP, LangChain, FAISS, GNNs/HGT, Kafka, Redis, PostgreSQL |
| **Certifications & Wins** | **AWS Certified Cloud Practitioner (CLF-C02)** &middot; **eJPT (INE Security)** &middot; **OCI Architect Associate, Networking & GenAI Pro** &middot; **NPTEL Cloud Computing (Elite)** &middot; **Infineon Hackathon 1st Prize (DSA Track)** &middot; **100+ LeetCode** |

---

## 🌐 Socials:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white&style=for-the-badge)](https://www.linkedin.com/in/yeshwanth-raj-selvaraj-153796248)
[![X](https://img.shields.io/badge/X-%23000000.svg?logo=X&logoColor=white&style=for-the-badge)](https://x.com/whoamiYesh)
[![Portfolio](https://img.shields.io/badge/Portfolio-%23000000.svg?logo=vercel&logoColor=white&style=for-the-badge)](https://yeshwanth-portfolio-nextjs.vercel.app/)
[![Credly](https://img.shields.io/badge/Credly-%23FF6B00.svg?logo=credly&logoColor=white&style=for-the-badge)](https://www.credly.com/users/yeshwanth-raj-selvaraj)
[![LeetCode](https://img.shields.io/badge/LeetCode-000000?style=for-the-badge&logo=LeetCode&logoColor=%23d16c06)](https://leetcode.com/u/YeshwanthRaj/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yeshselva1@gmail.com)

---

## 💻 Tech Stack:

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Shell Script](https://img.shields.io/badge/shell_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)
![Markdown](https://img.shields.io/badge/markdown-%23000000.svg?style=for-the-badge&logo=markdown&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-web-services&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=google&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)
![Playwright](https://img.shields.io/badge/-playwright-%232EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![ElasticSearch](https://img.shields.io/badge/-ElasticSearch-005571?style=for-the-badge&logo=elasticsearch)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/-Swagger-%23Clojure?style=for-the-badge&logo=swagger&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

---

## 📊 GitHub Stats:

![](https://github-readme-stats.vercel.app/api?username=YeshwanthRajSelvaraj&theme=dark&hide_border=false&include_all_commits=true&count_private=true)

![](https://streak-stats.demolab.com/?user=YeshwanthRajSelvaraj&theme=dark&hide_border=false)

![](https://github-readme-stats.vercel.app/api/top-langs/?username=YeshwanthRajSelvaraj&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)
