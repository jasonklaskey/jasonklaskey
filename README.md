# 👋 Hi, I'm Jason

DevOps engineer in Cape Town. Learning in public: self-hosting, monitoring, CI/CD and AI-assisted engineering.

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)

## 🎯 Currently

- 🤖 Learning AI tools like Claude
- 📚 Preparing for cloud and AI certification exams
- 🏗️ Building small DevOps projects in public

## 🚀 Projects

- 🔍 **Course Lens** (private, in progress): Browser extension and local helper that turn Udemy and YouTube lectures into focused study notes and flashcards. Also a study planner with Kanban boards, a study timer and phone reminders. Exports to PDF, Word or Obsidian, and includes Hoot, a chat that finds where you studied something. Runs in Docker, with your choice of AI model.
- 🏗️ [terraform-docker-starter](https://github.com/jasonklaskey/terraform-docker-starter): Terraform manages an nginx container locally. A small infrastructure-as-code starter.
- ⚙️ [github-actions-ci-demo](https://github.com/jasonklaskey/github-actions-ci-demo): CI pipeline that lints, tests and builds a Docker image for a small Python app.

## 🧰 Toolbox I'm exploring

Forks of open-source projects I'm studying and experimenting with. Credit to the original authors.

### 🏗️ Infrastructure

| Repo | What it is | Use it to |
| --- | --- | --- |
| [uptime-kuma](https://github.com/jasonklaskey/uptime-kuma) | Self-hosted monitoring tool | Get alerts when a site or service goes down |
| [coolify](https://github.com/jasonklaskey/coolify) | Self-hosted PaaS, alternative to Vercel and Heroku | Deploy apps and databases to your own server |
| [blocky](https://github.com/jasonklaskey/blocky) | DNS proxy for ad-blocking on a local network | Block ads and trackers for every device at home |

### 🤖 AI agents and skills

| Repo | What it is | Use it to |
| --- | --- | --- |
| [agents](https://github.com/jasonklaskey/agents) | Framework for building AI agents on Cloudflare | Run stateful AI agents at the edge |
| [switch](https://github.com/jasonklaskey/switch) | Self-hosted AI agent orchestration for chat platforms | Drive AI agents from your chat apps |
| [Windows-MCP](https://github.com/jasonklaskey/Windows-MCP) | MCP server for computer control on Windows | Let an AI client operate a Windows PC |
| [100x-engineer-skill](https://github.com/jasonklaskey/100x-engineer-skill) | Agent skill for generating verified code | Get AI code that is checked before you trust it |
| [unslop-anything](https://github.com/jasonklaskey/unslop-anything) | Agent skill that finds and fixes AI-looking UI | Clean up generic AI-generated interfaces |
| [ui-ux-pro-max-skill](https://github.com/jasonklaskey/ui-ux-pro-max-skill) | AI skill for UI/UX design guidance | Improve designs when building with an AI agent |

### 🛠️ Developer tools

| Repo | What it is | Use it to |
| --- | --- | --- |
| [drawdb](https://github.com/jasonklaskey/drawdb) | Online database diagram editor | Sketch a schema and export SQL |
| [rust-anything](https://github.com/jasonklaskey/rust-anything) | Incremental app rewrites to Rust with step-by-step checks | Migrate a codebase to Rust safely |
| [figcraft-snapshot](https://github.com/jasonklaskey/figcraft-snapshot) | Captures web page elements as editable FigCraft layers | Turn live web UI into editable design layers |

### 📱 Apps

| Repo | What it is | Use it to |
| --- | --- | --- |
| [Trilium](https://github.com/jasonklaskey/Trilium) | Personal knowledge base app | Keep hierarchical notes and a second brain |
| [drivecraft](https://github.com/jasonklaskey/drivecraft) | Private, open-source cloud storage client built on rclone | Sync and browse cloud storage privately |
| [cutout-app](https://github.com/jasonklaskey/cutout-app) | Offline AI background remover | Remove image backgrounds without uploading them |
| [ytm-rs](https://github.com/jasonklaskey/ytm-rs) | Native Rust desktop YouTube Music client | Play YouTube Music in a lightweight desktop app |
| [YTMS](https://github.com/jasonklaskey/YTMS) | YouTube and YouTube Music app for PS5 | Watch YouTube and play music on a PS5 |

## ⚡ Quick example

```bash
docker run -d -p 3001:3001 louislam/uptime-kuma
```

Then open `http://localhost:3001` to start monitoring your services.
