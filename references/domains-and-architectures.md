# Multi-Domain Project Architecture Reference

Use this reference when a project goes beyond a website or UI screen. Always pick the **smallest, cleanest architecture** that solves the problem (Anti-Bloat rule).

---

## 1. Web & Full-Stack Apps
- **Common Stacks:** Static HTML/CSS/JS (simple tools/landing), React/Next.js/Vue/Nuxt/Astro (full web apps), Tailwind or CSS custom properties.
- **Core Concerns:** Routing, SSR/SSG vs CSR, SEO/meta, auth sessions (cookies/JWT), API layer, caching, CDN, accessibility (WCAG 2.2), responsive 360–1440px.
- **Must-Have Gates:** Error/404 pages, loading/empty/error states, CSRF/XSS safety, env vars never exposed to client.

## 2. Mobile Apps (iOS / Android / Cross-Platform)
- **Common Stacks:** Flutter (cross-platform UI), React Native / Expo, SwiftUI (iOS), Kotlin / Jetpack Compose (Android).
- **Core Concerns:** Navigation stack/tabs/deep links, offline-first cache & sync, push notifications, permissions (camera/location/storage), safe-area insets, thumb-zone ergonomics, battery & memory usage, app store compliance/privacy.
- **Must-Have Gates:** Graceful offline state, permission denial fallback, keyboard avoidance, crash reporting.

## 3. Desktop Apps
- **Common Stacks:** Tauri (lightweight Rust + web UI), Electron (Node + web UI), PySide6/Qt (Python tools), C#/.NET (Windows).
- **Core Concerns:** Window lifecycle, tray/menus/shortcuts, local file system access, auto-updater, packaging/signing, IPC security (never expose raw shell to renderer).
- **Must-Have Gates:** Clean uninstall/data path, error logs, responsive resizing, dark/light OS theme sync.

## 4. Games & Interactive Worlds
- **Common Stacks:** Roblox Studio (Luau), Unity (C#), Godot (GDScript/C#), Unreal (C++/Blueprints), Phaser/Three.js (Web 2D/3D).
- **Core Concerns:** Core gameplay loop, game state machine (Menu → Playing → Pause → GameOver), physics/collision, camera & controls, audio/SFX, HUD/UI, save system, multiplayer networking (server-authoritative vs client prediction), anti-exploit/validation.
- **Must-Have Gates:** Fixed timestep or delta-time scaling, input buffering, pause/restart cleanly, server-side sanity checks for economy/damage/currency, performance budget (FPS/draw calls/memory).

## 5. Backend, APIs & Microservices
- **Common Stacks:** Node/TypeScript (Express/Fastify/Hono), Python (FastAPI/Django), Go (Gin/Fiber), Rust (Axum), Cloudflare Workers / Serverless.
- **Core Concerns:** API contract (REST / GraphQL / gRPC / WebSocket), auth & RBAC, rate limiting, input validation (schema-based), structured logging, error codes, idempotency, background jobs/queues, migrations.
- **Must-Have Gates:** Health check endpoint, secrets in env/vault only, SQL injection & SSRF prevention, proper HTTP status codes, timeout/retry strategy.

## 6. Databases, Storage & Data Pipelines
- **Common Stacks:** PostgreSQL (default relational), SQLite/D1 (local/edge), Redis (cache/queues), MongoDB/Firestore (document), Object storage (S3/R2/Blob), Vector DB (pgvector/Qdrant).
- **Core Concerns:** Schema normalization vs read speed, indexes on hot queries, transactions/ACID, backups & retention, PII privacy, migration versioning, ETL batch vs streaming.
- **Must-Have Gates:** No N+1 queries, pagination on list queries, soft-delete/audit trail where needed, least-privilege DB credentials.

## 7. AI, LLM & Agent Systems
- **Common Stacks:** OpenAI/Gemini/Anthropic SDKs, LangGraph/Vercel AI SDK/custom tool loop, MCP servers, RAG pipelines.
- **Core Concerns:** Prompt design, structured outputs (JSON schema), tool permissions & sandboxing, context window budget, streaming UX, fallback/retry on rate limits, cost tracking, evaluation dataset.
- **Must-Have Gates:** Prompt-injection defense, human-in-the-loop for destructive actions, citation/grounding check, clear error state when model fails.

## 8. CLI Tools, Automation, Bots & IoT
- **Common Stacks:** Python, Node/TS, Go, Rust, Bash/PowerShell; Discord/Telegram/LINE bots; ESP32/Raspberry Pi (MicroPython/C++).
- **Core Concerns:** Flags/subcommands/help text, idempotent reruns, dry-run mode, config files vs env vars, exit codes, scheduling/cron, hardware watchdog & reconnect logic (IoT).
- **Must-Have Gates:** Clear error messages with exit code ≠ 0, safe defaults (never delete without confirmation/flag), logging & retry backoff.

---

## Universal Architecture Checklist (every domain)
1. **Goal & Constraints:** Who uses it, scale target, deadline, budget/credit limit.
2. **System Diagram (text/mermaid):** Entry point → Core logic → State/Storage → External services.
3. **Failure Modes:** What breaks first (network, bad input, race condition, auth expiry) and how it recovers.
4. **Security Baseline:** Auth, validation, secrets management, least privilege, rate limiting.
5. **Maintainability:** Clear folder layout, minimal dependencies, concise code (no bloat).
6. **Verification Plan:** Unit/integration tests, manual smoke test, screenshot/live run.
