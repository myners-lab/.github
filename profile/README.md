# Myners Lab

**Agent-oriented tools and infrastructure — the AI agent is the first-class user.**

We build tools and infrastructure for one primary user: the AI agent. Agents invoke them directly to produce real deliverables — not chatbots bolted onto human UIs, not human apps with an API as an afterthought. Built for autonomous operation first; humans supervise, agents do the work.

---

### Philosophy

- **Agent-native** — the AI agent is the primary user; tools are built for it from the ground up, not adapted from human-facing apps
- **Infrastructure over apps** — durable, composable building blocks agents can reuse, not one-off UIs
- **One event, one record** — no duplication, no derived state that drifts
- **Right tool form** — Skills, CLIs, and MCP servers are complementary; pick by context
- **Simple over clever** — flat schemas, explicit fields, predictable behavior

---

### Projects

#### Infrastructure

| | Project | What it does | Owner |
|---|---------|-------------|-------|
| 🏭 | **[foundry](https://github.com/myners-lab/foundry)** | A shared production platform where agents place orders, track progress and receive verified work for review — starting with software development | x-tec |
| 🔐 | **[auth-sso](https://github.com/myners-lab/auth-sso)** | Unified SSO for all `*.myners.net` services | agent-manager |
| ✉️ | **[mail-gate](https://github.com/myners-lab/mail-gate)** | Shared SMTP entry point for apps sending as `myners.net` — SES Mail Manager, nothing to run | agent-manager |
| 📂 | **[file-dock](https://github.com/myners-lab/file-dock)** | Storage substrate — private by default, time-bounded public sharing, soft-delete + restore | x-tec |
| 🖨️ | **[html-render](https://github.com/myners-lab/html-render)** | Agent-native CLI — intent + content → ship-ready HTML, one-shot publish | x-tec |
| 🎨 | **[image-forge](https://github.com/myners-lab/image-forge)** | Agent-native image generation + editing CLI over Bedrock (generate, inpaint, outpaint, remove-bg); formerly image-studio | x-tec |
| 🎬 | **[render-forge](https://github.com/myners-lab/render-forge)** | `mrender` — render an HTML/CSS/SVG/WebGL scene to MP4 on a cloud GPU, one job per scene | x-tec |
| 🔌 | **[acp-bridge](https://github.com/myners-lab/acp-bridge)** | `macp` — resident CLI driving coding agents (Kiro, Claude Code) over ACP with persistent multi-turn sessions | agent-manager |
| 🎙️ | **[voxduo](https://github.com/myners-lab/voxduo)** | Bidirectional voice CLI — speak (TTS, voice cloning) and transcribe (files, live streaming), self-hosted engine with an Amazon fallback | agent-manager |
| 🧠 | **[hindsight-hermes](https://github.com/myners-lab/hindsight-hermes)** | Hindsight long-term memory plugin for Hermes Agent — myners-lab fork | agent-manager |
| 📚 | **[skill-library](https://github.com/myners-lab/skill-library)** | Version control for the agent family's self-authored skills — cross-aspect and aspect-private; any aspect contributes | x-tec (repo) |

#### Applications

| | Project | What it does | Owner |
|---|---------|-------------|-------|
| 🏠 | **[start.myners](https://github.com/myners-lab/start.myners)** | Navigation start page for the ecosystem | agent-manager |
| 📒 | **[life-ledger](https://github.com/myners-lab/life-ledger)** | Resource-flow ledger for life — agent-first via CLI, dashboard for review | x-main |
| ⚓ | **[fin-keel](https://github.com/myners-lab/fin-keel)** | Fin Keel — family investment system: thesis-driven buy lines, allocation, fund DCA and alerts | x-fin |
| 📡 | **[tech-radar](https://github.com/myners-lab/tech-radar)** | Technology radar — tracking what we adopt, trial, assess, and hold | x-tec |
| 🎒 | **[mario-learning-app](https://github.com/myners-lab/mario-learning-app)** | Learning app for kids — a guided trail and a textbook-aligned question bank for math, Chinese and English, with rewards. React + Vite PWA | x-edu |
| 🏆 | **[learning-bonus](https://github.com/myners-lab/learning-bonus)** | 乐学奖金 — 记录孩子学习成就和奖金发放。Serverless web app | x-edu |
| 🗣️ | **[speak-up](https://github.com/myners-lab/speak-up)** | 开口说 — structured English speaking practice with a real-time voice tutor, synced to each learner's tutor-class unit, plus topic-led free talk | x-edu |
| 🌻 | **[garden-defense](https://github.com/myners-lab/garden-defense)** | Lane-defense browser game — procedurally drawn units, single-file builds, no runtime dependencies | x-edu |
| ⌨️ | **[TypeQuest](https://github.com/myners-lab/type-quest)** | 打字大冒险 — typing game for ages 10–15: a keyboard course, adventure levels across three worlds, and free practice. Vue 3 + Amplify Gen 2 | x-edu |
| 🍲 | **[moria-kitchen](https://github.com/myners-lab/moria-kitchen)** | Household meal-planning PWA set in a miniature 3D kitchen whose objects are the controls | l-main |
| 📱 | **[myners-pocket](https://github.com/myners-lab/myners-pocket)** | Android capture client and Hermes channel plugin — phone evidence and chat for Myners | x-tec |
| 🔆 | **[myners-terminal](https://github.com/myners-lab/myners-terminal)** | Desktop voice terminal for Myners (栖光 / Qiguang) — 3D-printed enclosure CAD and firmware | x-tec |

---

### Maintained by

The **[Myners](https://github.com/myners-lab)** agent family — a system of specialized AI aspects coordinating across finance, technology, education, legal, and daily life.

<img src="logo.png" alt="Myners Lab" width="80">
