Una vez descargado el proyecto en su computador debe realizar una serie de pasos que se le detallaran a continuación para poder ejecutarlo:
## Ejecutar el servidor 

 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)

2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama Server  

![alt text](https://i.ibb.co/c26KrVP/2.png)

3.Al extender el árbol dando doble click sobre Server seleccione Source Packages->server->ServerDropbox.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/VBLMr1t/2.png)

4. Se desplegara una ventana como la que se muestra a continuación

![alt text](https://i.ibb.co/M1N7Rrt/3.png)

5. Presione el botón que dice Start y ahora se mostrara deshabilitado , esto significa que el servidor ya esta corriendo 

![alt text](https://i.ibb.co/HXCN1yF/4.png)

6. El siguiente paso es crear los usuarios para eso utilizaremos la sección Create User, en **Username **indique el nombre que usted desee ponerlo al usuario y en el campo **Password **digite la contraseña que desee luego presione el botón Create, al hacerlo los campos volverán a estar en blanco lo cual indica que su usuario ya fue creado
-------foto de usuarios y contraseña 
![alt text](https://i.ibb.co/nRt4d3r/6.png)

7.Para verificar que su usuario se creo correctamente puede ir a el escritorio de su computadora ahí encontrara una carpeta con el nombre NubeFTP

![alt text](https://i.ibb.co/2WDNpMz/3.png)

8.Adentro una carpeta con el nombre que usted dígito a la hora de crear el usuario 
 
![alt text](https://i.ibb.co/zb1mdfF/4.png)

## Ejecutar el cliente
 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)


2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama Cliente

![alt text](https://i.ibb.co/k0Q20rh/5.png)

3.Al extender el árbol dando doble click sobre Cliente seleccione Source Packages->cliente->Cliente.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/VDswFsp/6.png)

4. Se desplegara una ventana como la que se muestra a continuación 

![alt text](https://i.ibb.co/KLmYrQ6/7.png)


5.El campo **user **corresponde al nombre con el que creo previamente en el ServerFTP, en este caso seria test o el que usted ingreso cuando lo creo y en el campo **pass**  la contraseña que le asigno al usuario cuando lo creo anteriormente y luego presione el botón Log in, con esto hemos logrado conectarnos a nuestro ServerFTP 

![alt text](https://i.ibb.co/pyL4bVh/9.png)


6. Si al presionar Log In el mensaje que muestra es el siguiente:

![alt text](https://i.ibb.co/HYFyttC/10.png)

**Asegúrese de que ingreso los mismos datos  de username y password que uso a la hora crear el usuario en el Server FTP  ** ya que uno de los dos campos no coinciden 

7. Podemos observar que en nuestro escritorio se creó una carpeta llamada Dropbox y el nombre del user que ingresamos, en este caso seria Dropbox test ya que ha sido el usuario con el que he ingresado 

![alt text](https://i.ibb.co/Krsb8Z1/11.png)

8. Para subir un archivo a tu dropbox basta con copiar en la carpeta Dropbox test(tu carpeta) los archivos o arrastrarlos, inmediatamente estos datos apareceran en la Nube de  nuestro server      


12.Para cerrar la aplicación cliente solo debe dar click en la x ubicada en la parte superior derecha de la ventana

![alt text](https://i.ibb.co/tpJXXHV/12.png)

13.Para detener el servidor se hace de la misma manera solo debe dar click en la x ubicada en la parte superior derecha de la ventana y ya el servidor dejara de correr 

![alt text](https://i.ibb.co/JtRNPy4/22.png)
