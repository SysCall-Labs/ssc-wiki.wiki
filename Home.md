# SSC Salud — Wiki

Base de conocimiento **as-is** del sistema SSC Salud: plataforma de gestión, auditoría, cotización, entrega e inventario de medicamentos y prótesis para obras sociales, médicos, auditores, proveedores y efectores/prestadores.

> **Alcance de esta wiki:** dos partes separadas.
> - **As-is:** lo que *existe hoy* en los 4 sistemas de código (`siscon2_prod`, `ssc-api`, `ssc-api-go`, `ssc-frontend`): flujos de negocio, roles, datos y seguridad.
> - **To-be:** la propuesta de nueva plataforma multi-tenant: análisis crítico, arquitectura sugerida, mejoras de flujos y roadmap. Ver la sección [Fase To-Be](#-fase-to-be--nueva-plataforma) al final.

## 🆕 Novedades Pre-Demo

[Novedades Pre-Demo](Pre-Demo-Novedades) reúne el circuito completo, los flujos simplificados por rol, el cierre documental, el catálogo maestro de medicamentos y prótesis, los módulos por obra social y el dictado por voz. Llegaron con la pre-demo (2026-11-01) y ya están en `main`; la página también lista lo que se sumó después.

---

## 🔄 Flujos de Negocio

Columna vertebral de la wiki — cada flujo describe el proceso end-to-end, actores, pasos y sistemas involucrados.

- [Convenio Unión Personal - Alto Costo](Flujo-Convenio-Union-Personal)
- [Medicamentos Crónicos (Pacientes)](Flujo-Medicamentos-Cronicos)
- [Medicamentos Institucionales (Efectores)](Flujo-Medicamentos-Institucionales)
- [Provisión de Prótesis](Flujo-Provision-Protesis)
- [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones)
- [Entrega e Inventario](Flujo-Entrega-Inventario)

## 👥 Anexo: Roles y Actores

- [Roles y Actores](Roles-y-Actores) — qué puede hacer cada actor y en qué flujos participa

## 🖥️ Sistemas (as-is)

- [ssc-api-go](Sistema-ssc-api-go) — backend vigente (Go)
- [ssc-frontend](Sistema-ssc-frontend) — frontend vigente (React)
- [ssc-api](Sistema-ssc-api) — backend histórico (NestJS)
- [siscon2_prod](Sistema-siscon2-prod) — sistema histórico (Laravel, Gerenciadora Ortopédica)

## 🗄️ Datos

- [Panorama de Datos](Panorama-de-Datos) — resumen conceptual de las bases siscon, drogueria y zafiro

## 🔒 Seguridad y Compliance

- [Seguridad y Compliance](Seguridad-y-Compliance) — mapeo ISO/IEC 27001 Anexo A + ANMAT + gaps identificados

## 📊 Contexto de Mercado

- [Contexto de Mercado](Contexto-de-Mercado) — panorama competitivo y regulatorio (migrado desde market-research.md)

---

## 🚀 Fase To-Be — Nueva Plataforma

Propuesta para convertir SSC en una plataforma multi-tenant (muchas obras sociales) con flujos menos manuales. Leer en este orden:

1. [Roast: Análisis Crítico](Roast-Analisis-Critico) — dónde se rompe la idea hoy, con evidencia
2. [Arquitectura Sugerida](Arquitectura-Sugerida) — monolito modular, RLS por tenant, motor de reglas, IA asistida, integraciones regulatorias
3. [Mejoras de Flujos](Mejoras-de-Flujos) — automatización por carriles (automático / rechazo / humano) en cada flujo
4. [Reportería y Analítica](Reporteria-y-Analitica) — métricas de gasto, uso, crónicos, autorizaciones, convenios y fraude; reportes regulatorios; productos de datos
5. [Costos y Estrategia Competitiva](Costos-y-Estrategia-Competitiva) — costo del MVP, qué falta, precios sugeridos y punto de equilibrio
6. [Roadmap y Optimización](Roadmap-y-Optimizacion) — fases con criterios de salida y recorte de recursos

Insumos:

- [SSC-Agents (ex VADA Agents)](SSC-Agents-Insumo-Diseno) — prototipo de agente de IA para auditoría médica
- [Aprendizajes de Zafiro](Aprendizajes-de-Zafiro) — qué tomar del ERP de farmacias: validación online, liquidación a obras sociales, reglas por plan

---

*Última actualización: 2026-12-01* (páginas del frontend contrastadas contra `main`). Índice para agentes: [INDEX](INDEX).
