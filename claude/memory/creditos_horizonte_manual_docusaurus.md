---
name: creditos_horizonte_manual_docusaurus
description: Manual de usuario interactivo de creditos_horizonte con Docusaurus en frontend/manual, servido en /doc protegido por Auth0; esqueleto creado 2026-12-14, contenido pendiente
metadata:
  type: project
---

El 2026-12-14 el usuario eligió un manual web para agentes y admin. Primero pensó en Starlight y cambió a Docusaurus "porque es React igual que el front".

Decisiones:
- Vive en el repo del frontend (`frontend/manual/`), servido en `/doc` con el mismo deploy, protegido por el login (middleware de Auth0). Cualquier usuario logueado puede verlo.
- Sin botón ni enlace dentro de la app por ahora: solo por URL.
- Build: `docusaurus build manual --out-dir ../public/doc && next build`; `public/doc/` en .gitignore; rewrites en next.config.ts para servir `index.html`.
- Deps (devDependencies, exactas): @docusaurus/core y preset-classic 3.10.2, @easyops-cn/docusaurus-search-local 0.55.3 (buscador en español), @mdx-js/react 3.1.1.
- Esqueleto: inicio, inicio de sesión, clientes, préstamos (crear, stand by, liquidar, renovar, aplicar a capital), pagos, devoluciones, cierre del día (agentes, balance, caja), kardex, reportes, reporte de estado (admin), simulador, sistema.

Estado: esqueleto commiteado en dev (2026-12-14); probado por el usuario: `npm run dev` genera el manual y /doc pide login. Cambios al manual requieren reiniciar `npm run dev`. Siguiente: probar `npm run doc:dev` / build y llenar contenido por sección (clientes desde docs/CREAR_USUARIO.md).

Ojo: `corepack pnpm@9 install --lockfile-only` sin `CI=true --config.confirmModulesPurge=false` borra node_modules (pasó el 2026-12-14; se restauró con `npm ci`).

**Why:** documentación interactiva del sistema pedida por el usuario.
**How to apply:** al retomar el manual, partir de aquí. Ver [[creditos_horizonte_saldo_a_favor]].
