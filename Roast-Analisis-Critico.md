---
title: "Roast: Análisis Crítico"
audience: business
status: research
landing: none
systems: []
last_verified: 2026-10-21
known_drift: []
---

# Roast: Análisis Crítico de la Idea

> Fase **to-be**. Esta página es deliberadamente dura: el objetivo es encontrar dónde se rompe la idea *antes* de que la rompa el mercado, un regulador o un incidente de datos. Cada crítica está atada a evidencia del as-is o a research externo. Al final está lo que sí está bien, que es bastante.

> 🔄 **Estado al 2026-10-21** (el análisis de abajo se conserva como estaba): ✅ AI Auditor movido al backend; ✅ relay de outbox sin pérdida silenciosa de eventos; ✅ CI en `ssc-api-go` y `ssc-frontend`, y el frontend pasó de 0 a 149 tests; 🟡 multi-tenancy en curso (`tenants` + RLS en parte de las tablas). Siguen abiertos: receta electrónica (CUIR), ANMAT, OPME, motor de reglas y un sistema que sobreviva.

## Veredicto en una línea

Hoy SSC no es una plataforma: son **tres implementaciones del mismo dominio para tres clientes distintos**, un prototipo de IA corriendo sobre SQLite, y un esquema "multi-tenant" que no tiene ni una columna `tenant_id`. La idea es buena; la ejecución actual no escala ni pasa una auditoría regulatoria.

---

## 1. "El Bionexo de las obras sociales": la comparación te juega en contra

[Bionexo](Contexto-de-Mercado) arrancó en el año 2000, recibió US$ 80M de Bain Capital en 2021 (valuación > US$ 180M), declara más de 35.000 proveedores conectados y hoy opera como **Bionexo Tasy**, con un ERP hospitalario integrado. Su ventaja no es el software: es la **liquidez del marketplace** (miles de compradores y proveedores ya conectados) y 25 años de datos de precios.

Lo que eso implica para SSC:

- **Un marketplace sin liquidez es un formulario.** SSC necesita que haya proveedores cotizando *y* obras sociales pidiendo, en simultáneo. No hay en ningún repo ni documento una estrategia de *cold start* (¿quién entra primero y por qué?).
- **No está definido quién paga.** ¿Fee por transacción al proveedor? ¿Suscripción de la obra social? ¿Porcentaje del ahorro? Sin modelo de ingresos, no hay forma de decidir qué automatizar primero.
- **Competir de frente con Bionexo en compras hospitalarias es perder.** Donde Bionexo es débil es en lo que SSC ya sabe hacer: **autorización y auditoría médica del lado del pagador** (obra social), convenios entre obras sociales, y el ecosistema provincial/sindical argentino. Ese es el nicho; el marketplace es un medio, no el producto.

## 2. Multi-tenant que no existe

Se dice que SSC es multi-tenant con muchas obras sociales. La evidencia:

- **0 referencias a `tenant`** en las 24 migraciones de [ssc-api-go](Sistema-ssc-api-go). El `X-Tenant-ID` solo viaja como header de trazabilidad hacia los eventos; no particiona nada.
- `ObraSocial` es una entidad de catálogo más (ABM), no un límite de aislamiento de datos.

Agregar tenancy a un esquema que ya tiene datos es de los refactors más caros que existen: toca cada tabla, cada query, cada índice, cada test. **Cada migración nueva sin `tenant_id` encarece la deuda.** Y en salud, un bug de aislamiento entre tenants no es un bug: es una filtración de datos sensibles bajo la Ley 25.326.

## 3. Cuatro stacks para un solo dominio

| Sistema | Stack | Cliente | Estado |
|---|---|---|---|
| [siscon2_prod](Sistema-siscon2-prod) | Laravel + MySQL | Global Médica / APOS La Rioja | Con datos reales de volumen |
| [ssc-api](Sistema-ssc-api) | NestJS + Postgres | SISCON / Ministerio de Salud | Congelado |
| [ssc-api-go](Sistema-ssc-api-go) | Go + Postgres | "Plataforma" | Corre en Docker local |
| [SSC-Agents](SSC-Agents-Insumo-Diseno) | Python + SQLite sobre framework genérico | IOSEP (piloto) | Prototipo |

Y dentro de los datos, el patrón "convenio de alto costo con otra obra social" está **implementado tres veces por separado**: `up_consumos` (siscon), `upcn_consumos` y `osplad_consumos` (drogueria) — ver [Panorama de Datos](Panorama-de-Datos). Eso no es una plataforma: es copy-paste por cliente.

