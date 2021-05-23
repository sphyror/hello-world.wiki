# Instalación de Tomcat
## Docker
### Descargar imagen
`docker pull tomcat`

### Comprobar imágenes disponibles
`docker image ls`

### Iniciar Docker

Iniciar:

`sudo service docker start`

Agregar a `ec2-user` al grupo de Docker para ejecutar comandos de Docker sin usar `sudo`:

`sudo usermod -a -G docker ec2-user`

Reiniciar sesión SSH para que los cambios surtan efecto.

### Validación

`docker info`