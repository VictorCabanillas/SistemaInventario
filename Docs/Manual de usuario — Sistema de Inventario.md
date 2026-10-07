# Manual de usuario — Sistema de Inventario

Oct 7, 2026

## Introducción

El Sistema de Inventario sirve para saber qué material hay en el almacén, dónde está y en qué proyecto se usa. Funciona desde el navegador, en la pantalla táctil del almacén o en cualquier dispositivo de la red local.

- En los terminales Raspberry con pantalla táctil del almacén: el sistema se abre solo al encenderlos.
- En otro ordenador: escribe `http://<IP-del-host>:80` en el navegador.

No hace falta usuario ni contraseña. Cada movimiento de stock se registra con el nombre del operador que lo hace.

El sistema se organiza en tres niveles: **Proyectos** → **Artículos** → **Detalle del artículo**, donde se hacen las entradas, salidas y traslados.

## Uso en los terminales táctiles

Los terminales Raspberry se manejan con el dedo: un toque equivale a un clic. Hay algunos iconos que con ratón solo aparecen al pasar el puntero por encima, y en la pantalla táctil no se ven:

| Dónde | Iconos ocultos | Qué hacer en la pantalla táctil |
| --- | --- | --- |
| Fila de una ubicación (ficha del artículo) | Mover, editar (lápiz) y borrar (papelera) | Toca a la derecha de la fila, justo después de la cantidad. Los iconos responden aunque no se vean. |
| Miniatura de una imagen | **×** roja para borrarla | Bórrala desde un ordenador con ratón. Tocar la miniatura la abre a pantalla completa. |
| Tarjeta de proyecto (pantalla principal) | Menú **⋮** | Entra en el proyecto y usa el **⋮** de arriba a la derecha, que siempre está visible. |

Otros consejos para la pantalla táctil:

- Al tocar un campo de texto aparece el teclado en pantalla. Ciérralo antes de pulsar el botón de confirmar si lo tapa.
- Para volver atrás usa la flecha **←** de arriba a la izquierda. El terminal no tiene barra del navegador.
- Para retirar o añadir material, basta con los botones grandes de la ficha: **Retirar** (rojo) y **Añadir** (verde).

## Pantalla principal: Proyectos

Al abrir el sistema ves la lista de proyectos. Cada tarjeta muestra el nombre, el número de artículos y, en rojo, cuántos están **bajo mínimo**.

&#91;image: Pantalla principal con la lista de proyectos\]

- **Almacén general** es un proyecto especial: muestra el material de **TODOS** los proyectos y no se puede borrar.
- Arriba aparecen los avisos **Alertas de stock** y **Material dado de baja** cuando hay algo que revisar.
- El buscador superior busca artículos en todos los proyectos a la vez.
- El icono de la luna cambia entre modo claro y oscuro.

**Crear un proyecto**

1. Pulsa el botón azul redondo **+** (abajo a la derecha).
2. Escribe el **Nombre** y, si quieres, una **Descripción**. Elige color e icono.
3. Pulsa **Crear**.

**Editar, exportar o eliminar un proyecto**: pasa el ratón por la tarjeta y pulsa el menú **⋮**. Ahí están **Editar**, **Descargar Excel** y **Eliminar**.

## Artículos de un proyecto

Pulsa un proyecto para ver sus artículos. Cada fila muestra nombre, marca, referencia, categoría, ubicación y cantidad. Los artículos bajo mínimo aparecen en rojo con un triángulo de aviso.

&#91;image: Lista de artículos del Almacén general\]

- **Buscar por nombre o ubicación**: escribe en la barra superior.
- **Filtro** (embudo): filtra por categoría o sala y cambia el orden (alertas primero, más reciente, sin ubicación primero…).
- **Ajuste masivo** (icono de deslizadores): corrige varias cantidades de golpe, por ejemplo tras un recuento de inventario.
- **Menú ⋮**: Editar proyecto, Descargar Excel, Importar Excel y Eliminar proyecto.

**Añadir un artículo nuevo**

1. Pulsa el botón azul **+**.
2. Rellena **Nombre**, **Proyecto** y **Cantidad inicial** (obligatorios).
3. Completa si puedes **Marca**, **Referencia**, **Categoría**, **Unidad**, **Sala** y **Armario / Balda**.
4. Indica un **Stock mínimo** si quieres recibir alertas cuando baje de esa cantidad.
5. Pulsa **Crear artículo**.

