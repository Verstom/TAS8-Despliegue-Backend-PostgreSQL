# PrÃ¡ctica TAS8: Despliegue de backend con PostgreSQL, pgAdmin, Docker Compose y Multi-stage Builds

**Estudiante:** Luis Anthony Illescas MontalvÃ¡n  
**Asignatura:** Sistemas Operativos / Docker  
**Actividad:** TAS8  
**Tiempo de duraciÃ³n:** 120 minutos

## 1. TÃ­tulo

Despliegue de una aplicaciÃ³n backend conectada a PostgreSQL utilizando Docker y Docker Compose.

## 2. Tiempo de duraciÃ³n

La prÃ¡ctica tuvo una duraciÃ³n aproximada de **120 minutos (2 horas)**. Durante ese tiempo preparÃ© la base de datos, configurÃ© pgAdmin, desarrollÃ© y probÃ© el backend, construÃ­ las imÃ¡genes de Docker y subÃ­ los archivos del proyecto a GitHub.

## 3. Fundamentos

En esta prÃ¡ctica trabajÃ© con varias herramientas que permiten ejecutar una aplicaciÃ³n y su base de datos sin tener que instalar todos sus componentes directamente en Windows. Una de ellas fue **Docker**, que sirve para crear y ejecutar contenedores. Un contenedor reÃºne lo necesario para que un programa pueda funcionar y asÃ­ resulta mÃ¡s sencillo ponerlo en marcha en otro equipo.

TambiÃ©n utilicÃ© **Docker Compose**, que permite organizar varios servicios desde un solo archivo llamado `docker-compose.yml`. En mi caso lo utilicÃ© para levantar PostgreSQL, pgAdmin y el backend. De esta manera, no tuve que iniciar cada servicio por separado. En ese archivo se indican las imÃ¡genes que se van a utilizar, los puertos, las variables de entorno, las redes y los volÃºmenes.

La base de datos que utilicÃ© fue **PostgreSQL**. Su funciÃ³n es guardar la informaciÃ³n de la aplicaciÃ³n de forma organizada. Para esta actividad creÃ© una base de datos llamada `tas8_db` y una tabla llamada `productos`, que contiene un identificador, el nombre del producto y su precio. Para revisar la base de datos utilicÃ© **pgAdmin**, que tiene una interfaz grÃ¡fica desde donde pude registrar el servidor, conectarme a PostgreSQL y ejecutar una consulta SQL para crear la tabla.

Otro concepto importante fueron los **volÃºmenes**. Estos permiten conservar los datos aunque se detenga o se vuelva a crear un contenedor. Por ejemplo, el volumen de PostgreSQL mantiene la informaciÃ³n de la base de datos. TambiÃ©n configurÃ© una red para que los servicios pudieran comunicarse entre sÃ­. Dentro de Docker Compose, el backend se conecta al servicio de PostgreSQL usando el nombre `postgres` y el puerto interno `5432`.

Para desarrollar el backend utilicÃ© **Node.js**, junto con Express y el paquete `pg`. Express me permitiÃ³ crear las rutas para consultar, registrar, actualizar y eliminar productos. El paquete `pg` se encarga de conectar la aplicaciÃ³n con PostgreSQL. AdemÃ¡s, utilicÃ© un archivo `.env` para guardar valores de configuraciÃ³n, como el nombre de la base de datos y las credenciales. Este archivo no se debe publicar en GitHub cuando contiene contraseÃ±as; por eso agreguÃ© `.env` al `.gitignore` y preparÃ© un archivo `.env.example` como referencia.

Finalmente, investiguÃ© y apliquÃ© la construcciÃ³n **multi-stage** de Docker. Esta tÃ©cnica permite separar la etapa donde se preparan las dependencias de la etapa que ejecuta la aplicaciÃ³n. AsÃ­ se puede evitar llevar a la imagen final archivos que no hacen falta. En esta prÃ¡ctica comparÃ© una imagen de una sola etapa con otra de varias etapas. La diferencia de tamaÃ±o fue pequeÃ±a, pero pude comprobar cÃ³mo se organiza esta forma de construir imÃ¡genes.

![Esquema de los servicios utilizados](evidencias/11_compose_backend.png)

**Figura 3-1.** ConfiguraciÃ³n de los servicios de PostgreSQL, pgAdmin y backend en Docker Compose.

## 4. Conocimientos previos

