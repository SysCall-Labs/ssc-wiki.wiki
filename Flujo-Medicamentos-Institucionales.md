---
title: "Flujo: Medicamentos Institucionales (Efectores)"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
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
| **Auditor / Administrador** | Revisa el pedido (`EN_REVISION`), lo aprueba o rechaza, puede solicitar cambios. |
| **Proveedor** | Cotiza los ítems del pedido una vez disponible para cotización (`AvailableForQuotation`). |

> Nota de terminología: el código usa "effector"/"efector" en el dominio y endpoints de backend, pero el frontend tiene rutas inconsistentes (`/efector/...` registradas vs. links a `/effector/...` en algunos componentes — ver pendiente en [ssc-api-go](Sistema-ssc-api-go)). Esta wiki usa **"Efector"** como término canónico, con "Prestador" como alias equivalente usado informalmente.

## Pasos del proceso

### 1. Creación del pedido institucional
El efector crea un `EffectorRequest` con: título, descripción, prioridad, especialidades involucradas, fecha/dirección de entrega, persona y datos de contacto, departamento institucional, justificación institucional, cantidad estimada de beneficiarios, contexto de urgencia, y uno o más ítems (`EffectorItem`) con cantidad solicitada.

### 2. Revisión
El pedido pasa a estado `EN_REVISION`. Un auditor/administrador puede:
- **Aprobar** (`approve` o `quick-approve`) → pasa a `APROBADO`.
- **Rechazar** (`reject` o `quick-reject`) → pasa a `RECHAZADO`, con notas de revisión.
- **Solicitar cambios** → estado `CAMBIOS_SOLICITADOS`, el efector puede corregir y reenviar.

Cada revisión registra `reviewedBy`, `reviewedAt` y `reviewNotes`, y queda en el historial del pedido.

### 3. Disponibilidad para cotización
Un pedido aprobado y marcado `AvailableForQuotation` queda visible para que los proveedores lo coticen — continúa en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones).

### 4. Entrega
Tras la cotización y auditoría, el material se despacha vía [Entrega e Inventario](Flujo-Entrega-Inventario), con entrega a la institución (no a un paciente individual).

## Estados

```text
PENDIENTE → EN_REVISION → APROBADO → [cotización] → [entrega]
                        → RECHAZADO (fin)
                        → CAMBIOS_SOLICITADOS → (vuelve a revisión tras corrección)
                        → CANCELADO (en cualquier punto, por el efector)
```

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulo `effectorrequests`: creación, revisión, aprobación/rechazo, historial, estadísticas, adjuntos.
- [ssc-frontend](Sistema-ssc-frontend) — interfaz del rol Efector (`/efector/requests`).

## Datos sensibles que circulan

Nombre de la institución, departamento, cantidad estimada de beneficiarios, ítems solicitados (medicamentos/equipos), monto total estimado. A diferencia de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), este flujo no maneja datos de pacientes individuales (no hay PII de afiliado a nivel del pedido en sí). Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- ✅ Rutas unificadas en `/efector/...` (2026-10); la edición carga el pedido existente. Pendiente: el backend no valida el estado del pedido al editarlo.
- Fuera de alcance de esta fase: automatización de la revisión/aprobación vía motor de reglas o IA.
