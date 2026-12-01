---
title: "Mejoras de Flujos"
audience: flow
status: to-be
landing: none
systems: []
last_verified: null
known_drift: []
---

# Mejoras de Flujos: Automatización y Motor de Decisiones

> Fase **to-be**. Cómo pasar de flujos donde cada paso lo hace una persona a flujos donde **lo rutinario se resuelve solo y lo excepcional llega preparado a un humano**. Se apoya en la [Arquitectura Sugerida](Arquitectura-Sugerida) (motor de reglas por tenant + SSC-Agents como asistente).

## El patrón común: decisión en tres carriles

Todos los flujos de provisión comparten un punto de decisión (autorizar, aprobar, seleccionar, validar). Hoy ese punto es siempre manual. La propuesta es clasificar cada caso en tres carriles:

```mermaid
flowchart LR
    IN[Solicitud estructurada] --> R{Motor de reglas<br/>del tenant}
    R -->|Cumple todo| A[🟢 Automático<br/>aprobado con traza]
    R -->|Viola regla dura| X[🔴 Rechazo automático<br/>con motivo citado]
    R -->|Zona gris| G[🟡 Revisión humana]
    G --> AI[SSC-Agents prepara<br/>dictamen sugerido]
    AI --> H[Auditor decide y firma]
```

- 🟢 **Automático:** el caso cumple todas las reglas (afiliado activo, práctica cubierta, dentro de tope, sin duplicados, documentación completa, monto bajo el umbral). Se aprueba sin intervención y queda el registro de decisión.
- 🔴 **Rechazo automático:** viola una regla dura (afiliado inactivo, práctica fuera de cobertura sin excepción). Se rechaza con el motivo y la norma citada. Siempre apelable a un humano.
- 🟡 **Revisión humana:** todo lo demás. Llega al auditor con el dictamen sugerido de SSC-Agents, los hallazgos y la documentación faltante ya identificada.

Reglas para que esto sea seguro:

- El carril automático se habilita **por tenant y por tipo de prestación**, empezando por los casos de menor monto y menor riesgo.
- Antes de activarlo, se corre en **modo sombra**: el motor decide en paralelo y se compara contra lo que hizo el auditor sobre datos históricos (`siscon` tiene ~66.000 pedidos y ~64.000 cotizaciones para calibrar). Se activa cuando la coincidencia es alta y los desacuerdos están entendidos.
- Se audita una muestra aleatoria de las aprobaciones automáticas todos los meses.
- Prótesis/OPME, internación y alto costo **nunca** van al carril automático de aprobación al principio.

La métrica principal de toda esta página: **% de casos resueltos sin intervención humana** y **tiempo desde la solicitud hasta la entrega**, por tenant.

## Principio: la obra social hace lo mínimo (✅ decidido 2026-10-16)

SSC digitaliza el circuito **por cuenta de la obra social**. La obra social no construye ni opera validadores, integraciones con farmacias, presentaciones ni reportes: los pone SSC.

| La obra social aporta | SSC se encarga |
|---|---|
| Padrón de afiliados (archivo o conexión a su sistema) y su actualización | Importar y validar el padrón, avisar inconsistencias |
| Los seis parámetros de cada plan (cobertura, vademécum, topes, validez de receta, máximo por artículo, día de presentación) | Convertirlos en reglas y aplicarlas |
| Su cartilla de médicos y prestadores | Validar matrículas y mantener la cartilla |
| Sus convenios (con proveedores y otras obras sociales) | Cargar bandas, precios y topes; conciliar |
| Auditores para los casos dudosos | Resolver solos los casos claros; preparar el dictamen de los dudosos |
| | **Ser el validador** ante las farmacias, armar las presentaciones y liquidaciones, integrar Alfabeta, ANMAT y receta electrónica, y entregar la reportería |

