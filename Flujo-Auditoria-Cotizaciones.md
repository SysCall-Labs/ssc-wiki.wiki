---
title: "Flujo: Auditoría de Cotizaciones"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
  - "Missing auditor decision view /auditor/decisiones/:kind/:id."
---

# Flujo: Auditoría de Cotizaciones

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Bandeja única del auditor, comparativa de cotizaciones con adjudicación y auditor IA endurecido (opt-in por obra social). Ver [Novedades Pre-Demo](Pre-Demo-Novedades).

> 🚀 **Mejora propuesta (to-be):** ver [Auditoría de cotizaciones](Mejoras-de-Flujos#5-auditoría-de-cotizaciones) en Mejoras de Flujos.

## Contexto

Una vez que una orden médica ([Medicamentos Crónicos](Flujo-Medicamentos-Cronicos)) o un pedido institucional ([Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), que también cubre [Prótesis](Flujo-Provision-Protesis) vía `itemType=equipment`) queda aprobado y disponible para cotización, los proveedores presentan cotizaciones que deben ser auditadas (manual o con apoyo de IA) antes de aprobarse para entrega.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Proveedor** | Ve las solicitudes disponibles para cotizar, crea/edita/cancela su cotización. |
| **Auditor** | Revisa cotizaciones pendientes, evalúa criterios de auditoría, aprueba o rechaza. |
| **Administrador** | Mismo acceso completo que Auditor sobre este módulo. |

## Pasos del proceso

### 1. Cotización del proveedor
El proveedor consulta `available-requests` (solicitudes disponibles para cotizar) y crea una cotización (`POST /api/v1/provider-quotations`) con: ítems cotizados (cantidad, costo unitario/total, categoría), días de entrega, costo total. Puede editar o cancelar mientras no haya sido auditada.

### 2. Auditoría — manual
El auditor accede a `pending-quotations`, revisa el detalle (incluye la orden médica/pedido relacionado: paciente o institución, médico, especialidad, urgencia) y evalúa 5 criterios booleanos (`audit_criteria`):
- `price_reasonable` (precio razonable)
- `quality_adequate` (calidad adecuada)
- `delivery_time_acceptable` (tiempo de entrega aceptable)
- `provider_reliable` (proveedor confiable)
- `documentation_complete` (documentación completa)

Decide `approved`, `rejected` o `completed`, con `auditor_notes`, `approved_cost` (no puede ser mayor al cotizado) y, si rechaza, `rejection_reason` obligatorio.

### 3. Auditoría — asistida por IA (AI Auditor)
Antes de decidir, el auditor puede solicitar un análisis automático (botones "Análisis para Aprobación" / "Análisis para Rechazo" en `ssc-frontend`) que el frontend pide al backend (`POST /api/auditor/quotations/{id}/ai-analysis`, permiso `UPDATE_AUDIT_REQUESTS`); el backend llama a OpenAI sin el nombre del paciente y pre-completa `auditor_notes`, marca los `audit_criteria` sugeridos, y propone `approved_cost` o `rejection_reason`. El auditor revisa y puede modificar antes de confirmar — la decisión final siempre la toma una persona en el estado as-is actual.

> ✅ Desde 2026-10 la clave de OpenAI vive solo en el backend. Si no hay clave configurada, el botón responde "no disponible" (503) y el resto de la auditoría sigue igual. Pendientes de privacidad en [Seguridad y Compliance](Seguridad-y-Compliance).

### 4. Resultado
Una cotización `approved` continúa hacia [Entrega e Inventario](Flujo-Entrega-Inventario). Una cotización `rejected` finaliza el ciclo para ese proveedor (la solicitud puede recibir cotizaciones de otros proveedores si sigue disponible).

## Estados

```text
Cotización: pending → sent → approved → [entrega]
                           → rejected (fin)
                           → completed

Auditoría:  pending → in_progress → approved | rejected → completed
```

## Reglas de negocio relevantes

- Solo `auditor` o `admin` pueden aprobar/rechazar.
- Una cotización solo puede auditarse una vez.
- El costo aprobado no puede exceder el cotizado.
- Rechazar sin motivo está bloqueado por validación.

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulos `cotizaciones` y `auditoria`.
- [ssc-frontend](Sistema-ssc-frontend) — paneles de Proveedor (`/proveedor/quotations`) y Auditor (`/auditor/requests`), incluyendo el AI Auditor.

## Datos sensibles que circulan

Nombre de paciente (si la cotización deriva de una orden médica), diagnóstico/especialidad relacionada, costos y montos aprobados, notas del auditor. Cuando se usa el AI Auditor, el backend envía a OpenAI el contexto de la cotización **sin el nombre del paciente** — ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- El AI Auditor es asistencia a la decisión humana, no un motor de decisión autónomo — queda fuera de esta fase cualquier diseño de automatización más allá de lo ya implementado.
- ✅ `quotation.updated` y `quotation.cancelled` ya están registrados en el outbox-relay (2026-10).
