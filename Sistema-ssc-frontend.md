---
title: "Sistema: ssc-frontend"
audience: tech
status: as-is
landing: none
systems: [ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
  - "Says Tailwind 3.4.1; the code uses Tailwind 4."
  - "Missing routes /admin/coverage-rules, /auditor/decisiones/:kind/:id, /admin/circuit/ordenes/:id, /medico/pacientes."
---

# Sistema: ssc-frontend

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Design system de salud y layout mobile-first, rutas `/medico/ordenes/nueva`, `/catalogo` y `/admin/modulos`, bandeja del auditor, vista rápida del proveedor y checklist de cierre de entregas. Ver [Novedades Pre-Demo](Pre-Demo-Novedades).

**Estado:** ✅ Vigente — frontend único, consume [ssc-api-go](Sistema-ssc-api-go).

**Repositorio local:** `ssc-frontend/`

## Resumen

Frontend React para SSC Salud. Implementa Clean Architecture con capas separadas (domain, application, infrastructure, presentation) y Repository Pattern.

## Stack

React 19.1.0, TypeScript 5.8.3, Vite 6.3.5, Tailwind CSS 3.4.1, React Router 6.21.1, React Hook Form + Yup, Dayjs.

## Autenticación

- **OIDC contra Keycloak** (Authorization Code + PKCE) y **código de acceso sin contraseña**; ambos terminan en una sesión opaca del backend. El logout cierra también la sesión SSO.
- Manejo automático de tokens, refresh antes de expiración, logout limpia la sesión.
- Rutas protegidas por permisos (`ProtectedRoute` + `hasPermission`).

> Nota de consistencia: el backend vigente (`ssc-api-go`) usa **sesiones opacas server-side**, no JWT puro. La documentación de API más antigua del frontend (`API_COMPLETE_DOCS.md`) todavía referencia JWT Bearer — ver gap anotado en [Seguridad y Compliance](Seguridad-y-Compliance).

## Roles definidos en el frontend

| Rol | Ruta default | Usuario de prueba |
|---|---|---|
| Administrador | `/admin/dashboard` | `admin@sistema.com` |
| Auditor | `/auditor/requests` | `auditor@sistema.com` |
| Efector | `/efector/requests` | `efector@hospital.com` |
| Médico | `/medico/solicitudes` | `medico@hospital.com` |
| Proveedor | `/proveedor/quotations` | `proveedor1@farmacia.com` |
| Afiliado | `/afiliado/profile` | — |

Detalle de cada rol y a qué flujos de negocio corresponde: ver [Roles y Actores](Roles-y-Actores).

## Módulos implementados (relevantes para el as-is)

### Auditoría
Páginas: `AuditorDashboard`, `PendingAuditRequestsPage`, `AuditedRequestsPage`, `AuditRequestDetailPage`, `AuditStatisticsPage`.
Servicio `AuditorService` cubre: listar pendientes/auditadas, crear/actualizar solicitud de auditoría, detalle, estadísticas, aprobar/rechazar/completar.

Especificación completa de contrato esperado del backend: `BACKEND_AUDITOR_API_SPECIFICATION.md` y `BACKEND_IMPLEMENTATION_GUIDE.md` en el repo (define `Quotation`, `AuditRequest`, `audit_criteria`, códigos de error `AUDIT_001`–`AUDIT_006`).

### AI Auditor (análisis inteligente)
Funcionalidad que pide al backend (`POST /api/auditor/quotations/{id}/ai-analysis`) recomendaciones de aprobación/rechazo de cotizaciones, evaluando: precio razonable, calidad adecuada, tiempo de entrega, confiabilidad del proveedor, documentación completa.

> ✅ **Resuelto (2026-10):** la clave de OpenAI y el armado del prompt viven solo en el backend; el frontend envía únicamente el id de la cotización y el tipo de análisis. Un test falla si el código del cliente vuelve a referenciar `api.openai.com` o `VITE_OPENAI_API_KEY`. Queda pendiente confirmar que la clave expuesta en bundles anteriores se rotó. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

### Material Delivery (Entrega de materiales)
Página `MaterialDeliveryListPage` con filtros avanzados, estados visuales (Pendiente, En Tránsito, Entregado, Cancelado) y condiciones de ítem (Nuevo, Reacondicionado, Usado). Documentado end-to-end en `MATERIAL_DELIVERY_DEMO.md` y `AUDIT_AND_DELIVERY_IMPLEMENTATION.md`.

## Estructura de carpetas (Clean Architecture)

```text
src/
├── domain/          # entidades, constantes, interfaces de repositorios
├── application/     # servicios de negocio (AuthService, AuditorService, ...)
├── infrastructure/   # ApiClient, implementaciones HTTP de repositorios
├── presentation/     # contexts, páginas por rol
└── shared/           # componentes UI reutilizables
```

## Estado de integración frontend-backend

Según `FRONTEND_BACKEND_INTEGRATION_STATUS.md`, el módulo de auditoría está **100% implementado en frontend**, a la espera de que el backend expusiera los endpoints — hoy ya cubiertos por `ssc-api-go` (`/api/auditor/*`).

## Calidad

CI con build y tests; 149 tests (`node --test`) y lint sin errores a octubre de 2026. Quedan pantallas con datos simulados (`SettingsPage` simula guardar; `PendingAuditRequestsPage` no consulta al backend).

## Relación con otros sistemas

- Consume [ssc-api-go](Sistema-ssc-api-go) como backend vigente.
- No tiene relación directa de código con [siscon2_prod](Sistema-siscon2-prod) (sistemas separados), aunque comparten dominio de negocio (medicamentos, auditoría, convenios).

## Flujos de negocio donde interviene

Todos los flujos de negocio documentados en esta wiki tienen su interfaz en `ssc-frontend`: [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), [Provisión de Prótesis](Flujo-Provision-Protesis), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario).
