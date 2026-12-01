---
title: "Flujo: Auditoría de Cotizaciones"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Flujo: Auditoría de Cotizaciones

> 🚀 **Mejora propuesta (to-be):** ver [Auditoría de cotizaciones](Mejoras-de-Flujos#5-auditoría-de-cotizaciones) en Mejoras de Flujos.

## Contexto

Una vez que una orden médica ([Medicamentos Crónicos](Flujo-Medicamentos-Cronicos)) o un pedido institucional ([Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), que también cubre [Prótesis](Flujo-Provision-Protesis) vía `itemType=equipment`) queda autorizado y disponible para cotización, los proveedores presentan cotizaciones. El auditor las compara, audita (manual o con apoyo de IA) y **adjudica** el pedido a un proveedor antes de la entrega.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Proveedor** | Ve las *Oportunidades*, cotiza, sigue sus cotizaciones y, con la adjudicada, prepara la entrega. |
| **Auditor** | Compara las ofertas del mismo pedido, audita la elegida, la aprueba y adjudica, o la rechaza. |
| **Administrador** | Mismo acceso que el Auditor sobre este módulo, más las tablas por proveedor. |

## Pasos del proceso

### 1. Cotización del proveedor
El proveedor trabaja desde el menú **Cotizaciones**, con *Mis cotizaciones*, *Oportunidades* y *Cotizaciones auditadas*.

- **Oportunidades** (`/provider-services/available-requests`): bandeja de pedidos disponibles para cotizar, con filtro por tipo (*Órdenes médicas* o *Institucionales*), búsqueda por artículo, número o institución, y filtros de prioridad, antigüedad y orden (primero las urgentes). Cada fila arranca por qué cotizar (artículo × cantidad). La **vista rápida** muestra urgencia, médico solicitante o institución, obra social, paciente y qué se provee (medicamento, insumo o prótesis/implante).
- **Cotizar** (`/provider-services/create-quotation/:requestId`): en un solo formulario carga por artículo precio unitario, marca ofertada, plazo de entrega y observaciones; elige la validez (*Válida hasta*: una semana, dos semanas, un mes o tres meses); las condiciones de entrega, pago (con los datos bancarios) y garantía vienen precargadas del alta del proveedor. El total se calcula solo. **Enviar cotización** crea la cotización (`POST /api/v1/provider-quotations`).
- **Mis cotizaciones** y el detalle **Mi cotización** (`/provider-services/quotations/:id`) muestran el estado (*En auditoría*, *Aprobada*, *Parcial*, *Rechazada*, *Cancelada*), las condiciones y la solicitud original. El backend admite editar o cancelar una cotización mientras no haya sido auditada, pero el frontend actual no ofrece esas acciones.

### 2. Auditoría y adjudicación
La cotización entra en la **Bandeja** del auditor (`/auditor/dashboard`), cola *Cotizaciones por auditar*. **Auditar cotización** abre **Auditar cotizaciones** (`/auditor/audit-requests/:id/audit`), que muestra:

- El **pedido original**: la orden médica con sus ítems autorizados y adjuntos, o el pedido institucional.
- Las **ofertas comparadas** del mismo pedido, cada una con su número de cotización (`COT-…`). El auditor **elige el proveedor**: la decisión se registra sobre la cotización elegida, no sobre la que abrió.
- La **comparativa para adjudicar**: ofertas ordenadas por un puntaje combinado, con precio y diferencia porcentual, *Menor precio*, *Más rápida*, validez y cobertura. Cada proveedor tiene una **reputación** (Platino, Oro, Plata, Bronce o Nuevo) con *Ver por qué*. Una oferta puede venir marcada como *Sugerida*, con sus motivos y la leyenda "Sugerencia. La adjudicación la decidís vos." Con el módulo *Auditor IA de cotizaciones* se puede pedir además un resumen de IA, previo consentimiento (no se envían datos del paciente, diagnóstico ni justificación).
- Los **criterios de auditoría** (`audit_criteria`): precio razonable, calidad adecuada, plazo aceptable, proveedor confiable y documentación completa; las **Notas**; y la decisión.

El auditor puede:
- **Aprobar y adjudicar** en un solo paso. Si la aprobación sale pero la adjudicación falla, la pantalla lo avisa y permite reintentar la adjudicación. Una vez adjudicado, las demás cotizaciones del pedido ya no se pueden adjudicar.
- **Rechazar**, con motivo obligatorio (`rejection_reason`).
- **Solicitar información**: prepara en Notas el pedido de información adicional para enviarlo por el canal correspondiente (no cambia el estado).

Reglas que siguen vigentes en el backend: `approved_cost` no puede ser mayor al cotizado y una cotización se audita una sola vez.

### 3. Auditoría asistida por IA (AI Auditor)
Con el módulo *Auditor IA de cotizaciones* (`ai.quotation_audit`) encendido para la obra social, el auditor puede pedir **Analizar con IA** para aprobar o para rechazar. El frontend lo pide al backend (`POST /api/auditor/quotations/{id}/ai-analysis`, permiso `UPDATE_AUDIT_REQUESTS`); el backend llama a OpenAI sin datos del paciente y devuelve criterios, notas y, si corresponde, costo aprobado o motivo de rechazo sugeridos. **El formulario no cambia hasta que el auditor toca *Aplicar sugerencia*** (o *Descartar*). Cada análisis queda en el **Historial de análisis de decisión**, desde donde se puede reusar un resultado anterior como borrador. La decisión final siempre la toma una persona.

> ✅ Desde 2026-10 la clave de OpenAI vive solo en el backend. Si no hay clave configurada, el análisis responde "no disponible" (503) y el resto de la auditoría sigue igual. Pendientes de privacidad en [Seguridad y Compliance](Seguridad-y-Compliance).

### 4. Resultado y seguimiento
- Una cotización **aprobada y adjudicada** continúa hacia [Entrega e Inventario](Flujo-Entrega-Inventario): el proveedor la ve en *Cotizaciones auditadas* con **Preparar entrega** (o **Ver entrega** si ya existe una activa).
- Una cotización **rechazada** finaliza el ciclo para ese proveedor; el pedido puede recibir cotizaciones de otros proveedores si sigue disponible.
- El auditor sigue los pedidos en la cola *Autorizadas* de la Bandeja, con la etapa de cada uno (*Esperando cotizaciones*, *Para adjudicar*, *Adjudicada, sin entrega*, *En entrega*, *Entregada*, *Cerrada*) y accesos a *Comparar cotizaciones* y *Ver entrega*.
- El admin tiene además **Proveedores › Cotizaciones** (`/admin/proveedores/cotizaciones`): una tabla con proveedor, para quién es, ítems, total, plazo, estado y fecha, filtrable por proveedor y estado.

## Estados

```text
Cotización: sent → approved (+ adjudicada) → [entrega]
                 → rejected (fin)
                 → completed (auditoría parcial)
            sent → cancelled (antes de la auditoría; sin acción en el frontend actual)

Auditoría:  pending → in_progress → approved | rejected → completed
```

## Reglas de negocio relevantes

- Solo `auditor` o `admin` pueden aprobar/rechazar y adjudicar.
- Una cotización solo puede auditarse una vez.
- El costo aprobado no puede exceder el cotizado.
- Rechazar sin motivo está bloqueado por validación.
- Un pedido se adjudica a un solo proveedor; una vez adjudicado no se puede readjudicar.
- La comparativa y la IA sugieren; la adjudicación la decide el auditor.

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulos `cotizaciones` y `auditoria` (incluye adjudicación y comparativa: `/api/v1/provider-quotations/{id}/award`, `/api/auditor/award-comparison/*`).
- [ssc-frontend](Sistema-ssc-frontend) — Proveedor: `/provider-services/*`. Auditor: `/auditor/dashboard`, `/auditor-services/pending-quotations` (abre la cola de cotizaciones) y `/auditor/audit-requests/:id/audit`. Admin: `/admin/proveedores/cotizaciones` y `/admin/provider-services/*`.

## Datos sensibles que circulan

Nombre de paciente (si la cotización deriva de una orden médica), diagnóstico/especialidad relacionada, costos y montos aprobados, notas del auditor, condiciones comerciales y datos bancarios del proveedor. Cuando se usa la IA, el backend envía el contexto de la cotización **sin datos del paciente** — ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- El AI Auditor y la comparativa son asistencia a la decisión humana, no un motor de decisión autónomo — queda fuera de esta fase cualquier automatización más allá de lo ya implementado.
- La tabla *Proveedores › Cotizaciones* del admin no muestra el número de orden o pedido, porque los listados del auditor no lo informan.
- ✅ `quotation.updated` y `quotation.cancelled` ya están registrados en el outbox-relay (2026-10).
