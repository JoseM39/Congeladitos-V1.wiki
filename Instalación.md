## Configurar el Ambiente de Desarrollo
### Requisitos Previos
**1. Java 17:** 
* Descarga e instala desde Adoptium.
* Configura la variable de entorno JAVA_HOME. <br>
`export JAVA_HOME=/ruta/a/jdk17` <br>
`export PATH=$JAVA_HOME/bin:$PATH`

**2. Glassfish Server 7.0.0:**
* Descarga desde GlassFish.
* Instala y configura el servidor en tu sistema.

**NeTBeans IDE 22:**
* Descarga e instala desde NetBeans.

### Pasos
* Clona el repositorio: <br>
`git clone https://github.com/JoseM39/Congeladitos-V1.git` <br>
`cd Congeladitos-V1`
* Abre el proyecto en NetBeans IDE 22.
* Configura GlassFish Server en NetBeans: Ve a Tools > Servers. Añade GlassFish y configura la ubicación de instalación.
* Asegúrate de que los paquetes adicionales estén configurados: Coloca el archivo `jakarta.servlet-api-5.0.0.jar` en la carpeta `lib/`.
* Coloca el archivo `org-netbeans-modules-java-j2seproject-copylibstask.jar` en la carpeta `lib/`.

## Ejecutar pruebas manualmente
* Desde NetBeans, despliega el proyecto en GlassFish: Haz clic derecho en el proyecto > Run.
* El servidor arrancará automáticamente y desplegará la aplicación.
* Abre un navegador y ve a: `http://localhost:8080/Congeladitos-V1`.
* Inicia sesión usando la contraseña `admin123`.
* Prueba las siguientes acciones: Agregar productos, buscar productos por nombre, visualizar el inventario (con la contraseña `dbpass123`), ordenar productos.

## Implementar la Solución en Producción
**1. Configurar el servidor para producción:**
* Usa GlassFish en modo standalone.
* Configura el puerto y la seguridad (opcionalmente usa HTTPS).

**2. Desplegar la aplicación:**
* Exporta el archivo WAR desde NetBeans:
* Haz clic derecho en el proyecto > Clean and Build.
* El archivo WAR se generará en `dist/`.
* Copia el archivo WAR al directorio de despliegue de GlassFish (`glassfish/domains/domain1/autodeploy/`).

**3. Iniciar el servidor:**
* Ejecuta GlassFish desde la línea de comandos: <br>
`asadmin start-domain`

**4. Probar la aplicación:**
* Accede a `http://<tu-servidor>:8080/Congeladitos-V1`.