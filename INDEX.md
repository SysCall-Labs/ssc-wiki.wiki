# Índice para agentes

Punto de entrada para agentes (Claude Code, FlowCore) y para el build de la landing. Las personas pueden seguir usando [Home](Home).

Copia local: `/Users/estebana/Projects/SysCall/ssc-wiki.wiki` (clon de `SysCall-Labs/ssc-wiki.wiki.git`). Hacer `git pull` antes de leer.

## Cómo leer cada página

Cada página empieza con un frontmatter YAML:

| Campo | Valores | Significado |
|---|---|---|
| `audience` | `business`, `flow`, `tech`, `ops` | Para quién es: negocio, flujo funcional, técnico, operación y compliance. |
| `status` | `as-is`, `to-be`, `research`, `historical` | `as-is` existe hoy en el código. `to-be` es una propuesta. `research` es un análisis o insumo. `historical` es un sistema viejo. |
| `landing` | `source`, `context`, `none` | `source`: la landing puede mostrarlo. `context`: sirve para posicionamiento, pero no se publica tal cual. `none`: no va a la landing. |
| `systems` | repos | Repos de código que describe la página. |
| `last_verified` | fecha | Última vez que se contrastó contra el código. |
| `known_drift` | lista | Diferencias conocidas con el código actual que todavía no se corrigieron en el texto. |

Si `known_drift` no está vacío, **el código manda**. Corregir la página y vaciar la lista.

## Páginas

### Flujos de negocio (`flow`)

| Página | Status | Landing | Sistemas |
|---|---|---|---|
| [Novedades Pre-Demo](Pre-Demo-Novedades) | as-is | source | ssc-api-go, ssc-frontend |
| [Roles y Actores](Roles-y-Actores) | as-is | source | ssc-api-go, ssc-frontend |
| [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) | as-is | source | ssc-api-go, ssc-frontend |
| [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) | as-is | source | ssc-api-go, ssc-frontend |
| [Provisión de Prótesis](Flujo-Provision-Protesis) | as-is | source | ssc-api-go, ssc-frontend |
| [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones) | as-is | source | ssc-api-go, ssc-frontend |
| [Entrega e Inventario](Flujo-Entrega-Inventario) | as-is | source | ssc-api-go, ssc-frontend |
| [Convenio Unión Personal](Flujo-Convenio-Union-Personal) | as-is | context | siscon2_prod |
| [Mejoras de Flujos](Mejoras-de-Flujos) | to-be | none | — |

### Negocio (`business`)

| Página | Status | Landing |
|---|---|---|
| [Contexto de Mercado](Contexto-de-Mercado) | research | context |
| [Costos y Estrategia Competitiva](Costos-y-Estrategia-Competitiva) | to-be | context |
| [Reportería y Analítica](Reporteria-y-Analitica) | to-be | context |
| [Aprendizajes de Zafiro](Aprendizajes-de-Zafiro) | research | context |
| [Roadmap y Optimización](Roadmap-y-Optimizacion) | to-be | none |
| [Roast: Análisis Crítico](Roast-Analisis-Critico) | research | none |

### Técnico (`tech`) y operación (`ops`)

| Página | Audience | Status | Sistemas |
|---|---|---|---|
| [ssc-api-go](Sistema-ssc-api-go) | tech | as-is | ssc-api-go |
| [ssc-frontend](Sistema-ssc-frontend) | tech | as-is | ssc-frontend |
| [Panorama de Datos](Panorama-de-Datos) | tech | as-is | siscon2_prod |
| [Arquitectura Sugerida](Arquitectura-Sugerida) | tech | to-be | ssc-api-go |
| [SSC-Agents](SSC-Agents-Insumo-Diseno) | tech | research | — |
| [ssc-api](Sistema-ssc-api) | tech | historical | ssc-api |
| [siscon2_prod](Sistema-siscon2-prod) | tech | historical | siscon2_prod |
| [Seguridad y Compliance](Seguridad-y-Compliance) | ops | as-is | ssc-api-go, ssc-frontend, siscon2_prod |

## Qué vive acá y qué vive en cada repo

- **Wiki:** el *qué* y el *por qué* del negocio (flujos de punta a punta, roles, módulos, mercado, decisiones de producto).
- **`docs/` de cada repo:** el *cómo* del código (patrones, arquitectura interna, deuda). Se actualiza en el mismo PR que el código.

## Cuándo actualizar la wiki

Una tarea actualiza la wiki si cambia algo visible para el negocio: un rol, un flujo o un paso de un flujo, un módulo, un estado o una ruta principal. Al hacerlo:

1. Corregir el texto de la página afectada.
2. Poner `last_verified` en la fecha del día y quitar de `known_drift` lo que se resolvió.
3. Hacer commit con la clave de la tarea en el mensaje y push directo a `master` (la wiki no tiene PRs).

Las páginas `to-be`, `research` e `historical` no se tocan por cambios de código.
