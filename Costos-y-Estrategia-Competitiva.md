---
title: "Costos y Estrategia Competitiva"
audience: business
status: to-be
landing: context
systems: []
last_verified: null
known_drift: []
---

# Costos y Estrategia Competitiva

> Fase **to-be**. Investigación de costos y una estrategia de precios **sugerida** para el MVP con el equipo y la infraestructura actuales. Los precios de terceros son los publicados a octubre de 2026 y cambian: verificar antes de usarlos (para infraestructura, usar la [calculadora de DigitalOcean](https://www.digitalocean.com/pricing/calculator)). Los montos marcados como **supuesto** hay que reemplazarlos por los reales del equipo.

## Punto de partida

- **Equipo:** 5 desarrolladores.
- **Infraestructura:** una VM de DigitalOcean con 8 GB de RAM y 120 GB de disco.
- **Alcance MVP:** 2 obras sociales (APOS en La Rioja, IOSEP en Santiago del Estero), validación en farmacia, autorizaciones, liquidación y reportes básicos ([Aprendizajes de Zafiro](Aprendizajes-de-Zafiro#orden-sugerido)).

## La conclusión principal

**El costo de SSC es el equipo, no la infraestructura.** Con 5 personas, los sueldos son más del 95% del costo mensual. Optimizar servidores ahorra decenas de dólares; lo que define la viabilidad es cuántos afiliados se cobran y cuánto trabajo manual de alta de cada obra social se puede evitar.

## 1. ¿Alcanza la VM para el MVP?

**Sí, para el piloto**, si se respeta esto:

| Corre en la VM | Memoria aproximada |
|---|---|
| Sistema operativo y proxy con TLS (Caddy o Nginx) | ~1 GB |
| PostgreSQL con pgvector | 2–3 GB |
| API Go + worker (mismo binario) | < 1 GB |
| Frontend (archivos estáticos) | Despreciable |
| Margen | 3–4 GB |

**No** poner en esa VM: Superset o Metabase (consumen varios GB; los reportes del MVP se hacen en la app con SQL), un LLM propio (se usa por API), ni la copia de Zafiro (~31 GB y datos sensibles de terceros). Los adjuntos (recetas, fotos) van a almacenamiento de objetos, no al disco de la VM.

**El riesgo real es tener un solo servidor.** La validación en farmacia es en tiempo real: si la VM se cae, la farmacia no puede dispensar con cobertura. Ya pasó con el principal validador del país: en 2023 un ataque informático dejó varios días sin validación online a farmacias de AMBA y del interior, y operaron en forma manual hasta recuperarlo. Para el piloto alcanza con un **modo contingencia** documentado (la farmacia dispensa y valida después) y un tiempo de recuperación acordado. Antes de sumar más farmacias, separar la base de datos (ver la [fase 2 de infraestructura](#5-cuándo-crecer)).

## 2. Qué falta

### Infraestructura (≈ US$ 30–60 por mes adicionales)

| Falta | Por qué | Costo publicado |
|---|---|---|
| **Backups fuera de la VM** | Los backups de DigitalOcean son semanales (20% del costo de la VM) o diarios (30%). Para datos clínicos hace falta además un respaldo diario de la base en otro lugar, y probar la restauración una vez por mes | Spaces: US$ 5/mes, hasta 250 GB |
| **Almacenamiento de adjuntos** | Recetas y documentos, cifrados, fuera del disco | Incluido en la misma suscripción de Spaces |
| **Entorno de staging** | No probar con datos reales en producción | VM chica: US$ 12–24/mes |
| **Envío de emails** | El login es por enlace o código por mail (hoy se emite por CLI) | Hay planes gratuitos de proveedores de email transaccional para este volumen |
| Dominio y TLS | — | Dominio ~US$ 15/año; TLS gratis (Let's Encrypt) |
| Monitoreo y alertas | Saber que se cayó antes que la farmacia | Monitoreo de DigitalOcean gratis; chequeo externo de disponibilidad con plan gratuito |
| CI | Hoy ningún repo tiene ([Roast](Roast-Analisis-Critico#8-calidad-y-operación)) | GitHub Actions: incluido con límite de minutos en el plan gratuito |
| Firewall y acceso | PostgreSQL **nunca** expuesto a internet (el error que tiene la instalación de Zafiro analizada); SSH solo por clave | Firewall de DigitalOcean gratis |

### Legal y regulatorio (lo más urgente)

1. **Región de los datos.** DigitalOcean no tiene región en Sudamérica, así que los datos salen del país y eso es una transferencia internacional bajo el art. 12 de la Ley 25.326. La AAIP (Disp. 60-E/2016) reconoce como adecuados, entre otros, a la Unión Europea, el Reino Unido, Suiza, Uruguay y **Canadá (sector privado)**; **Estados Unidos no está en la lista**. **Propuesta:** usar la región **Toronto (TOR1)** o una europea, en lugar de Nueva York o San Francisco. ¿En qué región está hoy la VM? Igual hay que validarlo con un abogado, porque DigitalOcean es una empresa estadounidense; si no alcanza, existen cláusulas contractuales modelo aprobadas por la AAIP (Res. 198/2023).
2. **Inscripción de las bases de datos** en el Registro Nacional de Bases de Datos de la AAIP, por Trámites a Distancia, antes de operar con datos reales.
3. **ReNaPDiS:** confirmar si SSC tiene que inscribirse como plataforma digital sanitaria. Es obligatorio para emitir o almacenar recetas electrónicas; la propuesta es consumirlas, pero hay que confirmarlo.
4. **Contratos:** con cada obra social (SSC como encargado del tratamiento, SLA, confidencialidad), con el proveedor de IA (acuerdo de procesamiento de datos y que no entrene con ellos) y con **Alfabeta** (licencia multi-tenant y uso comercial del precio; ver [integración](Arquitectura-Sugerida#integración-con-alfabeta--decidido-2026-10-16)).
5. **Empresa y facturación:** sociedad, facturación electrónica, contador. Los servicios llevan IVA 21% más Ingresos Brutos de cada provincia.

### Personas (lo que 5 desarrolladores no cubren)

| Falta | Por qué | Mínimo |
|---|---|---|
| **Implementación y soporte** | Se decidió que [SSC hace el trabajo por la obra social](Mejoras-de-Flujos#principio-la-obra-social-hace-lo-mínimo--decidido-2026-10-16): padrón, planes, cartilla, convenios | Al principio, un desarrollador rotativo; después, una persona funcional |
| **Guardia** | Las farmacias atienden de noche y los fines de semana | Rotación entre los 5, con alertas al celular |
| **Auditor médico y farmacéutico** | Definen las reglas, validan el modo sombra y responden por los criterios de los dictámenes | Part-time o por honorarios |
| **Relación comercial** | Con las obras sociales y con los colegios de farmacéuticos de cada provincia, de los que depende que las farmacias adopten el validador | Uno de los fundadores |
| Legal y compliance | Contratos, Ley 25.326, ReNaPDiS | Estudio externo por proyecto |

### Licencias y uso

| Concepto | Costo |
|---|---|
| Alfabeta (Manual Farmacéutico Digital) | No publicado; **cotizar** con Alfa Beta |
| IA (SSC-Agents) | Por uso. Con los precios publicados de octubre de 2026, un dictamen de ~15.000 tokens de entrada y ~3.000 de salida cuesta entre **menos de US$ 0,01** (modelo chico) y **~US$ 0,07** (modelo intermedio). Con 10.000 casos dudosos por mes: US$ 100–700. El [carril automático](Mejoras-de-Flujos#el-patrón-común-decisión-en-tres-carriles) reduce este número |
| Protocolo de validación de farmacias | Integrarse con un protocolo existente puede requerir un acuerdo con quien lo administra: averiguar |

## 3. Costo mensual estimado del MVP

| Rubro | Mensual (US$) | Nota |
|---|---|---|
| Equipo (5 personas) | **12.500** | **Supuesto:** US$ 2.500 por persona. Las encuestas de 2026 ubican a un backend senior en Argentina entre ~US$ 1.800 y 2.500 mensuales en relación local, y bastante más en contratos remotos para el exterior. Reemplazar por el costo real |
| Infraestructura | 100–150 | VM actual + backups + Spaces + staging |
| IA | 100–700 | Según volumen de casos dudosos |
| Alfabeta | ? | Cotizar |
| Contador, legal, dominio, varios | 500–1.000 | **Supuesto** |
| **Total aproximado** | **≈ 13.500–14.500 + Alfabeta** | |

## 4. Estrategia de precios sugerida

### Qué se sabe del mercado

- **No hay precios públicos.** Ni los validadores de farmacia ni las gerenciadoras publican tarifas; se negocian por contrato.
- **La validación está concentrada.** Farmalink, con su plataforma IMED, es el principal validador. Procesa PAMI desde noviembre de 2024, con dificultades al inicio, y sufrió el ataque de 2023. FACAF, la federación de cámaras de farmacias, reúne 5.000 farmacias y convenios con 85 obras sociales.
- **Bionexo** compite en compras de hospitales, no en autorizaciones del lado de la obra social.
- **El equipo ya conoce el modelo de gerenciadora** (Global Médica con APOS en `siscon2_prod`). Su esquema real de cobro es la mejor referencia de precio, y hay que traerlo a esta página.

### Planes de suscripción (sugeridos)

El esquema sigue el de OpenAI y Anthropic: **un plan gratis para entrar, planes pagos con una cuota mensual que incluye un volumen de uso, cobro por excedente, y un plan empresarial a medida.** La unidad de uso no son tokens sino **afiliados activos** de la obra social, y **casos de IA** como consumo adicional.

| | 🥉 **Bronze** | 🥈 **Silver** | 🥇 **Gold** | 💠 **Platinum** | 💎 **Diamond** |
|---|---|---|---|---|---|
| **Para quién** | Farmacias, médicos, proveedores, efectores | Obra social chica o que empieza | Obra social mediana | Obra social grande o con alto costo | Gerenciadoras, obras sociales nacionales, varias provincias |
| **Precio mensual** | Gratis | US$ 1.500 | US$ 4.000 | US$ 8.000 | A medida, desde US$ 15.000 |
| **Afiliados incluidos** | — | 25.000 | 75.000 | 200.000 | A medida |
| **Excedente por afiliado/mes** | — | US$ 0,06 | US$ 0,05 | US$ 0,04 | A medida |
| Validación online en farmacia | ✅ (usa la de la obra social) | ✅ | ✅ | ✅ | ✅ |
| Padrón, planes y cartilla | — | ✅ (carga por archivo) | ✅ | ✅ + conexión al sistema de la obra social | ✅ |
| Autorizaciones y liquidación a farmacias | — | ✅ manual | ✅ | ✅ | ✅ |
| **Carril automático** (motor de reglas) | — | — | ✅ | ✅ | ✅ |
| Convenios comerciales (bandas de descuento) | Ver los propios | — | ✅ | ✅ | ✅ |
| Convenios entre obras sociales | — | — | — | ✅ | ✅ |
| Prótesis / OPME con trazabilidad | — | — | — | ✅ | ✅ |
| **SSC-Agents** (casos de IA incluidos por mes) | — | — | 1.000 | 5.000 | A medida |
| Reportería | Lo propio | Reportes estándar | Completa + reportes programados | + detección de fraude | + comparación anónima con el mercado, API de datos |
| Usuarios en varias obras sociales | ✅ | — | — | — | ✅ (gerenciadoras) |
| Soporte | Centro de ayuda | Horario comercial | Horario comercial + guardia del validador | Guardia 24/7 | Equipo dedicado |
| Disponibilidad comprometida | — | Mejor esfuerzo | 99,5% | 99,5% | 99,9% |
| Base de datos dedicada | — | — | — | — | Opcional |

**Escala del orden:** Bronze < Silver < Gold < Platinum < Diamond (Diamond como plan más alto, igual que "Enterprise" en OpenAI y Anthropic).

**Cargos adicionales:**

| Concepto | Precio sugerido | Nota |
|---|---|---|
| Implementación (una vez) | Silver US$ 2.000 · Gold US$ 5.000 · Platinum US$ 10.000 · Diamond a medida | Alta de padrón, planes, cartilla y convenios ([SSC hace el trabajo](Mejoras-de-Flujos#principio-la-obra-social-hace-lo-mínimo--decidido-2026-10-16)) |
| Casos de IA excedentes | US$ 0,25 por caso | El costo real estimado es de US$ 0,01–0,07 por caso |
| Expedientes de reintegro SURGE | % de lo recuperado | Solo obras sociales nacionales |
| Analítica para proveedores ("Bronze Pro") | Cuota mensual por proveedor | Su desempeño y tendencias de demanda agregadas; más adelante |

**Reglas comerciales:**

- **Prueba gratis = modo sombra:** 60 a 90 días sobre el histórico de la obra social, con el ahorro medido. Es el "probalo antes de pagar".
- **Pago anual:** dos meses bonificados.
- **Moneda:** precio en dólares como referencia, facturado en pesos con actualización mensual.
- Cambiar de plan en cualquier momento; si se superan los afiliados incluidos dos meses seguidos, se ofrece el plan siguiente.
- A las farmacias, médicos y proveedores **nunca** se les cobra por validar, autorizar ni cotizar. Pagan las obras sociales.

### Punto de equilibrio

Costo estimado del MVP: ~US$ 14.000/mes ([sección 3](#3-costo-mensual-estimado-del-mvp)).

```text
Gold con 150.000 afiliados = 4.000 + (150.000 − 75.000) × 0,05 = US$ 7.750 / mes
Platinum con 150.000       = US$ 8.000 / mes (le conviene Gold hasta ~155.000 afiliados)
```

| Escenario | Ingreso mensual | ¿Cubre el MVP? |
|---|---|---|
| 1 obra social de ~150.000 afiliados en Gold | US$ 7.750 | No, cubre ~55% |
| 2 obras sociales de ~150.000 en Gold | US$ 15.500 | Sí, con margen chico |
| 2 en Gold + 1 Silver | ~US$ 17.000 | Sí |

Los dos pilotos cubren el costo **solo si ambos firman**. Antes de fijar los precios hay que confirmar la cantidad real de afiliados activos de APOS e IOSEP (el número de `siscon` es una referencia, no un dato confirmado de APOS). El precio final se ajusta por el valor que mida el modo sombra.

### Estrategia competitiva

1. **Nicho:** obras sociales provinciales del NOA, empezando por La Rioja y Santiago del Estero, donde el equipo ya tiene relación y los grandes jugadores tienen menos foco.
2. **Llave en mano:** la obra social no compra un software para operarlo; SSC lo opera por ella. Es la diferencia frente a un ERP o un validador puro.
3. **Venta con sus propios datos:** ofrecer un piloto en modo sombra sobre el histórico de la obra social, con el ahorro medido antes de firmar.
4. **Confiabilidad como diferencial:** modo contingencia, disponibilidad publicada y seguridad demostrable, justo donde el mercado sufrió fallas.
5. **Precio por debajo del personal que reemplaza:** comparar la cuota mensual con el costo del personal administrativo y de auditoría que la obra social deja de necesitar.

### Riesgos comerciales

- **APOS e IOSEP son organismos públicos provinciales:** la contratación puede requerir licitación o contratación directa con su procedimiento, y los pagos pueden demorarse. Planificar caja para varios meses de demora.
- **Ingresos en pesos, costos en dólares** (infraestructura, IA, parte de los sueldos): el contrato necesita una cláusula de actualización (por índice de precios o tipo de cambio) y una revisión periódica.
- **Concentración:** con dos clientes, perder uno es perder la mitad del ingreso. Sumar una tercera obra social es prioridad comercial apenas el piloto funcione.

## 5. Cuándo crecer

| Señal | Cambio | Costo publicado |
|---|---|---|
| Farmacias reales validando en el piloto | PostgreSQL administrado, separado de la VM, con backups automáticos y restauración a un punto en el tiempo | Desde ~US$ 15/mes el plan más chico; un nodo de respaldo cuesta lo mismo que el principal |
| La VM pasa el 70% de CPU o memoria de forma sostenida | VM más grande (8 → 16 GB) | VM básica de 16 GB: US$ 96/mes |
| Hace falta alta disponibilidad de la API | Segunda VM y balanceador | Según el plan |
| Los reportes ponen lenta la operación | Réplica de lectura para reportería; recién ahí, Superset | Según el plan |
| Una obra social exige certificación (ISO 27001) | Auditoría externa; se apoya en lo ya mapeado en [Seguridad y Compliance](Seguridad-y-Compliance) | Cotizar |

El resto de la [infraestructura de la Arquitectura Sugerida](Arquitectura-Sugerida#7-infraestructura-de-bajo-costo) aplica cuando haya más obras sociales; no hace falta para el MVP.

## Fuentes

- Precios de DigitalOcean: [VMs](https://www.digitalocean.com/pricing/droplets), [backups](https://www.digitalocean.com/pricing/backups), [Spaces](https://docs.digitalocean.com/products/spaces/details/pricing/), [bases administradas](https://www.digitalocean.com/pricing/managed-databases)
- Países adecuados según la AAIP (Disp. 60-E/2016): <https://iapp.org/news/a/el-reino-unido-se-incorpora-a-la-lista-argentina-de-paises-adecuados-para-la-transferencia-internacional-de-datos-personales/>
- Cláusulas contractuales modelo (AAIP Res. 198/2023): <https://beccarvarela.com/novedades/30435-2/>
- Registro Nacional de Bases de Datos: <https://legalcoregroup.com.ar/registro-de-bases-de-datos-personales-en-argentina-obligaciones-segun-la-ley-25-326/>
- Sueldos de desarrolladores en Argentina 2026: <https://www.coderhouse.com/ar/sueldos/sueldo-desarrollador-backend-argentina-2025>, <https://www.revelo.com/salaries/back-end-developer-salary-argentina>
- Precios de la API de OpenAI: <https://openai.com/api/pricing/>
- Farmalink / IMED y validación PAMI: <https://www.fefara.org.ar/dificultades-en-validacion-pami/>; ataque de 2023: <https://www.lanacion.com.ar/sociedad/un-ataque-informatico-afecta-desde-hace-cinco-dias-las-ventas-de-medicamentos-en-farmacias-de-amba-y-el-nid16052023/>
- FACAF: <https://www.facaf.org.ar/>
