## Referencia para el Usuario Final
El sitio web de Congeladitos-V1 está diseñado para ser intuitivo y fácil de usar. A continuación, se detallan las acciones principales que puedes realizar:

**1. Inicio de Sesión:**
* Ingresa la contraseña proporcionada en la pantalla principal (`index.jsp`).
* Si la contraseña es válida, serás redirigido a la página de gestión de productos.

**2. Gestión de productos:**
* En la página principal (`indexPrincipal.jsp`), encontrarás las siguientes opciones:
* Agregar producto: Escribe el nombre del producto en el campo de texto y haz clic en el botón Agregar. Si el producto ya existe, se incrementará su cantidad en el inventario.
* Buscar producto: Escribe el nombre del producto en el campo de texto y haz clic en el botón Buscar. Si el producto existe, se mostrará su información (nombre y cantidad disponible). Si no existe, aparecerá un mensaje de error.
* Ver base de datos completa: Ingresa la contraseña de administrador en el campo correspondiente y haz clic en Ver DB. Se mostrará una lista con todos los productos en el inventario y sus cantidades.

**3. Detalles del Producto:**
* Al buscar un producto y seleccionarlo, se mostrará su información. En esta página puedes:
* Especificar una cantidad para ordenar el producto.
* Confirmar la orden para actualizar el inventario.

### Alcance de la aplicación

* El sistema está diseñado para manejar la gestión de productos en tiempo real.
* No requiere bases de datos externas; los datos se gestionan en memoria durante la ejecución.
* Ideal para pequeños negocios que necesitan una solución sencilla para gestionar inventarios.

## Referencia para el Usuario Administrador
El administrador tiene acceso adicional a la funcionalidad "Ver DB", donde puede visualizar la lista completa de productos en el inventario. A continuación, se detallan las opciones:

**1. Contraseña de administrador:**
* La contraseña predeterminada para acceder a la base de datos es `dbpass123`.
* Se ingresa en el campo correspondiente de la página principal (`indexPrincipal.jsp`).

**2. Gestión de productos desde la base de datos:**
* Una vez que accedas a la página `viewDB.jsp`, podrás ver todos los productos registrados con su nombre y cantidad disponible.
* Esta vista es de solo lectura; cualquier modificación debe realizarse a través de las opciones en la página principal.

### Recomendaciones para el administrador
* Mantén las contraseñas seguras y compártelas solo con usuarios autorizados.
* Antes de realizar una orden o modificación en el inventario, verifica los datos ingresados para evitar inconsistencias.