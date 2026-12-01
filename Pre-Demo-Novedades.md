---
title: "Novedades Pre-Demo"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift:
  - "ADR-007 to ADR-010 status (Proposed) not re-verified: ssc-architecture was not checked."
---

# Novedades Pre-Demo (2026-11-01)

> **Estado:** registro histórico de lo que trajo la pre-demo, publicada el 2026-11-01 en las ramas `feature/pre-demo` de `ssc-api-go`, `ssc-frontend` y `ssc-architecture`. Esas ramas **ya están integradas en `main`**, y el flujo vigente de cada circuito se describe en su página ([Crónicos](Flujo-Medicamentos-Cronicos), [Institucionales](Flujo-Medicamentos-Institucionales), [Prótesis](Flujo-Provision-Protesis), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario)). Lo que llegó a `main` después, hasta el 2026-11-20, está en [Después de la pre-demo](#después-de-la-pre-demo). Las decisiones de arquitectura asociadas (ADR-007 a ADR-010) quedaron en estado **Proposed**.
>
> Origen: reunión de requerimientos pre-demo del 2026-10-30, para la demo del circuito de prótesis con la jefa de prótesis de IOSEP. Prioridades: circuito completo, intuitivo, que no falle y usable en el celular.

## Circuito completo

```mermaid
flowchart LR
  M[Médico o admin<br/>orden en 3 pasos] --> A{Auditor<br/>autoriza por ítem}
  E[Efector<br/>pedido institucional] --> A
  A -->|aprobada| P[Proveedores cotizan<br/>con vista rápida]
  P --> Q{Auditor audita<br/>y adjudica}
  Q --> D[Proveedor entrega<br/>remito + acta]
  D --> R[Recepción<br/>DELIVERED]
  R --> C[Certificado de implante<br/>posquirúrgico]
  C --> Z[Admin cierra el circuito<br/>CLOSED]
```

Una orden nueva queda **pendiente de auditoría**. El proveedor la ve en *Oportunidades* recién cuando el auditor la autoriza.

## Flujos por rol

| Rol | Qué cambia | Pasos |
|---|---|---|
| **Médico** | Nueva orden en un wizard de 3 pasos (paciente → qué necesita → justificación), después revisar y enviar. Busca en el depósito de la obra social: prótesis, medicamento o insumo, con nombre, presentación, monodroga y laboratorio. Dicta por voz el diagnóstico y la justificación. Adjunta la orden con **Subir archivo** o **Sacar foto**. *Mis órdenes* muestra el estado, el historial y permite **Repetir orden**. | 3 pasos + confirmación |
| **Auditor** | Una sola **Bandeja** con pestañas: órdenes por autorizar, cotizaciones por auditar y entregas por cerrar. Decide por ítem (aprobar, parcial o rechazar), compara cotizaciones lado a lado y adjudica. | Auditar cotización: de 4 a 2 pantallas |
| **Proveedor** | *Oportunidades* en tarjetas con **vista rápida**: urgencia, médico o institución, obra social, iniciales del paciente y qué se provee. Cotiza en un solo formulario con total automático y entrega subiendo los documentos de cierre. | Cotizar: de 3 a 2 pantallas; adjuntar: de 3 acciones a 1 |
| **Administrador** | El inicio es el **Circuito de provisión**, con 6 etapas, contadores y los casos recientes de cada una; desde una orden del circuito abre su seguimiento (`/admin/circuit/ordenes/:id`). Elige la obra social activa en el encabezado. Carga órdenes con el **mismo wizard del médico** (el formulario completo queda como alternativa), administra los **Módulos y funciones** y cierra el circuito. | Replicar o revisar un caso desde el circuito |
| **Efector** | Sin cambios de flujo. El pedido institucional entra en la misma bandeja del auditor. | — |

Detalle: [ssc-frontend #11](https://github.com/SysCall-Labs/ssc-frontend/issues/11) (médico), [#14](https://github.com/SysCall-Labs/ssc-frontend/issues/14) (auditor), [#15](https://github.com/SysCall-Labs/ssc-frontend/issues/15) (proveedor), [#12](https://github.com/SysCall-Labs/ssc-frontend/issues/12) (admin).

## Cierre documental de entregas

El circuito termina con la documentación que sube el proveedor (ADR-008, Proposed; [ssc-api-go #5](https://github.com/SysCall-Labs/ssc-api-go/issues/5), [ssc-frontend #16](https://github.com/SysCall-Labs/ssc-frontend/issues/16)).

| Qué se provee | Documentos requeridos para cerrar | Cuándo |
|---|---|---|
| Prótesis / implantes (ítems `equipment`) | Remito + Acta de aceptación + **Certificado de implante** | Remito y acta antes de recibir; el certificado es posquirúrgico, después de `DELIVERED` |
| Medicamentos e insumos | Remito | Antes de recibir |
| Factura | Opcional (SSC no es un sistema de facturación) | Cualquier momento hasta el cierre |

Reglas:
- **Inmutabilidad (ARCH-014):** desde `DELIVERED`, `RETURNED` o `CANCELLED` no se borra ningún adjunto. Con `DELIVERED` solo se suben el certificado, la factura u otros documentos. Una entrega cerrada no admite cargas.
- El **cierre** (`POST /api/material-delivery/{id}/close`) lo hace el admin o quien tenga permiso de completar entregas, nunca el proveedor. Deja el historial `CLOSED` y el evento `material_delivery.closed` en la misma transacción.
- `GET /api/material-delivery/{id}/closure` informa qué falta.
- **Cambio posterior (2026-11-14):** el certificado de implante pasó a ser **opcional**: se puede adjuntar, pero no bloquea el cierre. Ver [Entrega e Inventario](Flujo-Entrega-Inventario#5-cierre-documental).

## Catálogo maestro de medicamentos y prótesis

Un solo catálogo global, sin datos de pacientes, que reemplaza a las tres copias (ADR-007, Proposed; [ssc-api-go #4](https://github.com/SysCall-Labs/ssc-api-go/issues/4), [ssc-frontend #13](https://github.com/SysCall-Labs/ssc-frontend/issues/13)).

| Fuente | Qué aporta | Volumen importado (local, 2026-11-01) |
|---|---|---|
| `drogueria.articulos` (familia/grupo 01) | Nombre comercial, presentación, laboratorio, troquel, código Alfabeta, precio de lista sin IVA y su fecha | 29.829 medicamentos activos, 19.226 con precio |
| `zafiro.articulos_fcia` y tablas `*_fcia` (mismo `id_articulo`) | **Monodroga**, acción terapéutica, forma, potencia, vía, multidrogas y GTIN | 2.823 monodrogas, 29.474 productos con GTIN |
| `siscon.articulos` (familia 13) | Prótesis/OPME agrupadas por especialidad (traumatología, neurocirugía, hemodinamia…) | 1.131 prótesis (8 duplicados rechazados) |

- **Precios:** el historial es append-only (cada cambio es una fila nueva con fecha y corrida de origen). Solo los ven el Admin y el Auditor, y únicamente con el módulo *Precios de referencia* activo. En la demo están ocultos y el depósito usa precio 0.
- **Control de calidad:** un lote queda retenido si desaparece más del 20 % de los productos activos o si hay un repricing masivo. Forzarlo queda registrado.
- **Hallazgo de datos:** las tablas farmacológicas de Zafiro guardan texto en CP850 dentro de columnas latin1 (`á` = `0xA0`), mientras que `drogueria` guarda latin1 real. El importador decodifica cada valor.
- **Puente con el flujo:** las órdenes siguen referenciando el depósito de cada obra social. El seeder habilita ahí los productos del catálogo maestro (código `MP-{fuente}-{código}`).
- **API:** `/api/v1/catalog/products`, `/monodrugs`, `/categories`, `/products/{id}/prices`, `/sync-runs`. Pantalla `/catalogo` (*Vademécum y prótesis*).

## Módulos por obra social (feature flags)

Cada obra social enciende o apaga funciones, estilo Unleash. Solo el **administrador de esa obra social** ve y cambia el panel *Módulos y funciones* (`/admin/modulos`). Cada cambio queda auditado ([ssc-api-go #7](https://github.com/SysCall-Labs/ssc-api-go/issues/7), [ssc-frontend #17](https://github.com/SysCall-Labs/ssc-frontend/issues/17)).

| Módulo | Para quién | Por defecto | Procesa datos fuera de SSC |
|---|---|---|---|
| Dictado por voz con IA (`ai.dictation`) | Médico | Apagado | Sí (Gemini) |
| Revisión IA de órdenes médicas (`ai.medical_order_review`) | Auditor, Admin | Apagado | Sí |
| Auditor IA de cotizaciones (`ai.quotation_audit`) | Auditor | Apagado | Sí |
| Consultas IA (`ai.knowledge`) | Auditor, Admin | Apagado | Sí |
| Vademécum y prótesis (`catalog.vademecum`) | Todos | Encendido | No |
| Precios de referencia (`catalog.reference_prices`) | Auditor, Admin | Apagado | No |

Un módulo apagado oculta su pantalla y el backend responde 403 en sus rutas. Si la plataforma no tiene configurado lo que un módulo requiere (por ejemplo, la clave del proveedor de IA), el panel lo muestra como *Activado, falta configuración del servidor*.

## Dictado por voz

- El médico toca **Dictar** junto al diagnóstico o la justificación. Graba hasta 2 minutos y el texto aparece resaltado y editable, con opción **Deshacer**. Nunca se envía solo.
- La transcripción la hace el backend con Gemini (`gemini-3.5-transcribe`, español latinoamericano, vocabulario clínico). La clave no llega al navegador, y no se guardan ni se registran el audio ni el texto ([ssc-api-go #8](https://github.com/SysCall-Labs/ssc-api-go/issues/8)).
- **Privacidad:** el audio sale de SSC hacia Google. Para producción hace falta un proyecto pago (sin uso de los datos para entrenamiento) y la validación de GRC sobre la transferencia internacional (Ley 25.326). En la demo se usan solo datos sintéticos.

## Inteligencia artificial: qué es seguro hoy

- **Consultas IA** no es un buscador de normativa. Responde preguntas operativas sobre el estado de órdenes, cotizaciones y entregas, a partir de eventos que no contienen texto clínico. Respeta la obra social y el usuario, y su riesgo de exfiltración es bajo.
- **Auditor IA de cotizaciones:** se endureció. La consulta no se guarda en el proveedor, la respuesta se valida con un esquema estricto, el prompt va minimizado (sin paciente ni textos libres), hay un límite de 5 consultas por minuto y cada sugerencia queda registrada. La IA no cambia estados ([ssc-api-go #9](https://github.com/SysCall-Labs/ssc-api-go/issues/9)).
- **Copiloto de auditoría** (ADR-010, Proposed; [ssc-architecture #30](https://github.com/SysCall-Labs/ssc-architecture/issues/30)). Toma lo reutilizable de los agentes de hermes en niveles: N1 reglas determinísticas que sugieren con cita, N2 criterios pre-llenados y editables, N3 automatización solo de casos sin hallazgos y por reglas, nunca con un LLM ni con la firma. No se reutiliza el runtime de hermes, que tenía shell local y no redactaba datos personales.

## Datos de la demo

- **Obras sociales:** APOS (La Rioja) e IOSEP (Santiago del Estero). El admin y un médico tienen acceso a las dos y cambian de obra social desde el encabezado.
- **Por obra social:** 15 afiliados **ficticios** (`DEMO-…`, DNI ≥ 90.000.000), 2 instituciones, 2 proveedores (ortopedia y droguería) y un depósito con artículos reales del catálogo maestro.
- **Escenarios listos:** prótesis pendiente de auditoría, prótesis aprobada para cotizar, medicamento de alto costo cotizado por 2 proveedores, adjudicado y en tránsito, pedido institucional pendiente y prótesis entregada esperando el certificado de implante.
- Se genera con `cmd/predemo-seed` (solo local, con confirmación explícita). Los usuarios y contraseñas locales **no se publican en la wiki**: están en un documento local del workspace ([ssc-api-go #6](https://github.com/SysCall-Labs/ssc-api-go/issues/6)).

## Design system de salud

Paleta teal clínico, con contraste AA verificado para el botón principal, y componentes accesibles con áreas táctiles de al menos 44 px. En el celular hay navegación inferior y barras de acción fijas al pie de la pantalla ([ssc-frontend #10](https://github.com/SysCall-Labs/ssc-frontend/issues/10), ADR-009 Proposed).

## Pendientes y unknowns

- **unknown:** licencia de uso de datos Alfabeta/Farmanor para multi-tenant y para vender la API de precios aparte.
- **unknown:** trazabilidad ANMAT en el cierre de medicamentos trazados.
- Entregas históricas sin remito ni acta quedan pendientes de cierre.
- Sincronización programada del catálogo, endpoint agregado para los contadores del circuito y prueba con micrófono real en Safari/iOS.
- Aceptación de ADR-007 a ADR-010. (El merge de `feature/pre-demo` a `main` ya se hizo.)

## Después de la pre-demo

Lo que llegó a `main` de `ssc-frontend` entre el 2026-11-01 y el 2026-11-20 (integración del 2026-11-14 y ajustes del 2026-11-20). El detalle está en cada página de flujo.

**Médico** ([Crónicos](Flujo-Medicamentos-Cronicos))
- *Mis órdenes* con buscador por paciente, número de orden o DNI, y nueva pantalla **Pacientes** (`/medico/pacientes`) con el historial de cada paciente y *Nueva orden para este paciente*.
- En el wizard: tipo **Práctica** (nomenclador), **chequeo de cobertura** en "Revisar y enviar" (orienta, no bloquea) y **Mejorar con entrenamiento inteligente** para la justificación.
- En el seguimiento: **Compartir** la orden (WhatsApp, correo, PDF o copiar), card **Auditoría** con el resultado por artículo, **nota al auditor** tras un rechazo o una autorización parcial, y corrección cuando el auditor devuelve la orden con observación.

**Auditor** ([Crónicos](Flujo-Medicamentos-Cronicos), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones))
- **Bandeja** con colas *Órdenes por autorizar*, *Cotizaciones por auditar*, *Entregas por cerrar*, *Autorizadas* (con la etapa de cada pedido) y *Rechazadas* (de consulta); resumen por cola, filtros en la URL y lista agrupada por prioridad.
- **Decisión del caso** (`/auditor/decisiones/:kind/:id`, para órdenes médicas y pedidos institucionales), con fecha de creación y plazo en días, **reglas de cobertura**, **dictamen de IA** (dictamen-v1) con **Usar sugerencias**, y **Devolver con observación** (2026-11-20).
- **Auditar cotizaciones** con el pedido original, elección del proveedor, **Aprobar y adjudicar** en un paso, número de cotización, **Analizar con IA** que solo se aplica con *Aplicar sugerencia*, y **comparativa para adjudicar** con reputación del proveedor.
- **Pacientes** (`/auditor/pacientes`): ficha del afiliado, quién lo atendió y todas sus solicitudes. El menú del auditor ya no muestra Administración.
- Historial de autorizaciones con actor y acciones legibles.

**Proveedor** ([Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario))
- *Oportunidades* como bandeja de trabajo, con filtros de prioridad y antigüedad; menú **Cotizaciones** (Mis cotizaciones, Oportunidades, Cotizaciones auditadas).
- Validez rápida, condiciones de entrega, pago y garantía precargadas desde su alta, y **Preparar entrega** / **Ver entrega** desde las cotizaciones auditadas.

**Administrador**
- Panel de inicio rediseñado: **Qué hacer ahora**, colas de prioridad y circuito completo con búsqueda, etapas expandibles y la etapa *Entregadas · cierre pendiente de verificación*.
- **Menú por actor**: Médicos, Institucional, Proveedores (tablas de **Cotizaciones** y **Entregas** por proveedor) e Inventario.
- *Pedidos institucionales* como bandeja con pestañas *Por revisar*, *Cambios solicitados*, *Aprobados* y *Todos* ([Institucionales](Flujo-Medicamentos-Institucionales)).
- Alta del proveedor con datos bancarios y condiciones, tipo **Ortopedia**, y dirección del consultorio del médico como dirección de entrega sugerida.
- **Reglas de cobertura** (`/admin/coverage-rules`), con propuestas de alta y archivo, y **guía rápida** (`/admin/guide`) (2026-11-20).
- Prótesis propias de la obra social en *Vademécum y prótesis* (permiso `MANAGE_TENANT_CATALOG`) ([Prótesis](Flujo-Provision-Protesis)).
- Vincular acceso SSO desde la edición del usuario (2026-11-01).

**Entregas** ([Entrega e Inventario](Flujo-Entrega-Inventario))
- Panel **Próximo paso**, notas unificadas, avisos de confirmación y explicación cuando una cotización no admite una entrega nueva.
- Certificado de implante **opcional** e historial con nombre y rol del usuario.

**Transversal:** marca **SSC Salud** (logo, favicon y título) y vista previa de adjuntos.

## Referencias

- Issues: ssc-api-go [#4](https://github.com/SysCall-Labs/ssc-api-go/issues/4)–[#10](https://github.com/SysCall-Labs/ssc-api-go/issues/10) · ssc-frontend [#10](https://github.com/SysCall-Labs/ssc-frontend/issues/10)–[#17](https://github.com/SysCall-Labs/ssc-frontend/issues/17) · ssc-architecture [#29](https://github.com/SysCall-Labs/ssc-architecture/issues/29), [#30](https://github.com/SysCall-Labs/ssc-architecture/issues/30).
- ADRs (Proposed): ADR-007 catálogo maestro, ADR-008 cierre documental, ADR-009 design system y flujos por rol, ADR-010 copiloto de auditoría (`ssc-architecture/adrs`, rama `feature/pre-demo`).