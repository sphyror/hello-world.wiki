# Publicar proyecto con Dockerfile
* Crear Dockerfile:
> 1. `vi Dockerfile`
> 1. <pre>FROM tomcat:latest<br/>COPY ./hello-world.war /usr/local/tomcat/webapps</pre>

* Construir imagen:
> 1. `docker build -t custom-tomcat .`
> 1. `docker image ls`

* Post-build actions > Send build artifacts over SSH
> 1. ...
> 1. Exec command: `docker run -d -p 8080:8080 --name custom-tomcat-container custom-tomcat`