Para realizar esta prÃ¡ctica necesitÃ© tener conocimientos bÃ¡sicos sobre:

- Uso de la terminal de Windows y de Visual Studio Code.
- Manejo de archivos y carpetas de un proyecto.
- Comandos bÃ¡sicos de Docker.
- Uso de Docker Compose para levantar servicios.
- Conceptos bÃ¡sicos de bases de datos y consultas SQL.
- Funcionamiento de una aplicaciÃ³n backend y sus rutas.
- Uso de variables de entorno mediante archivos `.env`.
- Comandos bÃ¡sicos de Git y GitHub para guardar y compartir el proyecto.

## 5. Objetivos a alcanzar

- Crear una base de datos PostgreSQL y administrarla desde pgAdmin.
- Configurar volÃºmenes y una red para los servicios.
- Crear un backend que permita realizar las operaciones bÃ¡sicas de un CRUD.
- Construir una imagen Docker para el backend.
- Levantar los servicios utilizando Docker Compose.
- Comprobar que el backend pueda conectarse a PostgreSQL.
- Aplicar una construcciÃ³n multi-stage y comparar el tamaÃ±o de las imÃ¡genes.
- Guardar el proyecto en un repositorio de GitHub sin publicar las contraseÃ±as del archivo `.env`.

## 6. Equipo necesario

- Computador portÃ¡til ASUS con Windows.
- Docker Desktop.
- Visual Studio Code.
- Node.js y npm.
- PostgreSQL 16 mediante Docker.
- pgAdmin 4 mediante Docker.
- PowerShell.
- Cuenta de GitHub.

## 7. Material de apoyo

- GuÃ­a de la actividad TAS8 proporcionada por el docente.
- DocumentaciÃ³n oficial de Docker: https://docs.docker.com/
- DocumentaciÃ³n de Docker Compose: https://docs.docker.com/compose/
- DocumentaciÃ³n oficial de PostgreSQL: https://www.postgresql.org/docs/
- DocumentaciÃ³n de pgAdmin: https://www.pgadmin.org/docs/
- DocumentaciÃ³n de Node.js: https://nodejs.org/docs/

## 8. Procedimiento

### Paso 1. PreparaciÃ³n de la carpeta del proyecto

Primero abrÃ­ Visual Studio Code y preparÃ© la carpeta `TAS8` dentro de mis documentos. AllÃ­ organicÃ© los archivos del proyecto y creÃ© la carpeta `backend`, donde coloquÃ© el cÃ³digo de la aplicaciÃ³n y sus archivos de configuraciÃ³n.

### Paso 2. CreaciÃ³n de los servicios de PostgreSQL y pgAdmin

DespuÃ©s creÃ© el archivo `docker-compose.yml`. En Ã©l agreguÃ© los servicios de PostgreSQL y pgAdmin, configurÃ© sus puertos y establecÃ­ volÃºmenes para conservar la informaciÃ³n. TambiÃ©n definÃ­ una red para que los servicios pudieran comunicarse.

![Archivo de Docker Compose](evidencias/01_creacion_compose.png)

**Figura 8-1.** CreaciÃ³n del archivo `docker-compose.yml` en Visual Studio Code.

### Paso 3. Ingreso a pgAdmin

Con los servicios levantados, abrÃ­ el navegador y entrÃ© a `http://localhost:5050`. IniciÃ© sesiÃ³n en pgAdmin con el correo configurado y su contraseÃ±a. Una vez dentro, pude observar la pantalla principal de la herramienta.

![Inicio de sesiÃ³n de pgAdmin](evidencias/02_inicio_pgadmin.png)

**Figura 8-2.** Pantalla de acceso a pgAdmin.

![pgAdmin abierto](evidencias/03_acceso_pgadmin.png)

**Figura 8-3.** Pantalla principal de pgAdmin despuÃ©s de iniciar sesiÃ³n.

### Paso 4. Registro y conexiÃ³n con PostgreSQL

En pgAdmin registrÃ© un nuevo servidor con el nombre `TAS8 PostgreSQL`. En la pestaÃ±a de conexiÃ³n coloquÃ© los datos de PostgreSQL: el servidor, el puerto, la base de datos, el usuario y la contraseÃ±a. DespuÃ©s guardÃ© la configuraciÃ³n y comprobÃ© que el servidor apareciera en el explorador de objetos.

![Datos de conexiÃ³n](evidencias/04_configuracion_conexion.png)

