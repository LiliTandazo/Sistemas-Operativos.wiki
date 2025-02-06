# 1. Instalación del repositorio de PostgreSQL:
`sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-$(rpm -E %{rhel})-x86_64/pgdg-redhat-repo-latest.noarch.rpm`
# 2. Deshabilitar el módulo de PostgreSQL:
`sudo dnf -qy module disable postgresql`
# 3. Instalar el Servidor y la Versión 15 de PostgreSQL:
`sudo dnf install -y postgresql15 postgresql15-server`
# 4. Iniciar un nuevo clúster de base de datos en PostgreSQL Versión 15:
`sudo /usr/pgsql-15/bin/postgresql-15-setup initdb`
# 5. Reiniciar y Verificar el estado de PostgreSQL Versión 15:
`sudo systemctl enable postgresql-15`

`sudo systemctl start postgresql-15`

`sudo systemctl status postgresql-15`
# 6. Iniciar sesión en una Shell:
`sudo -i -u postgres`

`psql`

`CREATE DATABASE odoo_db;

CREATE USER odoo_ntacuri WITH PASSWORD '78';

GRANT ALL PRIVILEGES ON DATABASE odoo_db TO odoo_ntacuri;

ALTER ROLE odoo_ntacuri SET client_encoding TO 'utf8';

ALTER ROLE odoo_ntacuri SET default_transaction_isolation TO 'read committed';

ALTER ROLE odoo_ntacuri SET timezone TO 'UTC';

exit`
# 7. Entramos en nano para editar el archivo:
`sudo nano /var/lib/pgsql/15/data/pg_hba.conf`
# 8. Iniciamos sesión de PostgreSQL:
`psql -U odoo_ntacuri -d odoo_db -W`
# 9. Creación de un Nuevo Usuario:
`sudo useradd -m -d /home/odoo_ntacuri -s /bin/bash odoo_ntacuri`
# 10. Crear un Directorio:
`sudo mkdir -p /home/odoo_ntacuri/odoo_env`
# 11. Cambiamos el Propietario y el Grupo de un Directorio:
`sudo chown -R odoo_ntacuri:odoo_ntacuri /home/odoo_ntacuri`
# 12. Cambiar al usuario odoo_ntacuri:
`sudo su - odoo_ntacuri`
# 13. Clonar el repositorio GitHub en una ubicación del sistema:
`git clone https://www.github.com/odoo/odoo --depth 1 --branch 16.0 /home/odoo_ntacuri/odoo_env/odoo`
# 14. Crear un entorno virtual en Python:
`python3 -m venv /home/odoo_ntacuri/odoo_env/venv`
# 15. Activar el entorno virtual en Python:
`source /home/odoo_ntacuri/odoo_env/venv/bin/activate`
# 16. Instalar las dependencias de un Proyecto de Python:
`pip install -r /home/odoo_ntacuri/odoo_env/odoo/requirements.txt`
# 17. Desactivamos y salimos del entorno virtual en Python:
`deactivate`

`exit`
# 18. Creamos un Nuevo Directorio en etc:
`sudo mkdir -p /home/odoo_ntacuri/odoo_env/etc`
# 19. Cambiar la Propiedad de Archivos y Directorios:
`sudo chown -R odoo_ntacuri:odoo_ntacuri /home/odoo_ntacuri/odoo_env/etc`
# 20. Entramos en nano para editar el archivo:
`sudo nano /home/odoo_ntacuri/odoo_env/etc/odoo.conf`

[options]

`addons_path = /home/odoo_ntacuri/odoo_env/odoo/addons

data_dir = /home/odoo_ntacuri/odoo_env/data

db_host = localhost

db_port = 5432

db_user = odoo_ntacuri

db_password = 78

db_name = odoo_db`
# 21. Creamos un Directorio en data:
`sudo mkdir -p /home/odoo_ntacuri/odoo_env/data`
# 22. Cambiar la Propiedad de Archivos y Directorios:
`sudo chown -R odoo_ntacuri:odoo_ntacuri /home/odoo_ntacuri`
# 23. Editamos en nano el archivo:
`sudo nano /etc/systemd/system/odoo.service`

[Unit]

Description=Odoo ERP

Documentation=https://www.odoo.com

After=network.target

[Service]

User=odoo_ntacuri

Group=odoo_ntacuri

ExecStart=/home/odoo_ntacuri/odoo_env/venv/bin/python3 /home/odoo_ntacuri/odoo_env/odoo/odoo-bin -c /home/odoo_ntacuri/odoo_env/etc/odoo.conf

StandardOutput=journal+console

[Install]

WantedBy=multi-user.target
# 24. Recargamos los Archivos del Sistema:
`sudo systemctl daemon-reload`
# 25. Habilitar, Arrancar e Iniciar el Servicio Odoo:
`sudo systemctl enable odoo`

`sudo systemctl start odoo`

`sudo systemctl status odoo`
# 26. Ingresamos con nuestra URL al Servicio Odoo:
`http://192.168.0.103:8069`

![image](https://github.com/user-attachments/assets/3238f524-bfd5-4960-8f40-ae1b15e6b7a0)
