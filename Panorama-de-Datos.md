---
title: "Panorama de Datos"
audience: tech
status: as-is
landing: none
systems: [siscon2_prod]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
---

# Panorama de Datos

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** `drogueria`, `zafiro` y `siscon` alimentan un catálogo maestro global. Hallazgo: las tablas `*_fcia` de Zafiro guardan texto CP850 dentro de columnas latin1. Ver [Catálogo maestro](Pre-Demo-Novedades#catálogo-maestro-de-medicamentos-y-prótesis).

Resumen conceptual (no exhaustivo, por decisión de alcance) de las bases de datos MySQL/MariaDB locales relacionadas con el ecosistema SSC: `siscon`, `drogueria` y `zafiro`.

> Relevamiento realizado contra la instancia local de MariaDB (usuario `root`). Se listaron tablas y conteos de filas, y se inspeccionó la estructura de un puñado de tablas centrales por base — sin diccionario de datos columna por columna, tal como se acordó para esta fase.

## `siscon` — base de [siscon2_prod](Sistema-siscon2-prod)

Esquema consistente con el sistema Laravel ya documentado. Tablas más voluminosas y su rol:

| Tabla | Filas (aprox.) | Rol |
|---|---|---|
| `afiliados` | 152.366 | Afiliados de obras sociales — PII: documento, nombre, domicilio, teléfono, email, obra social. |
| `pedido_medicamento` / `pedido_medicamento_detail` | 66.207 / 131.757 | Pedidos de medicamentos y su detalle por ítem. |
| `cotizacion_convenio` / `cotizacion_convenio_detail` | 64.512 / 90.440 | Cotizaciones de proveedores bajo convenio. |
| `lin_pedido` | 91.578 | Líneas de pedido (genérico). |
| `articulosZafiro` | 54.112 | **Tabla puente con el catálogo de Zafiro** — confirma integración/importación cruzada entre `siscon` y el ecosistema Zafiro. |
| `cotizaciones` / `cotizaciones_detail` | 7.200 / 14.026 | Cotizaciones (separadas de "convenio", posible flujo distinto o anterior). |
| `autorizaciones` | 3.834 | Autorizaciones — equivalente conceptual a la autorización de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) en `ssc-api-go`. |
| `validaciones_farmacias` | 22.584 | Validaciones de farmacia — relacionado con el flujo de entrega en convenios. |
| `up_consumos`, `up_transacciones_soap` | 212 / 1.318 | Tablas del módulo [Convenio Unión Personal](Flujo-Convenio-Union-Personal) — `up_consumos` tiene columnas de PII (afiliado, apellidos, nombres, plan, localidad, provincia, edad). |
| `afiliados_convenio_up`, `up_solicitudes`, `up_validaciones_entrega`, `up_entregas`, `up_elegibilidad`, `up_autorizacion_previa` | 0 filas | Tablas del flujo UP **reestructurado** (ver [Convenio Unión Personal](Flujo-Convenio-Union-Personal)) — existen en el esquema pero sin datos, consistente con que la reestructuración propuesta en `FLUJO_CONVENIO_UP_REESTRUCTURADO.md` parece no estar en uso productivo todavía. |
| `proveedores_protesis` | 0 filas | **Hallazgo relevante**: existe una tabla dedicada a proveedores de prótesis en el esquema de `siscon`, sin datos — contrasta con el gap de modelado ya señalado en [Provisión de Prótesis](Flujo-Provision-Protesis), donde se observó que `ssc-api-go` no tiene un módulo propio de prótesis. Esto sugiere que `siscon2_prod` sí contempló prótesis como categoría propia a nivel de datos, aunque no se haya profundizado en su uso. |
| `banda_descuentos` / `banda_descuentos24` | 981 / 1.076 | **Convenio comercial con proveedores**: % de descuento por artículo, con principio activo, acción farmacológica, laboratorio y patología. Sin proveedor, sin obra social y sin vigencia; la versión 2024 es una copia de la tabla. Ver [Mejoras de Flujos → Convenios comerciales](Mejoras-de-Flujos#32-convenios-comerciales-con-proveedores-bandas-de-descuento). |
| `proveedores_convenio` | 3 | Términos del convenio con el proveedor como texto libre (`convenio`, `tipo`, fechas como `varchar`). |
| `cms_*` (logs, notifications, menus, users, privileges) | variable | Tablas del framework de administración (CRUDBooster) — no son dominio de negocio. |

## `drogueria`

Base de una droguería (distribuidor mayorista). Esquema de `articulos` **estructuralmente casi idéntico** al de `zafiro.articulos` (mismos campos: `id_articulo`, `presentacion`, `des_articulo`, `id_marca`, `id_familia`, `id_grupo`, etc.) — fuerte indicio de que ambas bases comparten el mismo software base (Zafiro) o un esquema derivado de él.

Tablas más voluminosas:

| Tabla | Filas (aprox.) | Rol |
|---|---|---|
| `lin_licitaciones` | 179.330 | Licitaciones (líneas) — proceso de compra competitiva, análogo conceptual a [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones). |
| `lin_pedido_a_confirmar` | 146.786 | Pedidos pendientes de confirmación. |
| `entregastomadas`, `envios_domicilios` | 111.793 / 97.944 | Entregas — análogo a [Entrega e Inventario](Flujo-Entrega-Inventario), con la particularidad de "envíos a domicilio" (entrega directa al paciente/cliente final). |
| `upcn_consumos` | 47.095 | Consumos bajo convenio **UPCN** (Unión Personal Civiles de la Nación) — un convenio distinto al de Unión Personal documentado en `siscon2_prod`/[Convenio Unión Personal](Flujo-Convenio-Union-Personal), mismo patrón de negocio (obra social + alto costo) con otra contraparte. |
| `osplad_consumos` | 731 | Consumos bajo convenio con OSPLAD (otra obra social) — mismo patrón, tercera contraparte distinta. |
| `convenios` / `articulos_convenio` | 16 / 4.206 | **Convenios comerciales mejor estructurados que en `siscon`**: cliente, vigencia desde/hasta, presupuesto y tope de unidades; descuento por artículo, marca, familia o grupo. |
| `licitaciones_pedidos` | 1.386 | Pedidos derivados de licitaciones. |

**Hallazgo relevante**: la existencia de `upcn_consumos` y `osplad_consumos` junto a `up_consumos` (en `siscon`) sugiere que el patrón "convenio con otra obra social para alto costo" documentado en [Convenio Unión Personal](Flujo-Convenio-Union-Personal) **se repite con al menos 3 contrapartes distintas** (Unión Personal, UPCN, OSPLAD) — relevante para la fase de diseño: el flujo documentado no es un caso único, es un patrón recurrente que vale la pena generalizar.

## `zafiro`

Extracto parcial (confirmado por el usuario) del sistema [Zafiro Farmacias](https://www.zafirofarmacias.com.ar/software-para-droguerias--news--8-99), un ERP completo para droguerías — la base real en producción es mucho más grande que este extracto. Volumen de datos notablemente mayor que las otras dos bases (tablas de hasta 18M+ filas), consistente con ser un sistema transaccional de punto de venta/distribución a gran escala.

| Tabla | Filas (aprox.) | Rol |
|---|---|---|
| `movimientos_stock` | 18.270.926 | Movimientos de inventario — análogo directo (a escala masiva) de `inventory.movements` en [ssc-api-go](Sistema-ssc-api-go) / [Entrega e Inventario](Flujo-Entrega-Inventario). Clave primaria compuesta (`id_empresa`, `id_deposito`, `id_sucursal`, `nro_movimiento`) — modelo multi-empresa/multi-depósito/multi-sucursal, mucho más granular que el modelo actual de `ssc-api-go`. |
| `lin_comprobantes_de_ventas`, `comprobantes_de_ventas` | 13.1M / 6.5M | Ventas (comprobantes y líneas) — fuera del dominio actual de SSC (que no modela ventas, solo pedidos/cotizaciones/entregas). |
| `auditoria`, `auditoria_articulos` | 8.7M / 5.3M | Tablas de auditoría/trazabilidad a nivel de sistema (logs de cambios), no auditoría de cotizaciones como en SSC. |
| `articulos` | 85.525 | Catálogo de artículos — mismo esquema que `drogueria.articulos` (ver arriba). |
| `lotes_por_deposito` | 74.752 | Lotes por depósito — análogo a `inventory.lots` en `ssc-api-go`, con el mismo concepto de vencimiento de lote ya documentado en [Entrega e Inventario](Flujo-Entrega-Inventario#reglas-de-inventario). |
| `depositos` | 35 | Catálogo de depósitos — equivalente a `inventory.warehouses`. |
| `clientes` | 25.263 | Clientes (farmacias/instituciones compradoras) — rol más cercano a "Efector" que a "Afiliado" en términos de SSC. |
| `gerenciadoras` | 91 | **Tabla relevante**: "gerenciadoras" es el mismo término que aparece en el nombre completo de `siscon2_prod` ("Gerenciadora Ortopédica") — sugiere un vínculo de dominio entre ambos ecosistemas (droguería/Zafiro provee a gerenciadoras ortopédicas). |

## Relaciones conceptuales entre las 3 bases

```text
siscon (Gerenciadora Ortopédica / convenios)
   │
   ├── articulosZafiro ──→ catálogo compartido con Zafiro
   │
   └── up_* / autorizaciones ──→ patrón de convenio alto costo (Unión Personal)

drogueria (distribuidor mayorista, mismo esquema base que Zafiro)
   │
   ├── upcn_consumos ──→ mismo patrón de convenio, contraparte UPCN
   ├── osplad_consumos ──→ mismo patrón de convenio, contraparte OSPLAD
   └── articulos (esquema ≈ zafiro.articulos)

zafiro (ERP de droguería, extracto parcial)
   │
   ├── movimientos_stock / lotes_por_deposito ──→ análogo a inventory de ssc-api-go, a escala masiva
   └── gerenciadoras ──→ posible vínculo de dominio con siscon2_prod
```

## Notas / pendientes conocidos (as-is)

- Este relevamiento es conceptual: se identificaron entidades y volúmenes, no se mapearon claves foráneas exhaustivamente ni se verificó integridad referencial.
- **Hallazgo para la fase de diseño**: el patrón de "convenio con otra obra social para alto costo" (documentado en detalle solo para Unión Personal en [Convenio Unión Personal](Flujo-Convenio-Union-Personal)) se repite al menos 3 veces (Unión Personal, UPCN, OSPLAD) con estructuras de datos similares pero no unificadas — un candidato claro a generalizar en la plataforma nueva.
- **Hallazgo para la fase de diseño**: `siscon` tiene una tabla `proveedores_protesis` sin datos, que indica que prótesis sí fue contemplada como categoría propia en algún momento del diseño de `siscon2_prod`, a diferencia de `ssc-api-go` actual (ver [Provisión de Prótesis](Flujo-Provision-Protesis)).
- Fuera de alcance de esta fase: diccionario de datos exhaustivo, mapeo de FKs, o análisis de integridad de datos.
