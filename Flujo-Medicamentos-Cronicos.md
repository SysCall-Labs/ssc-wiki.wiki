---
title: "Flujo: Medicamentos Crónicos (Pacientes)"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Flujo: Medicamentos Crónicos (Pacientes)

> 🚀 **Mejora propuesta (to-be):** ver [Medicamentos crónicos](Mejoras-de-Flujos#1-medicamentos-crónicos) en Mejoras de Flujos.

## Contexto

Provisión de medicamentos (y, cuando corresponde, prótesis, insumos o prácticas) prescritos a un **afiliado/paciente individual** por indicación médica — típicamente para tratamientos crónicos o prolongados. En el modelo de datos de [ssc-api-go](Sistema-ssc-api-go) esto corresponde a la entidad **`MedicalOrder`** (orden médica), que siempre está asociada a un afiliado puntual (`AffiliateID`), a diferencia del flujo [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) que es a nivel efector/institución.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Médico** | Carga la orden médica, sigue su estado en *Mis órdenes*, consulta a sus *Pacientes* y responde a las observaciones o rechazos del auditor. |
| **Afiliado / Paciente** | Beneficiario de la orden médica (actor de negocio, no usuario del sistema). |
| **Auditor** | Decide la orden ítem por ítem (aprobar, parcial o rechazar) o la devuelve con observación. Se apoya en las reglas de cobertura y, si la obra social lo habilita, en el dictamen de IA. |
| **Administrador** | Carga órdenes con el mismo wizard del médico, ve todas las órdenes y sigue el caso en el circuito de provisión. |
| **Proveedor** | Cotiza los ítems de la orden una vez autorizada (ver [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones)). |

## Pasos del proceso

### 1. Creación de la orden médica
El médico entra a **Nueva orden** (`/medico/ordenes/nueva`), un wizard de 3 pasos más una revisión final:

1. **Paciente:** lo busca por nombre o número de afiliado. Con **Ver historial** mira las órdenes anteriores del paciente sin perder el borrador. Desde *Pacientes* puede llegar con el paciente ya cargado (**Nueva orden para este paciente**).
2. **Qué necesita:** elige el tipo de provisión (**Prótesis**, **Medicamento**, **Insumo** o **Práctica**) y busca en el depósito de la obra social; las prácticas salen del nomenclador. Ajusta la cantidad de cada ítem. Si el módulo *Vademécum y prótesis* está activo, tiene un acceso al catálogo.
3. **Justificación:** diagnóstico, urgencia (*Programado* o *Urgente*) y justificación médica. Puede **Dictar** ambos textos por voz (módulo *Dictado por voz con IA*) y pedir **Mejorar con entrenamiento inteligente**: la IA propone una redacción y el médico elige *Usar sugerencia* o *Mantener original*. Adjunta la orden en papel como foto o PDF (opcional).
4. **Revisar y enviar:** resumen del pedido y **chequeo de cobertura** con las reglas de la obra social (bloqueos y advertencias a la vista). El chequeo orienta pero no bloquea: si falla, la pantalla lo dice y se puede enviar igual. El botón es **Enviar a auditoría**.

El administrador carga con el mismo wizard en `/admin/medical-orders/create` (agrega el nombre del médico solicitante); el formulario completo sigue disponible en `/admin/medical-orders/formulario-completo`.

En el modelo, la `MedicalOrder` guarda afiliado, urgencia, título, justificación médica, diagnóstico, plan de tratamiento, duración estimada y uno o más ítems (`itemType`: `medication`, `equipment`, `supply` o `practice`) con cantidad solicitada y, si aplica, marca, presentación, concentración y vía de administración. El wizard completa el subconjunto esencial; el formulario completo, el resto.

### 2. Autorización (total, parcial, rechazo u observación)
La orden queda **En auditoría** y aparece en la **Bandeja** del auditor (`/auditor/dashboard`), cola *Órdenes por autorizar*, agrupada por urgencia y antigüedad. Con **Decidir** se abre la **Decisión del caso** (`/auditor/decisiones/medical/:id`), que muestra los datos del caso, la fecha de creación y el plazo en días, y el historial. El auditor:
- Decide **por ítem**: *Aprobar*, *Aprobar parcialmente* (con cantidad menor a la solicitada) o *Rechazar* (con motivo obligatorio). No hay decisión por defecto; *Aprobar todo* agiliza el caso simple. Confirma con **Confirmar decisión**.
- Puede **Devolver con observación**: no es un rechazo, no autoriza ningún ítem y le pide al médico que corrija y reenvíe (estado `pending_observation`).
- Ve al lado de los ítems el panel de **reglas de cobertura** (sin IA) y, con el módulo *Revisión IA de órdenes médicas*, el **dictamen de IA** por ítem, previo consentimiento que nombra al proveedor de IA y los datos enviados (sin nombre, DNI ni número de afiliado). **Usar sugerencias** precarga las aprobaciones sugeridas; nunca precarga un rechazo y la decisión sigue siendo del auditor.

Cada decisión queda en el historial de autorización con actor y fecha legibles (incluye cuándo se generó un dictamen de IA y cuándo se lo comparó). Las órdenes rechazadas quedan en la cola *Rechazadas*, de consulta.

### 3. Seguimiento y corrección por el médico
- **Mis órdenes** (`/medico/ordenes`): tarjetas con obra social, diagnóstico y qué se pidió; buscador por paciente, número de orden o DNI, y filtro por estado de autorización.
- **Seguimiento** (`/medico/ordenes/:id`): la card **Auditoría** muestra la decisión, quién y cuándo la tomó, las notas del auditor y el resultado por artículo. También muestra el historial de autorización y el circuito de provisión. Desde acá el médico puede **Compartir** la orden (WhatsApp, correo, PDF generado en el navegador o copiar) y **Repetir orden** (crea un borrador nuevo).
- Si la orden fue **rechazada** o **autorizada parcialmente**, el médico puede **Enviar al auditor** una nota sin cambiar la orden: la orden vuelve a auditoría y el auditor ve la *Nota del solicitante* arriba del caso.
- Para cambiar artículos, cantidades o la justificación usa **Corregir la orden** (`/medico/ordenes/:id/corregir`), disponible si la orden quedó con observación, rechazada o parcial. La corrección (`POST /api/medical-orders/{id}/correct`) la devuelve a auditoría.
- **Pacientes** (`/medico/pacientes`): busca por nombre, DNI o número de afiliado y ve DNI, CUIL, obra social y las órdenes del paciente.

El auditor tiene su propia vista **Pacientes** (`/auditor/pacientes`): ficha del afiliado, quién lo atendió y todas sus solicitudes en la obra social.

### 4. Cotización y entrega
Una orden autorizada pasa al flujo de [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones) (el proveedor cotiza los ítems autorizados y el auditor adjudica) y luego a [Entrega e Inventario](Flujo-Entrega-Inventario) para la entrega física al afiliado.

## Estados

```text
pending (En auditoría) → approved (Autorizada) → [cotización] → [entrega]
                       → partial (Autorizada parcialmente) → [cotización de ítems aprobados] → [entrega]
                       → rejected (Rechazada, con motivo por ítem)
                       → pending_observation (Pendiente con observación)

pending_observation → corrección del médico → pending
rejected / partial  → nota al auditor o corrección del médico → pending
```

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulo `medicalorders`: creación, autorización, observación, corrección, historial, adjuntos, chequeos de cobertura y estadísticas; reglas de cobertura (`/api/v1/coverage/*`).
- [ssc-frontend](Sistema-ssc-frontend) — Médico: `/medico/ordenes`, `/medico/ordenes/nueva`, `/medico/ordenes/:id`, `/medico/pacientes`. Auditor: `/auditor/dashboard`, `/auditor/decisiones/medical/:id`, `/auditor/pacientes`. Admin: `/admin/medical-orders` y `/admin/medical-orders/ai-review` (*Revisión asistida*).

## Datos sensibles que circulan

Nombre, DNI y número de afiliado, diagnóstico, justificación médica, plan de tratamiento, medicamento prescrito (nombre, concentración, vía de administración), costo estimado/aprobado. Compartir la orden por WhatsApp o correo la saca del sistema. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- El dominio no distingue explícitamente "medicamento crónico" de "medicamento agudo/puntual" a nivel de modelo de datos — la distinción es de uso/proceso, no un campo o estado propio del sistema. Esta página documenta el caso de uso típico (tratamiento prolongado para un afiliado), no una categoría técnica separada en el código.
- En el seguimiento del médico, la cotización, la entrega y el cierre documental aparecen como "a confirmar por provisión": todavía no hay un endpoint de seguimiento para el médico que informe esos hitos.
- Las reglas de cobertura y el dictamen de IA son **sugerencias**: la decisión de autorización la toma siempre una persona. Queda fuera de esta fase la automatización de la decisión.
