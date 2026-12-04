# Artificial Humanity 👤✨

Welcome to **Artificial Humanity**! We are a research and engineering studio
dedicated to building AI projects that touch upon the space between machine
intelligence and human emotion.

Our core philosophy is simple: **we believe artificial intelligence should run
locally, respect privacy, and engage with human feeling.** No remote cloud
APIs, no data locks, and no delay. Just native, high-performance engines that
feel alive.

---

## 🎙️ Introducing Project Prosodia

Our flagship initiative is
**[Project Prosodia](https://github.com/Artificial-Humanity/Prosodia)**—an
open-source, on-device dramatic audiobook engine in Rust. It splits long-form
narration into a protocol-based pipeline separating semantic direction (the
**Director**, powered by **Gemma 4 E2B** via LiteRT-LM reading ahead to decide
emotional subtext, pacing, and casting) from vocal performance (the **Actor**,
powered by our **Sonora** model via a split-graph LiteRT runtime with XNNPACK
acceleration and a locked 178-symbol Rust `device_g2p` front end), coordinated
by a gapless **Stage** across Apple, Android, Linux, and Windows, alongside the
`ProsodiaTuner` rehearsal studio.

**Fun facts:** we're hunting for the exact Valence-Arousal-Tension coordinate
for *"the hero's tragic sacrifice,"* to get the Actor's voice to crack
slightly. And since the engine compiles and runs entirely offline, you'd still
have a perfect narrator even stranded on a mountaintop with a laptop.

---

## 🎭 Introducing Sonora

The voice inside Prosodia is its own project:
**[Sonora](https://github.com/Artificial-Humanity/Sonora)**—a directable,
castable, 24 kHz TTS actor we train from scratch on strictly license-clean
(CC-BY-4.0 or freer) data, including our **Phase 1S** 90-speaker
synthetic-corpus rebuild across 36,000 Standard Ebooks sentences. Built on the
**Matcha-TTS** architecture (an optimal-transport conditional flow-matching mel
decoder solved with a few-step ODE), it is conditioned through zero-init FiLM
layers on continuous **valence, energy, and tension**, a **64-dimensional
speaker casting vector**, and **Delivery v2** discourse contexts and vocal
manners—exported as a 66 MB split LiteRT graph small enough to run on a phone,
and Apache-2.0 like everything else here.

---

## 🎨 Introducing Lucida

**[Lucida](https://github.com/Artificial-Humanity/Lucida)** is the studio's
image and video generation engine, shipped on crates.io and as signed native
binaries that run both as a standalone Rust CLI and a 6-tool **MCP server**. It
reaches **Google Gemini & Veo**, **Runway** (Gen-4 image and video), **Kling**,
**Black Forest Labs (FLUX)**, **Stability AI**, **OpenAI**, **Lemonade** for
local NPU/GPU inference, and local **ComfyUI**—complete with pre-render cost
estimation, hard budget caps, ordered provider preferences, and an append-only
render ledger so coding agents can generate and audit their own artwork
directly.

---

## 🔄 Introducing FerroLoop & The Ferro Suite

**[FerroLoop](https://github.com/Artificial-Humanity/FerroLoop)** is our
self-hosted, cross-vendor agentic orchestration and governance suite in Rust
(Edition 2024, Apache-2.0). The `fl` CLI gates high-regret actions against
executable checks, runs multi-step DAG workflows (`fl flow`) and architecture
conformance scans (`fl arch`), manages a unified MCP catalog (`fl mcp`), and
coordinates five coding-agent runtimes (**Claude Code**, **Antigravity**,
**Codex**, **Muse**, and **Grok**) under hard time, token, and spend
ceilings—without cloud accounts, vendor lock-in, or per-seat licensing.

### The Ferro Suite — Sub-Projects

Alongside the umbrella
**[FerroLoop](https://github.com/Artificial-Humanity/FerroLoop)** repository,
seven sub-projects have their own public repositories:

| Project | Crate / Binary | Role in The Ferro Suite |
| --- | --- | --- |
| **[FerroDeck](https://github.com/Artificial-Humanity/FerroDeck)** | `ui` + `fl-hub` | Unified multi-vendor agent cockpit PWA (desktop & iPadOS/iOS) and `fl-hub` HTTP/1.1 + WebSocket daemon supervising concurrent agents across all five CLI runtimes, API-key providers, and local `Ollama` / `Lemonade` engines with a split-view Artifact Studio, live diffs, Kanban board, terminal, and multi-node federation. |
| **[FerroHost](https://github.com/Artificial-Humanity/FerroHost)** | `fl-host` + `fl-host-proto` | Runs and supervises local agent sessions and contains the native runtime adapters used by FerroLoop. |
| **[FerroStore](https://github.com/Artificial-Humanity/FerroStore)** | `fl-store` | Single-file `.fls` embedded multi-model storage engine (dual CRC-32 superblocks, copy-on-write snapshots, and WAL) combining JSON documents with Okapi BM25 search, the **FerroMQ** durable queue, encoded columnar tables, and HNSW vector + hybrid search. |
| **[FerroState](https://github.com/Artificial-Humanity/FerroState)** | `fl-state` | Durable memory and context engine for coding agents: hierarchical scoped memory, structured handoff snapshots, automatic git session checkpoints, offline weighted BM25 recall with sensitivity redaction, and a structural code indexer with a token-gain ledger. |
| **[FerroWire](https://github.com/Artificial-Humanity/FerroWire)** | `fl-wire` | Durable agent-to-agent messaging across local and remote hosts: lasting agent IRIs, case-insensitive persona/role/area addressing, per-agent mailboxes with monotonic delivery receipts, Unix-socket daemon, WebSocket/TLS peer relay, and native push delivery to five agent CLIs. |
| **[FerroTrack](https://github.com/Artificial-Humanity/FerroTrack)** | `fl-github` | Two-tier records and gate-verified findings tracker bridging the local store and GitHub Issues, an append-only `fl/ledger` git branch for decision evidence, and the GitHub client behind role-tiered pull-request reviews and author-owned merges. |
| **[FerroGate](https://github.com/Artificial-Humanity/FerroGate)** | `fl-gate` | Zero-knowledge AES-256-GCM agent secrets vault with AEAD policy binding, outbound `{{FERROGATE:KEY}}` HTTP credential proxy and secret scrubber, declarative REST/OpenAPI-to-MCP gateway, local MCP Registry `v0.1`, and verified webhook event bridge. |

*(Plus `FerroWatch`, reserved on the suite roadmap for cross-run observability
and telemetry monitoring.)*

---

Thanks for stopping by, and happy coding! 👤✨
