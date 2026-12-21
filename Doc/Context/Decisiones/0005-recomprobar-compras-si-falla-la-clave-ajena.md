# 0005. Volver a comprobar las tablas de compras si la clave ajena falló

- Fecha: 2026-12-21
- Commits: `cb30f93`
- Estado: sustituida (2026-12-21): el núcleo aplaza la clave ajena desde `2fbed57ac` de facturascripts

## Contexto

`Extension/Table/*.xml` añade a las cuatro tablas de compras la columna `idinmueble180` con clave ajena a
`modelo180_inmuebles`. Al desplegar, esa restricción queda fusionada en `Dinamic/Table`, y el núcleo revisa una tabla
la primera vez que alguien crea su modelo. Si otro plugin anterior en el orden de carga (por ejemplo Proyectos, que
crea `FacturaProveedor` en su `update()`) o una página revisa `facturasprov` antes de que el `update()` de Modelo115
cree la tabla de inmuebles, MariaDB/MySQL rechaza el `ALTER TABLE` con
`errno: 150 "Foreign key constraint is incorrectly formed"`. `DbUpdater` marca la tabla como comprobada aunque falle,
así que la restricción no se vuelve a intentar hasta el siguiente despliegue. Ordenar los `new` dentro de nuestro
`Init::update()` no basta: el fallo ocurre antes.

## Decisión

`Init::update()` llama primero a `recheckPurchaseTables()`: si `modelo180_inmuebles` aún no existe en la base de datos
y alguna tabla de compras ya figura como comprobada, llama a `DbUpdater::rebuild()` para vaciar la lista de tablas
comprobadas. Después crea la tabla de inmuebles y los cuatro modelos de compras, que se revisan de nuevo y añaden la
clave ajena (la columna ya existe si el intento anterior llegó a crearla).

Se descartó quitar la clave ajena y hacer el `SET NULL` a mano en `Inmueble180::delete()`: se perdería la
integridad en la base de datos.

## Consecuencias

- Solo se reconstruye la lista en la primera instalación (o si la tabla de inmuebles se ha borrado); el resto de
  tablas se vuelven a revisar cuando se usen sus modelos, una sola vez.
- Una instalación que ya tenga el error se arregla con cualquier despliegue posterior (activar o actualizar un plugin),
  porque entonces la tabla de inmuebles ya existe.

## Sustituida

El núcleo resolvió el problema en `DbUpdater` (commit `2fbed57ac` de facturascripts): si la tabla a la que apunta una
clave ajena todavía no existe, no la añade, no marca la tabla como comprobada en el fichero y la vuelve a revisar en la
siguiente ejecución, cuando ya existe. Por eso se quitó `recheckPurchaseTables()` de `Init::update()`, que vuelve a
limitarse a crear los modelos en orden de dependencia.
