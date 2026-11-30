<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e1b4b,100:0f766e&height=180&section=header&text=Tushilesh%20Borse&fontSize=42&fontColor=f8fafc&animation=twinkling&fontAlignY=38&desc=AI%2FML%20Systems%20%C2%B7%20Full-Stack%20Engineering%20%C2%B7%20AppSec&descAlignY=62&descColor=cbd5e1" />
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:1e293b,50:312e81,100:0d9488&height=180&section=header&text=Tushilesh%20Borse&fontSize=42&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=AI%2FML%20Systems%20%C2%B7%20Full-Stack%20Engineering%20%C2%B7%20AppSec&descAlignY=62&descColor=e2e8f0" />
  <img alt="Tushilesh Borse Banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e1b4b,100:0f766e&height=180&section=header&text=Tushilesh%20Borse&fontSize=42&fontColor=f8fafc&animation=twinkling&fontAlignY=38&desc=AI%2FML%20Systems%20%C2%B7%20Full-Stack%20Engineering%20%C2%B7%20AppSec&descAlignY=62&descColor=cbd5e1" />
</picture>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&repeat=true&width=720&lines=Applied+AI%2FML+%26+Deep+Learning+(PyTorch%2C+RAG%2C+CV);Security-First+Systems+%26+Reverse+Engineering;Full-Stack+APIs%2C+Browser+Automation+%26+Telemetry)](https://github.com/tkb-bit)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Live%20Site-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white)](https://tkb-bit.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-tkb--bit-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tkb-bit)
[![Email](https://img.shields.io/badge/Email-tushi.borse26%40gmail.com-0D9488?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tushi.borse26@gmail.com)

</div>

---

## Core Focus

I build practical, benchmarked engineering systems spanning **Applied AI/ML**, **Application & AI Security**, **Computer Vision & Telemetry**, and **Full-Stack Automation**, based in **Pune, Maharashtra, India**.

| Pillar | What I Build | Core Tools |
| :--- | :--- | :--- |
| **AI / ML Systems** | Hybrid retrieval pipelines, semantic caching, sequence models, time-series anomaly detection, and semantic segmentation | `PyTorch`, `FAISS`, `BM25`, `sentence-transformers`, `scikit-learn` |
| **AI & App Security** | Multi-tenant RBAC/ABAC isolation, prompt-injection defense, tamper-evident audit logs, Android RE, and browser recon | `SQLite + FTS5`, `SHA-256`, `Frida`, `Chrome MV3`, `DevTools` |
| **Full-Stack & Tooling** | Backend services, interactive telemetry dashboards, pose/biomechanics pipelines, and automated browser workflows | `Python`, `Flask`, `FastAPI`, `JavaScript`, `Plotly.js`, `MediaPipe` |

---

## Featured Engineering Projects

### 1. [RelayRAG](https://github.com/tkb-bit/smart-rag-semantic-cache) — Hybrid RAG, Semantic Caching & Cost-Aware Routing
Local-first retrieval architecture combining dense (`FAISS`) and lexical (`BM25`) search via Reciprocal Rank Fusion, paired with a SQLite-backed cosine semantic cache and a 3-tier query complexity router.

* **88.0%** Recall@10 (Hybrid RRF) on **BEIR SciFact** (5,183 abstracts)
* **9.3x** warm-cache median latency speedup (`176.4 ms` $\rightarrow$ `19.0 ms`)
* **Stack:** `Python` · `Flask` · `sentence-transformers` · `FAISS` · `BM25` · `Plotly.js`

<details>
<summary><b>Architecture & Routing Details</b></summary>

- **Hybrid Retrieval:** Merges semantic embeddings and lexical matching via Reciprocal Rank Fusion before context assembly.
- **Cost & Latency Control:** Persists semantic cache entries in SQLite and routes queries across 3 complexity tiers.

</details>

---

### 2. [VaultRAG](https://github.com/tkb-bit/permission-aware-rag) — Permission-Aware Multi-Tenant RAG
Security-hardened retrieval system designed around **pre-retrieval RBAC/ABAC vector isolation**, prompt-injection filtering, and an append-only **SHA-256 hash-chained audit ledger**.

* **0.0%** cross-tenant leakage across 1,208 partitioned documents
* **100%** prompt-injection block rate across 14 adversarial red-team canary probes
* **Stack:** `Python` · `Flask` · `sentence-transformers` · `BM25` · `SQLite Hash Chain`

<details>
<summary><b>Security Controls & Verification</b></summary>

- **Access Enforcement:** Filters candidate records by tenant/attribute permissions prior to generation.
- **Auditability:** Records access and defense events in a SHA-256 hash-linked SQLite chain.

</details>

---

### 3. [CardioTrace](https://github.com/tkb-bit/ecg-arrhythmia-detection) — ECG Arrhythmia Classification (MIT-BIH)
AAMI 5-class heartbeat classifier (`N`, `S`, `V`, `F`, `Q`) trained on a **strictly patient-disjoint** PhysioNet MIT-BIH split (`42,408` train / `22,379` test beats) with **1D Gradient Saliency** attribution and custom CSV trace support.

* **Leak-Free Split:** Patient-disjoint train/test partition to prevent subject memorization
* **Explainability:** 1D Gradient Saliency highlights waveform regions driving predictions
* **Stack:** `Python` · `PyTorch (1D-ResNet)` · `scikit-learn` · `wfdb` · `SciPy` · `Plotly.js`

> *Note: Built as an experimental research and visualization tool—not for clinical diagnosis.*

---

### 4. [OrbitalWatch](https://github.com/tkb-bit/nasa-spacecraft-anomaly-detection) — NASA Spacecraft Telemetry Anomaly Detection
Unsupervised multivariate anomaly detection across 12 **NASA SMAP & MSL (Curiosity)** telemetry channels using per-channel PyTorch LSTM predictors, EWMA error smoothing, and nonparametric dynamic thresholding (`Telemanom`).

* **Multi-Channel Coverage:** 12 SMAP and MSL telemetry streams evaluated with LSTM forecasting and an Isolation Forest baseline
* **Dynamic Thresholding:** EWMA smoothing paired with nonparametric dynamic bounds and interactive Plotly inspection
* **Stack:** `Python` · `PyTorch (LSTM)` · `scikit-learn` · `Pandas` · `Plotly.js`

---

### 5. [RedRoverSeg](https://github.com/tkb-bit/mars-terrain-segmentation) — Mars Rover Terrain Semantic Segmentation
Pixel-level terrain segmentation (`Soil`, `Bedrock`, `Sand`, `Big Rock`) and rover traversability hazard estimation using a 4-level **PyTorch U-Net** trained on **NASA/JPL AI4Mars** consensus imagery.

* **89.95%** pixel accuracy and **60.57%** mIoU on held-out evaluation frames
* **Traversability Scoring:** Converts segmented terrain masks into hazard guidance for navigation
* **Stack:** `Python` · `PyTorch (U-Net)` · `Pillow` · `Flask`

---

## Multi-Language Systems & Full-Stack Engineering

| Project | Language | Highlight |
| :--- | :--- | :--- |
| **[PulseGate — Distributed Rate-Limiter Gateway](https://github.com/tkb-bit/go-distributed-rate-limiter-gateway)** | `Go` | Concurrent Token Bucket & Sliding Window reverse proxy with Circuit Breaker protection, Prometheus `/metrics`, and burst simulator UI |
| **[AegisRust — Secrets & Auth-Log Scanner](https://github.com/tkb-bit/rust-secrets-log-scanner)** | `Rust` | Zero-dependency multi-threaded credential & Shannon entropy scanner with brute-force IP burst detection and SARIF 2.1.0 output |
| **[SprintSync — Real-Time Collaborative Kanban](https://github.com/tkb-bit/ts-realtime-collab-kanban)** | `TypeScript` · `React` | Strict TypeScript full-stack sprint board with live WebSocket delta synchronization, story-point metrics, and Vite production bundle |
| **[TickCore — Low-Latency Limit Order Book](https://github.com/tkb-bit/cpp-orderbook-matching-engine)** | `C++20` | Price-time priority matching engine (Limit, Market, IOC, `O(1)` cancel) benchmarked at **865,066 orders/sec** with HTTP depth viewer |

---

## More Repositories

| Repository | Description | Primary Stack |
| :--- | :--- | :--- |
| **[APK-MCP](https://github.com/tkb-bit/APK-MCP)** | Async SQLite+FTS5-indexed Android APK reverse-engineering MCP server with Frida instrumentation, security auditing, and ARM64 tooling | `Python`, `SQLite FTS5`, `Frida`, `ARM64` |
| **[WebPilotpro](https://github.com/tkb-bit/WebPilotpro)** | Chrome Manifest V3 autonomous browser automation agent with batched actions and DevTools security recon mode | `JavaScript`, `Chrome MV3`, `DevTools` |
| **[AI Physiotherapy & Pose Detection System](https://github.com/tkb-bit/AI-Enabled-Automated-Physiotherapy-Pose-Detection-System)** | Real-time pose tracking, biomechanical form evaluation, and exercise feedback platform | `Python`, `MediaPipe`, `OpenCV` |
| **[Portfolio Website](https://github.com/tkb-bit/portfolio)** | Personal developer showcase ([tkb-bit.github.io/portfolio](https://tkb-bit.github.io/portfolio/)) | `HTML`, `CSS`, `JavaScript` |

---

## Tech Stack

| Category | Tools & Frameworks |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) |
| **AI / ML & CV** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) `FAISS` `sentence-transformers` `MediaPipe` `WFDB` |
| **Web & Systems** | ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) `WebSockets` `Pandas` `Plotly.js` |
| **Security & Ops** | ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) `Frida` `Burp Suite` `Nmap` `Wireshark` |

---

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=tkb-bit&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=tkb-bit&show_icons=true&theme=default&hide_border=true" />
  <img alt="GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=tkb-bit&show_icons=true&theme=tokyonight&hide_border=true" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=tkb-bit&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=tkb-bit&layout=compact&theme=default&hide_border=true" />
  <img alt="Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tkb-bit&layout=compact&theme=tokyonight&hide_border=true" />
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=tkb-bit&theme=tokyonight&hide_border=true&background=0d1117" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=tkb-bit&theme=default&hide_border=true" />
  <img alt="GitHub Streak" src="https://streak-stats.demolab.com?user=tkb-bit&theme=tokyonight&hide_border=true" />
</picture>

</div>
