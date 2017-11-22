[Codigo](https://github.com/Gusgal03/video/blob/master/usr/server_noExistenRegistros.png)

Esta funcion sirve para verificar que en el archivo dataDogs.dat hay por lo menos un registro vacio(TRUE) o no lo hay(FALSE) y notificar al cliente de esto. Para ello se usaran las siguientes instancias:
* returned que es un entero que guarda el valor retornado por las funciones para manipular ficheros y por las funcion send
* apuntadorAArchivoBinario que es un apuntador al archivo dataDogs.dat
* i que es un long para iterar
* clienteDesc que tiene el valor del descriptor del cliente

Se abre el archivo dataDogs.dat en modo lectura binaria, se verifica el error, despues se itera en cada estructura y si es encuentra una que tenga edad=-1 es porque alli hay un espacio vacio entonces inmediatamente se retorna falso y se envia al cliente la cadena '0' indicando falso. Si se leen todas las estructuras y no se ha retornado falso es porque todas tienen una edad diferente a -1 entonces no hay espacios vacios, por lo tanto se retorna verdadero y se envia al cliente la cadena '1' indicando verdadero