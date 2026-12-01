---
title: "Arquitectura Sugerida"
audience: tech
status: to-be
landing: none
systems: [ssc-api-go]
last_verified: null
known_drift:
  - "Proposes a GoRules ZEN rules engine; what was implemented is custom coverage rules (internal/coverage)."
---

# Arquitectura Sugerida

> Fase **to-be**. Propuesta de arquitectura objetivo para SSC como plataforma multi-tenant de provisión de medicamentos y prótesis. Responde a los problemas del [Roast](Roast-Analisis-Critico). Es una propuesta para discutir, no una decisión tomada.

## Principios

1. **Un solo sistema.** [ssc-api-go](Sistema-ssc-api-go) es la base: ya tiene las mejores decisiones (outbox, inventario inmutable, deny-by-default). `ssc-api` se archiva; `siscon2_prod` se reemplaza módulo por módulo.
2. **Monolito modular, no microservicios.** Un binario Go con módulos de dominio aislados, más workers que consumen eventos. Microservicios recién cuando un módulo tenga carga o equipo propio. Con un equipo chico, cada servicio extra es un costo operativo sin retorno.
3. **Tenant desde la primera tabla.** La obra social es el límite de aislamiento, aplicado por la base de datos y no solo por el código.
4. **Reglas como datos, no como código.** Cobertura, vademécum, topes y circuitos de aprobación se configuran por tenant y se versionan.
5. **Las reglas deciden; la IA asiste.** Toda decisión automática sale de una regla determinística y auditable. La IA prepara, resume y sugiere, y un humano firma.
6. **Interoperar con lo que ya es obligatorio.** Receta electrónica (ReNaPDiS/CUIR), ANMAT y FHIR AR Core se tratan como integraciones de primera clase, no como extras.

## Vista general

```mermaid
flowchart LR
    subgraph Canales
        WEB[ssc-frontend<br/>React]
        EXT[APIs externas<br/>obras sociales / prestadores]
        MAIL[Email / WhatsApp<br/>ingesta de solicitudes]
    end

    subgraph Core["ssc-core (monolito modular Go)"]
        API[API HTTP + Auth/RBAC<br/>contexto de tenant]
        DOM[Módulos de dominio<br/>órdenes · pedidos · convenios · cotizaciones<br/>auditoría · OPME · entregas · inventario]
        RULES[Motor de reglas<br/>GoRules ZEN embebido]
        OUTBOX[(Outbox)]
    end

    subgraph Workers
        RELAY[Outbox relay]
        AGENTS[SSC-Agents<br/>asistencia de auditoría]
        INTEG[Adaptadores de integración]
        NOTIF[Notificaciones]
        INDEX[Indexador RAG]
    end

    subgraph Datos
        PG[(PostgreSQL<br/>RLS por tenant)]
        VEC[(pgvector)]
        S3[(Object storage<br/>adjuntos cifrados)]
    end

    subgraph Externos
        UP[Unión Personal SOAP CA_V20<br/>y otros convenios]
        REC[Plataformas de receta<br/>ReNaPDiS / CUIR]
        ANMAT[ANMAT SNT<br/>medicamentos y productos médicos]
        LLM[Proveedor LLM<br/>con acuerdo de datos]
    end

    WEB --> API
    EXT --> API
    MAIL --> INTEG
    API --> DOM
    DOM --> RULES
    DOM --> PG
    DOM --> OUTBOX
    OUTBOX --> RELAY
    RELAY --> AGENTS
    RELAY --> INTEG
    RELAY --> NOTIF
    RELAY --> INDEX
    INDEX --> VEC
    AGENTS --> LLM
    AGENTS --> VEC
    INTEG --> UP
    INTEG --> REC
    INTEG --> ANMAT
    DOM --> S3
```

## 1. Multi-tenancy

**Modelo:** base compartida, columna `tenant_id` en toda tabla de negocio y **Row-Level Security** de PostgreSQL. Es el punto de partida recomendado para SaaS B2B: un solo esquema que migrar y aislamiento aplicado por el motor de base de datos aunque una query se olvide el filtro.

Implementación concreta:

- `tenant_id` es `NOT NULL` y forma parte de los índices compuestos de cada tabla.
- La aplicación setea el tenant **por transacción** (`SET LOCAL app.tenant_id = ...`) desde el contexto de sesión, nunca desde el body ni de un header que mande el cliente.
- **Trampa conocida:** el dueño de una tabla ignora RLS por defecto. La aplicación tiene que conectarse con un rol que **no** sea dueño de las tablas, y las tablas tienen que usar `FORCE ROW LEVEL SECURITY`. Si no, RLS está activado y no protege nada.
- Tests de aislamiento obligatorios en CI: para cada tabla, un tenant no puede leer ni escribir filas de otro.
- Si un tenant grande lo exige por contrato, se lo puede mover a una base dedicada sin cambiar el código (mismo esquema, otra conexión).

**Qué es un tenant y quién cruza tenants:**

| Actor | Alcance |
|---|---|
| Obra social | **Es el tenant** (✅ decidido 2026-10-16). Sus afiliados, órdenes, reglas, nomenclador y auditorías son privados. |
| Auditor, administrativo de la obra social | Pertenecen a un tenant (o a varios, vía membresías). |
| Médico | **Participante global** con habilitación (cartilla) en una o varias obras sociales (✅ decidido 2026-10-16). Ver [Médicos y afiliados en varias obras sociales](#médicos-y-afiliados-en-varias-obras-sociales--decidido-2026-10-16). |
| Afiliado | **Persona global** con una afiliación por cada obra social que lo cubre (✅ decidido 2026-10-16). Ver la misma sección. |
| Proveedor / droguería | **Participante global.** Ve solo las solicitudes de cotización que un tenant le publicó, y solo los datos mínimos para cotizar (sin diagnóstico ni datos de identidad del paciente). |
| Efector / prestador | Global, con vínculos (`convenios`) a uno o varios tenants. |
| Convenios | Tres tipos, todos propiedad del tenant (✅ decidido 2026-10-16): **cobertura** entre obras sociales (el caso pertenece al tenant que paga), **comercial** con proveedores (bandas de descuento por tipo de medicamento, precio fijo, topes) y **prestacional** con efectores. Los términos los ven solo las partes. Ver [Mejoras de Flujos](Mejoras-de-Flujos#3-motor-de-convenios-generalizado). |
| Gerenciadora (ej. Global Médica) | Usuario con **membresía en varios tenants**; elige el tenant activo en la sesión. Nunca ve datos de dos obras sociales mezclados. |

### Usuarios en varias obras sociales (✅ decidido 2026-10-16)

Un mismo usuario puede trabajar para varias obras sociales **sin cruzar datos**:

- Tabla `memberships (user_id, tenant_id, roles, estado)`. Los roles son **por tenant**: alguien puede ser auditor en una obra social y administrador en otra.
- La sesión tiene **un único tenant activo**. Cambiar de obra social es una acción explícita que queda registrada, y todo lo que se ve después sale de ese tenant por RLS.
- No hay pantallas, búsquedas ni exportaciones que mezclen tenants. Si en el futuro se necesitan reportes consolidados (por ejemplo, para una gerenciadora), se hacen sobre datos agregados y anonimizados, con un permiso específico.

### Médicos y afiliados en varias obras sociales (✅ decidido 2026-10-16)

Dos realidades del sector que el modelo tiene que soportar: **un médico atiende a afiliados de muchas obras sociales**, y **un afiliado puede tener más de una obra social** (por ejemplo, una provincial por su empleo público y otra nacional por un segundo empleo o por su cónyuge).

La solución separa **la persona** (global, única) de **su relación con cada obra social** (privada de cada tenant):

```mermaid
flowchart LR
    subgraph Global["Identidad global (sin datos clínicos)"]
        PER[Persona<br/>DNI / CUIL]
        PRO[Profesional<br/>matrícula · especialidad]
    end
    subgraph T1["Tenant: APOS"]
        AF1[Afiliación APOS<br/>plan · estado · historia]
        CA1[Cartilla APOS]
        OR1[Órdenes APOS]
    end
    subgraph T2["Tenant: IOSEP"]
        AF2[Afiliación IOSEP<br/>plan · estado · historia]
        CA2[Cartilla IOSEP]
        OR2[Órdenes IOSEP]
    end
    PER --> AF1
    PER --> AF2
    PRO --> CA1
    PRO --> CA2
    CA1 --> OR1
    CA2 --> OR2
    AF1 --> OR1
    AF2 --> OR2
```

**Médico**

- `profesionales` es global: identidad, matrícula (nacional y/o provincial) y especialidades. La matrícula se valida contra los registros oficiales de profesionales.
- `cartilla (tenant_id, profesional_id, especialidad, vigencia)` es por obra social: define para quién puede prescribir y qué prestaciones puede pedir.
- **Cada orden pertenece a la obra social que la cubre**, no al médico. Al crearla, el médico elige la cobertura del paciente (que la receta electrónica ya trae junto con el CUIL), y la orden queda en ese tenant.
- El médico ve **sus propias órdenes** de todas las obras sociales donde está en cartilla, en una sola bandeja. Nada más de cada tenant: ni órdenes de otros médicos, ni la historia completa del afiliado, ni auditorías internas. Es la única vista que muestra datos de varios tenants, y se justifica porque el médico es el autor de cada orden.

**Afiliado**

- `personas` es global y mínima: DNI/CUIL, nombre y fecha de nacimiento. **Sin datos clínicos ni de cobertura.**
- `afiliaciones (tenant_id, persona_id, nro_afiliado, plan, estado, vigencia)` es por obra social. Todo lo clínico (órdenes, diagnósticos, dispensas, auditorías) cuelga de la afiliación y queda dentro del tenant.
- Una obra social **no puede ver** que la persona tiene otra cobertura, ni nada de lo que pasa en la otra obra social.
- En el portal del afiliado, una sola cuenta muestra sus coberturas y él elige con cuál opera. Él sí puede ver todo lo suyo, porque es el titular de los datos.

**Duplicados entre obras sociales sin cruzar datos**

El riesgo concreto de la doble cobertura: el mismo medicamento o la misma prótesis se dispensa dos veces, cada vez facturada a una obra social distinta. Una obra social sola no lo puede detectar. La propuesta es un **servicio de verificación a nivel plataforma** que responde solo sí o no:

- Pregunta: "¿esta persona tiene una dispensa activa de este IFA (o un implante de este tipo) en otra obra social dentro de la ventana de N días?"
- Respuesta: **"posible duplicado" o "sin coincidencia"**. Nunca devuelve cuál es la otra obra social, ni fechas, ni montos.
- Un "posible duplicado" manda el caso al carril humano (ver [Mejoras de Flujos](Mejoras-de-Flujos#1-medicamentos-crónicos)), y su resolución entre obras sociales se hace por el circuito administrativo que definan.
- El servicio trabaja sobre un índice con identificadores seudonimizados y queda registrado cada uso.

Pendientes de negocio y legal:

1. **Qué obra social paga** cuando hay doble cobertura: depende de normas y acuerdos que hay que relevar. El motor de reglas puede codificar el criterio una vez definido.
2. **Base legal del servicio de verificación** bajo la Ley 25.326: hay que validarla con legal antes de activarlo.

### Provincias: muchas provincias, muchas obras sociales por provincia (✅ decidido 2026-10-16)

La provincia **no es el tenant ni el padre del tenant**: es una **jurisdicción**, una dimensión que atraviesa a las obras sociales. El motivo es que hay dos tipos de obra social:

| Tipo | Ejemplos en los datos | Alcance territorial |
|---|---|---|
| Provincial | APOS (La Rioja), IOSEP (Santiago del Estero) | Una provincia |
| Nacional / sindical | Unión Personal, UPCN, OSPLAD | Muchas provincias |

Si la provincia fuera el padre del tenant, una obra social nacional quedaría partida en 24 tenants. Por eso:

```mermaid
flowchart TB
    NAC[Nación<br/>ANMAT · Ley 27.553 · Ley 25.326] --> P1[Provincia A]
    NAC --> P2[Provincia B]
    P1 --> OS1[OS provincial A]
    P1 -.opera en.-> OSN[OS nacional]
    P2 -.opera en.-> OSN
    P2 --> OS2[OS provincial B]
```

- Catálogo `jurisdicciones` (Nación y las 24 provincias).
- Cada tenant declara en qué jurisdicciones opera (`tenant_jurisdicciones`).
- Afiliados, efectores, farmacias, depósitos y casos llevan la **jurisdicción donde ocurren**, además del `tenant_id`. El aislamiento sigue siendo por obra social; la provincia sirve para aplicar reglas y para reportar.
- Una obra social nacional puede tener **reglas distintas por provincia** (cartilla, topes, prestadores), como variante de su paquete de reglas.

**Alcance inicial (✅ decidido 2026-10-16):** se arranca con dos jurisdicciones, **La Rioja** y **Santiago del Estero**. El catálogo `jurisdicciones` las tiene activas a ellas solas; sumar otra provincia es cargar un registro y sus reglas, sin cambiar el esquema.

| Provincia | Obra social provincial | Qué ya existe |
|---|---|---|
| La Rioja | APOS | Opera en `siscon2_prod` (Global Médica) con datos reales |
| Santiago del Estero | IOSEP | Piloto de [SSC-Agents](SSC-Agents-Insumo-Diseno). IOSEP y el Colegio de Farmacéuticos provincial anunciaron la receta electrónica en 2020 (FEFARA) |

Pendiente: verificar la normativa provincial de cada una (adhesión a la Ley 27.553, normas de farmacia, nomenclador provincial) para cargarla como nivel provincial del motor de reglas.

Preguntas abiertas que el equipo tiene que validar:

1. ¿Algún ministerio de salud provincial va a ser usuario de la plataforma (por ejemplo, para supervisión)? Si es así, sería un rol de **solo lectura sobre datos agregados** de su jurisdicción, nunca sobre historias individuales.
2. ~~¿Alguna provincia exige alojar los datos en su territorio?~~ ✅ No, por ahora ninguna (decidido 2026-10-16). Si en el futuro alguna lo exige (la iniciativa C.U.R.A. plantea nodos por provincia), ese tenant se puede mover a una base dedicada sin cambiar el código.

## 2. Motor de reglas

**Propuesta:** [GoRules ZEN](https://github.com/gorules/zen) embebido en el binario Go. Es open source, el núcleo está escrito en Rust con bindings nativos para Go, evalúa en microsegundos, y las reglas son tablas de decisión y grafos en JSON (formato JDM) editables con un editor visual. Encaja con el ejemplo de "motor tipo JEV" que se mencionó: reglas declarativas, fuera del código.

Cómo se usa:

- Cada tenant tiene un **paquete de reglas versionado** (`rule_set` con `version`, `vigencia_desde`, `estado`) guardado en Postgres.
- **Las reglas se componen por niveles**, de lo general a lo particular:
  1. **Nacional:** obligaciones legales (receta electrónica con CUIR, trazabilidad ANMAT). Son un piso: ningún nivel inferior las puede desactivar.
  2. **Provincial:** normativa de la jurisdicción donde ocurre la prestación.
  3. **Obra social:** cobertura, vademécum, nomenclador, topes y circuitos de aprobación, con variantes por provincia si la obra social es nacional.
  4. **Convenio:** condiciones particulares entre dos obras sociales (cobertura), con un proveedor (precio: bandas de descuento por artículo, principio activo, acción farmacológica, patología o laboratorio) o con un prestador.

  El nivel más específico gana, salvo que contradiga un piso legal. El registro de decisión guarda qué versión de cada nivel se aplicó.
- Puntos de decisión explícitos en el dominio: elegibilidad, cobertura, circuito de aprobación, selección de cotización, validación de entrega.
- Cada evaluación genera un **registro de decisión inmutable**: entrada, versión de reglas, resultado y traza. Eso responde la pregunta "¿por qué se aprobó esto?" años después.
- Lo que hoy está hardcodeado (por ejemplo `CodigosAlfabetaPermitidos.php`) pasa a ser una tabla de decisión del tenant.

Alternativa evaluada: tablas de decisión propias en SQL. Son más simples al principio, pero terminan siendo un motor de reglas casero sin editor ni trazas.

## 3. Capa de IA (SSC-Agents integrado)

[SSC-Agents](SSC-Agents-Insumo-Diseno) pasa de prototipo a **worker del backend**:

- Se dispara por eventos (`medical_order.created`, `effector_request.created`, `quotation.created`) **solo cuando las reglas no pudieron resolver el caso**.
- **Minimización de datos:** el agente recibe un caso seudonimizado (sin nombre ni DNI; edad, sexo, diagnóstico codificado, prácticas). La re-identificación ocurre en el backend.
- **Salida estructurada con esquema fijo** (recomendación, riesgo, condiciones, fundamento citado, limitaciones), validada antes de persistir. Se conserva el formato de dictamen que el prototipo ya produce bien.
- **Una corrida por versión del caso.** Si cambia la documentación, se genera una nueva versión; no se "consolidan" corridas.
- RAG sobre **pgvector** dentro del mismo Postgres, alimentado por eventos del outbox (ya previsto en `ssc-api-go`) más el nomenclador y la normativa de cada tenant.
- El proveedor de LLM se usa solo desde el backend, con un acuerdo de procesamiento de datos. Se apaga el AI Auditor que llama a OpenAI desde el navegador.
- El agente usa herramientas de solo lectura: buscar en el nomenclador, ver historial del afiliado, ver decisiones previas. Nunca escribe estados de negocio.

## 4. Integraciones (puertos y adaptadores)

| Integración | Dirección | Nota |
|---|---|---|
| Convenios SOAP (Unión Personal CA_V20 y similares) | Saliente | Un adaptador por contraparte detrás de un mismo puerto `ConvenioGateway` (elegibilidad, autorización, anulación). |
| Receta electrónica | Entrante | Recomendación inicial: **consumir** recetas de plataformas inscriptas en ReNaPDiS y referenciar el CUIR, en lugar de emitirlas. Emitir obliga a registrarse en ReNaPDiS como plataforma. |
| ANMAT SNT (medicamentos) y SNT-PM (productos médicos) | Saliente | Informar dispensa e implantación. Requiere GTIN/serie por unidad entregada. |
| FHIR AR Core | Ambas | Modelar órdenes, pacientes y dispensas mapeables a recursos FHIR R4 (guía AR.FHIR.CORE), para hablar con el bus de interoperabilidad nacional cuando se requiera. |
| **Alfabeta** (Manual Farmacéutico Digital) | Entrante | Catálogo maestro de medicamentos y **precio de lista de referencia** (✅ decidido 2026-10-16). Ver [abajo](#integración-con-alfabeta--decidido-2026-10-16). |
| Ingesta email/WhatsApp | Entrante | Las solicitudes que hoy llegan por mail (como en el piloto de SSC-Agents) se convierten en casos estructurados con adjuntos en object storage. |

Todos los adaptadores son workers con reintentos, idempotencia y su propio registro de transacciones (como hoy `up_transacciones_soap`).

### Integración con Alfabeta (✅ decidido 2026-10-16)

El precio de lista y el catálogo de medicamentos vienen del **Manual Farmacéutico Digital** de Alfa Beta. Según su sitio, la base:

- Tiene un **código Alfabeta único por presentación**, que ya usan obras sociales, farmacias, prepagas y mandatarias. `siscon2_prod` ya trabaja con estos códigos (`CodigosAlfabetaPermitidos.php`).
- Incluye **precio sugerido al público**, presentaciones, número de troquel, **código de barras**, composición y acción terapéutica, **clasificación ATC** y **código SNOMED**.
- Se actualiza **al menos una vez por día hábil**.
- Se accede por **API REST, web service SOAP o archivo de texto plano**.

**Diseño del adaptador:**

1. **Sincronización diaria** por API REST, con el archivo plano como respaldo si la API falla. Cada corrida guarda el lote crudo recibido.
2. **Catálogo maestro global** (no pertenece a ninguna obra social): presentación por código Alfabeta, troquel, código de barras (GTIN), principio activo, acción terapéutica, ATC, SNOMED, laboratorio, forma farmacéutica y tamaño de envase. Reemplaza las tres copias actuales (`siscon.articulosZafiro`, `drogueria.articulos`, `zafiro.articulos`); las de `drogueria` y `zafiro` se mapean por código de barras o troquel.
3. **Historial de precios inmutable:** cada precio es una fila nueva con `vigencia_desde` y el lote de sincronización de origen. Nunca se sobreescribe. Cualquier cálculo (banda de descuento, cumplimiento de convenio, gasto) busca el precio vigente a la fecha del hecho y guarda qué versión usó.
4. **Control de calidad antes de publicar:** si un lote trae cambios anómalos (por ejemplo, una proporción muy alta de precios que cambian mucho de golpe, o desaparecen muchos productos), queda retenido para revisión en lugar de impactar en convenios y facturación.
5. **Eventos de cambio** (`catalog.price_changed`, `catalog.product_added`, `catalog.product_discontinued`) que disparan avisos: convenios afectados, planes crónicos con un producto discontinuado, vademécum a revisar.
6. Las obras sociales arman su **vademécum** referenciando códigos Alfabeta; el motor de reglas evalúa cobertura por código, principio activo o grupo ATC.

**A validar en el contrato con Alfa Beta antes de construir:**

- **Licencia multi-tenant:** si una suscripción alcanza para una plataforma que da servicio a varias obras sociales, o si hace falta una licencia de integrador o una por obra social.
- **Uso del precio para cálculos comerciales:** los términos de su app aclaran que ahí el precio sugerido es orientativo y no para transacciones comerciales. Hay que confirmar qué permite la licencia de la base de datos para calcular bandas, conciliar facturación y auditar precios.
- **Redistribución:** si se puede mostrar el precio a proveedores, efectores y afiliados, y si se puede usar en productos de datos agregados ([Reportería](Reporteria-y-Analitica#productos-de-datos-para-el-mercado)).
- Formato y frecuencia exactos de la API, límites de uso y SLA.

## 5. Datos y eventos

- **PostgreSQL** sigue siendo la fuente de verdad y el bus de eventos (outbox). Se mantiene la decisión de `ssc-api-go`.
- **Corrección pendiente:** el relay no debe marcar como procesado un evento sin handler. Tiene que fallar ruidosamente.
- **Adjuntos** (recetas, estudios, fotos) en object storage cifrado, con URLs firmadas de corta duración. Nunca en la base.
- **Analítica** sobre una réplica de lectura, alimentada por eventos, con modelo dimensional, capa de métricas y tableros embebidos con aislamiento por obra social. Un motor columnar recién cuando la réplica no alcance. Detalle en [Reportería y Analítica](Reporteria-y-Analitica).
- **Catálogo maestro único** alimentado por Alfabeta, con historial de precios inmutable (ver [Integración con Alfabeta](#integración-con-alfabeta--decidido-2026-10-16)).

## 6. Seguridad y compliance por diseño

- Cifrado en tránsito y en reposo; cifrado a nivel de campo para diagnóstico y documentos de identidad.
- Registro de accesos a datos clínicos (quién vio qué historia y cuándo).
- Retención configurable por tenant (las recetas archivadas exigen un mínimo de 3 años según la Res. 2214/2025).
- **Residencia de datos:** AWS no tiene región en Argentina. Hospedar en otra región (por ejemplo, São Paulo) implica una transferencia internacional de datos personales; hay que validarla con legal contra el art. 12 de la Ley 25.326 antes de elegir región.
- Mapeo continuo contra ISO/IEC 27001 Anexo A (ver [Seguridad y Compliance](Seguridad-y-Compliance)).

## 7. Infraestructura de bajo costo

> **MVP (decidido 2026-10-16):** una VM de DigitalOcean con 8 GB de RAM. La tabla de abajo es el destino cuando haya más obras sociales; qué hace falta antes y cuándo crecer está en [Costos y Estrategia](Costos-y-Estrategia-Competitiva).

Alineado con el pendiente que ya lista `ssc-api-go` ("empaquetado low-cost AWS"):

| Pieza | Propuesta inicial | Cuándo cambiar |
|---|---|---|
| API + workers | Un contenedor (ECS Fargate o App Runner) con el mismo binario en dos modos: `api` y `worker` | Cuando un worker necesite escalar distinto |
| Base de datos | RDS PostgreSQL chico, Multi-AZ desde el primer tenant productivo, backups automáticos | Réplica de lectura cuando la analítica moleste |
| Frontend | S3 + CloudFront | — |
| Vectores | pgvector en la misma RDS | Base vectorial separada solo si el volumen lo exige |
| Reglas | Embebidas en el binario | — |
| Observabilidad | Logs estructurados + métricas básicas de API, outbox y workers | — |

Para estimar costos, usar la [calculadora de precios de AWS](https://calculator.aws/).

## Qué se descarta y por qué

- **Microservicios desde el día uno:** costo operativo sin equipo que lo justifique.
- **Schema-per-tenant:** cada migración se multiplica por N tenants. Solo para tenants que lo exijan por contrato.
- **DynamoDB:** ya descartado en `ssc-api-go` por necesidad de relaciones y transacciones.
- **LLM decidiendo coberturas:** no es determinístico ni auditable.
- **Mantener Laravel + NestJS + Go en paralelo:** ver [Roadmap y Optimización](Roadmap-y-Optimizacion).

## Fuentes

- GoRules ZEN (bindings Go): <https://github.com/gorules/zen-go>
- RLS multi-tenant y la trampa del table owner: <https://dev.to/freddie_thompson_e0488262/multi-tenant-database-isolation-rls-schema-per-tenant-and-the-migration-wall-4og0>
- AWS, guía multi-tenant PostgreSQL: <https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/saas-multitenant-managed-postgresql/saas-multitenant-managed-postgresql.pdf>
- Guía AR.FHIR.CORE: <https://guias.hl7.org.ar/site/index.html>
- Res. 2214/2025 (receta electrónica): <https://legalcoregroup.com.ar/prescripcion-electronica-nuevas-obligaciones-para-plataformas-registradas-en-el-renapdis/>
