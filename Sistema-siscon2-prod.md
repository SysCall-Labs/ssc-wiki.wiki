---
title: "Sistema: siscon2_prod"
audience: tech
status: historical
landing: none
systems: [siscon2_prod]
last_verified: 2026-10-21
known_drift: []
---

# Sistema: siscon2_prod (histórico)

**Estado:** 🗄️ Histórico — "Sistema de Gestión y Control - Gerenciadora Ortopédica", desarrollado por Heap LR para **Global Médica** y **APOS La Rioja**. No es predecesor directo de [ssc-api-go](Sistema-ssc-api-go) (son bases de código separadas), pero documenta lógica de negocio real y vigente de convenios entre obras sociales que sigue siendo relevante.

**Repositorio local:** `siscon2_prod/`

## Resumen

Aplicación Laravel grande (~1700 archivos) orientada a la gestión de pedidos de medicamentos y prótesis/ortopedia para afiliados, con módulos de cotización de proveedores, autorizaciones, convenios con obras sociales, y reportería. Usa CRUDBooster como framework de administración (vistas Blade, controladores por convención `AdminXController`).

## Módulo destacado: Convenio Unión Personal (UP)

El módulo más documentado y relevante del repo es la integración con **Unión Personal** (otra obra social), para gestionar el convenio de **medicamentos de alto costo**. Documentado end-to-end en [Flujo Convenio Unión Personal](Flujo-Convenio-Union-Personal).

Resumen técnico:
- Integración **SOAP** (protocolo CA_V20) con 3 operaciones: **ELG** (elegibilidad), **AP** (autorizar prestación), **ATR** (anulación de transacción).
- Autocreación de afiliados: una consulta ELG exitosa crea/actualiza automáticamente el registro en `afiliados_convenio_up`.
- Tablas clave: `afiliados_convenio_up`, `up_consumos`, `up_solicitudes`, `up_solicitud_items`, `up_transacciones_soap`, y (en la versión reestructurada) `up_validaciones_entrega`.
- Ambientes: test y producción, configurables vía `.env` (`UP_AMBIENTE`, endpoints SOAP distintos por ambiente).

## Otros módulos presentes (no documentados en profundidad en esta wiki)

El repo incluye controladores para: cotización de convenios, autorizaciones, anulaciones, bandas de descuento, clínicas, especialidades médicas, patologías, provincias, puntos de retiro, validación de farmacias, reportes (accidentes, artículos, médicos, proveedores, medicamentos). Estos módulos no se detallan en esta wiki por estar fuera del foco de "convenio de alto costo" acordado para esta fase; quedan como superficie conocida para una futura exploración si se requiere.

## Relación con otros sistemas

- Dominio de negocio superpuesto (no código compartido) con [ssc-api-go](Sistema-ssc-api-go) / [ssc-api](Sistema-ssc-api): ambos gestionan pedidos de medicamentos, auditoría y convenios con obras sociales, pero son implementaciones independientes para clientes/contextos distintos (SISCON + Ministerio de Salud vs. Global Médica + APOS La Rioja).
- El caso de uso de "convenio entre obras sociales para alto costo" (UP) es el flujo de negocio más transferible conceptualmente hacia la plataforma unificada que se diseñará en la fase siguiente.

## Flujos de negocio que implementa

- [Convenio Unión Personal - Alto Costo](Flujo-Convenio-Union-Personal)