**Figura 8-4.** Datos utilizados para conectar pgAdmin con PostgreSQL.

![Servidor registrado](evidencias/05_servidor_registrado.png)

**Figura 8-5.** Servidor PostgreSQL registrado en pgAdmin.

### Paso 5. CreaciÃ³n de la base de datos y la tabla

Dentro del servidor localicÃ© la base de datos `tas8_db`. Luego abrÃ­ el editor SQL y ejecutÃ© una instrucciÃ³n para crear la tabla `productos`. La tabla quedÃ³ preparada con tres campos: `id`, `nombre` y `precio`. pgAdmin mostrÃ³ un mensaje indicando que la consulta se ejecutÃ³ correctamente.

![Base de datos](evidencias/06_base_datos_creada.png)

**Figura 8-6.** Base de datos `tas8_db` dentro de PostgreSQL.

![CreaciÃ³n de la tabla](evidencias/07_tabla_productos_sql.png)

**Figura 8-7.** Consulta SQL ejecutada para crear la tabla `productos`.

### Paso 6. PreparaciÃ³n del backend

En la carpeta `backend` preparÃ© el archivo `app.js`. La aplicaciÃ³n utiliza Express para recibir las solicitudes y el paquete `pg` para comunicarse con PostgreSQL. TambiÃ©n agreguÃ© las rutas necesarias para revisar la conexiÃ³n y trabajar con los productos.

![CÃ³digo del backend](evidencias/08_codigo_backend.png)

**Figura 8-8.** Parte del cÃ³digo del backend y configuraciÃ³n de la conexiÃ³n a la base de datos.

### Paso 7. ConfiguraciÃ³n de las variables de entorno

DespuÃ©s preparÃ© las variables de entorno para indicar el puerto de la aplicaciÃ³n y los datos de conexiÃ³n a PostgreSQL. TambiÃ©n creÃ© un archivo `.env.example` para mostrar quÃ© valores necesita el proyecto sin publicar las contraseÃ±as reales.

![Variables de entorno del backend](evidencias/09_variables_backend.png)

**Figura 8-9.** Archivo de variables de entorno utilizado durante las pruebas locales.

### Paso 8. CreaciÃ³n del Dockerfile

Luego preparÃ© el `Dockerfile` para construir la imagen del backend. Primero utilicÃ© una versiÃ³n de una sola etapa y despuÃ©s modifiquÃ© el archivo para aplicar multi-stage. En esta segunda versiÃ³n separÃ© la instalaciÃ³n de dependencias de la imagen final, copiando a producciÃ³n los archivos necesarios para ejecutar la aplicaciÃ³n.

![Dockerfile multi-stage](evidencias/10_dockerfile_multistage.png)

**Figura 8-10.** Dockerfile organizado en etapas para construir la imagen final.

### Paso 9. Agregar el backend a Docker Compose

DespuÃ©s agreguÃ© el servicio `backend` al archivo `docker-compose.yml`. ConfigurÃ© el puerto `3001`, indiquÃ© el archivo de variables de entorno y establecÃ­ la conexiÃ³n con PostgreSQL utilizando el nombre del servicio `postgres`. AsÃ­ los tres servicios quedaron definidos en el mismo archivo.

![Servicio backend en Compose](evidencias/11_compose_backend.png)

**Figura 8-11.** ConfiguraciÃ³n del servicio backend dentro de Docker Compose.

### Paso 10. ConstrucciÃ³n y arranque de los contenedores

Desde la terminal de PowerShell, ubicada en la carpeta principal `TAS8`, ejecutÃ©:

```powershell
docker compose up -d --build
```

El comando construyÃ³ la imagen del backend y levantÃ³ los contenedores. DespuÃ©s revisÃ© el estado con `docker ps` y comprobÃ© que los servicios de PostgreSQL, pgAdmin y el backend estuvieran ejecutÃ¡ndose.

### Paso 11. ComprobaciÃ³n de la conexiÃ³n

Para revisar que el backend pudiera comunicarse con la base de datos abrÃ­ en el navegador:

`http://localhost:3001/api/health`

La aplicaciÃ³n respondiÃ³ con el mensaje `{"ok":true,"database":"connected"}`. Esto indicÃ³ que el backend estaba funcionando y que pudo realizar una consulta de prueba a PostgreSQL.

![ComprobaciÃ³n de conexiÃ³n](evidencias/12_comprobacion_health.png)

