# Práctica TAS8: Despliegue de backend con PostgreSQL, pgAdmin, Docker Compose y Multi-stage Builds

**Estudiante:** Luis Anthony Illescas Montalván  
**Asignatura:** Sistemas Operativos / Docker  
**Actividad:** TAS8  
**Tiempo de duración:** 120 minutos

## 1. Título

Despliegue de una aplicación backend conectada a PostgreSQL utilizando Docker y Docker Compose.

## 2. Tiempo de duración

La práctica tuvo una duración aproximada de **120 minutos (2 horas)**. Durante ese tiempo preparé la base de datos, configuré pgAdmin, desarrollé y probé el backend, construí las imágenes de Docker y subí los archivos del proyecto a GitHub.

## 3. Fundamentos

En esta práctica trabajé con varias herramientas que permiten ejecutar una aplicación y su base de datos sin tener que instalar todos sus componentes directamente en Windows. Una de ellas fue **Docker**, que sirve para crear y ejecutar contenedores. Un contenedor reúne lo necesario para que un programa pueda funcionar y así resulta más sencillo ponerlo en marcha en otro equipo.

También utilicé **Docker Compose**, que permite organizar varios servicios desde un solo archivo llamado `docker-compose.yml`. En mi caso lo utilicé para levantar PostgreSQL, pgAdmin y el backend. De esta manera, no tuve que iniciar cada servicio por separado. En ese archivo se indican las imágenes que se van a utilizar, los puertos, las variables de entorno, las redes y los volúmenes.

La base de datos que utilicé fue **PostgreSQL**. Su función es guardar la información de la aplicación de forma organizada. Para esta actividad creé una base de datos llamada `tas8_db` y una tabla llamada `productos`, que contiene un identificador, el nombre del producto y su precio. Para revisar la base de datos utilicé **pgAdmin**, que tiene una interfaz gráfica desde donde pude registrar el servidor, conectarme a PostgreSQL y ejecutar una consulta SQL para crear la tabla.

Otro concepto importante fueron los **volúmenes**. Estos permiten conservar los datos aunque se detenga o se vuelva a crear un contenedor. Por ejemplo, el volumen de PostgreSQL mantiene la información de la base de datos. También configuré una red para que los servicios pudieran comunicarse entre sí. Dentro de Docker Compose, el backend se conecta al servicio de PostgreSQL usando el nombre `postgres` y el puerto interno `5432`.

Para desarrollar el backend utilicé **Node.js**, junto con Express y el paquete `pg`. Express me permitió crear las rutas para consultar, registrar, actualizar y eliminar productos. El paquete `pg` se encarga de conectar la aplicación con PostgreSQL. Además, utilicé un archivo `.env` para guardar valores de configuración, como el nombre de la base de datos y las credenciales. Este archivo no se debe publicar en GitHub cuando contiene contraseñas; por eso agregué `.env` al `.gitignore` y preparé un archivo `.env.example` como referencia.

Finalmente, investigué y apliqué la construcción **multi-stage** de Docker. Esta técnica permite separar la etapa donde se preparan las dependencias de la etapa que ejecuta la aplicación. Así se puede evitar llevar a la imagen final archivos que no hacen falta. En esta práctica comparé una imagen de una sola etapa con otra de varias etapas. La diferencia de tamaño fue pequeña, pero pude comprobar cómo se organiza esta forma de construir imágenes.

![Esquema de los servicios utilizados](evidencias/11_compose_backend.png)

**Figura 3-1.** Configuración de los servicios de PostgreSQL, pgAdmin y backend en Docker Compose.

## 4. Conocimientos previos

Para realizar esta práctica necesité tener conocimientos básicos sobre:

- Uso de la terminal de Windows y de Visual Studio Code.
- Manejo de archivos y carpetas de un proyecto.
- Comandos básicos de Docker.
- Uso de Docker Compose para levantar servicios.
- Conceptos básicos de bases de datos y consultas SQL.
- Funcionamiento de una aplicación backend y sus rutas.
- Uso de variables de entorno mediante archivos `.env`.
- Comandos básicos de Git y GitHub para guardar y compartir el proyecto.

## 5. Objetivos a alcanzar

- Crear una base de datos PostgreSQL y administrarla desde pgAdmin.
- Configurar volúmenes y una red para los servicios.
- Crear un backend que permita realizar las operaciones básicas de un CRUD.
- Construir una imagen Docker para el backend.
- Levantar los servicios utilizando Docker Compose.
- Comprobar que el backend pueda conectarse a PostgreSQL.
- Aplicar una construcción multi-stage y comparar el tamaño de las imágenes.
- Guardar el proyecto en un repositorio de GitHub sin publicar las contraseñas del archivo `.env`.

## 6. Equipo necesario

