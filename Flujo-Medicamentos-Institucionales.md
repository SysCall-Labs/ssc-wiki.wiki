---
title: "Flujo: Medicamentos Institucionales (Efectores)"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Flujo: Medicamentos Institucionales (Efectores)

> 🚀 **Mejora propuesta (to-be):** ver [Medicamentos institucionales](Mejoras-de-Flujos#2-medicamentos-institucionales-efectores) en Mejoras de Flujos.

## Contexto

Pedidos de medicamentos, equipamiento o insumos realizados por una **institución/efector** (hospital, clínica) para su propio stock o para un conjunto de beneficiarios — no para un afiliado puntual. En [ssc-api-go](Sistema-ssc-api-go) corresponde a la entidad **`EffectorRequest`** (pedido institucional de efectores), que se distingue de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) (`MedicalOrder`, siempre atada a un afiliado) por estar asociada a `EffectorID` y tener campos propios de contexto institucional (`InstitutionDepartment`, `EstimatedBeneficiaries`, `InstitutionalJustification`).

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Efector / Prestador** | Institución que crea el pedido: hospital, clínica. En el código aparece como `EffectorRequest.EffectorInfo` (nombre y tipo de efector). |
| **Auditor** | Decide el pedido desde su Bandeja, ítem por ítem. |
| **Administrador** | Trabaja la bandeja de *Pedidos institucionales*, aprueba o rechaza desde el detalle y puede cargar pedidos en nombre de una institución. |
| **Proveedor** | Cotiza los ítems del pedido una vez disponible para cotización (`AvailableForQuotation`). |

> Nota de terminología: el código usa "effector"/"efector" en el dominio y los endpoints de backend. En el frontend las rutas del efector son `/efector/...`; las antiguas `/effector/...` redirigen ahí. Esta wiki usa **"Efector"** como término canónico, con "Prestador" como alias equivalente usado informalmente.

## Pasos del proceso

### 1. Creación del pedido institucional
El efector crea el pedido en `/efector/requests/create` y lo sigue en su lista (`/efector/requests`) y en el detalle. El `EffectorRequest` lleva: título, descripción, prioridad, especialidades involucradas, fecha/dirección de entrega, persona y datos de contacto, departamento institucional, justificación institucional, cantidad estimada de beneficiarios, contexto de urgencia, y uno o más ítems (`EffectorItem`) con cantidad solicitada.

El administrador también puede cargar un pedido desde **Institucional › Nueva orden** (`/admin/effector-requests/create`).

### 2. Revisión
El pedido queda pendiente de revisión y aparece en dos lugares:

- **Bandeja del auditor** (`/auditor/dashboard`), cola *Órdenes por autorizar*, junto con las órdenes médicas. **Decidir** abre la **Decisión del caso** (`/auditor/decisiones/effector/:id`). Para pedidos institucionales cada ítem se **aprueba o rechaza completo** (sin cantidades parciales); el rechazo de un ítem exige motivo. Si se rechazan todos los ítems el pedido queda rechazado; si no, aprobado con los ítems elegidos.
- **Pedidos institucionales** del admin (`/admin/effector-requests`, menú *Institucional › Solicitudes*): una bandeja con pestañas *Por revisar*, *Cambios solicitados*, *Aprobados* y *Todos*, con conteos, búsqueda sobre lo cargado (número, título, institución, artículos) y filtros de prioridad, antigüedad y orden. Cada pedido abre su detalle, donde se **aprueba** o **rechaza** (permiso `APPROVE_REQUESTS`). Con el módulo *Revisión IA de órdenes médicas*, el admin tiene además una revisión asistida (`/admin/effector-requests/ai-review`) que sugiere recomendación, riesgo y confianza.

El backend admite también **solicitar cambios** (`CAMBIOS_SOLICITADOS`): el efector corrige y reenvía. En el frontend actual la pestaña *Cambios solicitados* lista esos pedidos, pero no hay un botón para pedir cambios.

Cada revisión registra `reviewedBy`, `reviewedAt` y `reviewNotes`, y queda en el historial del pedido, que se ve con actor y acción legibles. Los pedidos rechazados quedan en la cola *Rechazadas* de la Bandeja, de consulta.

### 3. Disponibilidad para cotización
Un pedido aprobado y marcado `AvailableForQuotation` aparece en las *Oportunidades* de los proveedores (filtro *Institucionales*) — continúa en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones). El auditor lo sigue en la cola *Autorizadas* de la Bandeja (esperando cotizaciones, para adjudicar, en entrega, cerrada).

### 4. Entrega
Tras la cotización y la adjudicación, el material se despacha vía [Entrega e Inventario](Flujo-Entrega-Inventario), con entrega a la institución (no a un paciente individual).

## Estados

```text
PENDIENTE → EN_REVISION → APROBADO → [cotización] → [entrega]
                        → RECHAZADO (fin)
                        → CAMBIOS_SOLICITADOS → (vuelve a revisión tras corrección)
                        → CANCELADO (en cualquier punto, por el efector)
```

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulo `effectorrequests`: creación, revisión, aprobación/rechazo, historial, estadísticas, adjuntos.
- [ssc-frontend](Sistema-ssc-frontend) — Efector: `/efector/requests`. Auditor: `/auditor/dashboard` y `/auditor/decisiones/effector/:id`. Admin: `/admin/effector-requests`.

## Datos sensibles que circulan

Nombre de la institución, departamento, cantidad estimada de beneficiarios, ítems solicitados (medicamentos/equipos), monto total estimado. A diferencia de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), este flujo no maneja datos de pacientes individuales (no hay PII de afiliado a nivel del pedido en sí). Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- ✅ Rutas unificadas en `/efector/...` (2026-10); la edición carga el pedido existente. Pendiente: el backend no valida el estado del pedido al editarlo.
- La revisión asistida por IA es una sugerencia: la aprobación o el rechazo los decide una persona. Queda fuera de esta fase la automatización de la decisión.
