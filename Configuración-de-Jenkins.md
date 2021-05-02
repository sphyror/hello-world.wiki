# Configuración de Jenkins
## Primeros pasos
### Desbloquear a Jenkins
Copiar la contraseña alfanumérica generada automáticamente del siguiente archivo:

`sudo cat /var/lib/jenkins/secrets/initialAdminPassword`

### Configuración inicial
1. Instalar complementos sugeridos
2. Crear usuario administrador
3. Usar URL sugerida
4. Finalizar

## Configuración de herramientas
### Java
1. Manage Jenkins
1. Global Tool Configuration
1. JDK
1. Add JDK
> 1. Escribir nombre
> 1. Escribir ruta de JAVA_HOME

### Maven
1. Manage Jenkins
1. Global Tool Configuration
1. Maven
1. Add Maven
> 1. Escribir nombre
> 1. Escribir ruta de MAVEN_HOME

### Git
1. En consola EC2, ejecutar `which git` para descubrir ruta de instalación
1. Manage Jenkins
1. Global Tool Configuration
1. Git
> 1. Escribir nombre
> 1. Escribir ruta de Git