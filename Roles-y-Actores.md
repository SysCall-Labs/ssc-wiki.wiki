---
title: "Roles y Actores"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
  - "Missing role Empleado and the APOS/IOSEP roles (branch demo/iosep)."
  - "Lists role Afiliado, which ssc-api-go has no role for."
---

# Roles y Actores

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Flujos simplificados para el médico, el auditor, el proveedor y el admin (este último con selector de obra social y panel de módulos). Ver [Flujos por rol](Pre-Demo-Novedades#flujos-por-rol).

Anexo de referencia: qué puede hacer cada actor del sistema y en qué flujos de negocio participa. El detalle operativo de cada acción vive en la página del flujo correspondiente — esta página no lo repite, solo enlaza.

> Nota general de terminología: el código de `ssc-api-go`/`ssc-frontend` usa consistentemente **"Efector"** en el dominio de pedidos institucionales. En el lenguaje de negocio y en `siscon2_prod` también aparece **"Prestador"** y "farmacia" como sinónimos operativos del mismo rol. Esta wiki adopta **"Efector"** como término canónico y usa "Prestador"/"farmacia" solo como alias contextual cuando el flujo histórico lo nombra así.

---

## Médico

Genera órdenes médicas para afiliados: diagnóstico, justificación médica, plan de tratamiento, ítems solicitados (medicamento, equipo o insumo).

- [Medicamentos Crónicos → Paso 1: Creación de la orden médica](Flujo-Medicamentos-Cronicos#1-creación-de-la-orden-médica)
- [Provisión de Prótesis → Pasos del proceso](Flujo-Provision-Protesis#pasos-del-proceso) (cuando la prótesis se solicita vía orden médica)

**Interfaz:** `ssc-frontend`, ruta `/medico/solicitudes`.

---

## Afiliado / Paciente

Beneficiario de una orden médica o de un consumo bajo convenio entre obras sociales. No opera el sistema directamente en los flujos documentados (salvo portal de perfil propio); es el sujeto de los datos clínicos y de entrega.

- [Medicamentos Crónicos → Actores](Flujo-Medicamentos-Cronicos#actores)
- [Convenio Unión Personal → Actores](Flujo-Convenio-Union-Personal#actores) (autocreación de afiliado vía ELG)
- [Entrega e Inventario → Actores](Flujo-Entrega-Inventario#actores) (destinatario final)

**Interfaz:** `ssc-frontend`, ruta `/afiliado/profile`.

---

## Auditor

Revisa y decide sobre órdenes médicas, pedidos institucionales y cotizaciones. Puede usar el AI Auditor como apoyo a la decisión, pero la decisión final es siempre humana en el estado as-is.

- [Medicamentos Crónicos → Paso 2: Autorización](Flujo-Medicamentos-Cronicos#2-autorización-total-parcial-o-rechazo)
- [Medicamentos Institucionales → Paso 2: Revisión](Flujo-Medicamentos-Institucionales#2-revisión)
- [Auditoría de Cotizaciones → Pasos 2 y 3](Flujo-Auditoria-Cotizaciones#2-auditoría--manual)

**Interfaz:** `ssc-frontend`, ruta `/auditor/requests`.

---

## Proveedor

Cotiza ítems de órdenes médicas y pedidos institucionales aprobados; despacha material una vez aprobada la cotización.

- [Auditoría de Cotizaciones → Paso 1: Cotización del proveedor](Flujo-Auditoria-Cotizaciones#1-cotización-del-proveedor)
- [Entrega e Inventario → Paso 2: Programación y tránsito](Flujo-Entrega-Inventario#2-programación-y-tránsito)

**Interfaz:** `ssc-frontend`, ruta `/proveedor/quotations`.

---

## Efector / Prestador

Institución (hospital, clínica) que genera pedidos institucionales para su propio stock o un conjunto de beneficiarios, y que en el flujo UP opera como la farmacia que consulta elegibilidad y entrega el medicamento al afiliado.

- [Medicamentos Institucionales → Paso 1: Creación del pedido institucional](Flujo-Medicamentos-Institucionales#1-creación-del-pedido-institucional)
- [Convenio Unión Personal → Actores](Flujo-Convenio-Union-Personal#actores) (como "farmacia")

**Interfaz:** `ssc-frontend`, ruta `/efector/requests` (la inconsistencia `/effector` vs `/efector` se corrigió en 2026-10).

---

## Administrador

Rol transversal con acceso completo a todos los módulos: gestión de usuarios, configuración, estadísticas, y las mismas capacidades de Auditor donde aplica. Único rol habilitado para confirmar la **recepción de materiales** en inventario.

- [Entrega e Inventario → Reglas de inventario](Flujo-Entrega-Inventario#reglas-de-inventario) (recepción solo-admin)
- Acceso completo a los 6 flujos de negocio.

**Interfaz:** `ssc-frontend`, ruta `/admin/dashboard`.

---

## Obra Social (origen del convenio)

En el flujo UP, la obra social de origen del afiliado no opera directamente el sistema de convenio (eso lo hace la farmacia/efector), pero es la parte administrativa del acuerdo con Unión Personal.

- [Convenio Unión Personal → Contexto](Flujo-Convenio-Union-Personal#contexto)

No tiene interfaz directa documentada en `ssc-frontend` — su gestión ocurre a nivel de configuración y convenio en [siscon2_prod](Sistema-siscon2-prod).
