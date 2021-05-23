# Instalación de Tomcat
## Docker
### Descargar imagen
`docker pull tomcat`

### Comprobar imágenes disponibles
`docker image ls`

### Crear contenedor

Crear:

`docker run -d -p 8888:8080 --name tomcat-container tomcat`

Comprobar contenedores disponibles:

`docker container ls`

### Validación

`docker info`