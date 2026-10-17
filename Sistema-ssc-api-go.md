# Sistema: ssc-api-go

**Estado:** ✅ Vigente — backend actual, en refactor activo desde [ssc-api](Sistema-ssc-api) (NestJS).

**Repositorio local:** `ssc-api-go/`

## Resumen

Backend en Go para SSC Salud. El objetivo del producto es una plataforma para **gestionar, seguir, auditar, cotizar, entregar, inventariar y analizar pedidos de medicamentos**, tanto unitarios como masivos, además de prótesis/materiales médicos.

Es una migración paralela del backend NestJS original (ver [ssc-api](Sistema-ssc-api)), que se mantiene intacto durante la transición.

## Arquitectura

- **DDD / Arquitectura hexagonal** (Ports and Adapters): la capa de aplicación define puertos, la infraestructura implementa los adaptadores (Postgres).
- **PostgreSQL** como única fuente de verdad.
- **Transactional Outbox**: los cambios de estado y los eventos de dominio se persisten en la misma transacción (`outbox_events` + `outbox_deliveries`), base para procesos reactivos y para un futuro RAG.
- **Autenticación por sesiones opacas server-side** (no JWT): token aleatorio, hash en base, revocación inmediata. Código de acceso de un solo uso emitido por CLI (`cmd/accesscode`).
- **Deny by default**: todas las rutas son privadas salvo whitelist explícita (`/api/health`, `/api/v1/auth/login`, `/api/v1/auth/verify`).
- **Inventario inmutable**: los movimientos de stock no se editan ni se borran; las correcciones son ajustes/compensaciones nuevas.
- Request context (identidad, permisos, trazabilidad) sale de la sesión/middleware, nunca del body de la request.

```text
cmd/
  api/                 # proceso HTTP principal
  accesscode/          # CLI para emitir códigos de acceso
  outbox-relay/        # worker de eventos outbox

internal/
  auth/                # sesiones, usuarios, roles, permisos
  proveedores/         # proveedores
  pedidos/             # pedido legacy unitario/bulk
  salud/               # afiliados, obras sociales, médicos, especialidades
  medicalorders/       # órdenes médicas completas
  effectorrequests/    # pedidos institucionales (efectores)
  cotizaciones/        # cotizaciones de proveedor
  auditoria/           # auditoría de cotizaciones
  attachments/         # adjuntos compartidos
  deposito/            # catálogo de artículos/grupos
  inventory/           # depósitos, lotes y movimientos
  materialdelivery/    # entregas y recepción de materiales
```

## Módulos de dominio implementados

| Módulo | Capacidad |
|---|---|
| Auth/RBAC | Usuarios, roles, permisos, sesiones opacas, magic links por CLI, navegación derivada de permisos |
| Proveedores | CRUD, contexto desde sesión y eventos |
| Pedidos legacy | Pedido unitario, bulk, búsqueda, cambio de estado, historial |
| Salud/ABM | Afiliados, obras sociales, médicos, especialidades, relaciones médico/afiliado/obra social |
| Órdenes médicas | Múltiples items, aprobación total/parcial, rechazo, correcciones, historial, adjuntos, estadísticas |
| Pedidos institucionales (efectores) | Múltiples artículos, dirección/fecha de entrega, revisión, aprobación/rechazo, historial, estadísticas, adjuntos |
| Cotizaciones de proveedor | Solicitudes disponibles, creación, edición, cancelación, mis cotizaciones, auditadas, dashboard |
| Auditoría | Cotizaciones pendientes, detalle, decisión de auditoría, estadísticas |
| Catálogo/depósito | Artículos, grupos, permisos de catálogo, protección cuando hay inventario asociado |
| Inventario | Depósitos, lotes, recepciones, salidas, ajustes, movimientos inmutables, idempotencia, eventos |
| Entregas de materiales | Creación desde cotización aprobada, seguimiento, agenda, recepción parcial/total, devolución, cancelación, adjuntos, reportes, estadísticas |

**Conexión entrega → inventario**: al confirmar o entregar material aceptado como `GOOD`, se exige `warehouse_id`; la entrega, los movimientos de inventario y los eventos de outbox quedan en la misma transacción atómica.

## Contratos principales (resumen)

- `GET/POST/PUT/DELETE /api/v1/proveedores`
- `GET/POST /api/v1/pedidos`, `/api/v1/pedidos/bulk`
- `GET/POST/PUT/DELETE /api/v1/afiliados`, `/obras-sociales`, `/medicos`
- `GET/POST/PUT /api/medical-orders`, `/{id}/authorize`, `/{id}/correct`
- `GET/POST/PUT/PATCH /api/v1/effector-requests`, `/{id}/approve`, `/{id}/reject`
- `GET/POST/PUT /api/v1/provider-quotations`, `/available-requests`, `/my-quotations`
- `GET/POST/PUT /api/auditor/pending-quotations`, `/audit-requests/{id}`, `/quotations/{id}/audit`
- `GET/POST /api/v1/inventory/warehouses`, `/lots`, `/movements`
- `GET/POST/PATCH /api/material-delivery`, `/{id}/schedule`, `/{id}/confirm`, `/{id}/deliver`

(Detalle completo de endpoints: ver `ssc-api-go/README.md` en el repo.)

## Eventos de dominio (outbox)

`provider.*`, `pedido.*`, `quotation.*`, `medical_order.*`, `effector_request.*`, `catalog_article.*`, `catalog_group.*`, `inventory_warehouse.created`, `inventory.moved`, `material_delivery.*`.

> ⚠️ Pendiente conocido: `cmd/outbox-relay` todavía no registra todos los eventos nuevos para el indexador RAG, y el sink RAG actual no persiste embeddings ni índice vectorial.

## Decisiones arquitectónicas registradas

- PostgreSQL como fuente de verdad y bus de eventos vía outbox/CDC (se descartó DynamoDB por necesidad de relaciones, consultas y transacciones consistentes).
- El RAG futuro debe alimentarse de eventos de negocio, no de scraping de tablas.
- La recepción de materiales queda en manos de perfiles administrativos con inventario, no del proveedor (migración `000023_receiving_is_admin_only.sql`).
- Entrega e inventario deben quedar atómicamente consistentes: si falla el stock, no se confirma la entrega; si falla el outbox, tampoco.

## Pendientes relevantes (as-is, no roadmap de diseño)

- Completar backend admin/users: editar/eliminar providers, auditors, effectors; `PATCH users/{id}/permissions`; `PATCH users/bulk-update`.
- Corregir inconsistencia de rutas: frontend usa `/effector/...`, backend registra `/efector/...` — ver nota de terminología en [Roles y Actores](Roles-y-Actores).
- Reemplazar el sink descartable de RAG por un índice real (opción barata: PostgreSQL + `pgvector`).
- Integración con Ministerio de Salud: contrato externo, puerto, adapter y reintentos — sin definir aún.

## Relación con otros sistemas

- Sucesor directo de [ssc-api](Sistema-ssc-api) (NestJS) — mismo dominio de negocio, nueva implementación.
- Consumido por [ssc-frontend](Sistema-ssc-frontend) como backend.

## Flujos de negocio que implementa

- [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos)
- [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales)
- [Provisión de Prótesis](Flujo-Provision-Protesis)
- [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones)
- [Entrega e Inventario](Flujo-Entrega-Inventario)
