Welcome to the Grupo 6 wiki!

# **Configurar WordPress**
# 1. Primero se actualiza el sistema:
`sudo dnf update -y`
# 2. Instalación de Nginx:
`sudo dnf install -y nginx`
# 3. Habilitar, Arrancar y Verificar Nginx:
`sudo systemctl enable nginx`

`sudo systemctl start nginx`

`sudo systemctl status nginx`
# 4. Se instala PHP-FPM:
`sudo dnf install -y php php-fpm php-mysqlnd php-gd php-xml php-mbstring php-curl php-zip`
# 5. Habilitar, Arrancar y Verificar PHP-FPM:
`sudo systemctl enable php-fpm`

`sudo systemctl start php-fpm`

`sudo systemctl status php-fpm`
# 6. Entramos en nano:
`sudo nano /etc/ngninx.conf.d/wordpress.conf`
# 7. Probamos la configuración Ngninx:
`sudo ngninx -t`
# 8. Instalación de Mariadb:
`sudo dnf install -y mariadb-server`
# 9. Habilitar y Arrancar Mariadb:
`sudo systemctl enable mariadb`

`sudo systemctl start mariadb`
# 10. Asegurar la Instalación Mariadb:
`sudo mysql_secure_installation`
# 11. Crear una base de datos, un usuario y una contraseña para WordPress:
`sudo mysql -u root -p`
# 12. Iniciar sesión en MySQL:
`mysql -u wpuser -p`
# 13. Ahora abra la dirección IP desde su navegador, esto lo redirigirá a la parte wp-admin para configurar las partes finales de la instalación de WordPress.
`cd /var/www/html`

`sudo wget https://wordpress.org/latest.tar.gz`
# 14. Eliminamos el archivo tar:
`sudo rm -f latest.tar.gz`
# 15. Cambiar el Propietario y Grupo de los archivos. Establecer permisos de todos los archivos y directorios
`sudo chown -R nginx:nginx /var/www/html/wordpress`

`sudo chmod -R 755 /var/www/html/wordpress`
# 16. Ingresamos a WordPress y movemos el archivo:
`cd /var/www/html/wordpress`

`sudo mv wp-config-sample.php wp-config.php`
# 17. Entramos a la configuración de nano:
`sudo nano wp-config.php`
# 18. Cambiar la seguridad SELinux de los archivo y directorios:
`sudo chcon -R -t httpd_sys_content_t /var/www/html`
# 19. Modificar SELinux:
`sudo setsebool -P httpd_can_network_connect 1`
# 20. Reiniciar el servicio Nginx y PHP-FPM:
`sudo systemctl restart nginx`

`Sudo systemctl restart php-fpm`
# 21. Cambiar a modo Permisivo:
`sudo setenforce 0`
# 22. Nuevamente modificamos SELinux:
`sudo setsebool -P httpd_can_network_connect 1`
# 23. Ver los registros:
`sudo tail -f  /var/log/audit/audit.log`
# 24. Cambiar a aplicación estricta:
`sudo setenforce 1`