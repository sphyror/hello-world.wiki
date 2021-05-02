# Instalación de Jenkins en Linux
## Fedora
### Instalar versión LTS
`sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo`

`sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key`

`sudo yum install jenkins`

### Iniciar Jenkins
Registrar a Jenkins como servicio:

`sudo systemctl daemon-reload`

Iniciar:

`sudo systemctl start jenkins`

Comprobar estatus:

`sudo systemctl status jenkins`