[Codigo](https://github.com/Gusgal03/video/blob/master/usr/server_nRegistrosExistentes.png)

Esta es una funcion que busca en el archivo dataDogs.dat cuantos archivos existentes hay, guarda este numero y lo envia al cliente y asimismo lo retorna en la funcion, usa las siguientes instancias:
* apuntadorAArchivoBinario que es un apuntador al archivo dataDogs.dat
* returned que es un entero que guarda el valor retornado por las funciones para manipular el fichero y la funcion send. Sirve unicamente para validar errores
* nRegistrosExistentes que es un long donde se guardara el valor a retornarde la funcion
* clienteDesc que es descriptor del cliente que esta pidiendo esta funcion

Se abre el archivo dataDogs.dat en modo lectura binaria y se valida el error. Despues, se leen cada una de las estructuras en el archivo y se verifica si la edad es diferente a -1, si es asi, significa que en esa estructura leida hay una mascota y por lo tanto se debe sumar en uno nRegistrosExistentes. Asi sea hace para cada una de las estructuras. Despues se cierra el archivo dataDogs.dat.

Se envia el valor de nRegistrosExistentes al cliente por medio de un send y se verifica el error. Despues se retorna nRegistrosExistentes