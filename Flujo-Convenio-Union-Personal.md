---
title: "Flujo: Convenio Unión Personal - Alto Costo"
audience: flow
status: as-is
landing: context
systems: [siscon2_prod]
last_verified: 2026-10-21
known_drift: []
---

# Flujo: Convenio Unión Personal - Alto Costo

> 🚀 **Mejora propuesta (to-be):** ver [Motor de convenios generalizado](Mejoras-de-Flujos#3-motor-de-convenios-generalizado) en Mejoras de Flujos.

> 📄 Esta página define, además del flujo, la **plantilla estándar** que se reutiliza en los demás flujos de negocio de esta wiki ([Medicamentos Crónicos](Flujo-Medicamentos-Cronicos), [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales), [Provisión de Prótesis](Flujo-Provision-Protesis), [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones), [Entrega e Inventario](Flujo-Entrega-Inventario)).

## Contexto

Convenio entre **Global Médica/APOS La Rioja** (vía [siscon2_prod](Sistema-siscon2-prod)) y **Unión Personal** (otra obra social), para la provisión de **medicamentos de alto costo** a afiliados. El afiliado pertenece administrativamente a una obra social, pero las farmacias/efectores necesitan validar y autorizar la prestación contra el sistema de Unión Personal antes de entregar el medicamento.

La integración es vía **SOAP, protocolo CA_V20**, con tres operaciones de negocio: ELG, AP y ATR.

## Actores

| Actor | Rol en este flujo |
|---|---|
| **Afiliado** | Persona que recibe el medicamento. Se autocrea en el sistema local (`afiliados_convenio_up`) a partir de la primera consulta ELG exitosa. |
| **Farmacia / Efector** | Consulta consumos pendientes del afiliado, ejecuta ELG y AP, y finalmente entrega el medicamento. |
| **Unión Personal (sistema externo)** | Resuelve las transacciones SOAP (ELG, AP, ATR) y es la autoridad de elegibilidad/autorización. |
| **SISCON / Global Médica (administrador)** | Opera el sistema (`siscon2_prod`), gestiona anulaciones, auditoría y configuración del ambiente SOAP (test/producción). |

> Nota de terminología: en este flujo se usa "farmacia" como el actor operativo, equivalente conceptual al rol "Efector/Prestador" documentado en [Roles y Actores](Roles-y-Actores#efector--prestador).

## Pasos del proceso (end-to-end)

El flujo correcto (según `FLUJO_CONVENIO_UP_REESTRUCTURADO.md`) tiene 4 pasos — reemplaza a un flujo anterior más corto y problemático que saltaba directo de "consumo generado" a "aprobar".

### 1. Consultar Consumos UP
La farmacia busca por número de afiliado y revisa los consumos pendientes disponibles (medicamento, cantidad, importe), con filtros por fecha, tipo de prestación y estado.

### 2. Consultar Elegibilidad (ELG)
La farmacia ejecuta la transacción **ELG** contra Unión Personal para validar que el afiliado y la prestación son elegibles.
- Si el afiliado no existe localmente, se **autocrea** en `afiliados_convenio_up` a partir de los datos devueltos por el SOAP.
- Resultado `elegibilidad_ok` → avanza al paso 3.
- Resultado `elegibilidad_no` → el sistema muestra el motivo del rechazo; el proceso no continúa.

### 3. Aprobación (AP)
Con elegibilidad confirmada, la farmacia ejecuta la transacción **AP** (Autorizar Prestación).
- Devuelve un número de autorización (**IDAUT**) y los importes autorizados por prestación.
- Resultado `aprobado` → avanza al paso 4.
- Resultado `rechazado` → fin del proceso.

### 4. Validación de Entrega
La farmacia confirma la entrega física del medicamento al afiliado: registra fecha, hora, usuario y farmacia que entrega.
- Se persiste en la tabla `up_validaciones_entrega`, vinculada al consumo original — este registro es la base de la auditoría del proceso.
- Resultado final: `entregado`.

### Camino alternativo: Anulación (ATR)
En cualquier punto posterior a una transacción exitosa, SISCON/el administrador puede ejecutar **ATR** (anulación) para revertir una transacción previamente autorizada, indicando motivo.

## Estados del consumo

```text
pendiente → elegibilidad_ok → aprobado → entregado
         ↘ elegibilidad_no (fin)
                        ↘ rechazado (fin)
(en cualquier estado posterior a una transacción exitosa) → anulado
```

## Sistemas involucrados

- [siscon2_prod](Sistema-siscon2-prod) — orquesta el flujo, UI de farmacia/administrador, persistencia local.
- Unión Personal (sistema externo, fuera del alcance de código de esta wiki) — resuelve ELG/AP/ATR vía SOAP.

## Datos sensibles que circula este flujo

Código y nombre de afiliado, plan/obra social, medicamento prescrito y cantidad, importes autorizados. Ver tratamiento en [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- El flujo de 4 pasos documentado aquí es una **propuesta de reestructuración** (fechada 4-nov-2025) sobre un flujo anterior más corto y "problemático". No se confirmó en este research si la reestructuración está desplegada en producción o seguía en fase de propuesta — a verificar con el equipo si se necesita precisión operativa.
- Fuera de alcance de esta fase: cualquier automatización de la decisión de elegibilidad/aprobación vía motor de reglas o IA (ver nota en Home).

---

## Plantilla de página de flujo (referencia para Tasks 5 y 6)

Toda página de flujo en esta wiki sigue esta estructura:

1. **Contexto** — qué resuelve el flujo y por qué existe.
2. **Actores** — tabla de quién participa y su rol específico en este flujo (con nota de alias terminológico si aplica).
3. **Pasos del proceso** — numerados, end-to-end, cada uno con su resultado/estado posible.
4. **Estados** — diagrama simple del ciclo de vida de la entidad principal del flujo.
5. **Sistemas involucrados** — qué repos/sistemas de esta wiki implementan cada parte.
6. **Datos sensibles que circulan** — enlace a Seguridad y Compliance.
7. **Notas / pendientes conocidos** — gaps o ambigüedades del as-is, sin proponer solución de diseño.
