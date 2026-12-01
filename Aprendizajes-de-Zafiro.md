---
title: "Aprendizajes de Zafiro"
audience: business
status: research
landing: context
systems: []
last_verified: null
known_drift: []
---

# Aprendizajes de Zafiro (ERP de farmacias)

> Fase **to-be**, insumo. Qué tomar del análisis por ingeniería inversa de **Zafiro**, el ERP para farmacias y droguerías de V&S Ingeniería en Sistemas, suponiendo que SSC quiera un modelo de negocio similar: software que usan farmacias y droguerías y que cobra a obras sociales. Solo lo bueno y lo implementable, sin sobrediseñar.
>
> Instancia analizada: una cadena de farmacias de **La Rioja** con 23 sucursales y ventas desde 2012. Se usa como referencia de dominio; no se copia código, esquema ni formatos propietarios. Los hallazgos de seguridad de esa instalación quedan fuera de esta wiki pública.

## El modelo de negocio de Zafiro, en una línea

La farmacia lo usa para **vender, validar la receta contra la obra social y cobrarle a la obra social**. El valor no está en la caja ni en el stock: está en que resuelve el cobro a decenas de obras sociales distintas desde un mismo sistema.

Para SSC el punto de entrada es el mismo, del lado opuesto: SSC ya tiene a la obra social. Si además le habla a la farmacia, cierra el circuito completo.

## Lo bueno, y cómo implementarlo simple

### 1. Validación online de la receta

**Qué hace Zafiro:** 28 validadores configurados (Adesfa, Observer, Imed, FACAF, PAMI y otros), asignados por obra social y sucursal. Al dispensar consulta al validador y recibe número de autorización y cobertura.

**Mínimo para SSC:** un endpoint de validación para APOS e IOSEP que reciba afiliado, receta y productos, y devuelva autorizado/rechazado, cobertura y número de autorización. Usa el mismo motor de reglas que ya está propuesto. **SSC opera como validador por cuenta de la obra social**: la obra social no instala ni mantiene nada ([principio de mínimo esfuerzo](Mejoras-de-Flujos#principio-la-obra-social-hace-lo-mínimo--decidido-2026-10-16)).

Empezar con **un solo protocolo**: el que usen las farmacias de La Rioja y Santiago del Estero (hay que preguntarles). Más protocolos solo cuando haya farmacias que lo pidan.

### 2. Presentación y liquidación a la obra social

**Qué hace Zafiro:** las dispensas con cupón de obra social se agrupan en una presentación periódica por obra social y plan, que se liquida y se paga. Las rechazadas se excluyen o se refacturan. La instancia tiene ~9.100 presentaciones y 1,7 millones de cupones.

**Mínimo para SSC:** como SSC ya autorizó cada dispensa, la presentación se arma sola:

1. Cada dispensa validada queda como **ítem a liquidar** con su número de autorización.
2. Al cierre del período, SSC genera la presentación por farmacia, obra social y plan.
3. La obra social aprueba o **debita** ítems con un motivo.
4. La farmacia ve el estado y el motivo de cada débito.

Esto hoy no existe en SSC, y es lo que más le importa a la farmacia: cobrar rápido y sin débitos sorpresa.

### 3. Reglas por plan de obra social

**Qué hace Zafiro:** cada plan tiene unos 40 parámetros. Los que importan:

| Parámetro | Regla en SSC |
|---|---|
| % de cobertura (y otro % fuera de vademécum) | Cobertura del plan |
| Vademécum del plan | Lista de códigos Alfabeta cubiertos |
| Límite de compra por afiliado | Tope mensual |
| Días de validez de la receta | Vigencia |
| Cantidad máxima por artículo | Tope por dispensa |
| Día de presentación | Calendario de liquidación |

**Mínimo para SSC:** estos seis parámetros como configuración del plan. No hace falta más para el piloto.

### 4. Alfabeta por archivo

**Qué hace Zafiro:** carga el Manual Farmacéutico Digital desde archivos descargados, con una tabla de staging antes de aplicar y exclusiones por artículo o marca. ~69% de sus artículos tienen código Alfabeta; el resto no son medicamentos o se cargaron a mano.

**Mínimo para SSC:** lo que ya está en la [integración con Alfabeta](Arquitectura-Sugerida#integración-con-alfabeta--decidido-2026-10-16), más dos cosas simples: **staging antes de publicar** y **exclusiones por artículo**. El formato exacto se obtiene de Alfa Beta con el contrato.

### 5. Tipo de venta

**Qué hace Zafiro:** clasifica cada producto como venta libre, bajo receta, receta archivada, receta oficial o control médico recomendado.

**Mínimo para SSC:** tomar el tipo de venta de Alfabeta y usarlo para decidir qué receta exige la dispensa.

### 6. Personas y roles

**Qué hace Zafiro:** `personas` y `organizaciones` como base, y `clientes`, `profesionales` y demás como roles.

**Para SSC:** confirma lo ya decidido ([identidad global y relación por obra social](Arquitectura-Sugerida#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16)). No requiere trabajo extra.

### 7. Prótesis y oxigenoterapia en APOS

Se encontró una base aparte, `afiliados_apos`, que funciona como sistema de dispensa para **APOS**, la obra social propuesta como piloto en La Rioja. Tiene dos circuitos que SSC tiene que cubrir para migrar ese piloto:

- **Prótesis:** solicitud con fecha de cirugía, clínica, ortopedia que entrega, médico, estado e imagen de la autorización. Es una buena base para el [módulo OPME](Mejoras-de-Flujos#4-prótesis--opme-módulo-nuevo) y no hace falta más que eso para empezar.
- **Oxigenoterapia:** solicitudes por afiliado con estado. No está documentada en esta wiki (`siscon2_prod` también tiene pedidos de O2). Se resuelve con el mismo circuito de solicitud y autorización, sin módulo aparte.

Además, APOS ya tiene **un sistema web propio de solicitudes** del que esa base importa datos. Hay que relevarlo antes de migrar el piloto.

## Lo que no hace falta ahora

Zafiro es un ERP completo. Para el modelo de negocio de SSC **no** se necesita:

- Caja, facturación fiscal (AFIP), tesorería, contabilidad ni impuestos: los sigue resolviendo el sistema de la farmacia.
- Fidelización, billeteras virtuales, tienda online, WMS.
- Replicación entre sucursales: SSC es centralizado.
- Múltiples protocolos de validación desde el inicio.
- Envío de datos a empresas de mercado (Close-Up, IQVIA): solo confirma que existe demanda para [productos de datos](Reporteria-y-Analitica#productos-de-datos-para-el-mercado) más adelante.

## Orden sugerido

1. Reglas por plan (los seis parámetros) y tipo de venta desde Alfabeta.
2. Validación online con un protocolo, para APOS e IOSEP.
3. Presentación y liquidación automática de lo validado.
4. Prótesis y oxigenoterapia con el circuito de solicitud y autorización existente.

Los puntos 1 a 3 juntos son el producto mínimo para farmacias: validar, dispensar y cobrar.

## Precauciones

- **Uso del material:** se usa para entender el dominio. Para cualquier otro uso (migrar datos, integrarse con el formato de Zafiro), hay que confirmar la autorización del dueño de los datos y lo que permite la licencia del fabricante.
- **Datos sensibles:** la copia de la base contiene datos personales y de salud. Tiene que guardarse cifrada y con acceso restringido (Ley 25.326).
