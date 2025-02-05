Welcome to the Grupo 6 wiki!

# **Configurar el Servidor de Voz Issabel**
# 1. Primero se actualiza el sistema:
`sudo dnf update`
# 2. Instalación de Mariadb:
`sudo dnf install httpd mariadb-server php php-mysql php-gd php-pear php-mbstring php-xml`
# 3. Se instala el drive:
`sudo dnf install php-mysqlnd`
# 4. Habilitar y arrancar el Servidor de Apache HTTP:
`systemctl start httpd`

`sudo systemctl status httpd`
# 5. Habilitar y arrancar el servicio de Mariadb:
`sudo systemctl start mariadb`

`sudo systemctl status mariadb`
# 6. Instalar los servicios de MySQL:
`sudo mysql_secure_installation`
# 7. Instalación del Servidor Issabel:
`wget http://repo.issabel.org/issabel4-netinstall.sh`


