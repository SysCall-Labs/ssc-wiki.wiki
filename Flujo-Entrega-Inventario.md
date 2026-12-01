---
title: "Flujo: Entrega e Inventario"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Flujo: Entrega e Inventario

> 🚀 **Mejora propuesta (to-be):** ver [Entrega e inventario](Mejoras-de-Flujos#6-entrega-e-inventario) en Mejoras de Flujos.

## Contexto

Último tramo de todos los flujos de provisión ([Crónicos](Flujo-Medicamentos-Cronicos), [Institucionales](Flujo-Medicamentos-Institucionales), [Prótesis](Flujo-Provision-Protesis)): una vez que una cotización fue aprobada y adjudicada en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), el material se prepara, despacha, recibe, se refleja en el inventario del depósito y el circuito se cierra con su documentación.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Proveedor** | Crea la entrega desde su cotización adjudicada, la prepara, la despacha y adjunta los documentos (remito, acta, certificado de implante, factura). |
| **Obra social: perfil habilitado para recibir (Administrador con inventario)** | Único habilitado para **registrar la recepción** y elegir el depósito — regla de negocio explícita del sistema. También **cierra el circuito**. |
| **Auditor** | Sigue las entregas en la cola *Entregas por cerrar* de su Bandeja. |
| **Afiliado / Institución** | Destinatario final de la entrega (según si el origen fue una orden médica o un pedido institucional). |

## Pasos del proceso

En el detalle de la entrega (`/material-delivery/:id`) un panel **Próximo paso** le dice a cada usuario qué le toca según el estado, los documentos y sus permisos (por ejemplo *Preparar pedido*, *Despachar*, *Adjuntar remito / acta*, *Registrar recepción*, *Cerrar circuito*). Cada acción confirma con un aviso y queda en el historial con nombre y rol del usuario.

### 1. Creación de la entrega
El proveedor, desde *Cotizaciones auditadas* o el detalle de su cotización, toca **Preparar entrega** (`/material-delivery/create`). Si la cotización ya tiene una entrega activa, el botón pasa a **Ver entrega**; si no es elegible (ya tiene entrega, no está adjudicada, sigue en auditoría, fue rechazada o cancelada), la pantalla explica por qué. Se crea una `MaterialDelivery` con ítems, dirección, contacto, fecha estimada y **Notas**. La dirección y el contacto vienen del solicitante (consultorio del médico, clínica o institución) y se pueden modificar. El admin también puede crear una entrega desde **Proveedores › Entregas**.

### 2. Preparación y despacho
El proveedor marca el pedido **en preparación** (`PREPARING`). Antes de despachar ve un checklist: lote de cada ítem y documentos previos a la recepción. Puede despachar igual, pero se le avisa que sin remito (y acta, si hay prótesis) la obra social no puede registrar la recepción. **Despachar** pasa la entrega a `IN_TRANSIT`, con datos logísticos (transportista, contacto) y tracking.

### 3. Recepción
Con la documentación previa completa, el perfil habilitado **registra la recepción**: por cada ítem la **cantidad recibida** y su **condición** (`GOOD`, `DAMAGED`, `MISSING` o `INCORRECT`; si no es `GOOD`, con nota obligatoria), quién recibe y el **depósito de recepción**.

> **Regla crítica**: si la cantidad aceptada en buen estado (`GOOD`) cambia, el sistema **exige `warehouse_id`** (depósito de destino). Si el ítem cotizado no puede mapearse a un `article_id` real del catálogo, la operación responde `409`.

### 4. Movimiento de inventario (atómico con la entrega)
Al confirmarse la recepción, se genera en la misma transacción:
- El registro de entrega actualizado (`DELIVERED`).
- El **movimiento de inventario** (`RECEIPT`) en el depósito indicado — crea o actualiza el lote correspondiente.
- El evento de dominio en el outbox.

Si falla el movimiento de stock, **no se confirma la entrega**; si falla el outbox, tampoco — consistencia atómica garantizada por diseño.

