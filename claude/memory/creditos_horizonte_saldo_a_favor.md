---
name: creditos_horizonte_saldo_a_favor
description: "Diseño en curso (2026-11-29) de saldo a favor, estado STAND BY y renovación de préstamos en creditos_horizonte; detalle en ~/Documents/notes/urgentev2.txt (solo Mac)"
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

**Why:** el usuario lo trata como urgente y va a seguir con el diseño.
**How to apply:** al retomar este tema, leer urgentev2.txt y empezar por las preguntas abiertas antes de diseñar tablas o endpoints. Ver [[creditos_horizonte_caja_balance_general]].
