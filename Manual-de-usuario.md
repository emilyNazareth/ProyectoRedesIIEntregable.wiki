Una vez descargado el proyecto en su computador debe realizar una serie de pasos que se le detallaran a continuación para poder ejecutarlo:
## Ejecutar el servidor FTP

 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)

2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama ServerFTP  

![alt text](https://i.ibb.co/KxZQdQG/1.png)

3.Al extender el árbol dando doble click sobre ServerFTP seleccione Source Packages->serverftp->Server.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/GsLYWJv/2.png)

4. Se desplegara una ventana como la que se muestra a continuación

![alt text](https://i.ibb.co/YXB4NyL/4.png)

5. Presione el botón que dice Start y ahora se mostrara deshabilitado , esto significa que el servidor ya esta corriendo 

![alt text](https://i.ibb.co/4p3rHTT/5.png)

6. El siguiente paso es crear los usuarios para eso utilizaremos la seccion Create User, en **Username **indique el nombre que usted desee ponerlo al usuario y en el campo **Password **digite la contraseña que desee luego presione el botón Create, al hacerlo los campos volverán a estar en blanco lo cual indica que su usuario ya fue creado

![alt text](https://i.ibb.co/nRt4d3r/6.png)

7.Para verificar que su usuario se creo correctamente puede ir a el escritorio de su computadora ahí encontrara una carpeta con el nombre ftp 

![alt text](https://i.ibb.co/kDPHcLz/7.png)

8.Adentro una carpeta con el nombre que usted dígito a la hora de crear el usuario 
 
![alt text](https://i.ibb.co/KjhzyG1/8.png)1. 

## Ejecutar el cliente
 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)


2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama ClienteFtp

![alt text](https://i.ibb.co/vqzd88L/9.png)

3.Al extender el árbol dando doble click sobre FTPServer seleccione Source Packages->cliene->Cliente.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/py8fTFv/10.png)

4. Se desplegara una ventana como la que se muestra a continuación 

![alt text](https://i.ibb.co/LgJ1Tjs/11.png)


5.El campo **user **corresponde al nombre con el que creo previamente en el FTPServer, en este caso seria test o el que usted ingreso cuando lo creo y en el campo **pass**  la contraseña que le asigno al usuario cuando lo creo anteriormente y luego presione el botón Log in, con esto hemos logrado conectarnos a nuestro FTPServer y nos mostrara un mensaje en caso de que la conexión fue exitosa 

![alt text](https://i.ibb.co/MsX32k8/12.png)


6. Si al presionar Log In el mensaje que muestra es el siguiente:

![alt text](https://i.ibb.co/J3dKRwq/13.png)

**Asegúrese de que ingreso los mismos datos  de username y password que uso a la hora crear el usuario en el FTPServer ** ya que uno de los dos campos no coinciden 

7. Lo que esta indicando la flecha de color rojo al lado izquierdo corresponde a la carpeta que carga por defecto de nuestro computador en este caso documentos por otro lado lo que esta indicando la flecha de color morado a la derecha hace referencia a la carpeta cuyo nomnbre es el del usuario con le que se hizo log in de momento vacía porque no contiene ningún archivo

![alt text](https://i.ibb.co/2nPGYzx/14.png)

8. Para subir un archivo es decir pasar un archivo ubicado en documentos a nuestra carpeta de usuario se hace de la siguiente manera:
     
8.1 Doble click sobre la carpeta Documents 
8.2 Para seleccionar el archivo que desea subir solo búsquelo y luego  click  
8.3 Por ultimo presione el botón Subir 

![alt text](https://i.ibb.co/4RLcVRm/15.png)

Luego de mostrarle el mensaje podrá del lado derecho dar doble click a la carpeta y encontrará el archivo que acaba de subir, puede repetir el procedimiento en caso de querer subir mas archivos a la carpeta del usuario

![alt text](https://i.ibb.co/sb5Tvd4/16.png)

9. En caso de querer enviar cosas que están en la carpeta del usuario a la carpeta Documents de nuestro computador debe hacer lo siguiente:
9.1 Doble click para extender la carpeta del usuario y ver su contenido
8.2 Para seleccionar el archivo que desea subir solo búsquelo y luego  click  
8.3 Por ultimo presione el botón Descargar 

![alt text](https://i.ibb.co/PQh0SLm/17.png)

En este caso se selecciono el archivo con el nombre iisstart.html que se subió previamente y se envió a la carpeta Documents

En la interfaz se observara el siguiente mensaje presione OK

![alt text](https://i.ibb.co/smFN9fx/18.png)

10.Al extender la carpeta Document podrá observar donde aparece el archivo iisstart.html que acaba de enviar 

![alt text](https://i.ibb.co/dk8b1ry/19.png)

11. En caso de querer ingresar con otro usuario puede presionar el boton Log out y repetir todo el proceso desde el punto 5 de la seccion Ejecutar el cliente

![alt text](https://i.ibb.co/DLcLS0B/20.png)

12.Para cerrar la aplicación solo debe dar click en la x ubicada en la parte superior derecha de la ventana

![alt text](https://i.ibb.co/Ms2z7nf/21.png)

13.Para detener el servidor se hace de la misma manera solo debe dar click en la x ubicada en la parte superior derecha de la ventana y ya el servidor dejara de correr 

![alt text](https://i.ibb.co/JtRNPy4/22.png)



 


