---
title: "Sistema: ssc-api"
audience: tech
status: historical
landing: none
systems: [ssc-api]
last_verified: 2026-10-21
known_drift: []
---

# Sistema: ssc-api (histórico)

**Estado:** 🗄️ Histórico — reemplazado en curso por [ssc-api-go](Sistema-ssc-api-go). Se mantiene intacto durante la migración, no se agregan features nuevas.

**Repositorio local:** `ssc-api/`

## Resumen

Backend NestJS "desarrollado para SISCON en convenio con el Ministerio de Salud Pública" (Global Médica S.A.). Plataforma para gestión, seguimiento y análisis de pedidos de medicamentos unitarios y masivos, con auditoría y trazabilidad — mismo dominio de negocio que hoy continúa [ssc-api-go](Sistema-ssc-api-go).

## Stack

NestJS 10, TypeScript, TypeORM + PostgreSQL, JWT (`@nestjs/jwt` + `passport-jwt`), Swagger (`/api/docs`), Nodemailer para envío de emails.

## Por qué está siendo reemplazado

- Autenticación por **JWT** (vs. sesiones opacas server-side en `ssc-api-go`) — ver nota de inconsistencia en [Seguridad y Compliance](Seguridad-y-Compliance).
- Arquitectura modular estándar de NestJS, sin el patrón DDD/hexagonal ni outbox transaccional que introduce `ssc-api-go`.
- El dominio de negocio (auditoría, cotizaciones, pedidos de efectores) es el mismo que documentan `BACKEND_AUDITOR_API_SPECIFICATION.md` y `API_COMPLETE_DOCS.md` del lado de `ssc-frontend` — esa documentación histórica de contrato de API describe en parte lo que `ssc-api` exponía o estaba destinado a exponer.

## Relación con otros sistemas

- Antecesor directo de [ssc-api-go](Sistema-ssc-api-go): mismo dominio (SISCON, Ministerio de Salud Pública), nueva implementación en Go con arquitectura más robusta.
- Separado de [siscon2_prod](Sistema-siscon2-prod) (Laravel) — aunque ambos operan en el ecosistema SISCON/obras sociales, son bases de código y stacks distintos.

## Alcance de esta página

Esta página es intencionalmente breve: el detalle de dominio, endpoints y reglas de negocio vigentes está documentado en [ssc-api-go](Sistema-ssc-api-go), que es la implementación activa del mismo dominio.
