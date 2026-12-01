---
title: "Roles y Actores"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Roles y Actores

Anexo de referencia: qué puede hacer cada actor del sistema y en qué flujos de negocio participa. El detalle operativo de cada acción vive en la página del flujo correspondiente — esta página no lo repite, solo enlaza.

> 🔄 **Actualizado 2026-12-01** contra `main` de `ssc-frontend` y `ssc-api-go`.

**Roles del sistema** (tabla `roles` de [ssc-api-go](Sistema-ssc-api-go)): Administrador, Auditor, Médico, Proveedor, Efector y Empleado. Cada usuario opera dentro de una **obra social** (tenant): hoy APOS e IOSEP. El admin puede cambiar de obra social con un selector. **Afiliado/Paciente** y **Obra Social** son actores de negocio, no roles del sistema.

> Nota general de terminología: el código de `ssc-api-go`/`ssc-frontend` usa consistentemente **"Efector"** en el dominio de pedidos institucionales. En el lenguaje de negocio y en `siscon2_prod` también aparece **"Prestador"** y "farmacia" como sinónimos operativos del mismo rol. Esta wiki adopta **"Efector"** como término canónico y usa "Prestador"/"farmacia" solo como alias contextual cuando el flujo histórico lo nombra así.

---

## Médico

Genera órdenes médicas para afiliados: diagnóstico, justificación médica, plan de tratamiento, ítems solicitados (medicamento, equipo o insumo).

- [Medicamentos Crónicos → Paso 1: Creación de la orden médica](Flujo-Medicamentos-Cronicos#1-creación-de-la-orden-médica)
- [Provisión de Prótesis → Pasos del proceso](Flujo-Provision-Protesis#pasos-del-proceso) (cuando la prótesis se solicita vía orden médica)

También puede consultar sus pacientes, con historial y buscador, y compartir una orden por WhatsApp, correo o PDF.

**Interfaz:** `ssc-frontend`, inicio en `/medico/ordenes`. Nueva orden en `/medico/ordenes/nueva` (wizard de 3 pasos, con chequeo de cobertura y dictado por voz si la obra social lo habilita) y pacientes en `/medico/pacientes`.

---

## Afiliado / Paciente

Beneficiario de una orden médica o de un consumo bajo convenio entre obras sociales. No opera el sistema: es el sujeto de los datos clínicos y de entrega. No es un rol del backend; el frontend conserva una ruta `/afiliado/profile` sin uso en los flujos.

- [Medicamentos Crónicos → Actores](Flujo-Medicamentos-Cronicos#actores)
- [Convenio Unión Personal → Actores](Flujo-Convenio-Union-Personal#actores) (autocreación de afiliado vía ELG)
- [Entrega e Inventario → Actores](Flujo-Entrega-Inventario#actores) (destinatario final)

---

## Auditor

Revisa y decide sobre órdenes médicas, pedidos institucionales y cotizaciones. Trabaja desde una bandeja con colas por prioridad (incluida una cola de Rechazadas). En cada caso ve el pedido original, las reglas de cobertura y, si la obra social lo habilita, un dictamen de IA con sugerencias por ítem; también compara cotizaciones para adjudicar. La decisión final es siempre humana. Puede consultar la ficha de cada paciente con todas sus solicitudes.

- [Medicamentos Crónicos → Paso 2: Autorización](Flujo-Medicamentos-Cronicos#2-autorización-total-parcial-o-rechazo)
- [Medicamentos Institucionales → Paso 2: Revisión](Flujo-Medicamentos-Institucionales#2-revisión)
- [Auditoría de Cotizaciones → Pasos 2 y 3](Flujo-Auditoria-Cotizaciones#2-auditoría--manual)

**Interfaz:** `ssc-frontend`, inicio en `/auditor/dashboard` (bandeja). Decisión del caso en `/auditor/decisiones/:kind/:id`, pacientes en `/auditor/pacientes`, cotizaciones en `/auditor-services/*`. Su menú no incluye Administración.

---

## Proveedor

Cotiza ítems de órdenes médicas y pedidos institucionales una vez que el auditor los autoriza (antes no los ve). Cotiza con una vista rápida de la solicitud y condiciones comerciales precargadas; despacha el material cuando le adjudican la cotización y carga la documentación de la entrega (remito, acta).

- [Auditoría de Cotizaciones → Paso 1: Cotización del proveedor](Flujo-Auditoria-Cotizaciones#1-cotización-del-proveedor)
- [Entrega e Inventario → Paso 2: Programación y tránsito](Flujo-Entrega-Inventario#2-programación-y-tránsito)

**Interfaz:** `ssc-frontend`, inicio en `/provider-services/available-requests` (Oportunidades), además de mis cotizaciones y cotizaciones auditadas.

---

## Efector / Prestador

Institución (hospital, clínica) que genera pedidos institucionales para su propio stock o un conjunto de beneficiarios, y que en el flujo UP opera como la farmacia que consulta elegibilidad y entrega el medicamento al afiliado.

- [Medicamentos Institucionales → Paso 1: Creación del pedido institucional](Flujo-Medicamentos-Institucionales#1-creación-del-pedido-institucional)
- [Convenio Unión Personal → Actores](Flujo-Convenio-Union-Personal#actores) (como "farmacia")

**Interfaz:** `ssc-frontend`, ruta `/efector/requests` (la inconsistencia `/effector` vs `/efector` se corrigió en 2026-10).

---

## Administrador

Rol transversal con acceso completo: gestión de usuarios y catálogos, configuración por obra social (reglas de cobertura y módulos habilitados), estadísticas, y las mismas capacidades de Auditor donde aplica. Puede cargar órdenes con el mismo wizard del médico. Sigue cada orden en su circuito completo y hace el **cierre administrativo** de las entregas. Único rol habilitado para confirmar la **recepción de materiales** en inventario.

- [Entrega e Inventario → Reglas de inventario](Flujo-Entrega-Inventario#reglas-de-inventario) (recepción solo-admin)
- Acceso completo a los 6 flujos de negocio.

**Interfaz:** `ssc-frontend`, inicio en `/admin/dashboard` (qué hacer ahora y colas de prioridad). Menú agrupado por actor (Médicos, Institucional, Proveedores, Inventario), circuito de una orden en `/admin/circuit/ordenes/:id`, reglas de cobertura en `/admin/coverage-rules`, módulos en `/admin/modulos`.

---

## Empleado

Rol del sistema sin permisos asignados. Solo ve su cuenta. No participa en ningún flujo de negocio.

**Interfaz:** `ssc-frontend`, ruta `/account`.

---

## Obra Social (origen del convenio)

En el flujo UP, la obra social de origen del afiliado no opera directamente el sistema de convenio (eso lo hace la farmacia/efector), pero es la parte administrativa del acuerdo con Unión Personal.

- [Convenio Unión Personal → Contexto](Flujo-Convenio-Union-Personal#contexto)

No tiene interfaz directa documentada en `ssc-frontend` — su gestión ocurre a nivel de configuración y convenio en [siscon2_prod](Sistema-siscon2-prod).
