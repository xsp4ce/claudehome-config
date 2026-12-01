---
name: finanzas-project
description: Personal finance tracker — moved from Excel/CSV to a self-hosted PWA in ~/Documents/FinanzasApp
metadata: 
  node_type: memory
  type: project
  originSessionId: 096860b1-32e0-4acb-a5af-89b75ea2b31b
  modified: 2026-09-16T17:16:33.961Z
---

**Current (since 2026-09-16): `~/Documents/FinanzasApp/`** — Spring Boot 3.5
(Java 21) + Postgres + Flyway + JWT backend, React 19 + Vite PWA frontend,
natural-language transaction entry via the Claude Messages API (tool-use
forced JSON). Single-user, installable on iPhone home screen (no App Store).
Backend serves the built frontend as static resources — one deployable jar/
Docker image. See that repo's README.md for local setup, env vars, and Railway
deploy steps. `build.sh` builds both into one jar; `Dockerfile` is multi-stage
for deployment.

Local dev environment on this machine now has: Homebrew Maven, Homebrew
Postgres 16 (db `finanzas`, user/pass `finanzas`/`finanzas`, started manually
with `postgres -D /opt/homebrew/var/postgresql@16 -k /tmp &` since `brew
services` didn't take under the sandboxed exec — works fine in a normal
Terminal). Local JDK 21 must be used explicitly (`JAVA_HOME=.../ms-21.0.11`) —
Homebrew's default `mvn` picked up a JDK 26 that silently breaks Lombok
annotation processing.

Known-fixed gotchas worth remembering if this app is touched again:
- `open-in-view: false` + lazy `@ManyToOne Account` on `Transaction` → calling
  `.getName()` outside a transaction throws `LazyInitializationException`.
  Fixed by adding `@Transactional(readOnly = true)` on the read methods in
  `TransactionService`/`AccountService` that touch the lazy association.
- The SPA-fallback `@Controller` (forwards non-API paths to `index.html`) must
  NOT use a `/**` trailing wildcard — it swallows `/assets/*.js` and
  `/assets/*.css` too and the browser gets `text/html` MIME errors on them.
  Only single-segment, dot-free paths should forward.

---

**Superseded (kept as historical record, not actively maintained):**
`~/Documents/Finanzas/` — CSV source-of-truth files + `generar_finanzas.py`
(openpyxl) regenerating `Finanzas.xlsx`. Built 2026-08-29/30 step by step in
chat. `CONTEXTO.md` there has the full glossary/schema/snapshot from that
phase (debt-cycling strategy via digital wallets ~1.5-1.8% fee, préstamo
familiar 2 of S/16,000 deferred ~2 years, TIPO_CAMBIO 3.34) — useful
background if migrating old history into the new app, but the balances in it
are stale (weeks passed before the move to FinanzasApp).
