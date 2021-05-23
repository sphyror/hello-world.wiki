# Publicar proyecto
### Configurar nuevo proyecto
* Git
> 1. Repository URL: `https://github.com/sphyror/hello-world.git`
> 1. Branch: `*/no-tomcat-embedded`

+ Maven
> 1. Seleccionar versión de Maven
> 1. Goal: `install`

* Post-build actions > Send build artifacts over SSH
> 1. SSH Server: `App Server`
> 1. Source files: `target/hello-world.war`
> 1. Remove prefix: `target/`
> 1. Remote directory: `.`
> 1. Exec command: `docker cp ./hello-world.war tomcat-container:/usr/local/tomcat/webapps`
