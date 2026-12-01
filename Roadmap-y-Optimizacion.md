---
title: "Roadmap y Optimización"
audience: business
status: to-be
landing: none
systems: []
last_verified: null
known_drift:
  - "Multi-tenancy is no longer only planned: ssc-api-go main has insurer tenancy (internal/tenantcatalog)."
---

# Roadmap y Optimización de Recursos

> Fase **to-be**. Orden propuesto para ejecutar la [Arquitectura Sugerida](Arquitectura-Sugerida) y las [Mejoras de Flujos](Mejoras-de-Flujos) con un equipo chico, sin reescribir todo de golpe. Las fases no tienen fechas: se avanzan cuando se cumple el criterio de salida.

## Optimización de recursos: dejar de mantener lo que no suma

El recurso más caro de SSC hoy no es la infraestructura, es **el tiempo del equipo repartido en cuatro bases de código** (ver [Roast](Roast-Analisis-Critico#3-cuatro-stacks-para-un-solo-dominio)).

| Decisión | Efecto |
|---|---|
| Congelar `ssc-api` (NestJS) y archivarlo | Un stack menos. Ya está reemplazado por `ssc-api-go`. |
| Feature freeze en `siscon2_prod`: solo correcciones | Cada feature nueva en Laravel es deuda que después hay que migrar. |
| SSC-Agents se reescribe como worker dentro de `ssc-core` | Se elimina el framework genérico y la SQLite paralela; se conservan prompts, nomenclador, normativa y formato de dictamen. |
| Un catálogo maestro de artículos | Reemplaza las tres copias de `articulos` (siscon, drogueria, zafiro). |
| Un módulo de convenios | Reemplaza `up_*`, `upcn_*` y `osplad_*` (cobertura) y `banda_descuentos*`, `proveedores_convenio`, `articulos_convenio` (comerciales). |
| Un solo Postgres con RLS | En lugar de una base por cliente. |
| Monolito + workers en el mismo binario | Un pipeline de deploy, un set de métricas. |

Optimización de infraestructura y de costo de IA:

- **Las reglas resuelven primero.** Cada caso que el motor de reglas resuelve es una llamada al LLM que no se paga. Es el principal ahorro de costo de IA.
- Modelos chicos para extracción y clasificación; el modelo grande solo para el dictamen del carril humano.
- Cache de respuestas por versión de caso (no re-auditar lo que no cambió; en el piloto, un caso se corrió 5 veces).
- pgvector en la misma base antes que una base vectorial aparte.
- Workers que escalan a cero cuando no hay cola.
- Para estimar costos de AWS, usar la [calculadora oficial](https://calculator.aws/).

---

## Fase 0: Decidir (antes de escribir código)

Responder las [preguntas incómodas](Roast-Analisis-Critico#preguntas-incómodas-que-hay-que-contestar-antes-de-escribir-más-código):

- Modelo de negocio: quién paga y cuánto. **Propuesta** en [Costos y Estrategia](Costos-y-Estrategia-Competitiva#4-estrategia-de-precios-sugerida): planes Bronze (gratis) a Diamond con afiliados incluidos y excedente, más implementación.
- Sistema que sobrevive (propuesta: `ssc-api-go` como base de `ssc-core`).
- Emitir o consumir recetas electrónicas (propuesta: consumir, ver [Arquitectura](Arquitectura-Sugerida#4-integraciones-puertos-y-adaptadores)).
- ~~Definición de tenant~~ → **decidido** (ver abajo). Pendiente: modelo de participantes globales y acceso de gerenciadoras.
- Primera obra social piloto y su métrica de éxito. Provincias ya decididas (La Rioja y Santiago del Estero). **Propuesta de tenants piloto:** APOS (La Rioja), que ya opera en `siscon2_prod` con datos reales, e IOSEP (Santiago del Estero), donde se probó SSC-Agents. Falta confirmar y definir la métrica.
- Contrato con Alfa Beta: licencia multi-tenant, uso del precio para cálculos comerciales y redistribución.
- Consulta legal: Ley 25.326 (datos sensibles, transferencia internacional), ReNaPDiS, responsabilidad sobre dictámenes asistidos por IA.

**Criterio de salida:** decisiones escritas en esta wiki.

### Decisiones tomadas

| Fecha | Decisión | Consecuencia |
|---|---|---|
| 2026-10-16 | **Un tenant = una obra social.** | Toda tabla de negocio lleva `tenant_id` de la obra social, con RLS. Afiliados, órdenes, reglas de cobertura, nomenclador, vademécum y auditorías son privados de cada obra social. Detalle en [Arquitectura → Multi-tenancy](Arquitectura-Sugerida#1-multi-tenancy). |
| 2026-10-16 | **Un usuario puede pertenecer a varias obras sociales, sin cruzar datos.** | Membresías con roles por tenant; un solo tenant activo por sesión. Detalle en [Arquitectura → Usuarios en varias obras sociales](Arquitectura-Sugerida#usuarios-en-varias-obras-sociales--decidido-2026-10-16). |
| 2026-10-16 | **Muchas provincias, muchas obras sociales por provincia.** | La provincia es una jurisdicción, no un tenant: las obras sociales nacionales operan en varias provincias. Reglas en niveles nacional → provincial → obra social → convenio. Detalle en [Arquitectura → Provincias](Arquitectura-Sugerida#provincias-muchas-provincias-muchas-obras-sociales-por-provincia--decidido-2026-10-16). |
| 2026-10-16 | **Jurisdicciones iniciales: La Rioja y Santiago del Estero.** | Solo estas dos provincias se cargan como jurisdicciones activas. El modelo sigue preparado para sumar más sin cambios de esquema. |
| 2026-10-16 | **Ninguna provincia exige hoy que los datos se alojen en su territorio.** | No se necesita una base por provincia. Sigue vigente la restricción nacional: alojar datos fuera de Argentina es transferencia internacional (Ley 25.326), a validar con legal. |
| 2026-10-16 | **Un médico puede trabajar con muchas obras sociales y un afiliado puede tener más de una.** | Médico y persona son identidades globales; cartilla y afiliación son por obra social. Cada orden pertenece a la obra social que la cubre. Duplicados entre obras sociales se detectan con una verificación que solo responde sí/no. Detalle en [Arquitectura](Arquitectura-Sugerida#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16). |
| 2026-10-16 | **MVP con 5 desarrolladores sobre una VM de DigitalOcean (8 GB RAM, 120 GB).** | Alcanza para el piloto si se suman backups fuera de la VM, staging y modo contingencia del validador. Región a revisar por la Ley 25.326. Detalle en [Costos y Estrategia](Costos-y-Estrategia-Competitiva). |
| 2026-10-16 | **SSC digitaliza los procesos con el mínimo esfuerzo para la obra social.** | SSC es el validador ante las farmacias y arma presentaciones, integraciones y reportes. La obra social aporta padrón, parámetros de plan, cartilla, convenios y auditores para casos dudosos. Detalle en [Mejoras de Flujos](Mejoras-de-Flujos#principio-la-obra-social-hace-lo-mínimo--decidido-2026-10-16). |
| 2026-10-16 | **El precio de lista viene de una integración con Alfabeta.** | Catálogo maestro global y precio de referencia con historial inmutable, sincronizado a diario. Resuelve también la clasificación ATC y SNOMED. Falta validar la licencia (multi-tenant, uso comercial, redistribución). Detalle en [Arquitectura](Arquitectura-Sugerida#integración-con-alfabeta--decidido-2026-10-16). |
| 2026-10-16 | **Los convenios también son entre obra social y proveedor** (ej. bandas de descuento por tipo de medicamento). | Tres tipos de convenio (cobertura, comercial, prestacional) en un solo módulo. Las bandas se definen por artículo, principio activo, acción farmacológica, patología o laboratorio, con vigencia y precedencia. Detalle en [Mejoras de Flujos](Mejoras-de-Flujos#32-convenios-comerciales-con-proveedores-bandas-de-descuento). |

### Preguntas que abre esta decisión

1. **Gerenciadoras.** ✅ Resuelto: membresía de usuario en varios tenants, con el tenant activo elegido en la sesión y sin cruce de datos.
2. **Convenios entre obras sociales** (Unión Personal, UPCN, OSPLAD). El afiliado es de un tenant y la prestación se autoriza contra otro. Propuesta: el caso pertenece al tenant que paga, y el otro recibe solo los datos mínimos del convenio.
3. **Proveedores y efectores** quedan como participantes globales, que ven solo lo que cada obra social les publica.
4. **Sub-planes o delegaciones** de una misma obra social (planes, sucursales): se modelan como atributos dentro del tenant, no como tenants separados. Las **provincias** son una jurisdicción aparte (✅ ver decisión arriba).

## Fase 1: Cimientos (mientras el negocio sigue en siscon2_prod)

1. CI en todos los repos que sigan vivos: build, tests, lint, escaneo de secretos y dependencias.
2. `tenant_id` + RLS en todas las tablas de `ssc-api-go`, con rol de aplicación no dueño y `FORCE ROW LEVEL SECURITY`. **Es lo primero porque cada migración sin tenant encarece el cambio.**
3. Tests de aislamiento entre tenants en CI.
4. Corregir el relay de outbox para que no descarte eventos sin handler. Completar el esquema de eventos y guardar la foto de precio, banda y reglas en cada hecho: es la base de toda la [reportería](Reporteria-y-Analitica).
5. Apagar el AI Auditor del navegador y rotar la API key de OpenAI que estuvo expuesta.
6. Limpiar el README de rutas locales; despliegue en un entorno de staging real (no Docker en una laptop).
7. Backups automáticos y prueba de restauración.
8. **Integración con Alfabeta** y catálogo maestro con historial de precios. Va en esta fase porque el vademécum, las bandas de descuento y toda la reportería dependen de él. Antes: cerrar la licencia con Alfa Beta.

**Estado al 2026-10-21:** ✅ 1 (CI; falta confirmar escaneo de secretos y dependencias) · 🟡 2 (tenancy en curso: tablas clínicas y de cotización/entrega con RLS; faltan efectores, salud, inventario, catálogo, pedidos y proveedores; un solo tenant operativo) · ❓ 3 · 🟡 4 (relay corregido; falta la foto de precio, banda y reglas) · ✅ 5 código / ❓ rotación de la clave · 🟡 6 (workflows de staging; el README conserva rutas locales) · ❌ 7 · ❌ 8.

**Criterio de salida:** staging multi-tenant con dos tenants de prueba que no se ven entre sí, y CI en verde.

## Fase 2: Motor de reglas y modo sombra

1. Integrar GoRules ZEN con `rule_set` versionado por tenant y registro de decisión.
2. Migrar las primeras reglas reales: vademécum (desde `CodigosAlfabetaPermitidos.php`), elegibilidad básica, umbrales de aprobación.
3. **Modo sombra** sobre el histórico de `siscon` (pedidos y cotizaciones): el motor decide y se compara contra lo que decidió el auditor.
4. Tablero de concordancia por tipo de prestación (primer tablero de [Reportería y Analítica](Reporteria-y-Analitica#4-autorizaciones-y-auditoría)).

**Criterio de salida:** concordancia medida y aceptada por el equipo de auditoría para al menos un tipo de prestación de bajo riesgo.

## Fase 3: Primer tenant en producción (strangler fig)

1. Migrar el primer tenant piloto: afiliados, convenios y catálogo desde `siscon` hacia `ssc-core`.
2. Encender el carril automático solo para el tipo de prestación validado en la fase 2.
3. Módulo de convenios generalizado, empezando por Unión Personal (el adaptador SOAP CA_V20 ya existe en PHP como referencia).
4. Tableros base para la obra social piloto: gasto, autorizaciones, convenios y ahorro, con reportes programados ([Reportería](Reporteria-y-Analitica)).
5. Ese tenant deja de operar en `siscon2_prod`.

**Criterio de salida:** el tenant opera de punta a punta en `ssc-core` durante un ciclo completo de facturación sin volver al sistema viejo.

## Fase 4: IA integrada

1. SSC-Agents como worker: casos seudonimizados, salida con esquema fijo, una corrida por versión de caso.
2. Proveedor de LLM con acuerdo de procesamiento de datos, invocado solo desde el backend.
3. RAG sobre pgvector con nomenclador y normativa del tenant, más eventos del outbox.
4. Ingesta de email/WhatsApp con confirmación humana de los datos extraídos.

**Criterio de salida:** el tiempo medio de revisión de casos del carril humano baja frente a la línea base, sin que suba la tasa de dictámenes revertidos.

## Fase 5: Regulación y escala

1. Integración con receta electrónica (CUIR) como entrada de órdenes.
2. Módulo OPME con trazabilidad ANMAT SNT-PM.
3. Informe de dispensa a ANMAT para medicamentos trazables, usando GTIN del catálogo.
4. Mapeo FHIR AR Core para interoperar con el bus nacional cuando se requiera.
5. Migración del resto de los tenants; apagado de `siscon2_prod`.
6. Reposición automática, pedidos contra contrato y score de proveedores.

**Criterio de salida:** `siscon2_prod` apagado.

---

## Métricas para todo el roadmap

| Métrica | Para qué |
|---|---|
| % de casos resueltos sin intervención humana, por tenant y tipo | Mide la automatización real |
| Tiempo desde la solicitud hasta la autorización y hasta la entrega | Lo que siente el afiliado |
| Tasa de decisiones automáticas revertidas en la auditoría por muestreo | Mide si la automatización es segura |
| Ahorro contra precio de referencia en cotizaciones | Lo que le importa a quien paga |
| Costo de IA por caso | Controla que la IA no se coma el margen |
| Incidentes de aislamiento entre tenants | Tiene que ser cero |

## Riesgos del roadmap

- **Tenancy tarde:** si la fase 1 se saltea "para avanzar más rápido", la fase 3 cuesta el triple.
- **Migración sin fin:** sin un criterio de salida y una fecha de apagado, `siscon2_prod` vive para siempre.
- **IA antes que reglas:** encender SSC-Agents antes del motor de reglas sube el costo y deja decisiones sin trazabilidad.
- **Regulación como "fase 5":** si la primera obra social piloto exige receta electrónica o trazabilidad ANMAT desde el día uno, esa integración se adelanta a la fase 3. Se decide en la fase 0.
