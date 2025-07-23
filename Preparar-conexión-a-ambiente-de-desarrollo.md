# Herramientas necesarias 

Para poder conectarse al ambiente de desarrollo usted necesita las siguientes herramientas

1. [Visual Studio Code](https://code.visualstudio.com/) <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/3a664ecb-802e-4529-a474-bfb590771649" />
> * Extensión "Remote - SSH" de Microsoft.
> 
<img width="787" height="142" alt="image" src="https://github.com/user-attachments/assets/68fb42ea-94e9-4ff8-b919-8642b902a54c" />

# Conexión

Para realizar la conexión debe conectarse remotamente por SSH con su usuario al servidor asignado. 

```
ssh <username>@<serverIPAddress> -p <portNumber>
```

Así que, si por ejemplo su usuario fuera "estudiante" y la ip de su servidor "10.10.10.10" y la conexión esta habilitada en el puerto 8001
```
ssh estudiante@10.10.10.10 -p 8001
```

Para realizar la conexión, **una vez haya instalado la extensión necesaria** diríjase a la pestaña "Remote explorer".

<img width="956" height="479" alt="image" src="https://github.com/user-attachments/assets/dce4800a-a47e-4888-8bd8-096477ff2e2c" />

Allí puede crear una nueva conexión agregando una nueva sesión remota.

<img width="954" height="479" alt="image" src="https://github.com/user-attachments/assets/71c717af-6649-4912-9238-704f8c1107ad" />

Allí escriba el comando de conexión por ssh para generar la conexión.

<img width="954" height="482" alt="image" src="https://github.com/user-attachments/assets/5946080c-c65a-4869-a598-c5e9f8f1c090" />



