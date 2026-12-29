---
name: creditos_horizonte_saldo_a_favor
description: "(actualizado 2026-12-14, pase a prod hecho) Saldo a favor, STAND BY, renovación y reportes en creditos_horizonte: implementado, en dev (2026-12-09); falta pase a prod con V038-V041; diseño en ~/Documents/notes/urgentev2.txt (solo Mac)"
metadata:
  type: project
---

El 2026-11-29 se ordenó la nota del usuario `~/Documents/notes/URGENTE CREHO.txt` en `~/Documents/notes/urgentev2.txt` (fuera de claudehome, solo en la Mac). Ahí están el estado actual del código, las decisiones tomadas y las preguntas abiertas.

Decisiones:
- "Saldo a favor" = dinero de un pago incompleto en espera. "INDEBIDO" sigue siendo solo el sobrante después de pagar todo el préstamo.
- Pago que no cubre la cuota: se cobran mora e interés y el resto pasa a saldo a favor. Préstamo y cuotas pendientes pasan a STAND BY (sin mora ni interés, tiempo indefinido).
- Salida de stand by: renovar (se cierra el anterior y se crea uno nuevo enlazado, de monto libre; se entrega préstamo nuevo − (capital pendiente − saldo a favor); la diferencia interna no cuenta como cobranza ni desembolso en efectivo), liquidar (solo capital pendiente − saldo a favor) o aplicar a capital.
- Renovación: resultado = préstamo nuevo − (capital pendiente − saldo a favor); si es positivo se entrega, si es negativo el cliente paga la diferencia.
- Aplicar a capital tras stand by: las fechas de las cuotas restantes se corren desde la salida de stand by.
- En stand by no se reciben pagos.
- Fechas tras stand by: siguiente cuota a 30 días de la salida y luego cada 30.
- Medio de pago nuevo en cada pago: efectivo suma en Balance/Caja; sistema (banco) solo en reportes.
- Cuadre diario = el de Caja que ya existe. Interés esperado del mes = según la tasa de cada préstamo.
- Medio de pago: solo CASH/BANK; los pagos existentes = CASH.
- Diseño técnico propuesto (V038, endpoints settle/apply-credit/renew, cash_disbursed para el Balance, orden de implementación) en la sección 8 de urgentev2.txt, y decisiones finales en 8.8: todo pago que no cubra la cuota pone el préstamo en stand by (mora → interés → saldo a favor; lo impago queda como deuda congelada); aplicar a capital recalcula cuotas (mismo número); nota de crédito Nubefact en renovación (confirmar con contador, al final); el agente puede renovar/liquidar/aplicar con notificación al admin. Sin preguntas abiertas.
- Implementación en rama feature/standby (backend y frontend, sin commits): paso 1 medio de pago (V038) y paso 2 stand by (V039) probados por el usuario el 2026-11-29. Paso 3 (liquidar: GET /loans/{id}/settlement + POST /settle; aplicar a capital: GET/POST /loans/{id}/apply-credit) escrito sin probar. Aplicar a capital cierra la cuota en stand by como PAID (vence la fecha de salida), recalcula las restantes con sistema francés y agrega una cuota al final (term + 1); bloqueado si el saldo no cubre interés+mora pendientes. Uso del saldo = pago R con credit_amount negativo. Notificaciones LOAN_SETTLED y LOAN_CREDIT_APPLIED al admin. Paso 3 probado por el usuario. Paso 4 (renovar: GET /loans/{id}/renewal?amount + POST /renew; préstamo anterior → RENEWED, nuevo con renewed_from_loan_id y cash_disbursed; V040; sin tabla loan_renewals por decisión del usuario; Balance suma cash_disbursed como vales) probado por el usuario. Paso 5 (reportes: medio de pago en operaciones, cartera con estado/saldo a favor/mora, GET /reports/customer-debt, GET /reports/expected-interest, enlace a Kardex con ?customerId) escrito sin probar. Después: pase de feature/standby a dev, V038-V040 en prod (PASE_PRODUCCION.md) y nota de crédito Nubefact (contador).

## Estado al 2026-12-09
- feature/standby se pasó a dev el 2026-12-01 (merge fast-forward, push hecho). Todo lo siguiente está commiteado en dev (backend y frontend); no se ha hecho push de los últimos commits: el usuario corre `./sync.sh push`.
- Bugs corregidos al probar: PaymentCreateUseCase (variable no efectivamente final en lambda) y LoanApplyCreditUseCase (cuota nueva con discount null, NOT NULL en BD).
- Reportes (operaciones del periodo), cambios del 2026-12-09:
  - Préstamos desembolsados: filtra por start_date, excluye REVERSED, columnas "Efectivo entregado" (cash_disbursed) y "Cuotas pagadas" (pagadas/total).
  - Pagos recibidos: excluye registros con amount 0 (aplicar a capital, renovación sin pago del cliente).
  - Extornos: V041 agrega loans.reversed_at/reversed_by (LoanReverseUseCase los llena); el reporte filtra por reversed_at en hora de Lima.
  - Resumen financiero: corte = fin del rango (u hoy); sin mora. Por cobrar = capital pendiente + interés de cuotas vencidas impago − saldo a favor al corte (todos los préstamos no extornados). Cobrado = capital + interés aplicados en el rango + saldo a favor generado. A recuperar = por cobrar + cobrado = saldo anterior + desembolsado + intereses del periodo.
  - Nueva sección/tarjeta "Préstamos cancelados": PAID o RENEWED cuyo último pago cae en el rango; Pagado o Renovado → préstamo nuevo; ganancia = interés + mora cobrados en toda la vida del préstamo (DTO PaidLoanItem).
  - Detalle y checklist en docs/PASE_PRODUCCION.md sección 12.
