---
title: "Flujo: Entrega e Inventario"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
---

# Flujo: Entrega e Inventario

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Tipos de adjunto `REMITO`, `ACTA_ACEPTACION`, `CERTIFICADO_IMPLANTE` y `FACTURA`, inmutabilidad desde `DELIVERED` (ARCH-014) y cierre administrativo `CLOSED`. Ver [Cierre documental](Pre-Demo-Novedades#cierre-documental-de-entregas).

> 🚀 **Mejora propuesta (to-be):** ver [Entrega e inventario](Mejoras-de-Flujos#6-entrega-e-inventario) en Mejoras de Flujos.

## Contexto

Último tramo de todos los flujos de provisión ([Crónicos](Flujo-Medicamentos-Cronicos), [Institucionales](Flujo-Medicamentos-Institucionales), [Prótesis](Flujo-Provision-Protesis)): una vez que una cotización fue aprobada en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), el material se programa, despacha, recibe y se refleja en el inventario del depósito correspondiente.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Proveedor** | Despacha el material según la cotización aprobada; actualiza tracking. |
| **Administrador (con permiso de inventario)** | Único rol habilitado para **recibir** materiales — regla de negocio explícita del sistema. |
| **Afiliado / Institución** | Destinatario final de la entrega (según si el origen fue una orden médica o un pedido institucional). |

## Pasos del proceso

### 1. Creación de la entrega
A partir de una cotización aprobada se crea una entrega (`MaterialDelivery`) con ítems, dirección y fecha estimada de entrega.

### 2. Programación y tránsito
La entrega se programa (`schedule`) y pasa a `IN_TRANSIT`, con actualización de tracking (`tracking_updated`).

### 3. Confirmación / recepción
Al confirmar o entregar (`confirm` / `deliver`), por cada ítem se registra la **cantidad recibida** y su **condición** (`GOOD`, u otra con nota obligatoria si no es `GOOD` — ej. reacondicionado, usado, dañado).

> **Regla crítica**: si la cantidad aceptada en buen estado (`GOOD`) cambia, el sistema **exige `warehouse_id`** (depósito de destino). Si el ítem cotizado no puede mapearse a un `article_id` real del catálogo, la operación responde `409`.

### 4. Movimiento de inventario (atómico con la entrega)
Al confirmarse la recepción, se genera en la misma transacción:
- El registro de entrega actualizado.
- El **movimiento de inventario** (`RECEIPT`) en el depósito indicado — crea o actualiza el lote correspondiente.
- El evento de dominio en el outbox.

Si falla el movimiento de stock, **no se confirma la entrega**; si falla el outbox, tampoco — consistencia atómica garantizada por diseño.

### 5. Casos alternativos
- **Devolución** (`return`): material entregado que se devuelve.
- **Cancelación** (`cancel`): la entrega se cancela antes de completarse.

## Estados

```text
PENDING → PREPARING → IN_TRANSIT → DELIVERED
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

- [ssc-api-go](Sistema-ssc-api-go) — módulos `materialdelivery`, `inventory` y `deposito` (catálogo).
- [ssc-frontend](Sistema-ssc-frontend) — `MaterialDeliveryListPage` y vistas de administración de inventario/depósito.

## Datos sensibles que circulan

Nombre de paciente o institución destinataria, dirección de entrega, costo del material, condición física del ítem recibido. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- ✅ Los eventos `material_delivery.*` están registrados en el relay (2026-10). Hay además reposiciones y devoluciones compensadas en desarrollo (migración `000036`).
- Fuera de alcance de esta fase: cualquier automatización de la decisión de recepción/ajuste de inventario vía reglas o IA.