&#91;image: Formulario de nuevo artículo\]

Si ya existe un artículo con el mismo nombre, marca y referencia, el sistema no lo duplica: suma la cantidad en esa ubicación o crea una ubicación nueva.

## Detalle del artículo: entradas, salidas y traslados

Pulsa un artículo para abrir su ficha. El número grande es la cantidad total; debajo están las imágenes, las ubicaciones donde se guarda, su información y el historial de movimientos.

&#91;image: Ficha de un artículo\]

| Botón | Para qué sirve |
| --- | --- |
| **Retirar** (rojo) | Sacar material del almacén. |
| **Añadir** (verde) | Meter material: reposición o compra. |
| **⇄** (flechas) | Transferir unidades a otro proyecto. |
| **Imágenes → Añadir** | Subir fotos del artículo. |
| **Información → Editar** | Cambiar nombre, marca, categoría, unidad, stock mínimo o notas. |
| **Papelera** (arriba) | Eliminar el artículo. |

**Retirar o añadir material**

1. Pulsa **Retirar** o **Añadir**.
2. Elige la **ubicación** (al añadir también puedes crear una nueva).
3. Escribe la **Cantidad**.
4. Selecciona tu nombre en **Operador** y, si quieres, un **Motivo**.
5. Confirma con el botón de abajo.

&#91;image: Ventana de retirar stock\]

Si el material está roto, marca **Marcar como dado de baja (material roto)** al retirarlo. Pasará a la lista de **Material dado de baja**, desde donde se puede **Reparar** más tarde.

**Mover a otra ubicación**

Para cambiar material de sitio dentro del mismo proyecto, pasa el ratón por una ubicación y pulsa el icono de mover. Elige la ubicación de destino (o una nueva), la cantidad y el operador, y pulsa **Mover**. El lápiz de esa misma fila edita el nombre de la ubicación y la sala.

&#91;image: Ventana de mover a otra ubicación\]

**Transferir a otro proyecto**

Sirve para pasar unidades de un proyecto a otro, por ejemplo del Almacén general al proyecto que las va a usar. Las unidades no se pierden ni se duplican: salen de un proyecto y entran en el otro.

1. En la ficha del artículo pulsa el botón **⇄**, a la derecha de **Añadir**.
2. En **¿Desde qué ubicación?** elige de dónde salen. Debajo se ve cuántas quedan ahí.
3. Elige el **Proyecto de destino**.
4. Escribe la **Cantidad a transferir**, tu nombre en **Operador** y, si quieres, un **Motivo**.
5. Pulsa **Transferir**.

&#91;image: Ventana de transferir a otro proyecto\]

El botón **⇄** solo aparece si el artículo tiene stock y existe al menos otro proyecto. En la ficha, el apartado **También en otros proyectos** muestra cuántas unidades hay del mismo artículo en cada proyecto.

**Imágenes del artículo**

Las fotos ayudan a reconocer el material sin tener que leer la referencia.

1. En la ficha, apartado **Imágenes**, pulsa **+ Añadir**.
2. Elige una o varias fotos. En un móvil puedes hacer la foto en ese momento.
3. Las imágenes aparecen como miniaturas. Toca una para verla a pantalla completa; toca otra vez o pulsa **×** para cerrarla.
4. Para borrar una imagen, pasa el ratón por la miniatura y pulsa la **×** roja de la esquina.

Cada foto puede pesar hasta 8 MB. El sistema la reduce automáticamente para que no ocupe espacio de más. Las imágenes son del artículo, así que se ven igual en todos los proyectos donde esté.

**Fusionar artículos duplicados**

A veces el mismo material se da de alta dos veces con nombres distintos, por ejemplo “Motor NEMA 17” y “Motor paso a paso NEMA17”. Fusionar junta los dos en una sola ficha.

1. Abre la ficha del artículo que **sobra**.
2. Pulsa el icono de fusionar (flechas que se unen), arriba a la derecha junto a la papelera.
3. Busca por nombre, marca o referencia el artículo que se queda y selecciónalo.
4. Comprueba el aviso amarillo (“Se fusionará X dentro de Y”) y pulsa **Fusionar**.

&#91;image: Ventana de fusionar artículos\]

Todo el stock y las bajas del artículo que sobra pasan al elegido. Si coinciden en una ubicación, las cantidades se suman; si no, se mantienen por separado. El artículo que sobra desaparece. **Esta acción no se puede deshacer**: revisa bien cuál es cada uno antes de confirmar.