**Figura 8-12.** Respuesta del endpoint de salud indicando que la base de datos estÃ¡ conectada.

### Paso 12. Prueba de las operaciones CRUD

Para comprobar que las rutas funcionaran utilicÃ© PowerShell con `Invoke-RestMethod`. Primero registrÃ© un producto llamado `Laptop ASUS` con un precio de 850. DespuÃ©s actualicÃ© sus datos a `Laptop ASUS VivoBook` y cambiÃ© el precio a 950. Finalmente eliminÃ© el producto y volvÃ­ a consultar la lista, que quedÃ³ vacÃ­a.

![Producto registrado](evidencias/13_producto_creado.png)

**Figura 8-13.** Producto registrado correctamente en la base de datos.

![Producto actualizado](evidencias/14_producto_actualizado.png)

**Figura 8-14.** Datos del producto despuÃ©s de realizar la actualizaciÃ³n.

![Producto eliminado](evidencias/15_producto_eliminado.png)

**Figura 8-15.** Resultado de la operaciÃ³n de eliminaciÃ³n del producto.

### Paso 13. ComparaciÃ³n de imÃ¡genes Docker

Para terminar la parte de multi-stage revisÃ© las imÃ¡genes con el comando:

```powershell
docker images tas8-backend
```

En la comparaciÃ³n observÃ© que la imagen de una sola etapa tenÃ­a un tamaÃ±o de contenido de 65 MB, mientras que la versiÃ³n multi-stage tenÃ­a 63.6 MB. La diferencia no fue muy grande, pero la segunda imagen quedÃ³ un poco mÃ¡s ligera.

![ComparaciÃ³n de imÃ¡genes](evidencias/16_comparacion_imagenes.png)

**Figura 8-16.** ComparaciÃ³n del tamaÃ±o de las imÃ¡genes de una sola etapa y multi-stage.

### Paso 14. Subida del proyecto a GitHub

Finalmente preparÃ© el repositorio `TAS8-Despliegue-Backend-PostgreSQL` en GitHub. Antes de subir los archivos configurÃ© `.gitignore` para evitar que se publique el archivo `.env` y agreguÃ© `.env.example` como referencia. Luego realicÃ© el commit y ejecutÃ© `git push` para subir el proyecto a la rama `main`.

Repositorio: https://github.com/Verstom/TAS8-Despliegue-Backend-PostgreSQL

![Repositorio de GitHub](evidencias/17_repositorio_github.png)

**Figura 8-17.** Repositorio creado en GitHub para guardar el proyecto de la prÃ¡ctica.

## 9. Resultados esperados

Al terminar la prÃ¡ctica conseguÃ­ levantar PostgreSQL, pgAdmin y el backend utilizando Docker Compose. TambiÃ©n pude ingresar a pgAdmin, registrar el servidor y crear la tabla `productos`.

La prueba de conexiÃ³n respondiÃ³ correctamente y pude realizar las operaciones de registro, actualizaciÃ³n y eliminaciÃ³n desde PowerShell. DespuÃ©s de eliminar el producto, la consulta de la lista devolviÃ³ un arreglo vacÃ­o, como se esperaba.

TambiÃ©n construÃ­ una imagen con multi-stage y la comparÃ© con la versiÃ³n de una sola etapa. La imagen multi-stage presentÃ³ un tamaÃ±o de contenido ligeramente menor. Por Ãºltimo, subÃ­ los archivos del proyecto a GitHub y dejÃ© fuera el archivo `.env` para no compartir las contraseÃ±as.

En general, la prÃ¡ctica me ayudÃ³ a entender cÃ³mo se pueden ejecutar varios servicios juntos y cÃ³mo un backend puede trabajar con una base de datos dentro de Docker.

## 10. BibliografÃ­a

- Docker. (s. f.). *Docker documentation*. https://docs.docker.com/
- Docker. (s. f.). *Docker Compose documentation*. https://docs.docker.com/compose/
- PostgreSQL Global Development Group. (s. f.). *PostgreSQL documentation*. https://www.postgresql.org/docs/
- pgAdmin Development Team. (s. f.). *pgAdmin 4 documentation*. https://www.pgadmin.org/docs/
- OpenJS Foundation. (s. f.). *Node.js documentation*. https://nodejs.org/docs/
- Material de la asignatura. (2026). *Actividad TAS8: Despliegue de backend con base de datos local*. GuÃ­a proporcionada por el docente.

