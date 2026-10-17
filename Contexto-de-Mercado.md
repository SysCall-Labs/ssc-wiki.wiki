# Contexto de Mercado

> Migrado desde `docs/market-research.md` del repo `sysc4ll`. Contenido original en inglés, preservado tal cual (documento de research de mercado, no de negocio operativo). Última actualización del research original: 2026-10-13.

> Healthcare supply chain & procurement platform with multi-party workflow
> (efectores/providers → medical orders → supplier quotations → auditing → delivery/inventory)

**Status:** Draft for internal learning / strategy
**Last updated:** 2026-10-13

> ✅ **Sourcing note:** Verified via live web search on **2026-10-13**. Vendor
> capabilities and dates below are confirmed against official sources (company
> sites, press releases, ANMAT). Links are provided in §8 References. Any
> remaining estimates (e.g., market sizing, SSC positioning) are analysis, not
> fact, and are marked as such.

---

## 1. What SSC Is (for framing)

SSC is a **healthcare supply chain + procurement platform** with a multi-party
workflow. Based on the `ssc-api-go` domain modules, the system covers:

| Domain module          | Business capability                                   |
|------------------------|-------------------------------------------------------|
| `auth`                 | RBAC authentication (magic-link + JWT)                |
| `proveedores`          | Suppliers                                             |
| `cotizaciones`         | Supplier quotations                                   |
| `pedidos`              | Orders                                                |
| `medicalorders`        | Medical orders / prescriptions                        |
| `effectorrequests`     | Requests from health providers (efectores)            |
| `auditoria`            | Auditing & approval of requests/quotations            |
| `inventory`/`deposito` | Inventory & warehouse management                      |
| `materialdelivery`     | Delivery of medicines/materials                       |
| `shared/rag`           | AI auditor (retrieval-augmented generation)           |

Core flow: **medical request → competitive supplier quotations → human/AI audit
→ approval → delivery → inventory tracking.**

Ver el detalle real de este flujo (as-is) en: [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario).

---

## 2. Direct Analogs — Healthcare Procurement & Supply Chain

### Enterprise / established players

