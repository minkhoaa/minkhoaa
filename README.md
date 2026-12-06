# Tu Minh Khoa

**Software Engineer — Distributed Backend, AI Systems & Systems Tooling**  
Building distributed .NET 10 / Python backends, speech ML inference pipelines, and Rust / TypeScript systems tooling. VNUHCM-UIT Software Engineering '27 · Previously Software Engineer at TISOHA Software Solutions (`Dec 2025 – Sep 2026`), Ho Chi Minh City.

---

## Selected Systems

| Project | Core Architecture / Problem | Stack | Verified Signal | Repo |
|---|---|---|---|---|
| **Project_Langfens_Microservice** | Distributed IELTS platform (13 runtime components: YARP gateway, 10 .NET 10 services, FastAPI AI service, TS generation harness; 9 PostgreSQL DBs, RabbitMQ EF Outbox, Qdrant RAG). Team of 2 (`97.7%` commits). | `.NET 10`, `Python`, `TypeScript`, `RabbitMQ`, `PostgreSQL`, `Qdrant` | `447` .NET + `337` pytest + `3,544` Node harness tests; `91/91` QA-01; `20/20` red-team; RQ2 verifier `120/120` (`F1 1.000`) | [GitHub](https://github.com/minkhoaa/Project_Langfens_Microservice) |
| **l2-english-phoneme-mdd** | Solo phoneme-level L2 pronunciation diagnosis (frozen XLSR-53 6-layer fusion, 75/75 IPA-to-ARPAbet-39 rules, 3-seed BiGRU, Platt-scaled gap calibration). | `PyTorch`, `XLSR-53`, `BiGRU`, `Python` | `66.24%` Held-6 / `69.02%` EpaDB F1; `155.8 ms` GPU P50 (`44.30 ms` CPU `score_frames` P50); `491/491` + `506/506` parity; `83` pytest | [GitHub](https://github.com/minkhoaa/l2-english-phoneme-mdd) |
| **peerzee-fullstack** | Solo real-time AI social discovery platform (WebRTC signaling, in-memory mutex match queue, Redis presence, pgvector similarity, CUDA `whisper.cpp` sidecar, 3-node TS workflow + Gemini Wingman). | `Next.js 16`, `NestJS 11`, `MikroORM`, `pgvector`, `Redis`, `WebRTC` | `51/51` Jest + `1/1` e2e; `9.57 ms` P50 `pgvector` CTE (`N=1,000`); `2.29 ms` P50 mutex queue (`500` profiles); `0.0353 ms` mean OPEN circuit | [GitHub](https://github.com/minkhoaa/peerzee-fullstack) |
| **oh-my-tui** | Solo presentation-only TUI cockpit for Pi coding agent (`HStack` viewport docking, 7 presets, `MotionCoordinator`, `chafa-wasm` rasterizer, fail-closed native guards). | `TypeScript`, `Node.js 22+`, `chafa-wasm`, `npm` | `v0.1.2` (`794` monthly npm downloads); `721/721` unit + `267/267` host-compat; `0.066 ms` frame median | [GitHub](https://github.com/minkhoaa/oh-my-tui) |
| **kaze-dots** | Solo native Rust Wayland shell (`kaze-shell`, 28 crates, `wl_shm`/GLES2 rendering, `ext-session-lock-v1` + `libpam`, Luau 128 MiB sandbox) and Hyprland Lua/CLI tooling. | `Rust`, `Wayland`, `Lua / Luau`, `Hyprland`, `Linux` | `854 passed (1 ignored)` Rust workspace + `185/185` Lua tests; `28` crates; `2.218 ms` P50 OSD CPU raster; `0` clippy/shellcheck errors | [GitHub](https://github.com/minkhoaa/kaze-dots) |
| **insta-quote-pdf-extractor** | Solo serverless invoice PDF extractor (deterministic `pdfjs-dist` + bundled `tesseract.js` OCR, token-boundary Evidence Gate, explicit `Refusal` contracts, zero LLMs). | `Next.js 15`, `TypeScript`, `pdfjs-dist`, `Tesseract.js`, `Zod` | `113/113` Vitest (`>120` numeric fields 100% grounded); `9.7–16.2 ms` warm native PDF / `1.64 s` local OCR; Live Vercel (`HTTP 200`) | [GitHub](https://github.com/minkhoaa/insta-quote-pdf-extractor) |

**Supporting Labs & Packages:** [oh-my-tui on npm](https://www.npmjs.com/package/oh-my-tui) · [minkhoaa/langfens-rq1-fold1-baseline-r on HuggingFace](https://huggingface.co/minkhoaa/langfens-rq1-fold1-baseline-r) · [pi-context-lab](https://github.com/minkhoaa/pi-context-lab) · [ktube](https://github.com/minkhoaa/ktube)

---

[Portfolio](https://porfolio-inky-two.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/min-khoaa) · [Email](mailto:tukhoa040505@gmail.com)
