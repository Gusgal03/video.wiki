Mediante los programas p2-dogClient.c y p2-dogServer.c, se gestiona los registros de mascotas de una veterinaria. Estos registros son almacenados en el disco, el servidor recibe peticiones de los clientes a través de la red para realizar solicitudes de insertar, leer, borrar y buscar. Al entrar en ejecución el servidor publica únicamente las peticiones que se están ejecutando con los clientes, se limita a gestionar las operaciones con los clientes y estas operaciones son almacenadas en serverDogs.log que han ocurrido. El número de clientes que se pueden conectar al servidor son 32, predefinido el puerto 3535.
En el cliente se muestra un menú donde:
1. Ingresar registro. Al ingresar pide uno a uno, los campos de un registro. Después, se muestran los datos ingresados en pantalla y se pide una confirmación. Al confirmar se ingresa el registro creado en la estructura dataDogs.dat por medio de un socket y una funcion tipo send(), y si no se confirma, se notifica al usuario y no se ingresa nada al archivo binario. Después se regresa al menú.

2. Ver registro. Al ingresar pide un numero que será el número de registro asociado a una mascota ingresada anteriormente. Se pide una confirmación para abrir la historia clínica de esta mascota, si se confirma se envia el identificador del registro al servidor por medio de un send() y se abre un archivo txt con la historia clínica y sino, se notifica al usuario y se vuelve al menú.

3. Borrar registro. Al ingresar se pide al usuario un número que corresponde al identificador que se quiere borrar, se verifica que el identificador sea valido y se pide una confirmación, si se confirma se envia el identificador al servidor por medio de un send() y este se encarga de borrar la estructura correspondiente, sino se confirma se notifica al usuario. Despues se vuelve al menú.
 
4. Buscar registro. Solicita una cadena de caracteres a buscar en los campos
nombre de los registros. Muestra todos los registros que coincidan
completamente con el nombre. No se distingue mayúsculas de minúsculas.
Se cuentan la cantidad de registros existentes en dataDogs.dat y este dato es enviado al cliente donde lo recibe y publica. Recibe el nombre de la mascota junto a la raza y el tipo, recordando que es indistinguible para el sistema las mayúsculas y minúsculas y es enviado de vuelta, revisa en dataDogs.dat las coincidencias que existen, en caso de existir regresa la información de este al cliente donde lo publica. 

5. Salir. Se cierra la conexión existente del cliente con el servidor y se cierra también el socket  donde se da un mensaje donde se termina la conexión. 

Cuando una opción es digitada en el cliente, esta es enviada al servidor a fin de iniciar su gestión, la transferencia de procesos se hará mediante la escritura directa de la estructura. La transferencia se hace carácter por carácter.
A continuacion se muestran diagramas donde se muestran las peticiones que puede hacer cada programa:

      *[Cliente](https://github.com/Gusgal03/video/blob/master/client.jpeg)

      *[Servidor](https://github.com/Gusgal03/video/blob/master/server.jpeg)