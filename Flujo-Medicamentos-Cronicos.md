---
title: "Flujo: Medicamentos Crónicos (Pacientes)"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
  - "Médico routes are now /medico/ordenes/* and /medico/pacientes, not /medico/solicitudes."
  - "Missing coverage precheck (/api/v1/coverage/precheck)."
---

# Flujo: Medicamentos Crónicos (Pacientes)

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** La orden médica se carga con un wizard de 3 pasos sobre artículos reales del catálogo maestro (monodroga, presentación, laboratorio) y admite dictado por voz. Ver [Flujos por rol](Pre-Demo-Novedades#flujos-por-rol) y [Catálogo maestro](Pre-Demo-Novedades#catálogo-maestro-de-medicamentos-y-prótesis).

> 🚀 **Mejora propuesta (to-be):** ver [Medicamentos crónicos](Mejoras-de-Flujos#1-medicamentos-crónicos) en Mejoras de Flujos.

## Contexto

Provisión de medicamentos (y, cuando corresponde, equipamiento/insumos) prescritos a un **afiliado/paciente individual** por indicación médica — típicamente para tratamientos crónicos o prolongados. En el modelo de datos de [ssc-api-go](Sistema-ssc-api-go) esto corresponde a la entidad **`MedicalOrder`** (orden médica), que siempre está asociada a un afiliado puntual (`AffiliateID`), a diferencia del flujo [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) que es a nivel efector/institución.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Médico** | Genera la orden médica: diagnóstico, justificación médica, plan de tratamiento, ítems solicitados (medicamento/equipo/insumo). |
| **Afiliado / Paciente** | Beneficiario de la orden médica. |
| **Auditor** | Revisa y autoriza (total o parcialmente) la orden médica antes de que avance a cotización/entrega. |
| **Administrador** | Gestión general, corrección de órdenes, visibilidad de estadísticas. |
| **Proveedor** | Cotiza los ítems de la orden una vez aprobada (ver [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones)). |

## Pasos del proceso

### 1. Creación de la orden médica
El médico (o el actor habilitado) crea una `MedicalOrder` con: afiliado, urgencia, título, justificación médica, diagnóstico, plan de tratamiento, duración estimada, y uno o más ítems (`itemType`: `medication`, `equipment` o `supply`), cada uno con cantidad solicitada, marca, presentación, concentración y vía de administración si aplica.

### 2. Autorización (total, parcial o rechazo)
Un auditor revisa la orden. Puede:
- **Aprobar totalmente**: todos los ítems en la cantidad solicitada.
- **Aprobar parcialmente**: ajusta `approvedQuantity` por ítem, deja constancia en `authorizationNotes`.
- **Rechazar**: registra `rejectionReason`.

Cada decisión se registra con autor (`authorizedBy`) y fecha (`authorizedAt`), y queda en el historial de autorización.

### 3. Corrección (opcional)
Si la orden tiene datos incompletos o erróneos, puede corregirse (`POST /api/medical-orders/{id}/correct`) antes de una nueva revisión.

### 4. Cotización y entrega
Una orden aprobada pasa al flujo de [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones) (el proveedor cotiza los ítems) y luego a [Entrega e Inventario](Flujo-Entrega-Inventario) para la entrega física del medicamento/equipo al afiliado.

## Estados

```text
pending → approved (total) → [cotización] → [entrega]
       → partial  → [cotización de ítems aprobados] → [entrega]
       → rejected (fin, con rejectionReason)
```

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulo `medicalorders`: creación, autorización, corrección, historial, adjuntos, estadísticas.
- [ssc-frontend](Sistema-ssc-frontend) — interfaz del rol Médico (`/medico/solicitudes`) y Auditor.

## Datos sensibles que circulan

Nombre y número de afiliado, diagnóstico, justificación médica, plan de tratamiento, medicamento prescrito (nombre, concentración, vía de administración), costo estimado/aprobado. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- El dominio no distingue explícitamente "medicamento crónico" de "medicamento agudo/puntual" a nivel de modelo de datos — la distinción es de uso/proceso, no un campo o estado propio del sistema. Esta página documenta el caso de uso típico (tratamiento prolongado para un afiliado), no una categoría técnica separada en el código.
- Fuera de alcance de esta fase: automatización de la decisión de autorización vía motor de reglas o IA.
