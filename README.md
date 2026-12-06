# Tu Minh Khoa

**Software Engineer — Distributed Backend, AI Systems & Systems Tooling**  
Building distributed .NET 10 / Python backends, speech ML inference pipelines, and Rust / TypeScript systems tooling. VNUHCM-UIT Software Engineering '27 · Previously Software Engineer at TISOHA Software Solutions (`Dec 2025 – Sep 2026`), Ho Chi Minh City.

---

## Selected Systems

| Project | Core Architecture / Problem | Stack | Verified Signal | Repo |
|---|---|---|---|---|
| **Project_Langfens_Microservice** | Distributed IELTS platform (13 runtime components: YARP gateway, 10 .NET 10 services, FastAPI AI service, TS generation harness; 9 PostgreSQL DBs, RabbitMQ EF Outbox, Qdrant RAG). Team of 2 (`97.7%` commits). | `.NET 10`, `Python`, `TypeScript`, `RabbitMQ`, `PostgreSQL`, `Qdrant` | `447` .NET + `334` pytest + `91/91` QA-01; RAG `R@5 90.0%`; Writing `MAE 1.40`; RQ2 `54/60` (`120/120` verifier) | [GitHub](https://github.com/minkhoaa/Project_Langfens_Microservice) |
| **l2-english-phoneme-mdd** | Solo phoneme-level L2 pronunciation diagnosis (frozen XLSR-53 6-layer fusion, 75/75 IPA-to-ARPAbet-39 rules, 3-seed BiGRU, Platt-scaled gap calibration). | `PyTorch`, `XLSR-53`, `BiGRU`, `Python` | `69.02%` strict micro-F1 (EpaDB), `66.24%` (L2-ARCTIC Held-6); `491/491` & `506/506` replay parity; `155.8 ms` P50 (GTX 1650) | [GitHub](https://github.com/minkhoaa/l2-english-phoneme-mdd) |
| **peerzee-fullstack** | Solo real-time AI social discovery platform (WebRTC signaling, Redis mutex match queue, pgvector similarity, CUDA `whisper.cpp` sidecar, 3-node TS workflow + Gemini Wingman). | `Next.js 16`, `NestJS 11`, `MikroORM`, `pgvector`, `Redis`, `WebRTC` | `37/37` unit/chaos tests; `3.46 ms` mean `pgvector` scan (1k × 768-D); `29.53 ms` (`33.86 QPS`) @ 50 concurrent clients | [GitHub](https://github.com/minkhoaa/peerzee-fullstack) |
| **oh-my-tui** | Solo presentation-only TUI cockpit for Pi coding agent (`HStack` viewport docking, 7 presets, `MotionCoordinator`, `chafa-wasm` rasterizer, fail-closed native guards). | `TypeScript`, `Node.js 22+`, `chafa-wasm`, `npm` | Published `oh-my-tui@0.1.2` (`794` monthly downloads); `721/721` unit + `267/267` host-compat tests (Pi `1.5.0–1.5.1`) | [GitHub](https://github.com/minkhoaa/oh-my-tui) |
| **kaze-dots** | Solo native Rust Wayland shell (`kaze-shell`, 29 crates, `wl_shm`/GLES2 rendering, `ext-session-lock-v1` + `libpam`, Luau 16 MiB sandbox) and Hyprland Lua/CLI tooling. | `Rust`, `Wayland`, `Lua / Luau`, `Hyprland`, `Linux` | `370/370` Cargo tests (`#![deny(clippy::unwrap_used)]`), `clippy -D warnings` pass; `177/177` Lua tests | [GitHub](https://github.com/minkhoaa/kaze-dots) |
| **insta-quote-pdf-extractor** | Solo serverless invoice PDF extractor (deterministic `pdfjs-dist` + bundled `tesseract.js` OCR, token-boundary Evidence Gate, explicit `Refusal` contracts, zero LLMs). | `Next.js 15`, `TypeScript`, `pdfjs-dist`, `Tesseract.js`, `Zod` | `108/108` Vitest tests (`16` files, `>120` fields 100% grounded); `tsc` + `lint` `0` errors; Live Vercel (`HTTP 200`) | [GitHub](https://github.com/minkhoaa/insta-quote-pdf-extractor) |

**Supporting Labs & Packages:** [oh-my-tui on npm](https://www.npmjs.com/package/oh-my-tui) · [minkhoaa/langfens-rq1-fold1-baseline-r on HuggingFace](https://huggingface.co/minkhoaa/langfens-rq1-fold1-baseline-r) · [pi-context-lab](https://github.com/minkhoaa/pi-context-lab) · [ktube](https://github.com/minkhoaa/ktube)

---

[Portfolio](https://porfolio-inky-two.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/min-khoaa) · [Email](mailto:tukhoa040505@gmail.com)
