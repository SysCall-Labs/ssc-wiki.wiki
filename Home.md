# SSC Salud — Wiki

Base de conocimiento **as-is** del sistema SSC Salud: plataforma de gestión, auditoría, cotización, entrega e inventario de medicamentos y prótesis para obras sociales, médicos, auditores, proveedores y efectores/prestadores.

> **Alcance de esta wiki:** documentar lo que *existe hoy* en los 4 sistemas de código (`siscon2_prod`, `ssc-api`, `ssc-api-go`, `ssc-frontend`), los flujos de negocio end-to-end, los roles/actores involucrados, y las consideraciones de seguridad de datos médicos. El diseño de la **nueva plataforma unificada** (motores de reglas, IA de agilización de procesos) es una fase posterior y **no** forma parte de este contenido.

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

## 🚧 Fase de Diseño — Insumos (fuera del alcance as-is)

Research exploratorio para la fase siguiente (diseño de la nueva plataforma), documentado aquí solo como insumo — no forma parte del estado actual operativo de SSC.

- [SSC-Agents (ex VADA Agents)](SSC-Agents-Insumo-Diseno) — prototipo de agente de IA para auditoría médica

---

*Última actualización: 2026-10-16*