En la práctica, una obra social nueva arranca con **un padrón, una planilla de planes y una cartilla**. Todo lo demás lo configura SSC. Lo que hoy llega en papel, mail o foto de WhatsApp entra por la [ingesta de solicitudes](#7-ingesta-de-solicitudes-nuevo), y las recetas en imagen se reemplazan por receta electrónica a medida que los prescriptores la adopten.

Cómo se mide: **tiempo de alta** de una obra social nueva y **horas por mes** que su personal dedica a la plataforma (debería ser casi solo auditoría de casos dudosos).

---

## 1. Medicamentos crónicos

Flujo actual: [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos). Hoy cada orden se autoriza a mano, aunque sea la misma medicación mes a mes.

**Mejoras:**

1. **Entrada por receta electrónica.** La orden se crea a partir de una receta con CUIR emitida por una plataforma registrada en ReNaPDiS, en lugar de cargarla a mano. Se validan CUIR, matrícula del prescriptor y vigencia.
2. **Plan de tratamiento crónico.** La primera autorización crea un *plan* (medicamento, dosis, duración, frecuencia). Las dispensas siguientes del mismo plan se aprueban en el carril automático mientras no cambien dosis, droga ni presentación, y la receta siga vigente.
3. **Reglas de cobertura por tenant** como tablas de decisión: vademécum (reemplaza listas hardcodeadas como `CodigosAlfabetaPermitidos.php`), topes mensuales, intercambio por genérico, requisitos documentales por patología.
4. **Recordatorios proactivos:** avisar al afiliado y al prestador antes del vencimiento de la receta o del plan, para que no se corte el tratamiento.
5. **Detección de duplicados:** misma droga, mismo afiliado, ventanas superpuestas, distinto prescriptor → carril humano. Si el afiliado tiene **otra obra social**, se consulta además el servicio de verificación entre obras sociales, que solo responde "posible duplicado" sin revelar datos de la otra (ver [Arquitectura](Arquitectura-Sugerida#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16)).

## 2. Medicamentos institucionales (efectores)

Flujo actual: [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales). Cada pedido de un hospital se revisa y se cotiza desde cero.

**Mejoras:**

1. **Reposición automática por punto de pedido.** Con el inventario que ya existe en `ssc-api-go` (lotes, movimientos), se calcula el consumo y se genera un borrador de pedido cuando un artículo cae bajo su mínimo. Es la misma idea que el módulo de Planejamento de Bionexo, que declara un 32% menos de compras de emergencia.
2. **Pedidos contra convenio.** Si el artículo tiene un convenio comercial vigente con un proveedor (banda de descuento, precio fijo o acuerdo marco), el pedido sale directo a ese proveedor al precio calculado, sin cotización. Ver [convenios comerciales](#32-convenios-comerciales-con-proveedores-bandas-de-descuento).
3. **Circuito de aprobación por montos.** Aprobación automática hasta un umbral por categoría; arriba, una o dos firmas según el monto.
4. **Pedido consolidado** entre efectores del mismo tenant para mejorar el precio.

## 3. Motor de convenios generalizado

Hay **tres tipos de convenio**, y hoy cada uno está resuelto por separado:

| Tipo | Entre | Qué regula | Dónde está hoy |
|---|---|---|---|
| Cobertura | Obra social ↔ obra social | Elegibilidad y autorización de prestaciones (alto costo) | `up_*` en `siscon`, `upcn_consumos` y `osplad_consumos` en `drogueria` |
| **Comercial** | Obra social ↔ proveedor | Precios: bandas de descuento por tipo de medicamento, precio fijo, topes de presupuesto | `banda_descuentos` y `banda_descuentos24` en `siscon`; `convenios` + `articulos_convenio` en `drogueria` |
| Prestacional | Obra social ↔ efector/farmacia | Qué prestaciones hace y en qué condiciones | Implícito en el flujo UP (farmacias) |

Los tres comparten estructura (partes, vigencia, condiciones, consumo contra topes) y se modelan como un único módulo con tres variantes. Las condiciones de todos se evalúan en el nivel **Convenio** del motor de reglas ([Arquitectura](Arquitectura-Sugerida#2-motor-de-reglas)).

### 3.1 Convenios de cobertura entre obras sociales

Flujo actual: [Convenio Unión Personal](Flujo-Convenio-Union-Personal), implementado aparte, y el mismo patrón repetido para UPCN y OSPLAD en otras bases ([Panorama de Datos](Panorama-de-Datos)).

**Mejora:** un único módulo de **convenios entre tenants** con:

- Un puerto `ConvenioGateway` con tres operaciones comunes: elegibilidad, autorización y anulación. Cada contraparte (Unión Personal SOAP CA_V20, UPCN, OSPLAD, y las que vengan) es un adaptador.
- El flujo de 4 pasos ya diseñado (consulta → elegibilidad → aprobación → validación de entrega) como flujo estándar para todos los convenios.
- **Elegibilidad y aprobación encadenadas automáticamente:** si la elegibilidad da OK y las reglas del convenio se cumplen, se pide la autorización sin que la farmacia tenga que apretar otro botón.
- Conciliación automática: cada consumo aprobado (`IDAUT`) se cruza con la validación de entrega y con la facturación. Lo que no cierra va a una bandeja de diferencias.
- Sumar un convenio nuevo pasa a ser **configuración más un adaptador**, no una tabla nueva por cliente.

### 3.2 Convenios comerciales con proveedores (bandas de descuento)

**Cómo es hoy:**
- `siscon.banda_descuentos` (~1.000 filas) asigna un % de descuento por artículo, con principio activo, acción farmacológica, laboratorio y patología. **No dice con qué proveedor ni para qué obra social es**, ni tiene vigencia.
- Para actualizar las bandas se copió la tabla entera (`banda_descuentos24`), y la pantalla de administración usa la copia. Es versionado por copia.
- `siscon.proveedores_convenio` guarda los términos del convenio como texto libre (`convenio`, `tipo`, `fecha_inicio` como `varchar`).
- `drogueria` lo tiene mejor resuelto: `convenios` (cliente, desde/hasta, presupuesto, unidades) y `articulos_convenio` (descuento por artículo, marca, familia o grupo).

**Mejora:**

1. **Convenio comercial como entidad del tenant:** obra social, proveedor, vigencia, estado, provincias donde aplica, presupuesto y tope de unidades opcionales.
2. **Condiciones con alcance por "tipo de medicamento":** cada condición elige a qué aplica, de lo más específico a lo más general:

   | Alcance | Ejemplo |
   |---|---|
   | Artículo / presentación | Un producto puntual |
   | Principio activo (IFA) | Todo lo que contenga esa droga |
   | Acción farmacológica | Antihipertensivos, oncológicos |
   | Patología | Medicación para la patología X |
   | Laboratorio | Todo un laboratorio |
   | Familia / grupo / marca | Agrupaciones del catálogo |

   y qué beneficio da: % de descuento sobre el precio de referencia, precio fijo, o bonificación por volumen.
3. **Precedencia:** si varias condiciones aplican, gana la más específica (artículo antes que IFA, IFA antes que laboratorio). El motor de reglas devuelve el precio calculado y **qué condición lo produjo**.
4. **Precio de referencia con fecha:** el descuento se aplica sobre el **precio de lista de Alfabeta** vigente al día de la dispensa ([integración](Arquitectura-Sugerida#integración-con-alfabeta--decidido-2026-10-16)), y el sistema guarda ese precio en el momento de la decisión. Con precios que cambian seguido, sin esta foto no se puede conciliar después.
5. **Versionado por vigencia**, no por copia de tablas: una banda nueva es una versión nueva con fecha desde.
6. **Confidencialidad:** los términos los ven solo la obra social y ese proveedor. Ningún otro proveedor ve las bandas de otro, y los precios negociados por una obra social no se usan para otra. Si en el futuro se ofrece un índice de precios de referencia (como hace Bionexo), solo con datos agregados y anónimos.

**Efecto en los flujos:**

- **Pedido contra convenio:** si el artículo está cubierto por un convenio vigente con presupuesto disponible, el pedido sale directo a ese proveedor al precio calculado, sin cotización ([institucionales](#2-medicamentos-institucionales-efectores) y [crónicos](#1-medicamentos-crónicos)).
- **Cotización:** si se cotiza igual, el precio del convenio es el techo. Una cotización por encima se marca automáticamente ([auditoría de cotizaciones](#5-auditoría-de-cotizaciones)).
- **Facturación:** se verifica que el precio facturado sea el de lista a la fecha menos la banda correspondiente. Las diferencias van a una bandeja.
- **Consumo:** seguimiento contra presupuesto y unidades, con alerta al acercarse al tope.
- El proveedor ve en una sola bandeja sus convenios con cada obra social. Como con el médico, ve solo lo que le corresponde como parte.

## 4. Prótesis / OPME (módulo nuevo)

Flujo actual: [Provisión de Prótesis](Flujo-Provision-Protesis). Hoy no existe como dominio: es `itemType = "equipment"` con texto libre. Es la categoría de mayor costo y la que más necesita control.

**Mejoras:**

1. **Modelo propio:** tipo de implante, lateralidad, tamaño/medida, marca, modelo, registro ANMAT del producto, garantía, cirujano y fecha de cirugía programada.
2. **Cotización con especificación técnica estandarizada**, para que tres proveedores coticen lo mismo y el precio sea comparable.
3. **Comparación de precios contra referencia histórica** (por código de producto y por proveedor) con alerta de desvíos.
4. **SLA por etapa** (cotización, auditoría, entrega antes de la cirugía) con alertas de vencimiento. Bionexo vende exactamente esto como Gestión de OPMEs.
5. **Trazabilidad de implantación (ANMAT SNT-PM):** después de la cirugía, se exige el registro de lo implantado (GTIN, lote, serie) y se informa al sistema de trazabilidad. Sin ese registro, no se libera el pago.
6. **Siempre carril humano** para la aprobación, con SSC-Agents armando el dictamen técnico.

## 5. Auditoría de cotizaciones

Flujo actual: [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones). Hoy el auditor revisa todas y marca a mano cinco criterios booleanos.

**Mejoras:**

1. **Cálculo automático de los cinco criterios** que hoy se tildan a mano:
   - *Precio razonable:* primero contra el **convenio comercial** vigente con ese proveedor (es el techo), después contra precio histórico propio y referencia de mercado.
   - *Tiempo de entrega aceptable:* contra la urgencia de la orden.
   - *Proveedor confiable:* score con historial de entregas a tiempo, devoluciones e ítems no `GOOD` (los datos ya existen en `materialdelivery`).
   - *Documentación completa:* checklist por tipo de producto.
   - *Calidad adecuada:* marca y registro sanitario contra lo especificado.
2. **Ranking y propuesta automática de adjudicación** (al estilo de los "perfiles de compra" del carrito inteligente de Bionexo: más barato, más rápido, mejor calificado, equilibrado). El auditor confirma en un click o elige otro con justificación.
3. **Aprobación automática** cuando la mejor cotización está dentro de la referencia de precio, el proveedor tiene buen score y el monto está bajo el umbral del tenant.
4. **Se elimina el AI Auditor del navegador.** Su función la cubre SSC-Agents desde el backend, con datos seudonimizados.

## 6. Entrega e inventario

Flujo actual: [Entrega e Inventario](Flujo-Entrega-Inventario). La base técnica es buena (atomicidad, inventario inmutable).

**Mejoras:**

1. **Recepción por escaneo** de código de barras GTIN/DataMatrix: se completan lote, vencimiento y serie sin tipeo. `zafiro` ya tiene ~22.000 GTIN de artículos para sembrar el catálogo.
2. **Informe automático a ANMAT** de la dispensa o implantación a partir del escaneo.
3. **Validación de entrega al paciente** con confirmación digital (código, firma o foto del remito), reemplazando el paso manual de "Generar Validación de Entrega" del flujo UP.
4. **Alertas de vencimiento de lotes** y propuesta de redistribución entre depósitos.
5. **Score de proveedor actualizado automáticamente** con cada recepción, que alimenta la auditoría de cotizaciones.

## 7. Ingesta de solicitudes (nuevo)

En el piloto de SSC-Agents las solicitudes llegaban por email con fotos de WhatsApp adjuntas. Ese canal no va a desaparecer, así que hay que absorberlo:

- Una casilla o número por tenant que convierte cada mensaje en un **caso estructurado** (afiliado, prácticas solicitadas, adjuntos).
- Extracción de datos y OCR de adjuntos en un worker, con un paso de **confirmación humana** de los datos extraídos antes de entrar al carril de decisión.
- Detección de inconsistencias como la que encontró el agente en el piloto (el asunto del mail nombra a un paciente y el cuerpo a otro) → se marca para revisión.

---

## Qué se gana

| Flujo | Hoy | Objetivo |
|---|---|---|
| Crónicos (renovación) | Autorización manual mes a mes | Carril automático mientras el plan no cambie |
| Institucionales | Cotización por cada pedido | Reposición automática + pedidos contra contrato |
| Convenios | Un desarrollo por obra social; bandas de descuento sin proveedor ni vigencia | Un módulo para cobertura, comerciales y prestacionales; pedido directo al precio de convenio |
| Prótesis | Texto libre, sin trazabilidad | Módulo OPME con SLA y trazabilidad ANMAT |
| Auditoría de cotizaciones | 5 criterios a mano en todas | Criterios calculados + aprobación automática bajo umbral |
| Entrega | Carga manual | Escaneo GTIN + informe a ANMAT |

Los porcentajes de mejora se miden en el modo sombra contra los datos históricos de `siscon`; no se prometen antes de medirlos.

Orden de implementación: [Roadmap y Optimización](Roadmap-y-Optimizacion).
