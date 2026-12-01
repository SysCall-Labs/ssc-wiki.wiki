---
title: "Sistema: ssc-api-go"
audience: tech
status: as-is
landing: none
systems: [ssc-api-go]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
  - "Says single fixed tenant; main has insurer tenancy (docs/insurer-tenancy.md, internal/tenantcatalog)."
  - "Migrations documented up to 000048; main goes to 000061."
  - "Missing coverage rules module (internal/coverage, /api/v1/admin/coverage-rules)."
---

# Sistema: ssc-api-go

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Módulos nuevos: `catalog` (catálogo maestro + `cmd/catalog-sync`), `features` (módulos por obra social), `dictation` (Gemini) y cierre documental en `materialdelivery`. Además, `cmd/predemo-seed` (solo local) y las migraciones `000046` a `000048`. Ver [Novedades Pre-Demo](Pre-Demo-Novedades).

**Estado:** ✅ Vigente — backend actual, en refactor activo desde [ssc-api](Sistema-ssc-api) (NestJS).

**Repositorio local:** `ssc-api-go/`

> 🔄 **Actualizado 2026-10-21:** contrastado contra el código vigente. Los pendientes de admin/users, rutas de efectores, relay de outbox y RAG quedaron resueltos; ver [Pendientes relevantes](#pendientes-relevantes-as-is-no-roadmap-de-diseño).

## Resumen

Backend en Go para SSC Salud. El objetivo del producto es una plataforma para **gestionar, seguir, auditar, cotizar, entregar, inventariar y analizar pedidos de medicamentos**, tanto unitarios como masivos, además de prótesis/materiales médicos.

Es una migración paralela del backend NestJS original (ver [ssc-api](Sistema-ssc-api)), que se mantiene intacto durante la transición.

## Arquitectura

- **DDD / Arquitectura hexagonal** (Ports and Adapters): la capa de aplicación define puertos, la infraestructura implementa los adaptadores (Postgres).
- **PostgreSQL** como única fuente de verdad.
- **Transactional Outbox**: los cambios de estado y los eventos de dominio se persisten en la misma transacción (`outbox_events` + `outbox_deliveries`), base para procesos reactivos y para un futuro RAG.
- **Autenticación por sesiones opacas server-side** (no JWT): token aleatorio, hash en base, revocación inmediata. Dos formas de entrar que terminan en la misma sesión: **OIDC Authorization Code + PKCE contra Keycloak** y código de acceso de un solo uso (CLI `cmd/accesscode` o envío por SMTP).
- **Deny by default**: todas las rutas son privadas salvo whitelist explícita (`/api/health`, `/api/v1/auth/login`, `/api/v1/auth/verify`).
- **Inventario inmutable**: los movimientos de stock no se editan ni se borran; las correcciones son ajustes/compensaciones nuevas.
- Request context (identidad, permisos, trazabilidad) sale de la sesión/middleware, nunca del body de la request.

```text
cmd/
  api/                 # proceso HTTP principal
  accesscode/          # CLI para emitir códigos de acceso
  outbox-relay/        # worker de eventos outbox
  rag-indexer/         # genera embeddings (pgvector) a partir de eventos
  migrate/             # aplica migraciones
  admin-access/        # alta del primer acceso administrativo
  staging-*/           # datos y accesos de demo para staging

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
  dashboard/           # resumen administrativo real
  activities/          # actividad reciente
  knowledge/           # RAG: documentos, embeddings y consultas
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

> ✅ Resuelto (2026-10): el relay registra todos los tipos de evento desde un catálogo (`cmd/outbox-relay/events.go`) y un test falla si el código emite uno que falta. Un evento sin handler **ya no se marca como procesado**: queda pendiente con su error. Los documentos RAG se persisten con embeddings en PostgreSQL + `pgvector` (migraciones `000029`–`000031`).

## Decisiones arquitectónicas registradas

- PostgreSQL como fuente de verdad y bus de eventos vía outbox/CDC (se descartó DynamoDB por necesidad de relaciones, consultas y transacciones consistentes).
- El RAG futuro debe alimentarse de eventos de negocio, no de scraping de tablas.
- La recepción de materiales queda en manos de perfiles administrativos con inventario, no del proveedor (migración `000023_receiving_is_admin_only.sql`).
- Entrega e inventario deben quedar atómicamente consistentes: si falla el stock, no se confirma la entrega; si falla el outbox, tampoco.

## Pendientes relevantes (as-is, no roadmap de diseño)

Resueltos desde la primera versión de esta página:

- ✅ Backend admin/users: edición y baja de proveedores, auditores y efectores, `PATCH users/{id}/permissions` y `PATCH users/bulk-update`.
- ✅ Rutas de efectores unificadas en `/efector/...`, con redirección desde `/effector/...`; la edición de pedidos carga los datos existentes.
- ✅ RAG con `pgvector` en lugar del sink descartable.

Siguen pendientes:

- **Multi-tenancy en curso:** existen `tenants`, membresías y sesiones atadas al tenant (`000037`), y RLS en órdenes médicas, cotizaciones, auditoría, entregas, outbox y RAG (`000038`). Todavía sin `tenant_id`: pedidos de efectores, afiliados, obras sociales, médicos, inventario, catálogo, pedidos legacy y proveedores. Opera un único tenant fijo.
- El backend no valida el estado del pedido de efector al editarlo (el frontend solo muestra "Editar" en PENDIENTE y RECHAZADO).
- El README todavía tiene rutas absolutas de una máquina local.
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