- **GHX (Global Healthcare Exchange)** — Closest large analog. B2B exchange
  connecting providers and suppliers: ordering, catalogs, invoicing, contract
  management. *Verified (2026):* ~26 years in market, positioning itself as an
  **AI-powered supply chain orchestration platform** — launched "ResiliencyAI"
  (2025) and a broader orchestration platform (2026) for sensing/responding to
  supply disruptions, backorders, and smart substitutions. Covers
  purchase-to-pay and order-to-cash. SSC's `efector ↔ proveedor ↔ cotización ↔
  orden` flow is a smaller, more vertically-integrated GHX.
- **Tecsys** — Hospital/health-system supply chain management (TSX: TCS).
  *Verified (2025):* "Elite" healthcare platform + pharmacy inventory management
  (PIMS), point-of-use (POU) logistics, and even hardware like the "ESL+"
  electronic shelf label (launched Jun 2025). Case studies cite multi-million
  drug-waste reductions. Maps directly to SSC's `deposito` + `inventory`
  modules.
- **Jump Technologies / Procurement Partners (GHX)** — Requisition-to-order
  procurement, supply-closet-level inventory.
- **Vizient / Premier** — Group purchasing organizations (GPOs) with software
  arms for contract pricing and spend management.
- **Oracle Health (Cerner) + SAP Ariba for Healthcare** — ERP-grade procurement
  with healthcare modules.

### Pharma / medicine-supplier specific

- **TraceLink** — Pharma supply chain + serialization / track-and-trace.
  *Verified (2025–26):* industry-leading "supply chain network digitalization
  platform" connecting manufacturers, CMOs and downstream partners. Handles
  serialization (generation, labeling, aggregation, decommissioning), DSCSA
  (US) compliance, and emerging global mandates (e.g., Egypt traceability with
  2026 deadlines). Offers a mobile "Smart Inventory Tracker" for serialized
  warehouse ops. Compliance-heavy; relevant if SSC ever touches controlled
  medicines or cross-border distribution.
- **McKesson / Cencora (AmerisourceBergen) / Cardinal Health** — Distributors
  with ordering portals resembling SSC's supplier/quotation flow.

---

## 3. The Quotation / Auditing Angle — SSC's Differentiator

The less-common part of SSC is the **auditor role + quotation auditing
workflow** (`auditoria` + `cotizaciones`, plus the AI auditor via `shared/rag`).

Most large platforms do **catalog-based fixed-price ordering**. A **competitive
quotation + human/AI audit + approval** flow is more typical of:

- **Public / social health systems and insurers** (obras sociales, government
  health programs) where every medicine/material request must be justified,
  quoted by multiple suppliers, and audited before approval. This is strongly a
  Latin American / public-health model.
- **Medical auditing software** — systems used by obras sociales, prepagas, and
  provincial health ministries.

### Regional competitors & relevant systems (LatAm / Argentina)

*Verified (2026):*

- **Sistema Nacional de Trazabilidad de Medicamentos (ANMAT)** — Argentina's
  **mandatory** national drug traceability system (ANMAT Disposición 3683/2011
  and successors; IFAs per Disp. 10564/2016). Establishments identify via
  **CUFE** code; data is reported by WebService or manual upload. Also a
  separate traceability regime for **productos médicos** (medical devices/
  implants). **This is a hard regulatory requirement, not a competitor** — any
  SSC module touching medicine dispensing must integrate with it. Ver tratamiento regulatorio en [Seguridad y Compliance](Seguridad-y-Compliance).
- **Verifarma** — Argentine company building integral tech for life sciences /
  health: **Track & Trace** serialization, a validated pharma **ERP** (SAP-
  based), and an **eQMS** quality-management module with full process
  traceability and audit support. The closest *local* commercial analog on the
  compliance/traceability + quality side.
- **GNU Health** — Free/libre Hospital Information System (HMIS/EMR/HIS/LIMS)
  with **stock management**, pharmacy and billing modules. Used in public-health
  contexts and studied locally for ANMAT traceability integration. Relevant as
  an **open-source alternative/baseline** and a reference implementation.
- **Internal systems** at obras sociales and prepagas (OSDE, Swiss Medical,
  **PAMI** — which operates ANMAT-linked traceability portals). PAMI is the
  largest social-health payer in Argentina and a key reference for the
  auditing/authorization workflow SSC targets.
- Local health-IT vendors doing *gestión de autorizaciones y auditoría médica*
  and *gestión de prestadores/proveedores*.

---

## 4. Where SSC's Architecture Stands Out

Honest technical assessment (based on reading `ssc-api-go`):

- Most incumbents run on **old, monolithic, often on-prem** stacks.
- SSC uses a **clean Go backend with DDD**, an **outbox pattern** for reliable
  event publishing, **RBAC**, and an **AI auditor (RAG)** — genuinely modern.
- The big players (GHX, Oracle, SAP) are slow and expensive; regional players
  are often technically dated.

**Realistic competitive edge:** not out-building GHX, but being a **modern,
cloud-native, workflow-specific** platform for a market (LatAm public/social
health procurement + auditing) that the giants underserve.

---

## 5. What to Study (Domain Learning)

1. **GHX** and **Tecsys** — the "mature" feature set SSC implicitly competes
   with (catalogs, contracts, inventory, EDI). Note both are now pushing
   **AI-powered** supply chain orchestration — a signal SSC's AI auditor is
   on-trend.
2. **TraceLink** and **Verifarma** — how serious supply-chain
   compliance/traceability is modeled (relevant if SSC ever touches controlled
   medicines). Verifarma is the local (Argentine) reference.
3. **GNU Health** (open source) — read its stock-management and pharmacy modules
   as a free reference implementation of health inventory/dispensing.
4. **Local regulation (mandatory):**
   - **ANMAT** Sistema Nacional de Trazabilidad de Medicamentos (Disp.
     3683/2011; IFAs per Disp. 10564/2016; CUFE establishment codes)
   - Separate **trazabilidad de productos médicos** regime for implants/devices
   - How *auditoría médica* works at obras sociales / PAMI
   > Domain knowledge here *is* the moat — more than the code.

---

## 6. Open Questions

1. Confirm the target market: **Argentina / LatAm social-health (obras sociales
   / prestadores) procurement and medical auditing**?
2. Scope of regulatory compliance needed at launch (traceability, audit logs,
   data protection — LGPD/GDPR/local).
3. Verify competitor specifics (funding, recent products) via live market
   research before using for strategy.

> Nota: estas preguntas abiertas son del documento original de research y se preservan como contexto histórico. El alcance de compliance de esta fase as-is se resolvió parcialmente en [Seguridad y Compliance](Seguridad-y-Compliance) (ISO/IEC 27001 + ANMAT).

---

## 7. Next Steps (del research original)

- [ ] Validate target market & regulatory scope
- [ ] Run live competitive research to confirm/refresh this document
- [ ] Decide positioning: vertical workflow platform vs. broad procurement suite
- [ ] Map SSC feature gaps against GHX / Tecsys baseline

---

## 8. References (verified 2026-10-13)

- GHX — platform & AI orchestration:
  <https://www.ghx.com/platform/>,
  <https://www.ghx.com/news-releases/2025/ghx-deploys-new-wave-of-ai-capabilities-to-advance-the-healthcare-supply-chain/>,
  <https://www.ghx.com/news-releases/2026/ghx-launches-orchestration-platform-to-help-healthcare-supply-chain-leaders-sense-decide-and-act-faster/>
- Tecsys — healthcare supply chain / pharmacy inventory:
  <https://www.tecsys.com/industries/healthcare-overview>,
  <https://www.tecsys.com/blog/press-release/tecsys-introduces-esl-an-interactive-shelf-labeling-solution-for-hospital-inventory-management>
- TraceLink — serialization & track-and-trace:
  <https://www.tracelink.com/products/product-orchestration/serialization>,
  <https://www.tracelink.com/knowledge/prepare-egypt-pharmaceutical-traceability-compliance>
- ANMAT — Sistema Nacional de Trazabilidad de Medicamentos:
  <https://www.anmat.gob.ar/trazabilidad/acerca_de.asp>,
  <http://anmat.servicios.pami.org.ar/> (medicamentos),
  <http://productosmedicos.servicios.pami.org.ar/medico.html> (productos médicos)
- Verifarma — Track & Trace / ERP / eQMS:
  <https://verifarma.com/>, <https://www.verifarma.com/track-trace>
- GNU Health — open-source HMIS/stock:
  <https://docs.gnuhealth.org/his/>,
  <https://docs.gnuhealth.org/his/userguide/modules/stockmanagement.html>
