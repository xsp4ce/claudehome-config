---
name: creditos_horizonte_manual_docusaurus
description: Manual Docusaurus en frontend/manual servido en /doc (Auth0); Clientes y Préstamos completos; EN PAUSA por decisión del usuario hasta que el sistema esté estable (2026-12-14)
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

Estado al 2026-12-14 (todo commiteado en dev del frontend; sin push a main):
- Infraestructura lista: `npm run dev` genera el manual y levanta Next; /doc pide login (probado por el usuario). Cambios al manual requieren reiniciar `npm run dev`.
- Clientes (clientes.mdx): completo, revisado contra zod y CustomerValidator; CREAR_USUARIO.md sincronizado. Se corrigieron en zod: número de cuenta max 40, expiración MM/AA (mes 01-12, no vencida en mes de Lima), comentario no vacío.
- Préstamos (prestamos.mdx): completo desde el código (lista, crear, detalle, stand by: renovar/liquidar/aplicar a capital, extornar). Revisado en pantalla por el usuario.
- Resto de páginas: solo título y "Contenido pendiente".

**Decisión del usuario (2026-12-14): el manual queda en pausa.** No seguir escribiendo secciones hasta que el sistema esté estable; si no, habría que actualizar la documentación a cada cambio. No proponer continuar el manual por iniciativa propia; retomarlo solo cuando el usuario lo pida.

Hallazgos sin corregir (documentados tal como funcionan, preguntar antes de cambiar):
- El buscador de la lista de préstamos filtra solo la página actual (filtro en el cliente).
- La lista de préstamos solo muestra ACTIVE y ON_HOLD; el Kardex muestra los demás pero sin enlace al detalle.
- Mensajes de negocio del backend en inglés llegan al usuario (ej. "Cannot reverse loan with paid installments", tarjeta vencida).

Al retomar una sección: leer el código real (frontend features/<módulo> y backend), escribir en .mdx con Tabs/details/admonitions, tono formal (usted), y si toca reglas de clientes mantener CREAR_USUARIO.md sincronizado.

**Why:** documentación interactiva del sistema pedida por el usuario.
**How to apply:** al retomar el manual, partir de aquí. Ver [[creditos_horizonte_saldo_a_favor]].
