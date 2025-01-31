Welcome to the Grupo 6 wiki!
# **Creación de la Máquina Virtual**
* Primero definimos el nombre del sistema operativo **Servidor CentOS Stream9** 

![Imagen1](https://github.com/user-attachments/assets/e11fa430-5a63-4f78-b059-3fe5f646a251)

* Luego pasamos a la sección de **hardware** donde seleccionamos la cantidad de memoria y el procesador que vamos a usar en nuestra VM
![image](https://github.com/user-attachments/assets/1708347d-3df0-4bb7-9de4-d66847b93618)

* Lo siguiente pasamos a la sección de **disco duro** y creamos el disco duro virtual y creamos nuestra VM.
![image](https://github.com/user-attachments/assets/667396ae-979f-4f39-a6f2-d3e1f20823ef)

# **Instalación de CentOS Stream 9**
* Iniciamos nuestra MV.

![image](https://github.com/user-attachments/assets/5a6ebeda-7918-457b-a734-96d4d6dea65f)

* Elegimos el idioma para la instalación.

* Luego en **Selección de Software** elegimos **Server with GUI**

* En la opción **Destino de la Instalación** seleccionamos el disco.

![image](https://github.com/user-attachments/assets/4f674f5b-8a39-4f55-b46f-abc575236ca1)

* Luego creamos un **Usuario y Contraseña**.

* Una vez configurado todo procedemos a la **instalación y reiniciar el sistema**.

![image](https://github.com/user-attachments/assets/2da9b173-b631-4d68-9317-40a1e85cdbd1)

* Finalmente se mostrará la interfaz de inicio indicando la instalación realizada con éxito.

![image](https://github.com/user-attachments/assets/aec20e5f-5903-4bd4-bca6-e338ff793398)

# **Instalación del Servidor DNS**
* Instalamos **BIND y Utilidades**

`sudo dnf install bind bind-utils -y`

![image](https://github.com/user-attachments/assets/f45d9523-36be-42e4-a20e-5428673bad7b)

`sudo dnf install nginx -y`

* Configuramos **BIND**

`sudo nano /var/named/TechOrders.local.zone`

$TTL 86400

@   IN  SOA     ns1.TechOrders.local. admin.TechOrders.local. (
              
2025012501 ; Serial
             
 3600       ; Refresh
             
 1800       ; Retry
              
1209600    ; Expire
             
 86400 )    ; Minimum TTL
      
IN  NS      ns1.TechOrders.local.

ns1  IN  A       192.168.18.249

odoo IN  A       192.168.18.249

wordpress IN  A  192.168.18.249

telefonia IN  A  192.168.18.249

`sudo named-checkzone TechOrders.local /var/named/TechOrders.local.zone`

`sudo nano /etc/named.conf`

![image](https://github.com/user-attachments/assets/781b9a2d-70c2-486e-8354-23162507c385)

listen-on port 53 { any; };

allow-query { any; };

`sudo systemctl restart named`

`sudo systemctl enable named`

`sudo systemctl status named`

![image](https://github.com/user-attachments/assets/009da506-3f0d-4c79-ac5b-512ee1adfeff)

# **Instalación del Servidor SSH**

* Instalar el paquete OpenSSH Server:

`sudo dnf install openssh-server`

![image](https://github.com/user-attachments/assets/84bad81d-c5ac-4d03-8141-3dc6807a6731)

* Verifica que el servicio esté funcionando. Habilita el servicio que inicie automáticamente al arrancar el sistema. Inicia el Servicio SSH.

`sudo systemctl enable sshd`

`sudo systemctl status sshd`

`sudo systemctl start sshd`

`sudo systemctl stop firewalld`

`sudo systemctl disable firewalld`

`sudo firewall-cmd –state`

`sudo systemctl status firewalld`

`firewall-cmd –list-port`

`sudo nano /etc/ssh/sshd_config`

![image](https://github.com/user-attachments/assets/1e2e05cd-2b64-4bb4-80b8-e738531f25e7)

`sudo semanage port -a -t ssh_port_t -p tcp 2362`

`sudo systemctl restart sshd`

`sudo systemctl status sshd`

![image](https://github.com/user-attachments/assets/66b96c7f-976e-4e3d-b9e3-a7cd97dcd4bb)

# **Instalación del Servidor Apache**

`sudo dnf install httpd`

![image](https://github.com/user-attachments/assets/8e1d3601-cc80-4b66-98a7-bdd4a4fe201a)

`sudo systemctl start httpd`

`sudo systemctl enable httpd`

`sudo systemctl status httpd`

![image](https://github.com/user-attachments/assets/34204d57-068d-4e5b-8cd1-5e09d82f929e)

# **Instalación del Servidor Multimedia Kodi usando Flatpak**

* Actualizar paquetes del sistema.

`sudo dnf clean all`

`sudo dnf update -y`

* Habilitar el repositorio EPEL.

`sudo dnf install epel-release -y`

* Instalar dependencias multimedia.

`sudo dnf install ffmpeg sqlite taglib -y`

* Cambiar a Usuario con Privilegios de Administrador.

`sudo -`

* Instalar Kodi con Flatpak.

`sudo flatpak install flathub tv.kodi.Kodi`

![image](https://github.com/user-attachments/assets/405544a3-bf34-44a5-a55d-95a6c08ba746)

![image](https://github.com/user-attachments/assets/27799c4d-8c1d-4ad0-89b2-3d294e4c1e3b)

* Configurar Permisos Adicionales.

`sudo flatpak override tv.kodi.Kodi --share=network`

* Dar acceso a una carpeta específica.

`sudo flatpak override tv.kodi.Kodi --filesystem=/ruta/a/tu/carpeta`

* Verificar Dependencias de Flatpak.

`sudo dnf install flatpak`

* Asegúrate también de que Flathub está configurado como un repositorio remoto válido.

`sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

* Actualiza las aplicaciones y dependencias Flatpak.

`sudo flatpak update`

* Ejecutar Kodi.

`flatpak run tv.kodi.Kodi`

![image](https://github.com/user-attachments/assets/ed49c1a8-dc48-4f5e-a4b7-7e1b7560c19c)

# **Instalación del Servidor de Correo Posfixt+Dovecot**

`su -`

`dnf -y install postfix`

![image](https://github.com/user-attachments/assets/373f7665-007e-4772-983e-65c12526e61f)

`dnf -y install dovecot`

`nano /etc/postfix`

#myhostname = host.domain.tld

myhostname = localhost.localdomain

mydomain = nicolasgrupo6.org

myorigin = $myhostname

#myorigin = $mydomain

inet_interfaces = all

#inet_interface = $myhostname

#inet_interface = $myhostname, localhost

#inet_interface = localhost

# Enable IPv4, and IPv6 if supported

inet_protocols = ipv4

mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain

mynetworks = 192.168.18.249/24

#home_mailbox = Mailbox

home_mailbox = Maildir/

smtpd_banner = $myhostname ESMTP

`sudo vim main.cf`

smtp_tls_CApath = /etc/pki/tls/certs

smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt

meta_directory = /etc/postfix

shlib_directory = /usr/lib64/postfix

smtpd_sasl_type = devecot

smtpd_sasl_path = private/auth

![image](https://github.com/user-attachments/assets/4bd0060d-34c3-467e-aacb-fb3951afb9c6)

`sudo systemctl restart dhcpd`

`sudo systemctl restart named`

`sudo systemctl restart vsftpd`

`sudo systemctl restart httpd`

`sudo systemctl enable –now postfix`

`firewall-cmd –add-service=smtp`

`firewall-cmd –runtime-to-permanent`

`sudo systemctl restart firewalld`

`firewall-cmd –list-all`

`sudo systemctl restart postfix`

`sudo systemctl status postfix`

`cd /etc/devecot`

`cp devecot.conf devecot.conf.orig`

`sudo vim devecot.conf`

listen = *

disable_plaintext_auh = yes

auth_mechanisms = plain login

# <doc/wiki/MailLocation.txt>

#

mail_location = maildir:~/Maildir

# Postfix smtp-auth

unix_listener /var/spool/postfix/private/auth {
	
  mode = 0666
	
  user = postfix
	
  group = postfix
}

ssl = yes

`sudo systemctl status firewalld`

`sudo systemctl enable –-now dovecot`

`firewall-cmd --add-service=pop3`

`firewall-cmd –add-service=imap`

`firewall-cmd –runtime-to-permanent`

`sudo yum –y install s-nail`

`sudo reboot`

`su-`

`cd /etc`

![image](https://github.com/user-attachments/assets/06645491-3334-4598-aa6b-3df17fb1b517)

`echo ‘export MAIL=$HOME/Maildir’ >> /etc/profile.d/mail.sh`

`useradd DTenemaza`

`useradd FGallegos`

`useradd BCabrera`

`passwd DTenemaza`

`passwd FGallegos`

`passwd BCabrera`

`su DTenemaza`

`su FGallegos`

`su BCabrera`

`mail [DTenemaza@nicolasgrupo6.org](mailto:DTenemaza@nicolasgrupo6.org)`

`su DTenemaza`

`mail [FGallegos@nicolasgrupo6.org](mailto:FGallegos@nicolasgrupo6.org)`

`su FGallegos`

`mail [BCabrera@nicolasgrupo6.org](mailto:BCabrera@nicolasgrupo6.org)`

![image](https://github.com/user-attachments/assets/c6bc15d1-eaeb-40f6-b444-c55a98c14f80)

# **Instalación de Issabel**

![image](https://github.com/user-attachments/assets/ff17d9dd-41c3-4403-bbf9-1d43506c36b1)

* Creacion de la contrasena de la base de datos MariaDB.

* Creacion de la contrasena para Issabel.

* Idioma, Puerto.

* Instalacion completa.

![image](https://github.com/user-attachments/assets/901efa04-6b4a-451d-9634-7227111f6905)

![image](https://github.com/user-attachments/assets/f7cc7480-73c9-43f7-abd9-9fdf519a0748)

# **Instalación del Servidor Issabel VoIP**

`sudo dnf update`

`sudo dnf install httpd mariadb-server php php-mysql php-gd php-pear php-mbstring php-xml`

`sudo dnf install php-mysqlnd`

`sudo dnf install httpd mariadb-server php php-mysql php-gd php-pear php-mbstring php-xml`

![image](https://github.com/user-attachments/assets/3a95d66e-eac5-49e2-8e6c-80d769f992eb)

`systemctl start httpd`

`sudo systemctl status httpd`

`sudo systemctl start mariadb`

`sudo systemctl status mariadb`

`sudo mysql_secure_installation`

`wget http://repo.issabel.org/issabel4-netinstall.sh`

![image](https://github.com/user-attachments/assets/0d5e95c6-7940-4f19-a04a-b389c7878b5e)

