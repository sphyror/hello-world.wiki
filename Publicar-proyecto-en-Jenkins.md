# Publicar proyecto
### Crear nueva instancia EC2
1. [Referencia](https://github.com/sphyror/hello-world/blob/main/DevOps.pdf)
1. Autenticarse y cambiar contraseña vía `sudo passwd ec2-user`.
1. Habilitar autenticación con contraseña:
> 1. `sudo vi /etc/ssh/sshd_config`
> 1. `PasswordAuthentication yes`
> 1. `sudo service sshd restart`

### Configurar Jenkins
1. Instalar `Publish Over SSH`.
1. Manage Jenkins
1. System Configuration
1. Configurar SSH Server
> 1. Name: `App Server`
> 1. Hostname: `IP`
> 1. Username: `ec2-user`
> 1. Remote directory: `.`
> 1. Advanced:
> > 1. Habilitar `Use password authentication, or use a different key`
> > 1. Proporcionar contraseña