- Computador portátil ASUS con Windows.
- Docker Desktop.
- Visual Studio Code.
- Node.js y npm.
- PostgreSQL 16 mediante Docker.
- pgAdmin 4 mediante Docker.
- PowerShell.
- Cuenta de GitHub.

## 7. Material de apoyo

- Guía de la actividad TAS8 proporcionada por el docente.
- Documentación oficial de Docker: https://docs.docker.com/
- Documentación de Docker Compose: https://docs.docker.com/compose/
- Documentación oficial de PostgreSQL: https://www.postgresql.org/docs/
- Documentación de pgAdmin: https://www.pgadmin.org/docs/
- Documentación de Node.js: https://nodejs.org/docs/

## 8. Procedimiento

### Paso 1. Preparación de la carpeta del proyecto

Primero abrí Visual Studio Code y preparé la carpeta `TAS8` dentro de mis documentos. Allí organicé los archivos del proyecto y creé la carpeta `backend`, donde coloqué el código de la aplicación y sus archivos de configuración.

### Paso 2. Creación de los servicios de PostgreSQL y pgAdmin

Después creé el archivo `docker-compose.yml`. En él agregué los servicios de PostgreSQL y pgAdmin, configuré sus puertos y establecí volúmenes para conservar la información. También definí una red para que los servicios pudieran comunicarse.

![Archivo de Docker Compose](evidencias/01_creacion_compose.png)

**Figura 8-1.** Creación del archivo `docker-compose.yml` en Visual Studio Code.

### Paso 3. Ingreso a pgAdmin

Con los servicios levantados, abrí el navegador y entré a `http://localhost:5050`. Inicié sesión en pgAdmin con el correo configurado y su contraseña. Una vez dentro, pude observar la pantalla principal de la herramienta.

![Inicio de sesión de pgAdmin](evidencias/02_inicio_pgadmin.png)

**Figura 8-2.** Pantalla de acceso a pgAdmin.

![pgAdmin abierto](evidencias/03_acceso_pgadmin.png)

**Figura 8-3.** Pantalla principal de pgAdmin después de iniciar sesión.

### Paso 4. Registro y conexión con PostgreSQL

En pgAdmin registré un nuevo servidor con el nombre `TAS8 PostgreSQL`. En la pestaña de conexión coloqué los datos de PostgreSQL: el servidor, el puerto, la base de datos, el usuario y la contraseña. Después guardé la configuración y comprobé que el servidor apareciera en el explorador de objetos.

![Datos de conexión](evidencias/04_configuracion_conexion.png)

**Figura 8-4.** Datos utilizados para conectar pgAdmin con PostgreSQL.

![Servidor registrado](evidencias/05_servidor_registrado.png)

**Figura 8-5.** Servidor PostgreSQL registrado en pgAdmin.

### Paso 5. Creación de la base de datos y la tabla

Dentro del servidor localicé la base de datos `tas8_db`. Luego abrí el editor SQL y ejecuté una instrucción para crear la tabla `productos`. La tabla quedó preparada con tres campos: `id`, `nombre` y `precio`. pgAdmin mostró un mensaje indicando que la consulta se ejecutó correctamente.

![Base de datos](evidencias/06_base_datos_creada.png)

**Figura 8-6.** Base de datos `tas8_db` dentro de PostgreSQL.

![Creación de la tabla](evidencias/07_tabla_productos_sql.png)

**Figura 8-7.** Consulta SQL ejecutada para crear la tabla `productos`.

### Paso 6. Preparación del backend

En la carpeta `backend` preparé el archivo `app.js`. La aplicación utiliza Express para recibir las solicitudes y el paquete `pg` para comunicarse con PostgreSQL. También agregué las rutas necesarias para revisar la conexión y trabajar con los productos.

![Código del backend](evidencias/08_codigo_backend.png)

**Figura 8-8.** Parte del código del backend y configuración de la conexión a la base de datos.

### Paso 7. Configuración de las variables de entorno

Después preparé las variables de entorno para indicar el puerto de la aplicación y los datos de conexión a PostgreSQL. También creé un archivo `.env.example` para mostrar qué valores necesita el proyecto sin publicar las contraseñas reales.

![Variables de entorno del backend](evidencias/09_variables_backend.png)

**Figura 8-9.** Archivo de variables de entorno utilizado durante las pruebas locales.

### Paso 8. Creación del Dockerfile

Luego preparé el `Dockerfile` para construir la imagen del backend. Primero utilicé una versión de una sola etapa y después modifiqué el archivo para aplicar multi-stage. En esta segunda versión separé la instalación de dependencias de la imagen final, copiando a producción los archivos necesarios para ejecutar la aplicación.

![Dockerfile multi-stage](evidencias/10_dockerfile_multistage.png)

**Figura 8-10.** Dockerfile organizado en etapas para construir la imagen final.

### Paso 9. Agregar el backend a Docker Compose