El riesgo real no es técnico, es de foco: si no se decide **cuál es el sistema que sobrevive**, el próximo cliente va a disparar la reescritura número cinco.

## 4. El volumen real vive en el sistema "legacy"

`siscon` tiene ~152.000 afiliados, ~66.000 pedidos de medicamentos y ~64.000 cotizaciones de convenio. `ssc-api-go` corre con Docker Compose y su README tiene **8 rutas absolutas de la máquina de un desarrollador** (`/Users/charli/...`). El sistema "vigente" es, operativamente, un laboratorio; el que factura es el Laravel.

Consecuencia: no hay plan de migración documentado. Sin un plan tipo *strangler fig* (reemplazar módulo por módulo, tenant por tenant), el Go nunca va a recibir tráfico real, y el Laravel nunca se va a apagar.

## 5. Regulación: el elefante en el quirófano

Este es el punto más grave, porque no se arregla con código lindo.

- **Receta electrónica.** La Ley 27.553 y la Resolución 2214/2025 del Ministerio de Salud hacen obligatoria la prescripción electrónica no solo de medicamentos (desde el 1/1/2025) sino también de **dispositivos médicos, estudios, prácticas y procedimientos** (desde julio de 2025). Solo pueden emitir o almacenar esas recetas plataformas inscriptas en el **ReNaPDiS**, con **CUIR** (clave única de receta) y datos mínimos: CUIL y cobertura del paciente, diagnóstico, IFA/presentación, firma electrónica o digital. El modelo `MedicalOrder` de `ssc-api-go` **no tiene CUIR, ni CUIL, ni IFA, ni firma**. Hay que decidir ya: o SSC *emite* órdenes (y entonces necesita inscribirse en ReNaPDiS y cumplir todo), o SSC *consume* recetas emitidas por plataformas registradas (y entonces la orden médica tiene que referenciar un CUIR válido, no reinventarlo).
- **Prótesis.** La trazabilidad de productos médicos implantables (ANMAT, Disposición 2303/2014, SNT-PM) hace **solidariamente responsables** al médico, al establecimiento y a su director de informar la implantación. En `ssc-api-go`, una prótesis es `itemType = "equipment"` con texto libre ([Provisión de Prótesis](Flujo-Provision-Protesis)). Bionexo tiene un módulo entero (Gestión de OPMEs) con SLAs y trazabilidad pre y postoperatoria. Las prótesis son la categoría **de mayor costo y mayor riesgo de fraude** del sector, y SSC la modela como un campo de texto.
- **Medicamentos.** Ningún sistema integra la trazabilidad de ANMAT (ya señalado en [Seguridad y Compliance](Seguridad-y-Compliance)). Curiosamente, `zafiro` ya tiene ~22.000 GTIN de artículos: el dato para trazar existe, nadie lo usa.

## 6. La IA: hoy es una demo, no un auditor

**AI Auditor del frontend** ([Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones)): la API key de OpenAI viaja en el bundle de JavaScript, y nombre de paciente + contexto clínico se mandan a un tercero sin acuerdo de procesamiento documentado. Datos de salud son datos sensibles bajo la Ley 25.326. Esto no es "mejorable": hay que apagarlo.

**SSC-Agents** ([SSC-Agents](SSC-Agents-Insumo-Diseno)) es más serio, pero:

- El mismo caso se auditó **5 veces** y el dictamen se "consolidó" entre corridas. ¿Qué le respondés a una obra social cuando la corrida 3 dijo una cosa y la 5 otra? Un LLM no es determinístico; una decisión de cobertura tiene que serlo.
- En los resultados registrados, `motor_reglas_json` dice **`"ejecutado": false`**. El motor de reglas no corrió: el LLM hizo todo.
- Corre sobre un framework de agentes genérico (`hermes-cli`, con personalidades como "pirate" y "uwu" en su config), persiste en SQLite local y no pudo acceder a la base de la obra social ("BD APOS inaccesible"). Es una prueba de concepto valiosa, no una arquitectura.

La regla tiene que ser al revés: **reglas determinísticas deciden lo obvio; la IA prepara el caso difícil para un humano.** Nunca al revés.

## 7. Reglas de negocio enterradas en el código

