## Configuración del Producto
**Archivo `build.xml`**
El archivo de construcción de Ant configura la compilación y despliegue del proyecto. Principales secciones configuradas:
* Compilación del código fuente (`javac`):

> <javac srcdir="${src.dir}" destdir="${build.dir}" includeantruntime="false">
    <classpath>
        <pathelement location="lib/jakarta.servlet-api-5.0.0.jar"/>
        <pathelement location="lib/org-netbeans-modules-java-j2seproject-copylibstask.jar"/>
    </classpath>
</javac>

* Creación del archivo WAR:
> <war destfile="${dist.dir}/Congeladitos-V1.war" webxml="${src.dir}/WEB-INF/web.xml">
    <fileset dir="${build.dir}" />
</war>

**Archivo `web.xml`**
El descriptor de despliegue del proyecto ubicado en `src/WEB-INF/web.xml` contiene la configuración para los servlets:

* Configuración de `ControllerServlet`:
> <servlet>
    <servlet-name>ControllerServlet</servlet-name>
    <servlet-class>controller.ControllerServlet</servlet-class>
> </servlet>
> <servlet-mapping>
    <servlet-name>ControllerServlet</servlet-name>
    <url-pattern>/ControllerServlet</url-pattern>
</servlet-mapping>

* Configuración de `LoginServlet`:
> <servlet>
    <servlet-name>LoginServlet</servlet-name>
    <servlet-class>controller.LoginServlet</servlet-class>
> </servlet>
> <servlet-mapping>
    <servlet-name>LoginServlet</servlet-name>
    <url-pattern>/LoginServlet</url-pattern>
> </servlet-mapping>

* Archivo `GitHub Actions`
El pipeline de integración continua configurado en `.github/workflows/ant.yml`:
> name: Build with Ant <br>
  run: ant -noinput -buildfile build.xml

## Configuración de los Requerimientos
**1. Herramientas necesarias**
* JDK: Se requiere Java 17 para ejecutar el proyecto. <br>
* Servidor de Aplicaciones: GlassFish Server 7.0.0 para desplegar la aplicación. <br>
* IDE: Apache NetBeans 22 para el desarrollo del código. <br>
* Herramientas de construcción: Apache Ant 1.10 o superior. <br>

**2. Dependencias y paquetes**
* Ubicación del archivo: `lib/jakarta.servlet-api-5.0.0.jar`.
* Configurado en el classpath del proyecto en el archivo `build.xml`.
* Ubicación del archivo: `lib/org-netbeans-modules-java-j2seproject-copylibstask.jar`.
* Necesario para la compilación de proyectos NetBeans con Ant.

**3. Configuración del Entorno**
* Configura la variable `JAVA_HOME` para apuntar al directorio de instalación de JDK 17.
> export JAVA_HOME=/ruta/a/jdk17 <br>
export PATH=$JAVA_HOME/bin:$PATH

* Configura el puerto y asegúrate de que el dominio predeterminado esté iniciado:
> asadmin start-domain
