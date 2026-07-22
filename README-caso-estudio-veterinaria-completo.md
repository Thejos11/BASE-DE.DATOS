# Diagrama ER — Sistema de Gestión Clínica Veterinaria "PetCare"

Diagrama Entidad-Relación (notación de Chen) del caso de estudio de la
clínica veterinaria, construido en **draw.io / diagrams.net**, en un único
lienzo con tema oscuro.

📄 Archivo: `caso-estudio-veterinaria-completo.drawio`

## Cómo abrirlo

1. Ve a [app.diagrams.net](https://app.diagrams.net) (o abre la app de escritorio).
2. **Archivo → Abrir...** y selecciona `caso-estudio-veterinaria-completo.drawio`.
3. Todo el diagrama está en una sola pestaña, editable libremente (puedes
   arrastrar cualquier óvalo, rombo o rectángulo).

## Notación / cómo leerlo

| Forma | Significa | Estilo |
|---|---|---|
| 🟦 Rectángulo | Entidad (futura tabla) | Fondo azul oscuro, texto blanco |
| 🟤 Óvalo | Atributo (futura columna) | Fondo marrón/oliva, texto dorado |
| 🔵 Óvalo subrayado en celeste | Atributo clave primaria (PK) | Texto celeste subrayado |
| 🟢 Rombo | Relación entre entidades | Fondo verde oscuro, texto blanco |
| Línea con "1", "N" o "M" | Cardinalidad de la relación en ese extremo | Línea gris |

## Entidades incluidas (13)

Dueño, Mascota, Veterinario, Cita, HistorialClinico, Vacuna,
AplicacionVacuna, Proveedor, Compra, Producto, Factura, DetalleFactura,
Hospitalizacion.

## Relaciones y cardinalidad

| Relación | Entidades | Cardinalidad |
|---|---|---|
| tiene | Dueño – Mascota | 1:N |
| atiende | Veterinario – Cita | 1:N |
| agenda | Mascota – Cita | 1:N |
| posee | Mascota – HistorialClinico | 1:N |
| recibe | Mascota – AplicacionVacuna | 1:N |
| de | AplicacionVacuna – Vacuna | N:1 |
| realiza | Proveedor – Compra | 1:N |
| incluye | Compra – Producto | N:M (directa, sin tabla intermedia) |
| genera | Dueño – Factura | 1:N |
| detalla | Factura – DetalleFactura | 1:N |
| incluye | DetalleFactura – Producto | N:1 |
| tiene | Mascota – Hospitalizacion | 1:N |

> `AplicacionVacuna` y `DetalleFactura` son las tablas que resuelven las
> relaciones muchos-a-muchos entre Mascota↔Vacuna y Factura↔Producto.
> La relación Compra↔Producto se dejó como N:M directa (rombo con "N" y "M"
> en cada extremo), igual que el ejemplo de referencia.

## De este diagrama a la base de datos

1. Cada **rectángulo** → una tabla SQL.
2. Cada **óvalo** → una columna de esa tabla.
3. El óvalo **subrayado en celeste** → `PRIMARY KEY`.
4. Cada relación **1:N** → `FOREIGN KEY` en la tabla del lado "N".
5. Cada relación **N:M** → tabla puente con dos `FOREIGN KEY` (una por cada entidad relacionada).

## Ajustes de layout

Las posiciones se generaron de forma automática/manual para que no se
superpongan las formas, pero al ser un diagrama grande es normal que quieras
mover algún óvalo o rombo para despejar cruces de líneas. En draw.io eso se
hace con clic y arrastre, sin romper ninguna conexión.
