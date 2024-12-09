## Servidores de aplicación, web, bases de datos, etc
1. Java 17: Lenguaje de programación principal.
2. Jakarta Servlet API 5.0: Para la creación de servlets que gestionan la lógica de la aplicación.
3. JSP (JavaServer Pages): Para la construcción de las vistas dinámicas.
4. GlassFish Server 7.0.0: Compatible con Jakarta EE 10, usado para ejecutar la aplicación web.
5. Apache NetBeans IDE 22: Para el desarrollo, compilación y despliegue de la aplicación.
6. Apache Ant: Usado para compilar y construir el proyecto.
7. Archivo de configuración: build.xml.
8. Git y GitHub: Repositorio para versionamiento y despliegue continuo.
9. GitHub Actions: Configurado para ejecutar un flujo CI/CD que incluye compilación y pruebas automáticas.
10. Almacenamiento en memoria: Los productos se manejan en listas estáticas durante la ejecución.

## Paquetes Adicionales
### Jakarta Servlet API: Versión 5.0.
1. Asegúrate de descargar y colocar el archivo jakarta.servlet-api-5.0.0.jar en la carpeta lib/ del proyecto.
2. Configura el archivo build.xml para incluir este paquete:
<property name="libs.jakarta.servlet-api" location="lib/jakarta.servlet-api-5.0.0.jar" />

### CopyLibs: Necesario para compilar proyectos de NetBeans con Ant.
Coloca el archivo org-netbeans-modules-java-j2seproject-copylibstask.jar en la carpeta lib/.

## Requerimientos del Sistema
1. Sistema operativo: Windows, macOS o Linux.
2. RAM: 4 GB mínimo, 8 GB recomendado.
3. Espacio en disco: 500 MB para herramientas y dependencias.