Todo queda en el **Historial** al final de la ficha: quién hizo cada movimiento, cuándo y por qué.

## Buscar material y revisar alertas

**Búsqueda global.** En la pantalla principal escribe en **Buscar artículos en todos los proyectos…**. Busca por nombre, marca, referencia, ubicación, categoría o sala. Pulsa un resultado para abrir su ficha; la **×** borra la búsqueda.

&#91;image: Resultados de búsqueda\]

**Alertas de stock.** Pulsa el aviso rojo **Alertas de stock** de la pantalla principal. Verás todos los artículos por debajo de su stock mínimo, en cualquier proyecto, con la cantidad actual y el mínimo. Es la lista de lo que hay que reponer.

&#91;image: Lista de alertas de stock\]

**Material dado de baja.** El aviso ámbar lista el material roto. Desde la ficha del artículo puedes **Reparar** esas unidades para devolverlas al stock.

## Importar y descargar Excel

**Importar artículos desde Excel**

Sirve para dar de alta muchos artículos de una vez, por ejemplo al empezar a usar el sistema. Es más cómodo hacerlo desde un ordenador que desde el terminal táctil.

1. Abre la ventana de importar. Desde **Configuración** (engranaje) → **Importar desde Excel**, cada fila va al proyecto que diga el Excel. Desde el menú **⋮** de un proyecto → **Importar Excel**, las filas sin proyecto van a ese proyecto.
2. Pulsa **Descargar plantilla de ejemplo**. Tiene dos filas de ejemplo y una hoja **Instrucciones**.
3. Rellena la plantilla con una fila por artículo y guárdala como .xlsx.
4. Pulsa **Selecciona un archivo .xlsx**, elige tu archivo y pulsa **Importar**.
5. Revisa el resultado: cuántos artículos se han importado y, si alguna fila ha fallado, el número de fila y el motivo.

&#91;image: Ventana de importar desde Excel\]

| Columna | Obligatoria | Notas |
| --- | --- | --- |
| Proyecto | No | Si el proyecto no existe, se crea. Si se deja vacía, la fila va al proyecto desde el que importas o al Almacén general. |
| Nombre | Sí |  |
| Marca, Referencia | No | Junto con el nombre identifican el artículo. |
| Categoría, Sala | No | Si no existen, se crean. |
| Cantidad | No | Vacía = 0. |
| Unidad | No | Por defecto “ud”. |
| Ubicación | No | Armario o balda. |
| Stock Mínimo | No | Para las alertas. |
| Notas | No |  |

Si un artículo ya existe con el mismo nombre, marca, referencia, ubicación y proyecto, se suma la cantidad en vez de duplicarlo. Si importas dos veces el mismo archivo, las cantidades se sumarán dos veces.

**Descargar el inventario en Excel**

En el menú **⋮** de un proyecto pulsa **Descargar Excel**. El archivo tiene dos hojas:

- **Inventario**: un artículo por fila, con nombre, marca, referencia, categoría, cantidad, unidad, ubicación, stock mínimo, estado y fecha de la última actualización.
- **Historial de movimientos**: fecha, artículo, tipo, cantidad, operador y motivo de cada movimiento.

Es útil para hacer informes, para un recuento en papel o para enviar el inventario a alguien sin acceso al sistema. Cada descarga incluye solo el material de ese proyecto; para tener todo, descarga el Excel de cada proyecto.

## Configuración y consejos

El engranaje de la pantalla principal abre **Configuración**:

- **Copia de seguridad**: **Descargar backup** guarda toda la base de datos en un archivo. **Restaurar backup** la sustituye por la de un archivo anterior.
- **Importar desde Excel**: carga muchos artículos de una vez. Cada fila del Excel indica a qué proyecto va.
- **Categorías**, **Salas / Ubicaciones** y **Operadores**: añade o borra las opciones de los desplegables. Añade aquí a cada persona que vaya a mover material.

&#91;image: Ventana de configuración\]

**Consejos**

- Registra cada movimiento en el momento de hacerlo, con tu nombre. Así el historial es fiable.
- Pon siempre sala y armario/balda. Los artículos sin ubicación aparecen en naranja como **Sin ubicación**.
- Define un stock mínimo en lo que no puede faltar para que salga en **Alertas de stock**.
- Descarga un backup de vez en cuando y guárdalo fuera del host.
- **Restaurar backup** sobrescribe todos los datos actuales: úsalo solo si estás seguro.
