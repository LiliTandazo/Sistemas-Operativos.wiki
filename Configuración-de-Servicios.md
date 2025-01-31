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

![image](https://github.com/user-attachments/assets/9cebc3d2-07c0-45fb-addc-80d12f4b45e3)

* Luego en **Selección de Software** elegimos **Server with GUI**

![image](https://github.com/user-attachments/assets/e44fb773-66b1-44af-8801-83f13c859a3e)

* En la opción **Destino de la Instalación** seleccionamos el disco.

![image](https://github.com/user-attachments/assets/4f674f5b-8a39-4f55-b46f-abc575236ca1)

* Luego creamos un **Usuario y Contraseña**.

![image](https://github.com/user-attachments/assets/77ff00af-eb0a-4b21-bad6-327dcb1b9588)

![image](https://github.com/user-attachments/assets/f2b3ec42-872c-4f0f-aff4-4c711dcc59b7)

* Una vez configurado todo procedemos a la **instalación y reiniciar el sistema**.

![image](https://github.com/user-attachments/assets/2da9b173-b631-4d68-9317-40a1e85cdbd1)

* Finalmente se mostrará la interfaz de inicio indicando la instalación realizada con éxito.

![image](https://github.com/user-attachments/assets/aec20e5f-5903-4bd4-bca6-e338ff793398)

# **Instalación del Servidor DNS**
* Instalamos **BIND y Utilidades**

`sudo dnf install bind bind-utils -y`

![image](https://github.com/user-attachments/assets/f45d9523-36be-42e4-a20e-5428673bad7b)

`sudo dnf install nginx -y`

![image](https://github.com/user-attachments/assets/2d2f3e00-2c9c-4f53-bf3a-8e475c07d273)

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

![image](https://github.com/user-attachments/assets/22c68df6-bde2-48be-ab8d-5c8876ebb92d)


`sudo named-checkzone TechOrders.local /var/named/TechOrders.local.zone`
![image](https://github.com/user-attachments/assets/7686ef08-657f-4bfc-8bbb-57395a4a9583)

`sudo nano /etc/named.conf`

![image](https://github.com/user-attachments/assets/781b9a2d-70c2-486e-8354-23162507c385)

listen-on port 53 { any; };

allow-query { any; };

![image](https://github.com/user-attachments/assets/84a5c5fe-109f-4659-8d07-5550580001ab)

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

![image](https://github.com/user-attachments/assets/8166b141-2b2a-472a-a3d0-e0a6a4d3fa3e)

`sudo systemctl stop firewalld`

`sudo systemctl disable firewalld`

![image](https://github.com/user-attachments/assets/4a6a6814-dc18-4ce2-86a3-98cdb77dda35)

`sudo firewall-cmd –state`

`sudo systemctl status firewalld`

![image](https://github.com/user-attachments/assets/8c01c476-ce3f-4a17-94cf-406328d1e5cd)

`firewall-cmd –list-port`

![image](https://github.com/user-attachments/assets/3b2eb5fb-2cde-45eb-b8c2-a48559bcda0a)

`sudo nano /etc/ssh/sshd_config`

![image](https://github.com/user-attachments/assets/d20885d6-1493-4e48-811c-64e77da0ac06)

![image](https://github.com/user-attachments/assets/1e2e05cd-2b64-4bb4-80b8-e738531f25e7)

`sudo semanage port -a -t ssh_port_t -p tcp 2362`

`sudo systemctl restart sshd`

`sudo systemctl status sshd`

![image](https://github.com/user-attachments/assets/66b96c7f-976e-4e3d-b9e3-a7cd97dcd4bb)