### 5. Cierre documental
El panel **Documentación y cierre** muestra qué falta (`GET /api/material-delivery/{id}/closure`):

| Qué se provee | Documentos que bloquean el cierre | Opcionales |
|---|---|---|
| Prótesis / implantes (ítems `equipment`) | Remito + Acta de aceptación (antes de la recepción) | **Certificado de implante** (posquirúrgico, se adjunta después de `DELIVERED`), factura |
| Medicamentos e insumos | Remito (antes de la recepción) | Factura |

Con la documentación completa, el responsable de la obra social toca **Cerrar circuito** (`POST /api/material-delivery/{id}/close`), nunca el proveedor. Deja el historial `CLOSED` y el evento `material_delivery.closed` en la misma transacción.

**Inmutabilidad (ARCH-014):** desde `DELIVERED`, `RETURNED` o `CANCELLED` no se borra ningún adjunto. Con `DELIVERED` solo se suben el certificado, la factura u otros documentos. Una entrega cerrada no admite cargas.

### 6. Casos alternativos
- **Devolución** (`return`): material entregado que se devuelve, con motivo. El panel **Saldo de la entrega** muestra lo recibido neto y lo pendiente; tras una devolución compensada se puede **Crear reposición**. Si la devolución está pendiente de reconciliación, la reposición queda bloqueada.
- **Cancelación** (`cancel`): la entrega se cancela antes de completarse, con motivo.
- **Archivar**: una entrega se puede archivar desde *Otras acciones*.

### Dónde se siguen las entregas
- **Bandeja del auditor/admin** (`/auditor/dashboard`), cola *Entregas por cerrar*: entregas recibidas con el cierre documental pendiente y los documentos que faltan.
- **Proveedores › Entregas** del admin (`/admin/proveedores/entregas`): tabla con entrega, proveedor, afiliado o institución, orden o pedido, estado, fecha programada y documentación, filtrable por proveedor y estado.
- **Circuito de provisión** del admin (`/admin/dashboard`): etapas *En entrega*, *Entregadas sin cierre*, *Entregadas · cierre pendiente de verificación* y *Cerradas*.
- El proveedor ve sus entregas en `/material-delivery`.

## Estados

```text
PENDING → PREPARING → IN_TRANSIT → DELIVERED → CLOSED (cierre documental)
                                 → RETURNED
       → CANCELLED (en cualquier punto previo a DELIVERED)
```

## Reglas de inventario

- `RECEIPT` crea/actualiza lote.
- `ISSUE` descuenta stock y bloquea saldo negativo.
- `ADJUSTMENT` corrige por recuento, merma o compensación — nunca se editan ni borran movimientos (inventario inmutable); toda corrección es un movimiento nuevo.
- Un lote vencido no puede recibir ni emitir stock; el ajuste sigue permitido.
- La idempotencia de operaciones se valida por actor + clave + payload.
- **La recepción de materiales está reservada a perfiles administrativos con inventario — el proveedor no puede autoconfirmar su propia entrega como recibida** (decisión arquitectónica registrada en `ssc-api-go`, migración `000023_receiving_is_admin_only.sql`).

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — módulos `materialdelivery` (incluye cierre documental), `inventory` y `deposito` (catálogo).
- [ssc-frontend](Sistema-ssc-frontend) — `/material-delivery` (lista, alta y detalle), `/admin/proveedores/entregas`, `/admin/inventario` y las vistas de depósito (`/admin/deposito/*`).

## Datos sensibles que circulan

Nombre de paciente o institución destinataria, dirección de entrega, costo del material, condición física del ítem recibido, documentos adjuntos (remito, acta, certificado de implante). Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- ✅ Los eventos `material_delivery.*` están registrados en el relay (2026-10). Las reposiciones y devoluciones compensadas ya tienen pantalla en el detalle de la entrega.
- Las entregas históricas sin remito ni acta quedan pendientes de cierre.
- Fuera de alcance de esta fase: cualquier automatización de la decisión de recepción/ajuste de inventario vía reglas o IA.
