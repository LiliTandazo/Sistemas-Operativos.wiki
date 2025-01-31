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

`sudo named-checkzone TechOrders.local /var/named/TechOrders.local.zone`
![image](https://github.com/user-attachments/assets/7686ef08-657f-4bfc-8bbb-57395a4a9583)

