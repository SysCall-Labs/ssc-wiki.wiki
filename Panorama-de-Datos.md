# Panorama de Datos

Resumen conceptual (no exhaustivo) de las bases de datos MySQL locales relacionadas con el ecosistema SSC: `siscon`, `drogueria` y `zafiro`.

## Estado de esta página

⚠️ **No se pudo completar el relevamiento.** Se intentó la conexión a MySQL local (`127.0.0.1`, usuario `axelcrkv`) usando un archivo de credenciales temporal (`--defaults-extra-file`, nunca en línea de comando) para listar bases y tablas a nivel conceptual. La conexión fue rechazada por el servidor:

```
ERROR 1045 (28000): Access denied for user 'axelcrkv'@'localhost' (using password: YES)
```

Se probó también sin especificar host (conexión por socket local) con el mismo resultado. No se insistió con más variantes para evitar un posible bloqueo de cuenta por intentos fallidos repetidos.

## Qué se sabe de cada base (por nombre e inferencia del dominio, sin acceso a esquema real)

- **`siscon`** — base asociada al ecosistema SISCON / [siscon2_prod](Sistema-siscon2-prod) (Gerenciadora Ortopédica, Global Médica + APOS La Rioja). Por el dominio del sistema, se infiere que contiene entidades equivalentes a las documentadas en el código: afiliados, convenios, cotizaciones, autorizaciones, y las tablas específicas del módulo UP (`afiliados_convenio_up`, `up_consumos`, `up_solicitudes`, `up_solicitud_items`, `up_transacciones_soap`, `up_validaciones_entrega`) — ver [Convenio Unión Personal](Flujo-Convenio-Union-Personal).
- **`drogueria`** — base de una droguería (distribuidor mayorista de medicamentos). No se exploró su esquema; conceptualmente debería contener catálogo de productos, stock, y pedidos/facturación hacia farmacias o efectores — dominio adyacente al de [Entrega e Inventario](Flujo-Entrega-Inventario) de `ssc-api-go`, pero en un sistema externo/no integrado documentado en el código revisado.
- **`zafiro`** — base parcial de **Zafiro Farmacias**, software de gestión para droguerías ([zafirofarmacias.com.ar](https://www.zafirofarmacias.com.ar/software-para-droguerias--news--8-99)). Se aclaró explícitamente que solo se dispone de una porción de esta base (el sistema completo es mucho más grande). No se exploró su esquema.

## Cómo completar esta página

Si se recupera acceso a MySQL (credenciales corregidas, permisos de usuario revisados, o acceso vía otra herramienta/cliente), el relevamiento conceptual recomendado es:

```sql
SHOW TABLES FROM siscon;
SHOW TABLES FROM drogueria;
SHOW TABLES FROM zafiro;
```

Y, para las 5–10 tablas que parezcan más centrales por nombre, un `DESCRIBE` rápido — sin necesidad de diccionario de datos exhaustivo, alcanza con identificar entidades principales y relaciones clave (FKs) para contrastarlas contra las entidades ya documentadas en los flujos de negocio de esta wiki.

## Notas / pendientes conocidos (as-is)

- Este es el único entregable de la fase as-is que quedó incompleto por un bloqueo de acceso, no por decisión de alcance.
- Fuera de alcance de esta fase: diccionario de datos exhaustivo (columna por columna) de cualquiera de las 3 bases — explícitamente acordado como innecesario para este research.
