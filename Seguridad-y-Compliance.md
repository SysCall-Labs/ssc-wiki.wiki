---
title: "Seguridad y Compliance"
audience: ops
status: as-is
landing: none
systems: [ssc-api-go, ssc-frontend, siscon2_prod]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
---

# Seguridad y Compliance

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** La IA es opt-in por obra social, el auditor IA de cotizaciones usa un prompt minimizado y salida validada, y el dictado por voz envía audio a un proveedor externo (pendiente de validación GRC). Ver [Inteligencia artificial](Pre-Demo-Novedades) y [Módulos por obra social](Pre-Demo-Novedades#módulos-por-obra-social-feature-flags).

Mapeo as-is de los flujos de datos médicos/PII actuales contra dominios de control de **ISO/IEC 27001 Anexo A**, más una referencia al requisito regulatorio argentino de **ANMAT**. No es una certificación ni una auditoría formal — es un checklist de referencia interna para identificar gaps antes de diseñar la nueva plataforma unificada.

## Datos sensibles identificados y en qué flujos circulan

| Dato | Flujos donde aparece | Sistema(s) |
|---|---|---|
| Nombre, número de afiliado | [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Convenio UP](Flujo-Convenio-Union-Personal), [Entrega e Inventario](Flujo-Entrega-Inventario) | ssc-api-go, siscon2_prod |
| Diagnóstico, justificación médica, plan de tratamiento | [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) | ssc-api-go |
| Medicamento prescrito (nombre, concentración, vía de administración) | [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Convenio UP](Flujo-Convenio-Union-Personal) | ssc-api-go, siscon2_prod |
| Costos y montos aprobados | Todos los flujos de cotización/auditoría/entrega | ssc-api-go, siscon2_prod |
| Contexto de cotización (sin nombre de paciente) enviado a servicio externo | [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones) (AI Auditor) | ssc-api-go → API externa de OpenAI |
| Texto de eventos de negocio para embeddings (RAG) | Todos los flujos con eventos | ssc-api-go → API de embeddings de OpenAI (contenido a verificar) |
| Datos institucionales (sin PII de paciente) | [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) | ssc-api-go |

## Mapeo contra ISO/IEC 27001 Anexo A (por dominio de control)

| Dominio de control (Anexo A) | Situación as-is observada | Gap identificado |
|---|---|---|
| **A.5 Políticas de seguridad de la información** | No se encontró documentación de políticas de seguridad en ninguno de los 4 repos. | ⚠️ Sin política formal documentada. |
| **A.8 Gestión de activos** | Los datos de afiliados/pacientes están identificados a nivel de modelo (`MedicalOrder.AffiliateID`, etc.), pero no hay un inventario de activos de información ni clasificación de sensibilidad documentada. | ⚠️ Sin clasificación formal de datos (ej. "dato de salud" vs "dato administrativo"). |
| **A.9 Control de acceso** | `ssc-api-go` implementa RBAC con sesiones opacas server-side, deny-by-default, y revocación inmediata — buena práctica. Desde 2026-10 suma OIDC con Keycloak y permisos por usuario. `ssc-api` (legacy) usa JWT. `ssc-frontend` tiene permisos granulares por rol. | ⚠️ **Inconsistencia de modelo de autenticación entre sistemas** (sesiones opacas vs JWT) — ningún gap de diseño individual, pero sí de coherencia si ambos backends coexisten durante la migración. |
| **A.10 Criptografía** | No se relevó en este research si las conexiones a PostgreSQL/MySQL usan TLS, ni si hay cifrado en reposo de campos sensibles (ej. diagnóstico). | ⚠️ Sin verificar — pendiente de relevamiento técnico específico. |
| **A.12 Seguridad de las operaciones** | `ssc-api-go` tiene inventario inmutable (sin edición/borrado de movimientos) y outbox transaccional — buena práctica operativa. Sin logs estructurados ni observabilidad confirmada (pendiente propio listado en el README de `ssc-api-go`: "Agregar observabilidad mínima"). | ⚠️ Observabilidad y logging estructurado pendientes (reconocido por el propio equipo). |
| **A.13 Seguridad de las comunicaciones** | *Actualizado 2026-10-21.* El análisis con IA se hace **desde el backend**: la clave no llega al navegador y el prompt de cotizaciones omite el nombre del paciente; el análisis de órdenes médicas envía solo indicadores (si hay diagnóstico o justificación), no el texto clínico. El RAG envía texto de eventos al endpoint de embeddings de OpenAI. | 🟡 **Gap parcial**: (1) ✅ clave fuera del bundle — falta confirmar la rotación de la clave expuesta antes; (2) ⚠️ sigue sin DPA documentado con OpenAI, y no se verificó qué datos personales contiene el texto de eventos que se envía a embeddings. |
| **A.14 Adquisición, desarrollo y mantenimiento de sistemas** | Existe separación de ambientes (test/producción) en la integración SOAP de `siscon2_prod`. `ssc-api-go` y `ssc-frontend` tienen CI en GitHub Actions (build y tests) y un workflow de promoción de staging a producción. | ⚠️ Falta confirmar escaneo de secretos y dependencias en CI. |
| **A.16 Gestión de incidentes de seguridad** | No se encontró documentación de proceso de respuesta a incidentes en ningún repo. | ⚠️ Sin proceso documentado. |
| **A.18 Cumplimiento** | Ningún repo referencia explícitamente ISO 27001, ANMAT, o normativa de protección de datos de salud (Ley 25.326 de Protección de Datos Personales, Argentina) a nivel de código o documentación técnica — la única mención regulatoria encontrada está en `docs/market-research.md` / [Contexto de Mercado](Contexto-de-Mercado), a nivel de análisis de mercado, no de implementación. | 🔴 **Gap**: no hay evidencia de que el sistema haya sido diseñado considerando compliance regulatorio de forma explícita. |

## ANMAT — requisito regulatorio adicional (no es ISO 27001)

El **Sistema Nacional de Trazabilidad de Medicamentos** de ANMAT (Disposición 3683/2011 y sucesoras; IFAs según Disp. 10564/2016) es un requisito **legal obligatorio en Argentina** para cualquier sistema que dispense medicamentos — identificado mediante código **CUFE** por establecimiento, reportado por WebService o carga manual. Existe además un régimen de trazabilidad separado para **productos médicos** (prótesis/implantes), relevante para el gap de modelado ya señalado en [Provisión de Prótesis](Flujo-Provision-Protesis#notas--pendientes-conocidos-as-is).

**Ninguno de los 4 sistemas revisados en esta wiki muestra evidencia de integración con el sistema de trazabilidad de ANMAT.** Esto es un hallazgo relevante para la fase de diseño de la nueva plataforma: cualquier módulo que dispense medicamentos a afiliados debería contemplar esta integración para operar de forma legal.

## Resumen de gaps priorizados (as-is → insumo para fase de diseño)

1. 🟡 **IA con terceros sin DPA:** la clave ya no está en el frontend (resuelto 2026-10), pero falta el acuerdo de procesamiento con el proveedor, confirmar la rotación de la clave expuesta y revisar qué datos van a embeddings.
2. 🔴 **Sin integración con trazabilidad ANMAT** — requisito legal, no solo de buenas prácticas.
3. ⚠️ Inconsistencia de modelo de autenticación entre sistemas (sesiones opacas vs JWT) durante la coexistencia legacy/vigente.
4. ⚠️ Sin clasificación formal de datos sensibles ni políticas de seguridad documentadas.
5. ⚠️ Observabilidad/logging estructurado pendiente (ya reconocido en el roadmap técnico de `ssc-api-go`).

## Alcance y limitaciones de este relevamiento

Este mapeo se basó en lectura de código y documentación de los 4 repos (`siscon2_prod`, `ssc-api`, `ssc-api-go`, `ssc-frontend`), más un relevamiento conceptual de las 3 bases de datos ([Panorama de Datos](Panorama-de-Datos)) — no incluye pruebas de penetración, revisión de infraestructura de despliegue, ni auditoría de configuración de bases de datos más allá de lo observado. Los gaps marcados "sin verificar" requieren relevamiento técnico adicional, no se marcan como ausentes por defecto.

> Dato de escala relevante: la base `siscon` tiene ~152.000 registros de afiliados con PII (documento, domicilio, teléfono, email) y las bases de droguería/Zafiro manejan movimientos de stock del orden de los millones de filas — el volumen real de datos sensibles en juego es significativamente mayor al que sugiere el código de `ssc-api-go` en aislamiento (ver [Panorama de Datos](Panorama-de-Datos)).

**Explícitamente fuera de alcance de esta página**: diseño de solución para los gaps identificados. Las propuestas están en [Arquitectura Sugerida → Seguridad y compliance por diseño](Arquitectura-Sugerida#6-seguridad-y-compliance-por-diseño) y en la [Fase 1 del Roadmap](Roadmap-y-Optimizacion#fase-1-cimientos-mientras-el-negocio-sigue-en-siscon2_prod). La obligación de receta electrónica (Ley 27.553, Res. 2214/2025, ReNaPDiS/CUIR) también aplica y se analiza en el [Roast](Roast-Analisis-Critico#5-regulación-el-elefante-en-el-quirófano).
