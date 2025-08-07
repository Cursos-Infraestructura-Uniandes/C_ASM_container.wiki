# 1. Herramientas necesarias 

Para poder conectarse al ambiente de desarrollo usted necesitará las siguientes herramientas:

1. [Visual Studio Code](https://code.visualstudio.com/) <img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/3a664ecb-802e-4529-a474-bfb590771649" />
> * [Extensión "Remote - SSH" de Microsoft](https://github.com/Cursos-Infraestructura-Uniandes/C_ASM_container/wiki/Extensiones-de-VSCode)
> 
<img width="787" height="142" alt="image" src="https://github.com/user-attachments/assets/68fb42ea-94e9-4ff8-b919-8642b902a54c" />

# 2. Conexión

Para conectarse al servidor use SSH, para esto debe construir el siguiente comando (el cual será utilizado más adelante). El servidor, el puerto y el usuario serán indicados por el profesor del curso. 

```
ssh <username>@<serverIPAddress> -p <portNumber>
```

Así que, si por ejemplo su usuario fuera "estudiante" y la ip de su servidor "10.10.10.10" y la conexión esta habilitada en el puerto 8001, el comando se vería así:
```
ssh estudiante@10.10.10.10 -p 8001
```

Para realizar la conexión, **después de haber instalado la extensión necesaria** diríjase a la pestaña "Remote explorer" (como se indica en la figura siguiente).

<img width="956" height="479" alt="image" src="https://github.com/user-attachments/assets/dce4800a-a47e-4888-8bd8-096477ff2e2c" />

En la ventana desplegada, adicione una nueva conexión remota.

<img width="954" height="479" alt="image" src="https://github.com/user-attachments/assets/71c717af-6649-4912-9238-704f8c1107ad" />

A continuación, escriba el comando de conexión por ssh.

<img width="954" height="482" alt="image" src="https://github.com/user-attachments/assets/5946080c-c65a-4869-a598-c5e9f8f1c090" />

En el caso del ejemplo hipotético expuesto anteriormente, el comando de conexión sería: 

<img width="587" height="85" alt="image" src="https://github.com/user-attachments/assets/53d376df-c1d7-45b4-add1-e8b4aee1d4ea" />

Al conectarse, la extensión preguntará el tipo de sistema operativo del host remoto; seleccione la opción "Linux". Luego le preguntará si quiere aceptar el fingerprint del servidor, seleccione "yes". Finalmente, le pedirá la contraseña de su usuario. 

Si todos los datos son correctos se habrá conectado al ambiente de desarrollo y debería ver, en la parte inferior izquierda, que está conectado por SSH a la IP asignada. 

<img width="960" height="483" alt="image" src="https://github.com/user-attachments/assets/0f26f275-fe5c-4c51-a267-caeb33ef2c4a" />

## Conexión fuera de la universidad
El servidor es accesible desde fuera de la universidad. Si necesita conectarse desde otro lugar (su casa por ejemplo) debe conectarse por medio del proxy del departamento. Puede encontrar la guía de **conexión por SSH** en el contenido del curso, debe agregar al comando de conexión la especificación del proxy. 


# 3. Ver el espacio de trabajo

El servidor tiene preparada una carpeta de trabajo que puede utilizar para subir sus archivos y desarrollar sus programas. Para ingresar diríjase al explorador de archivos y seleccione "open folder".

<img width="963" height="479" alt="image" src="https://github.com/user-attachments/assets/50a79d7e-fec6-4fe4-84c0-61f511757901" />

Aparecerá una pequeña ventana mostrando el directorio home con su nombre de usuario ("testing" en la imagen). Seleccione la carpeta "work".

<img width="960" height="479" alt="image" src="https://github.com/user-attachments/assets/b3846e89-95e5-4957-a2de-6008bda24186" />

Podrá ver los archivos en la carpeta.  

Siga las instrucciones en el "README.md" para poder compilar y ejecutar sus programas en C. Para esto, necesitará utilizar la terminal. En caso de que no vea la terminal en su ventana, puede abrirla seleccionando en el menú superior "Terminal->New Terminal". También puede utilizar el comando (ctr+J) o en mac (⌘+J).

<img width="960" height="479" alt="image" src="https://github.com/user-attachments/assets/677ea061-3bf3-4e6b-ace2-9c42b4c47f3a" />


