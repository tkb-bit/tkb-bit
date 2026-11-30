# Hi, I'm Tushilesh Borse 👋

### AI/ML Systems Developer · Full-Stack Engineer · Application Security Enthusiast

I build practical, end-to-end software across **Applied AI/ML**, **Security-Aware Systems**, **Computer Vision**, and **Web Automation**. Based in Pune, Maharashtra, India, I focus on shipping tested, reproducible engineering projects powered by open-source tooling.

- 🤖 **AI / Machine Learning**: PyTorch deep learning (1D-ResNet, LSTM, U-Net), Hybrid RAG, Semantic Caching, and Time-Series Anomaly Detection
- 🔐 **AI & App Security**: Multi-tenant RBAC/ABAC retrieval isolation, prompt-injection defense, Android reverse-engineering tooling, and browser pentesting
- 🌐 **Full-Stack & Automation**: Python (Flask, FastAPI), JavaScript (Chrome MV3, Node.js), SQLite/FAISS, and interactive telemetry interfaces
- 🔗 **Portfolio**: [tkb-bit.github.io/portfolio](https://tkb-bit.github.io/portfolio/)

---

## 🚀 Featured AI/ML & Security Projects

### 1. [RelayRAG — Smart RAG with Semantic Caching & Cost-Aware Routing](https://github.com/tkb-bit/smart-rag-semantic-cache)
Local-first Hybrid RAG (`FAISS` + `BM25` + Reciprocal Rank Fusion) paired with a SQLite-persisted cosine semantic cache and 3-tier complexity router, benchmarked on **BEIR SciFact** (5,183 abstracts).
- **Measured Performance**: 88.0% Recall@10 (Hybrid RRF), 9.3x warm-cache median latency speedup (`176.4 ms` → `19.0 ms`).
- **Stack**: Python, Flask, `sentence-transformers`, FAISS, BM25, Plotly.js

### 2. [VaultRAG — Permission-Aware Multi-Tenant RAG](https://github.com/tkb-bit/permission-aware-rag)
Security-first Multi-Tenant RAG enforcing **pre-retrieval RBAC/ABAC vector isolation**, prompt-injection filtering, and a **SHA-256 hash-chained audit ledger**.
- **Measured Security**: 0.0% cross-tenant leakage and 100% prompt-injection block rate across 14 adversarial red-team canary probes over 1,208 partitioned documents.
- **Stack**: Python, Flask, `sentence-transformers`, BM25, SQLite Audit Chain

### 3. [CardioTrace — ECG Arrhythmia Classification (MIT-BIH)](https://github.com/tkb-bit/ecg-arrhythmia-detection)
AAMI 5-class heartbeat classifier (`N`, `S`, `V`, `F`, `Q`) trained on a **strictly patient-disjoint** PhysioNet MIT-BIH split (`42,408` train / `22,379` test beats) with **1D Gradient Saliency** beat attribution and custom CSV trace support. *(Experimental research tool only.)*
- **Stack**: Python, PyTorch (1D-ResNet), scikit-learn (Random Forest baseline), `wfdb`, SciPy, Plotly.js

### 4. [OrbitalWatch — NASA Spacecraft Telemetry Anomaly Detection](https://github.com/tkb-bit/nasa-spacecraft-anomaly-detection)
Unsupervised multivariate anomaly detection across 12 **NASA SMAP & MSL (Curiosity)** telemetry channels using per-channel PyTorch LSTM predictors, EWMA smoothing, and nonparametric dynamic thresholding (`Telemanom`).
- **Stack**: Python, PyTorch (LSTM), scikit-learn (Isolation Forest baseline), Pandas, Plotly.js

### 5. [RedRoverSeg — Mars Rover Terrain Semantic Segmentation](https://github.com/tkb-bit/mars-terrain-segmentation)
Pixel-level semantic segmentation (`Soil`, `Bedrock`, `Sand`, `Big Rock`) and rover traversability hazard scoring using a 4-level **PyTorch U-Net** trained on **NASA/JPL AI4Mars** consensus imagery (`89.95%` pixel accuracy, `60.57%` mIoU on held-out frames).
- **Stack**: Python, PyTorch (U-Net), Pillow, Flask

---

## 🛠️ Additional Engineering & Security Repositories

- **[APK-MCP](https://github.com/tkb-bit/APK-MCP)** — Async SQLite+FTS5-indexed Android APK reverse-engineering MCP server with Frida instrumentation, security auditing, and ARM64 tooling.
- **[WebPilotpro](https://github.com/tkb-bit/WebPilotpro)** — Chrome Manifest V3 autonomous browser automation agent with batched execution and DevTools security recon mode.
- **[AI Physiotherapy & Pose Detection System](https://github.com/tkb-bit/AI-Enabled-Automated-Physiotherapy-Pose-Detection-System)** — Real-time MediaPipe pose tracking, biomechanical form evaluation, and exercise assessment platform.
- **[Portfolio Website](https://github.com/tkb-bit/portfolio)** — Personal developer portfolio ([live site](https://tkb-bit.github.io/portfolio/)).

---

## 🧰 Technical Stack

| Domain | Technologies |
|:---|:---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **AI / ML & CV** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) `FAISS` `Sentence-Transformers` `MediaPipe` `WFDB` |
| **Web & Data** | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) `Pandas` `Plotly.js` |
| **Security & Tooling** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) `Frida` `Burp Suite` `Nmap` `Wireshark` |

---

## 📊 GitHub Statistics

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=tkb-bit&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=tkb-bit&layout=compact&theme=tokyonight&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=tkb-bit&theme=tokyonight&hide_border=true)

</div>

---

## 🤝 Connect

- **GitHub**: [@tkb-bit](https://github.com/tkb-bit)
- **Portfolio**: [tkb-bit.github.io/portfolio](https://tkb-bit.github.io/portfolio/)
- **Email**: `tushi.borse26@gmail.com`