Después agregué el servicio `backend` al archivo `docker-compose.yml`. Configuré el puerto `3001`, indiqué el archivo de variables de entorno y establecí la conexión con PostgreSQL utilizando el nombre del servicio `postgres`. Así los tres servicios quedaron definidos en el mismo archivo.

![Servicio backend en Compose](evidencias/11_compose_backend.png)

**Figura 8-11.** Configuración del servicio backend dentro de Docker Compose.

### Paso 10. Construcción y arranque de los contenedores

Desde la terminal de PowerShell, ubicada en la carpeta principal `TAS8`, ejecuté:

```powershell
docker compose up -d --build
```

El comando construyó la imagen del backend y levantó los contenedores. Después revisé el estado con `docker ps` y comprobé que los servicios de PostgreSQL, pgAdmin y el backend estuvieran ejecutándose.

### Paso 11. Comprobación de la conexión

Para revisar que el backend pudiera comunicarse con la base de datos abrí en el navegador:

`http://localhost:3001/api/health`

La aplicación respondió con el mensaje `{"ok":true,"database":"connected"}`. Esto indicó que el backend estaba funcionando y que pudo realizar una consulta de prueba a PostgreSQL.

![Comprobación de conexión](evidencias/12_comprobacion_health.png)

**Figura 8-12.** Respuesta del endpoint de salud indicando que la base de datos está conectada.

### Paso 12. Prueba de las operaciones CRUD

Para comprobar que las rutas funcionaran utilicé PowerShell con `Invoke-RestMethod`. Primero registré un producto llamado `Laptop ASUS` con un precio de 850. Después actualicé sus datos a `Laptop ASUS VivoBook` y cambié el precio a 950. Finalmente eliminé el producto y volví a consultar la lista, que quedó vacía.

![Producto registrado](evidencias/13_producto_creado.png)

**Figura 8-13.** Producto registrado correctamente en la base de datos.

![Producto actualizado](evidencias/14_producto_actualizado.png)

**Figura 8-14.** Datos del producto después de realizar la actualización.

![Producto eliminado](evidencias/15_producto_eliminado.png)

**Figura 8-15.** Resultado de la operación de eliminación del producto.

### Paso 13. Comparación de imágenes Docker

Para terminar la parte de multi-stage revisé las imágenes con el comando:

```powershell
docker images tas8-backend
```

En la comparación observé que la imagen de una sola etapa tenía un tamaño de contenido de 65 MB, mientras que la versión multi-stage tenía 63.6 MB. La diferencia no fue muy grande, pero la segunda imagen quedó un poco más ligera.

![Comparación de imágenes](evidencias/16_comparacion_imagenes.png)

**Figura 8-16.** Comparación del tamaño de las imágenes de una sola etapa y multi-stage.

### Paso 14. Subida del proyecto a GitHub

Finalmente preparé el repositorio `TAS8-Despliegue-Backend-PostgreSQL` en GitHub. Antes de subir los archivos configuré `.gitignore` para evitar que se publique el archivo `.env` y agregué `.env.example` como referencia. Luego realicé el commit y ejecuté `git push` para subir el proyecto a la rama `main`.

Repositorio: https://github.com/Verstom/TAS8-Despliegue-Backend-PostgreSQL

![Repositorio de GitHub](evidencias/17_repositorio_github.png)

**Figura 8-17.** Repositorio creado en GitHub para guardar el proyecto de la práctica.

## 9. Resultados esperados

Al terminar la práctica conseguí levantar PostgreSQL, pgAdmin y el backend utilizando Docker Compose. También pude ingresar a pgAdmin, registrar el servidor y crear la tabla `productos`.

La prueba de conexión respondió correctamente y pude realizar las operaciones de registro, actualización y eliminación desde PowerShell. Después de eliminar el producto, la consulta de la lista devolvió un arreglo vacío, como se esperaba.

También construí una imagen con multi-stage y la comparé con la versión de una sola etapa. La imagen multi-stage presentó un tamaño de contenido ligeramente menor. Por último, subí los archivos del proyecto a GitHub y dejé fuera el archivo `.env` para no compartir las contraseñas.

En general, la práctica me ayudó a entender cómo se pueden ejecutar varios servicios juntos y cómo un backend puede trabajar con una base de datos dentro de Docker.

## 10. Bibliografía

- Docker. (s. f.). *Docker documentation*. https://docs.docker.com/
- Docker. (s. f.). *Docker Compose documentation*. https://docs.docker.com/compose/
- PostgreSQL Global Development Group. (s. f.). *PostgreSQL documentation*. https://www.postgresql.org/docs/
- pgAdmin Development Team. (s. f.). *pgAdmin 4 documentation*. https://www.pgadmin.org/docs/
- OpenJS Foundation. (s. f.). *Node.js documentation*. https://nodejs.org/docs/
- Material de la asignatura. (2026). *Actividad TAS8: Despliegue de backend con base de datos local*. Guía proporcionada por el docente.
