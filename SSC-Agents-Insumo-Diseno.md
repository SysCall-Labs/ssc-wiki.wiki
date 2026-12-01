---
title: "SSC-Agents (ex VADA Agents)"
audience: tech
status: research
landing: none
systems: []
last_verified: null
known_drift: []
---

# SSC-Agents (ex VADA Agents) — Insumo para fase de diseño

> ⚠️ **Esta página NO es parte del as-is de SSC.** Documenta un prototipo de agente de IA para auditoría médica (nombre original "VADA Agents", renombrado a **SSC-Agents**) explorado en un repositorio separado (`hermes-backup`), pensado para evaluarse e integrarse en la fase de **diseño de la nueva plataforma** — la misma fase que excluye el resto de esta wiki (ver [Home](Home)). Se documenta aquí como research/insumo, no como sistema operativo de SSC.
>
> Los casos de ejemplo citados (ej. paciente "Ferreyra") usan **datos ficticios de prueba**, confirmado por el equipo — no son datos reales de pacientes.

## Qué es

Un agente de IA autónomo (corre sobre `hermes-cli`, un framework de orquestación de agentes genérico) especializado en **auditoría médica**: recibe una solicitud (ej. por email), consulta un nomenclador médico y normativa de la obra social correspondiente, y produce un **dictamen de auditoría estructurado** con recomendación (`AUTORIZAR`, `AUTORIZAR_CON_CONDICIONES`, `SOLICITAR_INFO`, `RECHAZAR`) y nivel de riesgo (`BAJO`/`MEDIO`/`ALTO`) por cada práctica solicitada.

Es, en esencia, una automatización asistida por IA del mismo rol que cumple el **Auditor** humano en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones) — pero aplicado a autorización de prestaciones médicas/internación, no a cotizaciones de proveedores.

## Piloto: IOSEP — y la necesidad de pensar multi-tenant

El prototipo se construyó y probó inicialmente sobre **IOSEP** (una obra social específica, con su propio nomenclador — "HPUC v2.0" en los ejemplos relevados — y su propia normativa interna). Sin embargo, el diseño objetivo para SSC-Agents **no debe quedar atado a una sola obra social**: SSC como plataforma apunta a ser **multi-tenant**, dando servicio a múltiples obras sociales simultáneamente.

Esto conecta directamente con un hallazgo ya documentado en [Panorama de Datos](Panorama-de-Datos): el patrón de "convenio con otra obra social" ya se repite al menos 3 veces en los datos existentes (Unión Personal, UPCN, OSPLAD) con estructuras similares pero no unificadas. Un diseño multi-tenant de SSC-Agents debería poder cargar **nomenclador y normativa por tenant/obra social**, no un único nomenclador hardcodeado como en el piloto IOSEP.

## Arquitectura observada (a partir de `hermes-backup`)

- **Framework base**: `hermes-cli`, un orquestador de agentes de IA genérico (no específico de salud) con gestión de sesiones/tareas (`kanban.db`), estado conversacional (`state.db`), logs por tarea, y "workspaces" aislados por tarea (`t_<hash>/`).
- **Perfil de dominio**: `vada-auditor` — un perfil/persona especializado con *skills* propias:
  - `nomenclador-medico`: base de datos de prácticas médicas (`nomenclador.json`) con código, descripción, cobertura básica, si requiere autorización previa, y frecuencia máxima anual.
  - `normativa-iosep`: referencias normativas internas de la obra social (en el piloto, IOSEP) y marco legal nacional (ej. Ley 26.529 de Derechos del Paciente, citada en los dictámenes).
  - Skill de OCR para procesar adjuntos (ej. imágenes de WhatsApp con documentación médica) — mencionada pero no siempre disponible en las corridas observadas.
