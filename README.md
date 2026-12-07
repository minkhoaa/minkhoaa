<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-banner-light.png" />
  <img alt="Tu Minh Khoa — Software Engineer: Distributed Backend, AI Agents & Systems Tooling" src="./assets/profile-banner-dark.png" width="100%" />
</picture>

Building distributed `.NET 10` / Python backends, AI agents, and Rust / TypeScript systems tooling. VNUHCM-UIT Software Engineering '27 · Previously Software Engineer at TISOHA Software Solutions (`Dec 2025 – Sep 2026`), Ho Chi Minh City.

---

## Selected Systems

| Project | Core Architecture / Problem | Stack | Verified Signal | Repo |
|---|---|---|---|---|
| **Project_Langfens_Microservice** | Distributed IELTS platform (13 runtime components: YARP gateway, 10 .NET 10 services, FastAPI AI service, TS RQ2 harness; 9 PostgreSQL DBs, RabbitMQ EF Outbox, Qdrant RAG, Whisper STT). Team of 2 (`97.7%` commits). | `.NET 10`, `Python`, `TypeScript`, `RabbitMQ`, `PostgreSQL`, `Qdrant` | `447` .NET + `337` pytest + `259/259` harness; `20/20` red-team; `91/91` QA-01; RAG `R@5 90.0%` | [GitHub](https://github.com/minkhoaa/Project_Langfens_Microservice) |
| **peerzee-fullstack** | Solo real-time AI social discovery platform (WebRTC signaling, in-memory mutex match queue, Redis presence, pgvector similarity, CUDA `whisper.cpp` sidecar, 3-node TS workflow + Gemini Wingman). | `Next.js 16`, `NestJS 11`, `MikroORM`, `pgvector`, `Redis`, `WebRTC` | `51/51` Jest + `1/1` e2e; `9.57 ms` P50 `pgvector` CTE (`N=1,000`); `2.29 ms` P50 mutex queue (`500` profiles); `0.0353 ms` mean OPEN circuit | [GitHub](https://github.com/minkhoaa/peerzee-fullstack) |
| **tau-agent** | 10-crate Rust coding agent runtime; SQLite BLAKE3 KV-cache lock, pure-Rust `.tau/shadow.git`, Lua 5.4, Linux PTY PGID. Solo (`92` commits; pending initial push). | `Rust`, `SQLite`, `Lua 5.4` | `506/506` tests (`65` suites), `0` clippy; `11.37 MiB` binary; `0.86 ms` cold start, `8.10 MiB` idle RSS | [GitHub](https://github.com/minkhoaa/tau-agent) *(pending initial push)* |
| **kaze-dots** | Solo native Rust Wayland shell (`kaze-shell`, 28 crates, `wl_shm`/GLES2 rendering, `ext-session-lock-v1` + `libpam`, Luau 128 MiB sandbox) and Hyprland Lua/CLI tooling. | `Rust`, `Wayland`, `Lua / Luau`, `Hyprland`, `Linux` | `854 passed (1 ignored)` Rust workspace + `185/185` Lua tests; `28` crates; `2.218 ms` P50 OSD CPU raster; `0` clippy/shellcheck errors | [GitHub](https://github.com/minkhoaa/kaze-dots) |
| **oh-my-tui** | Solo presentation-only TUI cockpit (`HStack` viewport docking, 7 presets, `MotionCoordinator`, `chafa-wasm` rasterizer, fail-closed native guards). | `TypeScript`, `Node.js 22+`, `chafa-wasm`, `npm` | `npm v0.1.2` (`794` downloads/30d); `721/721` unit + `267/267` host-compat; `0.066 ms` frame median | [GitHub](https://github.com/minkhoaa/oh-my-tui) |
| **ktube** | Solo ad-free YouTube web client (`Bun` + `Express 5` dual `WEB`/`VISIONOS` InnerTube BFF, `14` LRU caches, HLS manifest rewriting, `Preact 11` + `Hls.js` DOM-reparented player). `57` solo commits. | `Bun`, `Express 5`, `Preact 11`, `Hls.js`, `TypeScript` | `35/35` offline tests (`+ 18` live-gated); `0` typecheck errors across `56` files; `254 ms` UI build | [GitHub](https://github.com/minkhoaa/ktube) |

**Case Studies & Package:** [Editorial Portfolio & Case Studies](https://porfolio-inky-two.vercel.app/) ([source](https://github.com/minkhoaa/porfolio)) · [oh-my-tui on npm](https://www.npmjs.com/package/oh-my-tui)

---

[Portfolio](https://porfolio-inky-two.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/min-khoaa) · [Email](mailto:tukhoa040505@gmail.com)
