¡Gracias por tu interés en contribuir a Congeladitos-V1! A continuación, se detalla la guía para colaborar en este proyecto.

## 1. Clonar el repositorio
Primero, clona el repositorio en tu máquina local:

* Asegúrate de tener Git instalado. Si no lo tienes, descárgalo e instálalo desde [Git](https://git-scm.com/).
* En la terminal, ejecuta el siguiente comando para clonar el repositorio:
`git clone https://github.com/JoseM39/Congeladitos-V1.git`
* Cambia al directorio del proyecto:
`cd Congeladitos-V1`

## 2. Crear un nuevo branch
Antes de realizar cambios, crea un nuevo branch para trabajar en tu funcionalidad o corrección:

* Crea un branch con un nombre descriptivo:
`git checkout -b nombre-del-branch`
* Realiza los cambios necesarios en el proyecto.
* Guarda tus cambios y realiza un commit:
`git add .` <br>
`git commit -m "Descripción breve del cambio realizado"`

## 3. Subir los cambios a branch develop y luego a GitHub
* Cambiate a la branch `develop` para después hacer un merge: `git checkout develop` <br>
`git merge nombre-del-branch`
* Revisa que todos los cambios no causen ningún problema al código principal y sube tu branch al repositorio remoto: `git push origin nombre-del-branch`

## 4. Crear un Pull Request
* Ve al repositorio en GitHub: [Congeladitos-V1 (https://github.com/JoseM39/Congeladitos-V1).
* Haz clic en la pestaña Pull Requests.
* Haz clic en el botón New Pull Request.
* Selecciona tu branch en el menú desplegable.
* Proporciona una descripción clara y detallada de los cambios realizados.
* Envía el Pull Request.

## 5. Esperar revisión y merge
* El equipo de mantenimiento revisará tu Pull Request.
* Si es necesario, recibirás comentarios para ajustar tu contribución.
* Una vez aprobado, se realizará el merge y tu contribución se integrará al proyecto principal.

### Reglas generales
* Sigue la convención de nombres de branch (`feature-, bugfix-`, etc.).
* Proporciona mensajes de commit claros y concisos.
* Asegúrate de probar tus cambios antes de enviarlos.
* No olvides actualizar tu branch principal (main) antes de trabajar en una nueva funcionalidad:

¡Gracias por ayudar a mejorar Congeladitos-V1!
