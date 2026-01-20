# windows-ai-dev-setup
A Windows-based AI and Data Science setup using WSL2 that provides a native Linux workflow with Docker, local LLMs, and modern data tools.
# 🖥️ Windows Setup for AI & Data Science (WSL2)

This repository documents my **Windows-based AI & Data Science development setup**, designed to provide the **same workflow and reliability as macOS/Linux**, using **WSL2 (Windows Subsystem for Linux)**.

The goal is a **clean, modern, and production-grade environment** for AI, ML, data engineering, and local LLM development.

## 🧠 Core Philosophy
> **Windows is used only for UI and editing.  
> All development and services run inside Linux (WSL2).**

This avoids:
- Windows path issues
- Docker instability
- Dependency conflicts
And provides:
- Linux performance
- Identical commands to macOS/Linux tutorials
- Cloud-ready workflows
## 🧱 Foundation Layer

### 1️⃣ WSL2 (Ubuntu)
WSL2 runs a **real Linux kernel** inside Windows.
- Ubuntu is the primary development environment
- All tools run inside Linux
- Same experience as macOS or cloud VMs

This replaces:
- Native Windows tooling
- macOS Homebrew-based setups

### 2️⃣ System Package Manager (APT)
Ubuntu’s `apt` package manager is used instead of Homebrew.
Used to install:
- `git`
- `gcc`
- `docker`
- `redis`
- `neo4j`
- core system libraries
Equivalent to:
```bash
brew install ...

🐳 Containers & Services
3️⃣ Docker (Inside WSL)
Docker runs natively inside Linux, not Windows.
Benefits:
Stable networking
No Docker Desktop required
Same behavior as Docker on macOS/Linux
Used for:
Open WebUI
Future AI services
Microservices

🧠 AI Runtime
4️⃣ Ollama (Local LLM Engine)
Ollama provides a local runtime for large language models.
Downloads and runs models (LLaMA, Mistral, etc.)
Exposes a local API
Used by Open WebUI and Python applications
No cloud dependency
Equivalent to Ollama on macOS.

5️⃣ Open WebUI
Open WebUI runs as a Docker container.
Web interface available at:
http://localhost:8080
Connects to Ollama automatically
Provides a ChatGPT-style UI for local models
Accessed from a Windows browser while running inside Linux.

🗄️ Data & Memory Layer
6️⃣ Redis
Redis is used for:
Caching
Session storage
AI state and fast memory
Runs as a Linux service inside WSL.

7️⃣ Neo4j (Graph Database)
Neo4j is used for:
Knowledge graphs
Graph-based AI memory
Relationship modeling
Runs inside WSL and exposes:
Bolt protocol (7687) for applications
Browser UI is optional in WSL environments
This mirrors how Neo4j is commonly deployed on servers or cloud infrastructure.

🐍 Python Tooling
8️⃣ uv — Modern Python Environment Manager
UV replaces traditional Python tooling:
pip
conda
pyenv
Benefits:
Fast dependency resolution
Per-project isolated environments
Clean and reproducible setups
Same workflow as macOS/Linux.

🌐 Role of Windows
Windows are used only for:
Browser access (Open WebUI, documentation)
Editors (VS Code)
Terminal window (Windows Terminal)
All computation and services run inside Linux.

🧠 One-Line Summary
“On Windows, I use WSL2 to run a native Linux environment where Docker, Ollama, Redis, and Neo4j operate exactly like macOS or cloud Linux systems, while Windows is used only for UI and editing.”

✅ Result
This setup provides:
A Mac/Linux-equivalent development experience on Windows
Stable AI and data tooling
Cloud-ready workflows
Clean separation between OS and development stack

🔴 **🟥 WE ARE DONE**
If you want next, I can:
- Add an **architecture diagram**
- Add **setup commands section**
- Turn this into a **portfolio project README**
- Optimize wording for **resume / LinkedIn**
Just tell me 👍

