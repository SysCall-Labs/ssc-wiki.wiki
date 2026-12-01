---
title: "Sistema: ssc-frontend"
audience: tech
status: as-is
landing: none
systems: [ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Sistema: ssc-frontend

**Estado:** ✅ Vigente — frontend único, consume [ssc-api-go](Sistema-ssc-api-go).

**Repositorio local:** `ssc-frontend/`

> 🔄 **Actualizado 2026-12-01:** contrastado contra `origin/main` (`99fa91d`, 2026-11-20), que ya incluye la pre-demo y `demo/iosep`.

## Resumen

Frontend React para SSC Salud, mobile-first. Capas al estilo Clean Architecture (domain, application, infrastructure, presentation, shared). El acceso y el menú los decide el backend: después del login, `GET /v1/auth/me` trae los permisos y las rutas disponibles del usuario, y el frontend solo arma el menú con eso.

## Stack

React 19, TypeScript 6, Vite 8, Tailwind CSS 4, React Router 7, lucide-react, React Hook Form + Yup (solo en algunos formularios). HTTP con un wrapper propio de `fetch`, sin librería de estado ni de data fetching.

## Ramas

`main` tiene la funcionalidad de negocio vigente. `dev` se separó el 2026-10-31 y tiene trabajo de layout mobile y documentación para agentes (`AGENTS.md`, `docs/rules.md`) que todavía no está en `main`. Esta página describe `main`.

## Autenticación

- **Enlace mágico sin contraseña** (`/login` → correo → `/auth/verify`) y **SSO con OIDC** cuando el backend lo configura. Ambos terminan en una sesión opaca del backend en una cookie; el logout cierra también la sesión SSO.
- El admin puede vincular el acceso SSO de un usuario desde la edición del usuario.
- Cada escritura pide antes un token CSRF; cada pedido declara la obra social activa (tenant).
- Rutas protegidas por permisos (`ProtectedRoute` + `hasPermission`) con los permisos que manda el backend.

> Nota de consistencia: la documentación de API más antigua del repo (`API_COMPLETE_DOCS.md`) todavía habla de JWT Bearer. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Roles y pantalla de inicio

La ruta de inicio de cada rol la define el backend (`roles.default_route`).

| Rol | Inicio | Pantallas principales |
|---|---|---|
| Administrador | `/admin` → `/admin/dashboard` | Panel "qué hacer ahora", circuito de cada orden, menú por actor (Médicos, Institucional, Proveedores, Inventario), usuarios, catálogos, reglas de cobertura, módulos |
| Auditor | `/auditor/dashboard` | Bandeja con colas por prioridad, decisión del caso, pacientes, auditoría de cotizaciones, historial y estadísticas |
| Médico | `/medico/ordenes` | Órdenes, nueva orden (wizard de 3 pasos), pacientes |
| Proveedor | `/provider-services/available-requests` | Oportunidades para cotizar, mis cotizaciones, cotizaciones auditadas |
| Efector | `/efector/requests` | Pedidos institucionales propios |
| Empleado | `/account` | Solo su cuenta, sin permisos |

"Afiliado" tiene una ruta `/afiliado/profile` en el frontend, pero no existe como rol en el backend. Detalle por actor: [Roles y Actores](Roles-y-Actores).

## Módulos

### Órdenes médicas
- El médico (y el admin, con el mismo wizard) carga la orden en 3 pasos: paciente, qué necesita, justificación. Usa artículos del catálogo maestro, admite dictado por voz y adjuntar archivo o foto.
- El wizard chequea la cobertura contra las reglas de la obra social y las prácticas del nomenclador.
- La orden se puede compartir por WhatsApp, correo o un PDF generado en el navegador.
- Rutas: `/medico/ordenes`, `/medico/ordenes/nueva`, `/medico/ordenes/:id` (y `editar`, `corregir`), `/admin/medical-orders/*`.

### Pacientes
- `/medico/pacientes`: pacientes del médico con historial y buscador.
- `/auditor/pacientes`: ficha completa del paciente, quién lo atendió y todas sus solicitudes.

### Auditoría
- **Bandeja** (`/auditor/dashboard`): resumen por cola, filtros en la URL, lista agrupada por prioridad y cola de Rechazadas con motivo.
- **Decisión del caso** (`/auditor/decisiones/:kind/:id`): pedido original, reglas y dictamen junto a los ítems ("Usar sugerencias"), fecha de creación y plazo en días, historial de autorizaciones con actor.
- **Dictamen IA (dictamen-v1):** opt-in por obra social, con progreso y resultado por ítem. La decisión final la toma el auditor.
- **Cotizaciones:** comparativa para adjudicar, con reputación del proveedor y leyenda de IA (`/auditor-services/*`).
- El menú del auditor no muestra Administración.

### Pedidos institucionales (efectores)
- El efector crea y sigue sus pedidos (`/efector/requests`).
- El admin los gestiona como bandeja de trabajo (`/admin/effector-requests/*`), incluida una revisión asistida por IA.

### Proveedores
- Oportunidades para cotizar con vista rápida de la solicitud, validez rápida y condiciones comerciales precargadas (`/provider-services/*`).
- El admin ve tablas de cotizaciones y entregas por proveedor (`/admin/proveedores/cotizaciones`, `/admin/proveedores/entregas`) y carga datos bancarios y condiciones del proveedor.

### Entregas e inventario
- Entregas (`/material-delivery/*`) con notas unificadas, próximo paso y confirmaciones; "Preparar entrega" lleva a la entrega existente.
- Cierre documental: remito, acta de aceptación, certificado de implante (opcional) y cierre administrativo.
- Depósito e inventario: `/admin/deposito/*`, `/admin/inventario`.

### Circuito y panel del admin
- `/admin/dashboard`: qué hacer ahora y colas de prioridad.
- `/admin/circuit/ordenes/:id`: el circuito completo de una orden, con búsqueda y etapas expandibles, que lleva a la etapa correcta.

### Configuración por obra social
- **Reglas de cobertura** sin IA (`/admin/coverage-rules`).
- **Módulos por obra social** (`/admin/modulos`): habilitan funciones como `ai.knowledge` (Consultas IA en `/consultas`), `ai.medical_order_review`, `ai.dictation` y `catalog.vademecum` (`/catalogo`).

### Catálogos y usuarios
Afiliados, médicos (con consultorio), especialidades, obras sociales, usuarios por tipo (auditores, efectores, proveedores, incluido el tipo Ortopedia), actividades, analítica y configuración (`/admin/healthcare/*`, `/admin/users/*`).

## Estructura de carpetas

```text
src/
├── domain/          # entidades, permisos, interfaces de repositorios
├── application/     # servicios de negocio (AuthService, AuditorService, ...)
├── infrastructure/  # ApiClient, servicios y repositorios HTTP
├── presentation/    # contexts, hooks y páginas por rol
└── shared/          # UI reutilizable, layout, navegación, utilidades
```

## Calidad

CI con escaneo de secretos, `npm audit`, tests (`node --test`, 143 archivos de test en `main`), build y lint con cero advertencias. Los `*.md` de la raíz distintos del README (`BACKEND_AUDITOR_API_SPECIFICATION.md`, `MATERIAL_DELIVERY_DEMO.md` y otros) son notas viejas de implementación, no especificaciones vigentes.

## Relación con otros sistemas

- Consume [ssc-api-go](Sistema-ssc-api-go) como backend vigente.
- No tiene relación de código con [siscon2_prod](Sistema-siscon2-prod), aunque comparten dominio (medicamentos, auditoría, convenios).

## Flujos de negocio donde interviene

Todos los flujos de negocio de esta wiki tienen su interfaz en `ssc-frontend`: [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), [Provisión de Prótesis](Flujo-Provision-Protesis), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario).
