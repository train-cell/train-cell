<p align="center">
  <img src="./banner.svg" alt="AKRIVOS — train-cell · finswimmer · local-first AI" width="900"/>
</p>

# John Akrivos · train-cell

**Local-first AI builder & Computer Science student.** I build apps that own their data — iOS apps, AI agents, and my own trained coding models, all running on my own hardware.

🎓 BSc **Computer Science, 3rd year** — [University of Piraeus (UNPI)](https://www.unipi.gr), Piraeus, Greece 🇬🇷

🏊 Why **train-cell**? Because I'm a competitive **finswimmer** — technical swimming with monofin & oxygen cylinder (immersion). I've raced the 400m underwater event in 2:56. Training and code, same discipline.

---

## 🤖 AI Agents — my main obsession

I live inside the agent world: I orchestrate multi-agent fleets on local models, maintain a **276+ skill master workspace (Skyd3n HQ)** with ECC directives and architecture guides, and built **CyclopsAgent** — my personal AI assistant that runs my whole AI Lab.

---

## 🏛️ SofosCoder — my own frontier coding model

> *Trained 100% locally on Apple Silicon — M5 Max, 128 GB, MLX. Zero cloud GPUs. My own model, my own rules, my own benchmarks.*

**SofosCoder isn't a fork or a fine-tune you download — it's mine, end to end.** I post-train frontier MoE models from scratch on my own machine: SFT runs that never overfit, lossless weight fusion verified bit-by-bit, DPO rounds that beat the base model head-to-head, and benchmark suites I wrote myself. I love running experiments locally — my own benchmarks, my own harnesses, my own data — and pushing **uncensored models** to their limits to see what they can really do.

| | |
|---|---|
| 🧬 **v3.4.2 · production SFT** | 44h+ run · 680/680 steps · 10.23M tokens · holdout loss **-17.27%**, strictly monotonic, zero overfitting |
| 🔒 **Lossless MoE fusion** | 32,451/32,451 keys bit-exact · 310/310 LoRA projections · MoE/MTP/visual weights SHA-256 verified |
| ⚔️ **176-trial benchmarks** | **69.3% vs 62.5%** vs pristine base · 6.0× pass-rate at max thinking tier |
| 💘 **v3.5-DPO** | length-normalized DPO + RPO · loss -19.41% · wins multi-file repo engineering |
| ⚡ **Native MTP** | 130 tok/s sustained (+22.5% over base) |
| 🧪 **Local experiments** | my own benchmarks & harnesses · uncensored models pushed to the limit |
| 📊 **Plus** | hardened benchmark suites ([bench-tc](https://github.com/train-cell/bench-tc)) · data pipelines · forensic audits |

---

## 🧠 What I've built & learned across my projects

- **Swift 6 / SwiftUI / HealthKit / watchOS** — R0lling (Meta glasses lifelogger), DIAτροφή (nutrition & recovery), L4NE Performance (deterministic training engine), LoggedInWatch (Apple Watch swim training)
- **Rust** — deterministic core engine for L4NE (PCr race predictor, protocol analytics)
- **Python / FastAPI** — LOGGED.IN athlete digital-twin platform, DevRAR, smart-mars-colony backend
- **Kotlin / Jetpack Compose / Android DSP** — [CaveFM](https://github.com/train-cell/CaveFM) (24/7 autonomous underground AI radio APK for any Android 8.0+ device with pure-Kotlin broadcast DSP, Gemini LLM & Native Audio TTS, and Spotify PKCE)
- **Local LLM training on MLX** — SFT, DPO/RPO, LoRA fusion, MoE architectures, MTP speculative decoding (SofosCoder)
- **Deterministic LLM benchmarking ([bench-tc](https://github.com/train-cell/bench-tc))** — open-source 16-pillar / 267-task frontier evaluation harness with 18 deterministic graders, 873-entry coverage matrix, SSE telemetry & TUI for Apple Silicon + frontier APIs
- **Agent orchestration** — multi-agent governance, skill systems, local STT/TTS pipelines, Meta Ray-Ban DAT capture

---

## 🛠 Tech & Languages

![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-53919F?style=for-the-badge&logo=powershell&logoColor=white)

`Swift / SwiftUI` · `Rust` · `Python` · `FastAPI` · `TypeScript` · `JavaScript` · `HTML / CSS` · `C#` · `Kotlin / Jetpack Compose` · `Java` · `Shell` · `PowerShell` · `MLX / local LLMs` · `HealthKit` · `watchOS` · `Meta DAT SDK`

---

### 📌 Projects

**Open Source** *(PRs, Issues & Discussions welcome!)*

| Project | Stack | What it is |
|---|---|---|
| [CaveFM](https://github.com/train-cell/CaveFM) | `Kotlin` · `Android` · `DSP` | 24/7 autonomous underground AI radio station — 100% self-contained native Android APK (Jetpack Compose, pure-Kotlin broadcast DSP, Gemini LLM & Native Audio TTS, Spotify PKCE) for any Android 8.0+ device |
| [bench-tc](https://github.com/train-cell/bench-tc) | `Python` · `MLX` · `TUI` | Deterministic, contamination-resistant frontier LLM benchmark harness — 267 tasks, 16 pillars, 18 graders, SSE telemetry & TUI for Apple Silicon (oMLX/Splash) + frontier APIs |
| [R0lling](https://github.com/train-cell/R0lling) | `Swift` · `iOS` · `Python` | Local-first lifelogger & AI assistant for Meta Glasses Gen 2 & iPhone (Meta DAT SDK, encrypted vault, Obsidian export, local bridge) |
| [DIATROFIPROJECT](https://github.com/train-cell/DIATROFIPROJECT) | `Swift 6` · `SwiftUI` · `HealthKit` | Offline-first iOS athletic nutrition, supplement, Apple Watch recovery & energy rhythm assistant with Gemini BYOK coach |
| [DPS.guide](https://github.com/train-cell/DPS.guide) | `TypeScript` · `PWA` · `Capacitor` | Local-first AI study assistant for Open eClass & Moodle (PWA, Android & iOS, AES-256-GCM vault, offline OCR, Ollama/Gemini tutor) |
| [DevRAR](https://github.com/train-cell/DevRAR) | `Python` · `CLI` · `HTML` | Your AI coding, rated and wrapped — private local-first developer recap for Claude Code, Codex, OpenCode, Gemini CLI & Antigravity |
| [smart-mars-colony](https://github.com/train-cell/smart-mars-colony) | `Python` · `FastAPI` · `SQLite` | University HCI project: Smart Mars Colony simulation backend with physics models, life support, greenhouses & rover missions |
| [l4ne-train-legal](https://github.com/train-cell/l4ne-train-legal) | `HTML` · `Pages` | Public Privacy Policy, Terms, Cookies & Support pages for L4NE Train |

**Private**

| Project | What it is |
|---|---|
| SofosCoder | My own frontier coding model — local post-training, benchmarks & audits |
| L4NE-Performance | Deterministic athletic training protocol logger & analytics engine (Rust + SwiftUI) |
| LOGGED.IN | Calibrated athlete digital twin & biomechanics telemetry platform |
| LOGGEDIN-B2B | B2B edition of the LoggedIn platform |
| LoggedInWatch | Swim training for Apple Watch Ultra 3 — standalone watchOS app |
| skyd3n-hq | Master workspace HQ — 276 skills, ECC directives, architecture guides |
| CyclopsAgent | Personal AI agent assistant — "my goat" |
| training-log | Python training log |

---

*Everything I build runs local-first: no clouds I don't control, no data I don't own.*

**Want to contribute or collaborate?** Open an Issue, start a Discussion on any project above, or DM me! 📩