- Datos de prueba en metro (2026-12-09): se limpiaron préstamos/pagos/devoluciones/caja/agentes/balances/notificaciones y se cargaron por API (1 nov – 9 dic, todo INTERNO) préstamos A–K y L1–L8 con todos los flujos (pago a tiempo, mora, stand by, renovación con entrega y con pago del cliente, liquidación, aplicar a capital, excedente devuelto y pendiente, extorno, descuento, vencido) y cierres diarios lun–sáb (agente, balance, caja cuadrada, balance general). Agente = usuario con rol Agent; balance general solo lo crea ADMIN. Clientes existentes (27) reutilizados.
- Tokens de prueba en claudehome/.creho-token y .creho-token-admin (ignorados por git): el usuario debe borrarlos.

**Pendiente:** nada abierto al 2026-12-14 (pase a producción hecho y verificado; nota de crédito Nubefact descartada como pendiente por el usuario).

## 2026-12-13
- DDL.txt y DATABASE.md actualizados con V011-V016 y V033 (commit 0908a7a en docs).
- Reporte "Préstamos desembolsados": LoanReportItem trae `status`; si es RENEWED, "Cuotas pagadas" muestra "Renovado" (pantalla e impresión). Commits a39367d (backend) y d19e169 (frontend) en dev, sin probar.
- Rama feature/standby: ya estaba integrada en dev (sin commits pendientes); borrada en local en backend y frontend el 2026-12-13 (no existía en remoto).
- reversed_at del préstamo de prueba I (P0044) movido al 2026-11-12 (misma hora Lima) en metro.
- Las variables del backend local (BD metro) están en ~/Documents/notes/envs.txt línea 14 (separadas por ';'); credentials.txt solo tiene CORS. Usarlas sin imprimir valores. Las CRYPTO_* traen el padding escapado como `\=` (formato IntelliJ): quitar el escape al exportarlas.

**Why:** el usuario lo trató como urgente; el flujo ya está implementado y probado en metro.
**How to apply:** al retomar, partir de "Pendiente". Ver [[creditos_horizonte_bd_migraciones_metro]] y [[creditos_horizonte_caja_balance_general]].

## Reporte de estado (2026-12-13)
Módulo nuevo solo ADMIN (backend `statusreport`, GET /api/v1/status-reports?year=&month=; frontend `features/status-report`, página /dashboard/status-report con redirect si no es admin, sidebar `adminOnly`). Reglas decididas por el usuario en docs/PROJECT.md (MODULO: STATUS REPORTS): activos en el mes, estado por la cuota del mes, importe = último pago hasta fin de mes (renovado = deuda cerrada), total clientes = filas. Probado por el usuario y commiteado en dev el 2026-12-13.

## Pase a producción (2026-12-13)
- Migraciones aplicadas en trolley (2026-12-13).
- Incidente: al inspeccionar trolley.txt (JSON) se imprimieron CRYPTO_* de prod, token Nubefact y claves R2. El usuario las rotó el 2026-12-14 y limpió trolley.txt. Lección: nunca inspeccionar un archivo de secretos con awk/print de líneas; solo grep -q / conteos.
- 2026-12-14: APP_RATE_LIMIT_REQUESTS_PER_MINUTE=300 agregada en Railway; NEXT_PUBLIC_BACKEND_URL ya existía y basta (no se agregó BACKEND_URL). Merge dev → main (fast-forward) y push en backend (ba9d6c3) y frontend (b31617a): deploy en Railway. Falta verificación del paso 5 y cerrar sesión de todos los usuarios.
- 2026-12-14: el usuario verificó producción (paso 5 de PASE_PRODUCCION.md): pase completo.

## Reporte de estado: rediseño pendiente (2026-12-26)
- Hecho y commiteado (sin push): orden por cliente A-Z (backend d944ae8, docs 21190bb), nombres en mayúscula (frontend 20b9914), encabezado fijo con sticky en cada th y `-top-6` (frontend 6916015).
- Objetivo del admin: ver lo que debe cobrar en el mes, si ya se pagaron las cuotas del mes, las renovaciones y lo que falta cobrar.
- Decidido por el usuario: un préstamo aparece desde el mes siguiente a su inicio (no el mes del desembolso); columna x/y (cuota del mes / número de cuotas); importe cancelado = lo pagado de la cuota del mes, mora incluida (0 si no se pagó); importe pendiente = cuota − lo pagado (cuota completa si no se pagó); renovado se mantiene como ahora.
- Sin decidir: pagos después de fin de mes (se recomendó contar solo hasta fin de mes); stand by (cuota congelada o no listar); cuotas atrasadas de meses anteriores (sumarlas o no).
- Propuesta: listar por cuota que vence en el mes, en lugar de por start_date.
- Pizarra de flujo para el cliente (privada, 2026-12-29): https://claude.ai/artifact/7mti86Zg5te1PtRcH8RgN6 — préstamo, pago, stand by, salidas, excedente, extorno y 5 preguntas abiertas con espacio para respuesta.
