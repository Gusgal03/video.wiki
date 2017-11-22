[Codigo](https://github.com/Gusgal03/video/blob/master/usr/server_existenRegistros.png)

Esta funcion sirve para verificar que por lo menos hay un registro en el archivo dataDogs.dat(TRUE) y por lo tanto se puede hacer una accion de borrado, asimismo se notifica este resultado al cliente. Para ello se usaran las siguientes instancias:
* returned que es un entero que recibe los resultados de las funciones de manipulacion de archivos y de send para verificar el error
* enviar que es un entero que tiene valor 1 para enviar TRUE al cliente y 2 para enviar FALSE al cliente. Este valor es el enviado al cliente para saber el estado del archivo.
* i que es un long para iterar
* apuntadorAArchivoBinario que es un apuntador al archivo dataDogs.dat
* clienteDesc que es un parametro de la funcion que tiene el numero del descriptor del cliente

Se abre el archivo dataDogs.dat en modo rb y se leen todas las estructuras por medio de un for. Si se encuentra que alguna tiene el atributo edad diferente a -1 significa que alli hay una mascota ingresada y por lo tanto la funcion debe retornar TRUE, se pone el valor de 1 a enviar y se envia al cliente por medio de un send.

Si se salio del for anterior es porque todas las estructuras tenian el valor de -1 en la edad y por lo tanto estaban vacias, entonces se pone 2 en enviar y se envia este valor al cliente por medio de un send, ademas se retorna FALSE