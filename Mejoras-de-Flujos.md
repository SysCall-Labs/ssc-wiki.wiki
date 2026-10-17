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
2. **Pedidos contra contrato.** Si el artículo tiene precio acordado con un proveedor (acuerdo marco), el pedido sale directo a ese proveedor, sin cotización.
3. **Circuito de aprobación por montos.** Aprobación automática hasta un umbral por categoría; arriba, una o dos firmas según el monto.
4. **Pedido consolidado** entre efectores del mismo tenant para mejorar el precio.

## 3. Motor de convenios generalizado

Flujo actual: [Convenio Unión Personal](Flujo-Convenio-Union-Personal), implementado aparte, y el mismo patrón repetido para UPCN y OSPLAD en otras bases ([Panorama de Datos](Panorama-de-Datos)).

**Mejora:** un único módulo de **convenios entre tenants** con:

- Un puerto `ConvenioGateway` con tres operaciones comunes: elegibilidad, autorización y anulación. Cada contraparte (Unión Personal SOAP CA_V20, UPCN, OSPLAD, y las que vengan) es un adaptador.
- El flujo de 4 pasos ya diseñado (consulta → elegibilidad → aprobación → validación de entrega) como flujo estándar para todos los convenios.
- **Elegibilidad y aprobación encadenadas automáticamente:** si la elegibilidad da OK y las reglas del convenio se cumplen, se pide la autorización sin que la farmacia tenga que apretar otro botón.
- Conciliación automática: cada consumo aprobado (`IDAUT`) se cruza con la validación de entrega y con la facturación. Lo que no cierra va a una bandeja de diferencias.
- Sumar un convenio nuevo pasa a ser **configuración más un adaptador**, no una tabla nueva por cliente.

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
   - *Precio razonable:* contra precio histórico propio y referencia de mercado.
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
| Convenios | Un desarrollo por obra social | Un módulo + un adaptador por contraparte |
| Prótesis | Texto libre, sin trazabilidad | Módulo OPME con SLA y trazabilidad ANMAT |
| Auditoría de cotizaciones | 5 criterios a mano en todas | Criterios calculados + aprobación automática bajo umbral |
| Entrega | Carga manual | Escaneo GTIN + informe a ANMAT |

Los porcentajes de mejora se miden en el modo sombra contra los datos históricos de `siscon`; no se prometen antes de medirlos.

Orden de implementación: [Roadmap y Optimización](Roadmap-y-Optimizacion).
