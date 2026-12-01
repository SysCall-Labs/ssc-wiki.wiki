---
title: "Reportería y Analítica"
audience: business
status: to-be
landing: context
systems: [ssc-api-go]
last_verified: null
known_drift: []
---

# Reportería y Analítica

> Fase **to-be**. La reportería es lo que ve quien paga la plataforma: la gerencia de la obra social. Si SSC automatiza el flujo pero no muestra cuánto se gasta, en qué, quién lo consume y cuánto se ahorró, el producto parece un formulario. Esta página define qué medir, para quién, cómo calcularlo bien y cómo construirlo con poco costo.

## Cómo está hoy

| Sistema | Qué hay | Problema |
|---|---|---|
| [siscon2_prod](Sistema-siscon2-prod) | 14 exportaciones a Excel (`app/Exports`: medicamentos, médicos, proveedores, especialidades, "sin cotizar", mensual, accidentes, entregas OSPLAD) y un `ReportesGenerales` | Son listados, no análisis. Cada uno define sus propios cálculos. |
| [ssc-api-go](Sistema-ssc-api-go) | Endpoints de estadísticas por módulo (`/provider-quotations/stats/dashboard`, `/effector-requests/admin/statistics`, `/auditor/statistics`, `/material-delivery/statistics`) | Se calculan sobre las tablas transaccionales. El dashboard general y los *read models* están pendientes en su propio README. |
| `zafiro` | Tablas `estadisticas01/02`, `cuadros_graficos`, `log_informes_automaticos` | Vacías en el extracto disponible. |
| `drogueria` | `objetivos_ventas` (~29.600 filas), `informes` | Orientado a ventas de la droguería, no al pagador. |

Además, un mismo medicamento existe en tres catálogos distintos (`siscon`, `drogueria`, `zafiro`; ver [Panorama de Datos](Panorama-de-Datos)), así que hoy no se puede sumar "gasto en tal droga" de forma confiable.

## Principios

1. **Una sola definición por métrica.** "Gasto", "afiliado activo" o "tiempo de autorización" se definen una vez, en código versionado, y todos los tableros, exportaciones y APIs usan esa definición.
2. **Modelo dimensional.** Hechos (dispensas, autorizaciones, cotizaciones, entregas) cruzados con dimensiones comunes (tiempo, obra social, provincia, medicamento, profesional, proveedor, efector, convenio).
3. **El aislamiento por obra social también rige en la analítica.** Cada obra social ve solo lo suyo, igual que en la operación.
4. **Privacidad por agregación.** Ningún reporte muestra grupos chicos que permitan identificar a una persona.
5. **Foto en el tiempo.** Precio, banda de descuento, plan y reglas se guardan como estaban al momento de cada hecho. Sin esto, con precios que cambian seguido, los números del mes pasado cambian cada vez que se recalculan.
6. **Los eventos son la fuente.** Los eventos de negocio del outbox de `ssc-api-go` alimentan la analítica, sin consultas pesadas contra la base operativa.
7. **Tres formas de consumo:** tableros dentro de la plataforma, reportes programados (PDF/Excel por email) y API de exportación.

## Quién ve qué

