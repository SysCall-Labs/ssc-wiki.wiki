---
title: "Flujo: Provisión de Prótesis"
audience: flow
status: as-is
landing: source
systems: [ssc-api-go, ssc-frontend]
last_verified: 2026-12-01
known_drift: []
---

# Flujo: Provisión de Prótesis

> 🚀 **Mejora propuesta (to-be):** ver [Prótesis / OPME](Mejoras-de-Flujos#4-prótesis--opme-módulo-nuevo) en Mejoras de Flujos.

## Contexto

A diferencia de [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) e [Institucionales](Flujo-Medicamentos-Institucionales), **no existe en [ssc-api-go](Sistema-ssc-api-go) ni en [ssc-frontend](Sistema-ssc-frontend) un módulo de dominio dedicado a "prótesis"**. La provisión de prótesis/ortopedia usa el mismo mecanismo que cualquier otro ítem no-medicamento: el campo `itemType = "equipment"` dentro de una `MedicalOrder` (si está atada a un afiliado puntual) o un `EffectorRequest` (si es un pedido institucional), seguido del mismo flujo de cotización, auditoría y entrega.

Lo que sí cambió es que la prótesis ya es **visible como tal** en las pantallas:
- En el wizard del médico el tipo de provisión **Prótesis** es la primera opción (internamente `equipment`).
- El catálogo **Vademécum y prótesis** (`/catalogo`, módulo `catalog.vademecum`) incluye las prótesis/OPME del catálogo maestro, agrupadas por especialidad. Con permiso `MANAGE_TENANT_CATALOG`, la obra social puede crear, editar y archivar **prótesis propias**.
- El proveedor ve el ítem como *Prótesis / implante* en la vista rápida, y existe el tipo de proveedor **Ortopedia**.
- La entrega de prótesis tiene su propio **cierre documental** (remito, acta de aceptación y certificado de implante).

Esto contrasta con [siscon2_prod](Sistema-siscon2-prod), cuyo propio nombre de sistema es **"Gerenciadora Ortopédica"** — es decir, en el sistema histórico la gestión de prótesis/ortopedia era un caso de uso central y nombrado, mientras que en la plataforma vigente quedó dentro de "equipment"/"material delivery" sin un módulo propio.

## Actores

Mismos actores que [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos) (si la prótesis es para un afiliado puntual, vía orden médica) o [Medicamentos Institucionales](Flujo-Medicamentos-Institucionales) (si es un pedido de la institución): Médico/Efector solicitante, Afiliado/paciente, Auditor, Proveedor (típicamente una ortopedia), Administrador, y los roles de [Entrega e Inventario](Flujo-Entrega-Inventario) para la recepción y el cierre.

## Pasos del proceso

Los mismos que la orden médica o el pedido institucional, con el ítem clasificado como `equipment`:

1. **Solicitud**: el médico (o el admin, con el mismo wizard) elige *Prótesis* en **Qué necesita** y busca en el depósito de la obra social; puede consultar *Vademécum y prótesis*. Adjunta la orden en papel como foto o PDF. En "Revisar y enviar" ve el chequeo de cobertura. Ver [Medicamentos Crónicos](Flujo-Medicamentos-Cronicos#1-creación-de-la-orden-médica).
2. **Autorización**: el auditor decide por ítem (aprobar, parcial o rechazar) o devuelve con observación, con reglas de cobertura y dictamen de IA opcional.
3. **Cotización y adjudicación**: los proveedores cotizan desde *Oportunidades*; el auditor compara las ofertas (precio, plazo, reputación del proveedor) y adjudica — ver [Auditoría de Cotizaciones](Flujo-Auditoria-Cotizaciones). Las prótesis suelen tener mayor variabilidad de costo y marca que un medicamento.
4. **Entrega y cierre documental**: ver [Entrega e Inventario](Flujo-Entrega-Inventario). Para ítems `equipment` el proveedor adjunta **remito** y **acta de aceptación** antes de que la obra social registre la recepción. El **certificado de implante** es posquirúrgico, se adjunta después de `DELIVERED` y es **opcional**: no bloquea el cierre. La recepción la registra un perfil habilitado de la obra social, nunca el proveedor, y el responsable cierra el circuito (`CLOSED`).

## Estados

Mismos estados que el flujo contenedor (orden médica o pedido institucional) y que la entrega — no hay un ciclo de vida propio para "prótesis" como entidad.

## Sistemas involucrados

- [ssc-api-go](Sistema-ssc-api-go) — sin módulo propio; usa `medicalorders`/`effectorrequests` (campo `itemType = equipment`) + `materialdelivery` (con `item_condition` y el cierre documental, que lista el certificado de implante como documento opcional para ítems `equipment`) + catálogo maestro.
- [ssc-frontend](Sistema-ssc-frontend) — wizard de orden médica, `/catalogo`, Oportunidades del proveedor y detalle de entrega (`/material-delivery/:id`).
- [siscon2_prod](Sistema-siscon2-prod) — históricamente el sistema completo ("Gerenciadora Ortopédica") estaba orientado a este caso de uso, aunque no se investigó en profundidad su módulo de ortopedia específico en esta fase (fuera del foco acordado de "convenio de alto costo").

## Datos sensibles que circulan

Los mismos que el flujo contenedor (datos de afiliado o de institución) más: marca/modelo de la prótesis, condición del ítem al momento de entrega y el certificado de implante. Ver [Seguridad y Compliance](Seguridad-y-Compliance).

## Notas / pendientes conocidos (as-is)

- **Gap de modelado**: sigue sin haber un modelo de datos propio de prótesis. Hoy depende de que el ítem se cargue como `equipment` y de la clasificación libre en `category`/`description`, sin campos estructurados propios (ej. lateralidad, tipo de prótesis, garantía). El tipo *Prótesis* del wizard y las prótesis del catálogo mejoran la carga, pero no agregan esos campos.
- No se exploró en este research si `siscon2_prod` tiene un módulo de ortopedia/prótesis más estructurado que el de `ssc-api-go` — queda como posible profundización futura si se requiere para el diseño to-be.
- Fuera de alcance de esta fase: diseño de un modelo de datos dedicado a prótesis.
