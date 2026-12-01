---
title: "Flujo: Provisión de Prótesis"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-10-21
known_drift:
  - "Says pre-demo is not in main yet; feature/pre-demo is already merged into main in ssc-api-go and ssc-frontend."
---

# Flujo: Provisión de Prótesis

> **Novedades en `feature/pre-demo` (2026-11-01, todavía no en `main`):** Wizard de 3 pasos para el médico (también lo usa el admin), vista rápida para el proveedor y **cierre documental** con remito, acta de aceptación y certificado de implante. Ver [Cierre documental](Pre-Demo-Novedades#cierre-documental-de-entregas) y [Flujos por rol](Pre-Demo-Novedades#flujos-por-rol).

> 🚀 **Mejora propuesta (to-be):** ver [Prótesis / OPME](Mejoras-de-Flujos#4-prótesis--opme-módulo-nuevo) en Mejoras de Flujos.

## Contexto

A diferencia de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) e [Institucionales](Flujo-Medicamentos-Institucionales), **no existe en [ssc-api-go](Sistema-ssc-api-go) ni en [ssc-frontend](Sistema-ssc-frontend) un módulo de dominio dedicado y nombrado explícitamente "prótesis"**. La provisión de prótesis/ortopedia se maneja hoy con el mismo mecanismo genérico que cualquier otro ítem no-medicamento: a través del campo `itemType = "equipment"` dentro de una `MedicalOrder` (si está atada a un afiliado puntual) o un `EffectorRequest` (si es un pedido institucional), seguido del mismo flujo de cotización, auditoría y entrega que cualquier otro material.

Esto contrasta con [siscon2_prod](Sistema-siscon2-prod), cuyo propio nombre de sistema es **"Gerenciadora Ortopédica"** — es decir, en el sistema histórico la gestión de prótesis/ortopedia era un caso de uso central y nombrado, mientras que en la plataforma vigente quedó generalizado dentro de "equipment"/"material delivery" sin un módulo propio.

## Actores

Mismos actores que [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) (si la prótesis es para un afiliado puntual, vía orden médica) o [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) (si es un pedido de la institución): Médico/Efector solicitante, Afiliado/paciente, Auditor, Proveedor, y los roles de [Entrega e Inventario](Flujo-Entrega-Inventario) para la recepción y entrega física.

## Pasos del proceso

Idénticos a los de orden médica o pedido institucional, con la particularidad de que el ítem se clasifica como `equipment` en lugar de `medication`:

1. **Solicitud**: se crea la orden médica o pedido institucional con el ítem de tipo `equipment` (prótesis), incluyendo marca y presentación si aplica.
2. **Autorización**: igual que en los flujos de medicamentos — aprobación total/parcial o rechazo.
3. **Cotización**: el proveedor cotiza el ítem — ver [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones). Las prótesis suelen tener mayor variabilidad de costo y condición del ítem (nuevo/reacondicionado/usado) que un medicamento, lo cual sí está modelado explícitamente en el módulo de entrega (`item_condition`).
4. **Entrega**: ver [Entrega e Inventario](Flujo-Entrega-Inventario). La recepción de materiales está restringida a perfiles administrativos con inventario (regla general del sistema, no específica de prótesis).

## Estados

Mismos estados que el flujo contenedor (orden médica o pedido institucional) — no hay un ciclo de vida propio para "prótesis" como entidad.

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — sin módulo propio; usa `medicalorders`/`effectorrequests` (campo `itemType = equipment`) + `materialdelivery` (con `item_condition`: `GOOD`/reacondicionado/usado, visible en `MATERIAL_DELIVERY_DEMO.md` de `ssc-frontend`).
- [siscon2_prod](Sistema-siscon2-prod) — históricamente el sistema completo ("Gerenciadora Ortopédica") estaba orientado a este caso de uso, aunque no se investigó en profundidad su módulo de ortopedia específico en esta fase (fuera del foco acordado de "convenio de alto costo").

## Datos sensibles que circulan

Los mismos que el flujo contenedor (datos de afiliado o de institución) más: marca/modelo de la prótesis, condición del ítem al momento de entrega. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- **Gap de modelado identificado**: la ausencia de un módulo o categoría explícita de "prótesis" en la plataforma vigente es una observación relevante para la fase de diseño de la nueva plataforma — hoy depende de que el usuario elija correctamente `itemType = equipment` y de la clasificación libre en `category`/`description`, sin campos estructurados propios (ej. lateralidad, tipo de prótesis, garantía).
- No se exploró en este research si `siscon2_prod` tiene un módulo de ortopedia/prótesis más estructurado que el de `ssc-api-go` — queda como posible profundización futura si se requiere para el diseño to-be.
- Fuera de alcance de esta fase: diseño de un modelo de datos dedicado a prótesis.