| Audiencia | Qué necesita | Alcance |
|---|---|---|
| Dirección de la obra social | Gasto, tendencia, ahorro, presupuesto, alto costo | Su obra social, por provincia y plan |
| Auditoría médica | Volumen, tiempos, aprobaciones, carril automático, casos atrasados | Su obra social |
| Farmacia y compras | Convenios, precios, proveedores, stock, vencimientos | Su obra social |
| Proveedor | Sus pedidos, sus convenios, su desempeño, su facturación | Solo lo propio, de cada obra social con la que trabaja |
| Efector | Sus pedidos, tiempos de respuesta, entregas | Solo lo propio |
| Médico | Sus órdenes y en qué estado están | Solo lo propio ([decisión](Arquitectura-Sugerida#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16)) |
| Ministerio de salud provincial | Indicadores sanitarios de su provincia | **Solo agregados**, nunca casos individuales (pendiente de confirmar que sea usuario) |
| Equipo SSC | Uso de la plataforma, costo de IA por caso, salud de las integraciones | Sin datos clínicos |

---

## Catálogo de métricas

Las métricas siguen prácticas usadas por pagadores y gestores de beneficios farmacéuticos (PBM), adaptadas al vocabulario local. Todas se pueden abrir por obra social, provincia, plan, período, medicamento y prestador.

### 1. Gasto

| Métrica | Definición | Para qué |
|---|---|---|
| Gasto total y variación | Importe aprobado y dispensado, contra período anterior | Seguimiento de presupuesto |
| **Gasto por afiliado por mes** (PMPM) | Gasto / afiliados activos del mes | Compara obras sociales, provincias y planes de distinto tamaño |
| Gasto por principio activo, grupo terapéutico y patología | Agrupado por la clasificación ATC | Saber dónde está el dinero |
| Curva ABC (Pareto) | Artículos ordenados por gasto acumulado | Encontrar el puñado de productos que concentra la mayor parte del gasto |
| Concentración de alto costo | % del gasto que va al 1% de afiliados que más consumen | Gestión de casos y negociación de alto costo |
| Gasto en prótesis / OPME | Por tipo de implante, prestador y cirujano | La categoría más cara |
| Proyección | Gasto proyectado al cierre del período con la tendencia actual | Anticipar desvíos de presupuesto |

### 2. Uso de medicamentos

| Métrica | Definición | Para qué |
|---|---|---|
| Dispensas cada 1.000 afiliados | Por grupo terapéutico | Uso comparable entre poblaciones |
| **DDD cada 1.000 afiliados por día** | Metodología ATC/DDD de la OMS: dosis diarias definidas, independiente de precio y tamaño de envase | Estándar internacional para comparar consumo entre provincias y períodos |
| Tasa de genéricos / opción más barata | Dispensas de la alternativa de menor costo / total | Ahorro sin cambiar el tratamiento |
| Adherencia al vademécum | % dispensado dentro del vademécum de la obra social | Control de cobertura |

### 3. Pacientes crónicos

| Métrica | Definición | Para qué |
|---|---|---|
| **Adherencia (PDC)** | Proporción de días cubiertos por la medicación en el período; se considera adherente con 80% o más | Detectar abandono de tratamiento, que después sale más caro |
| Planes crónicos activos | Por patología | Tamaño de la población crónica |
| Interrupciones | Planes sin dispensa en la fecha esperada | Alerta temprana |
| Recetas por vencer | Planes cuya receta vence en los próximos N días | Que el tratamiento no se corte |

### 4. Autorizaciones y auditoría

Inspirado en las métricas que la autoridad sanitaria de EE. UU. (CMS) exige publicar a los pagadores sobre autorizaciones previas, una referencia útil de buenas prácticas.

| Métrica | Definición |
|---|---|
| % aprobado, parcial y rechazado | Por tipo de prestación |
| % aprobado después de una apelación | Mide rechazos que no debieron ocurrir |
| Tiempo de respuesta, **promedio y mediana** | Desde que se recibe la solicitud hasta la decisión, en horas si es menos de un día |
| % resuelto en el carril automático | El indicador central de [Mejoras de Flujos](Mejoras-de-Flujos) |
| Concordancia del modo sombra | Decisión del motor vs decisión del auditor |
| Tasa de reversión | Decisiones automáticas corregidas en la auditoría por muestreo |
| Casos pendientes y su antigüedad | Por auditor y por prioridad |
| Documentación faltante | Motivos más frecuentes de "solicitar información" |

### 5. Compras y convenios

| Métrica | Definición |
|---|---|
| **Ahorro por convenio** | Precio de lista a la fecha menos precio pagado, por convenio y por banda de descuento |
| Cumplimiento de banda | Precio facturado vs precio esperado según el [convenio comercial](Mejoras-de-Flujos#32-convenios-comerciales-con-proveedores-bandas-de-descuento) |
| Consumo vs presupuesto | Por convenio, con alerta al acercarse al tope |
| % comprado por convenio vs por cotización | Madurez de la gestión de compras |
| Cotizaciones por solicitud | Nivel de competencia entre proveedores |
| Dispersión de precios | Diferencia entre la cotización más alta y la más baja del mismo artículo |
| Compras urgentes | % de pedidos marcados urgentes; Bionexo reporta su reducción como métrica de valor |

### 6. Proveedores

| Métrica | Definición |
|---|---|
| **Entrega a tiempo y completa** (OTIF) | % de entregas en fecha y con todas las cantidades |
| Plazo de entrega real vs comprometido | Por proveedor y categoría |
| % ítems no conformes | Ítems recibidos en estado distinto de `GOOD`, devoluciones |
| Score del proveedor | Combina lo anterior; se usa en la [auditoría de cotizaciones](Mejoras-de-Flujos#5-auditoría-de-cotizaciones) |

### 7. Inventario

| Métrica | Definición |
|---|---|
| Rotación y días de stock | Por depósito y artículo |
| Quiebres de stock | Pedidos que no pudieron cumplirse por falta de stock |
| Vencidos y mermas valorizados | Dinero perdido por vencimiento |
| Lotes por vencer | Para redistribuir entre depósitos a tiempo |

### 8. Prótesis / OPME

| Métrica | Definición |
|---|---|
| Costo por tipo de procedimiento | Y su variación |
| Variación por prestador y cirujano frente a pares | Mismo procedimiento, costos muy distintos |
| Cumplimiento de plazos antes de la cirugía | Cotización, auditoría y entrega dentro del plazo |
| % implantes con trazabilidad informada | Requisito ANMAT (SNT-PM) |

### 9. Prescripción

| Métrica | Definición |
|---|---|
| Perfil de prescripción frente a pares | Gasto, alto costo y genéricos por médico, comparado con su especialidad |
| Prescripción fuera de vademécum | Por médico |

Estas métricas son sensibles: se muestran solo a la auditoría de la obra social sobre su propia cartilla, como herramienta de gestión y no como ranking público.

### 10. Fraude, desperdicio y abuso

| Señal | Ejemplo |
|---|---|
| Duplicados | Misma droga y mismo afiliado en ventanas superpuestas; entre obras sociales vía el [servicio de verificación sí/no](Arquitectura-Sugerida#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16) |
| Reposición anticipada | Nueva dispensa antes de que se consuma la anterior |
| Dosis fuera de rango | Cantidad mayor que la esperable para el tratamiento |
| Muchos prescriptores | Un afiliado con recetas de varios médicos para lo mismo |
| Precios fuera de banda | Proveedor que factura por encima del convenio |
| Picos atípicos | Aumentos bruscos por prestador, médico o artículo |

Cada señal abre un caso para revisión humana. Nunca se sanciona automáticamente.

### 11. Calidad de datos

% de órdenes sin CUIR, artículos sin GTIN o sin clasificación ATC, afiliados sin CUIL, entregas sin lote. Si estos números son malos, el resto de los reportes no es confiable, así que se publican junto con ellos.

---

## Reportes regulatorios y de financiamiento

| Reporte | Para quién | Nota |
|---|---|---|
| **Expedientes de reintegro SURGE** | Obras sociales nacionales (Unión Personal, UPCN, OSPLAD) | La Superintendencia de Servicios de Salud reintegra parte del costo de prestaciones de baja incidencia y alto costo y de tratamientos prolongados (Res. SSS 731/2023, que reemplazó al SUR). La plataforma ya tiene la orden, la autorización, la dispensa y la documentación: puede armar el expediente. **Es dinero que la obra social recupera**, y es un argumento de venta fuerte. No aplica a APOS ni IOSEP, que son provinciales y no forman parte del sistema nacional. |
| Trazabilidad ANMAT | Obra social, efector | Estado de informes de dispensa e implantación |
| Conservación de recetas | Obra social | La Res. 2214/2025 exige conservar ciertas recetas al menos 3 años |
| Registro de accesos | Seguridad / ISO 27001 | Quién accedió a qué datos clínicos y cuándo |

## Productos de datos para el mercado

La reportería puede ser una línea de ingresos además de una funcionalidad. Bionexo vende análisis de mercado a proveedores y un índice de precios (Brasíndice). Opciones para SSC, de menor a mayor riesgo:

1. **Para la obra social (incluido o premium):** todo el catálogo de arriba, más **comparación anónima con otras obras sociales** ("su gasto por afiliado en oncológicos está en el cuartil más alto de la región").
2. **Para proveedores:** su desempeño y su participación en lo que se le compró, más **tendencias de demanda agregadas** por grupo terapéutico y provincia.
3. **Para laboratorios y el sector público:** tendencias de consumo agregadas (DDD por provincia), sin identificar obras sociales.

Reglas para cualquier dato que cruce obras sociales:

- Solo **agregados**, con un mínimo de personas por celda (por ejemplo 10) y de **al menos 3 obras sociales** aportando, para que ninguna pueda ser deducida.
- **Nunca** se exponen precios negociados identificables por obra social o por proveedor.
- Requiere autorización contractual de cada obra social y validación legal bajo la Ley 25.326.
- Si el producto muestra precios de lista, tiene que estar permitido por la licencia de Alfabeta.

## Analítica avanzada

- **Pronóstico de demanda** por artículo y depósito, que alimenta la reposición automática.
- **Detección de anomalías** sobre las señales de fraude y sobre el gasto.
- **Cohortes de crónicos:** adherencia y gasto en el tiempo por patología.
- **Preguntas en lenguaje natural** ("¿cuánto gastamos en oncológicos en La Rioja este trimestre?"). La IA solo traduce la pregunta a **métricas ya definidas**; nunca consulta tablas directamente y respeta el aislamiento por obra social. Así la respuesta coincide con el tablero.

## Arquitectura de la analítica

```mermaid
flowchart LR
    OPS[(PostgreSQL operativo)] -->|outbox| EV[Eventos de negocio]
    EV --> RAW[(Esquema analítico<br/>eventos crudos)]
    RAW -->|transformaciones versionadas y testeadas| STAR[(Modelo dimensional<br/>hechos + dimensiones)]
    STAR --> SEM[Capa de métricas<br/>una definición por KPI]
    SEM --> BI[Tableros embebidos<br/>en ssc-frontend]
    SEM --> SCH[Reportes programados<br/>PDF / Excel]
    SEM --> API[API de exportación]
    SEM --> NL[Preguntas en lenguaje natural]
```

**Hechos:** dispensa, autorización (con carril y tiempos), cotización, entrega, movimiento de inventario, consumo de convenio, decisión del motor de reglas.

**Dimensiones:** fecha, obra social, provincia, plan, afiliado (seudonimizado, con edad y sexo), profesional y especialidad, medicamento (artículo, IFA, **clasificación ATC**, laboratorio), proveedor, efector, convenio y banda, depósito.

**Herramientas, empezando barato:**

| Pieza | Inicio | Cuándo cambiar |
|---|---|---|
| Almacenamiento analítico | Esquema separado en una **réplica de lectura** de PostgreSQL, con tablas particionadas por mes | Cuando el volumen lo exija (el extracto de `zafiro` ya tiene 18 millones de movimientos de stock): un motor columnar |
| Transformaciones | SQL versionado con tests (estilo dbt) | — |
| Capa de métricas | Definiciones en código, versionadas junto con las transformaciones | — |
| Tableros | **Apache Superset** (open source) embebido en `ssc-frontend` con *guest tokens* y filtros por fila según la obra social de la sesión | Herramienta comercial solo si hace falta |
| Reportes programados | Worker que genera PDF/Excel desde la capa de métricas | — |

**Aislamiento en analítica:** el token del tablero lleva el tenant de la sesión y Superset aplica un filtro por fila obligatorio. Además, las tablas analíticas tienen RLS, igual que la base operativa: si el filtro del tablero falla, la base igual no devuelve datos ajenos.

**Resuelto:** la clasificación ATC y el código SNOMED vienen de Alfabeta, que los incluye por presentación ([integración](Arquitectura-Sugerida#integración-con-alfabeta--decidido-2026-10-16)). La dimensión medicamento se construye sobre el catálogo maestro, y los gastos se valorizan con el precio de lista vigente a la fecha de cada hecho. Pendiente: las DDD de la OMS no vienen en Alfabeta; se cargan aparte desde la tabla oficial ATC/DDD.

## En qué orden

| Fase del [Roadmap](Roadmap-y-Optimizacion) | Reportería |
|---|---|
| 1. Cimientos | Esquema de eventos completo y foto de precios y reglas en cada hecho. Sin esto, todo lo demás se recalcula mal. |
| 2. Motor de reglas | **Primer tablero:** concordancia del modo sombra. Es lo que habilita encender la automatización. |
| 3. Primer tenant | Tableros base para la obra social piloto: gasto, autorizaciones, convenios y ahorro. Reportes programados. |
| 4. IA integrada | Detección de fraude y anomalías, pronóstico de demanda, preguntas en lenguaje natural. |
| 5. Regulación y escala | SURGE (cuando entre la primera obra social nacional), ANMAT, comparación anónima entre obras sociales, productos de datos para proveedores. |

## Fuentes

- Metodología ATC/DDD de la OMS: <https://www.who.int/tools/atc-ddd-toolkit/methodology>, indicadores DDD: <http://www.who.int/tools/atc-ddd-toolkit/indicators>
- Métricas de autorización previa (CMS): <https://www.cms.gov/prior-authorization-metrics-reporting-overview-template>
- Adherencia (PDC) y tasa de genéricos en reportes de PBM (URAC): <https://www.urac.org/wp-content/uploads/2021/02/URAC__PBM_Aggregate-Summary-Report_2020_FINAL.pdf>
- SURGE, Res. SSS 731/2023: <https://www.estudio-ofarrell.com/la-superintendencia-de-servicio-de-salud-reemplaza-el-sistema-unico-de-reintegro-sur-para-el-apoyo-financiero-de-las-obras-sociales/>
- Bionexo Analytics & BI: <https://bionexo.com/analytics-bi/>
- Superset embebido con filtros por fila: <https://www.npmjs.com/package/@superset-ui/embedded-sdk>