- **Persistencia de auditorías**: base `vada-auditor.db` (SQLite) con tablas `auditorias`, `hallazgos`, `resultados` — cada corrida registra el dictamen, los hallazgos (observaciones/alertas con su fundamento normativo) y el resultado estructurado en JSON.
- **Múltiples corridas por caso**: se observó que un mismo caso puede re-auditarse varias veces (ej. el caso de ejemplo tuvo 5 corridas: `t_74baea3c`, `t_e52ca5d5`, `t_1df8165d`, `t_60d69cfc`, `t_d1740059`), consolidando el dictamen final a partir de las anteriores — el agente tiene capacidad de "recordar" y referenciar auditorías previas del mismo paciente/caso.

## Qué produce un dictamen (estructura observada)

Por cada práctica/solicitud dentro de un caso:
- Código de nomenclador y descripción.
- Si tiene cobertura básica y si requiere autorización previa.
- **Riesgo** (bajo/medio/alto) y **recomendación** (autorizar, autorizar con condiciones, solicitar información, rechazar).
- **Condiciones** a cumplir si se autoriza (ej. "verificar DNI del acompañante", "notificar al prestador sobre autorización previa").
- **Fundamento**: cita normativa concreta (ej. Ley 26.529, nomenclador HPUC, norma interna de autorización previa de la obra social).

A nivel de caso completo: resumen ejecutivo tabulado, recomendación general, riesgo general, y una sección explícita de **limitaciones de la auditoría** (ej. "BD de la obra social inaccesible, no se pudo verificar estado de cuenta del afiliado" — el agente reporta honestamente lo que no pudo verificar, no lo oculta).

## Relación con SSC (estado actual: no integrado)

SSC-Agents **no está integrado hoy** con [ssc-api-go](Sistema-ssc-api-go) ni [ssc-frontend](Sistema-ssc-frontend) — es un prototipo independiente, probado sobre el caso IOSEP, con su propia base de datos (`vada-auditor.db`, SQLite) separada de PostgreSQL (fuente de verdad de `ssc-api-go`). La intención expresada es evaluar su implementación **dentro de** SSC como motor de asistencia a la auditoría médica.

Esto es conceptualmente análogo al **AI Auditor** ya documentado en [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones#3-auditoría--asistida-por-ia-ai-auditor) de `ssc-frontend` (que llama a OpenAI para sugerir aprobación/rechazo de cotizaciones) — pero SSC-Agents es un agente más estructurado y con dominio propio (nomenclador + normativa + persistencia de dictámenes), no una llamada directa a un LLM genérico desde el frontend.

## Preguntas abiertas para la fase de diseño (no se resuelven en esta página)

- ¿Cómo se integra el nomenclador/normativa por obra social en un modelo multi-tenant? (¿tabla de nomencladores por tenant, carga dinámica, versionado?)
- ¿Dónde vive la persistencia de auditorías de SSC-Agents? (¿se integra a PostgreSQL de `ssc-api-go`, o queda como servicio separado con su propio storage?)
- ¿Qué relación tiene con el **AI Auditor** ya existente en `ssc-frontend`? ¿Lo reemplaza, lo complementa, o son dos capacidades distintas (SSC-Agents para autorización de prestaciones médicas/internación, AI Auditor para cotizaciones de proveedores)?
- ¿Qué controles de seguridad/compliance aplican? — mismo tipo de análisis que [Seguridad y Compliance](Seguridad-y-Compliance) hace para el AI Auditor actual (datos de pacientes viajando a un proveedor de IA) debería repetirse para SSC-Agents antes de integrarlo.
- Gestión de adjuntos/OCR observada en el prototipo (imágenes de WhatsApp) — ¿cómo se recibe y valida documentación médica en el flujo real de SSC?

## Notas / pendientes conocidos

- Esta página se basa en explorar un repositorio de backup (`cerkvenihaxel/hermes-backup`) con workspaces de ejecuciones reales del agente — no en documentación formal de diseño del propio SSC-Agents (no se encontró un README o spec propio del proyecto en ese repo).
- Respuestas propuestas a las preguntas abiertas: ver [Arquitectura Sugerida → Capa de IA](Arquitectura-Sugerida#3-capa-de-ia-ssc-agents-integrado) y la crítica en [Roast → La IA](Roast-Analisis-Critico#6-la-ia-hoy-es-una-demo-no-un-auditor).