`siscon2_prod/app/Enums/CodigosAlfabetaPermitidos.php` es una lista hardcodeada de **cientos de códigos Alfabeta** permitidos. Es una regla de cobertura (qué medicamentos se aceptan) escrita como constante de PHP. Cambiarla requiere un desarrollador y un deploy. Multiplicá eso por N obras sociales, cada una con su vademécum, su nomenclador y su normativa, y el modelo no escala. Ese es exactamente el problema que resuelve un **motor de reglas con reglas como datos por tenant** (ver [Mejoras de Flujos](Mejoras-de-Flujos)).

## 8. Calidad y operación

- **Sin CI en ningún repo** (ni `.github/` ni equivalente en los cuatro).
- `ssc-frontend`: **0 tests**, 8 archivos con mocks, y documentos que dicen "100% implementado" sobre pantallas que corrían contra datos de prueba.
- `siscon`: tablas `*_backup` dentro de la base productiva (`pedido_medicamento_backup`, `cotizacion_convenio_backup`): migraciones hechas por copia manual.
- `ssc-api-go` es la excepción: 82 archivos de test para 122 de código. Bien.
- **La reportería son exportaciones a Excel** (14 en `siscon2_prod`) y estadísticas calculadas sobre tablas operativas en `ssc-api-go`. No hay una definición común de métricas, y con tres catálogos de artículos no se puede sumar el gasto de una droga de forma confiable. Es justo lo que mira quien paga. Propuesta en [Reportería y Analítica](Reporteria-y-Analitica).
- El relay de outbox marca como procesados eventos sin handler (pendiente reconocido en el propio README): en un sistema donde los eventos alimentan auditoría y RAG, perder eventos en silencio es perder evidencia.

## 9. Lo que está bien (y es mucho)

- **El conocimiento de dominio es el foso.** Integración SOAP CA_V20 con Unión Personal, nomenclador y normativa en SSC-Agents, flujo de autorización total/parcial, convenios entre obras sociales. Eso no se copia en un fin de semana.
- **`ssc-api-go` tiene buenas decisiones de base**: transactional outbox, inventario inmutable, entrega + inventario atómicos, deny-by-default, sesiones opacas revocables, contexto de identidad desde la sesión y no desde el body.
- **Hay datos reales** para entrenar reglas, calibrar umbrales y medir: ~66k pedidos y ~64k cotizaciones históricas en `siscon`.
- **SSC-Agents ya produce el formato correcto de salida**: recomendación, riesgo, condiciones y *fundamento normativo citado*, más una sección honesta de limitaciones. Esa estructura es exactamente lo que hay que conservar.

## Preguntas incómodas que hay que contestar antes de escribir más código

1. ¿Quién paga y por qué? (obra social, proveedor, efector)
2. ¿Cuál es el único sistema que sobrevive? ¿Qué fecha tiene el apagado de los otros?
3. ¿SSC emite recetas/órdenes (ReNaPDiS) o las consume?
4. ~~¿Qué es un tenant?~~ ✅ **La obra social** (decidido 2026-10-16). Sigue abierto: ¿cómo opera una gerenciadora que trabaja para varias? (propuesta en [Roadmap → Decisiones tomadas](Roadmap-y-Optimizacion#decisiones-tomadas)).
5. ¿Quién firma legalmente un dictamen sugerido por IA?
6. ¿Cuál es la primera obra social que migra, y con qué métrica se declara éxito?

Respuestas propuestas: [Arquitectura Sugerida](Arquitectura-Sugerida), [Mejoras de Flujos](Mejoras-de-Flujos) y [Roadmap y Optimización](Roadmap-y-Optimizacion).

## Fuentes externas

- Bionexo, inversión Bain Capital: <https://eleconomista.com.ar/negocios/bionexo-recibio-una-inversion-us-80-millones-n47391>
- Bionexo Marketplace y OPMEs: <https://bionexo.com/marketplace-compras/>, <https://bionexo.com/sobre-a-bionexo/>
- Resolución 2214/2025 (receta electrónica, ReNaPDiS, CUIR): <https://legalcoregroup.com.ar/prescripcion-electronica-nuevas-obligaciones-para-plataformas-registradas-en-el-renapdis/>
- ANMAT, trazabilidad de productos médicos (Disp. 2303/2014): <http://productosmedicos.servicios.pami.org.ar/medico.html>
- Ley 25.326 de Protección de Datos Personales: <https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/norma.htm>
