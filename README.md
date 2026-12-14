<p align="center">
  <img src="./banner.svg" alt="Aymane Amounas, lethebyte" width="100%">
</p>

# Aymane Amounas

I'm a Computer Science student at Al Akhawayn University, on the cybersecurity and AI track, learning software engineering by building real projects.

Software increasingly acts on behalf of people. I build and break the layer that decides what it is allowed to do: agents where the model proposes and a runtime decides, tools that keep working on your own machine, and security reviews that read the code.

> Be the engineer who secures the place where minds and machines meet.

## Public projects

| Project | What it does | Stack | Where it stands |
|---|---|---|---|
| [jarvS](https://github.com/aymane-amounas/jarvS) | Local AI agent. A Python/LangGraph agent proposes tool calls; a Rust runtime allows them, holds them for approval, or denies them. | Rust, Python, Ollama, SQLite | v0.1.0. Recorded session where the workspace guard still blocks a write after it was approved. |
| [WekI](https://github.com/aymane-amounas/WekI) | Offline Wikipedia: a Kiwix ZIM base plus a synced overlay of articles that changed since. | Python, FastAPI, SQLite, libzim | Experimental, single user. Works for Simple English Wikipedia, not yet for full English. |
| [Canvas Course Downloader](https://github.com/aymane-amounas/Canvas-Course-Downloader) | Archives Canvas course material to disk, with host pinning, SSRF guards and resumable downloads. | Python | Usable CLI. CI on Python 3.10 to 3.13. |

## In progress, not public yet

- **AgentTrace**: tracing for agent runs. Rust SDK with argument redaction, a SQLite collector, and a waterfall viewer.
- **mcpbait**: runs a coding agent against a hostile MCP server in a Docker sandbox to see whether it leaks a planted secret. Early prototype: the harness is built and unit-tested; nothing has run against a live model yet.
- **PhishLab**: offline phishing investigation. Parses suspicious email, defangs indicators, inspects attachments without executing them.
- **venusAgent**: a single-binary Rust agent runtime with provider adapters and permission profiles.
- **homelab-ig**: a one-command homelab and isolated security lab for a single small machine, with a `lab` operations CLI, container hardening audits and encrypted backups.
- **neuro**: my neuroscience track toward neurosecurity, with small runnable models (integrate-and-fire and Hodgkin-Huxley neurons, Hopfield memory, a toy EEG classifier).

## Security work

Pre-launch security review of a student journal platform: six merged pull requests covering authentication, session handling, confidentiality and dependency patching. The repository is private.

## What I work in

Rust for the parts that enforce rules (jarvS runtime, AgentTrace, venusAgent). Python for agents, tooling and services (jarvS, WekI, PhishLab). TypeScript for mcpbait. Go and React for my portfolio. SQLite wherever state has to survive a restart. Ollama for local models.

## Find me

| Who | Where |
|---|---|
| Aymane, the person and the journey | [LinkedIn](https://www.linkedin.com/in/aymane-amounas), [YouTube](https://www.youtube.com/@amounas.mp4), [Instagram](https://www.instagram.com/amounas.mp4) |
| Lethebyte, the technical work | [X](https://x.com/lethebyte), [Instagram](https://www.instagram.com/lethebyte) |

---
<sub>Built by [lethebyte](https://github.com/aymane-amounas)</sub>
