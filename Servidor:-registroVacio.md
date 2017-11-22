[Codigo](https://github.com/Gusgal03/video/blob/master/usr/server_registroVacio.png)

Esta funcion recibe un id y un clienteDesc que es el descriptor del cliente. Esta funcion sirve para saber si en la posicion id del archivo dataDogs.dat hay un espacio vacio(TRUE). Para ello se usaran las siguientes variables:
* returned que es entero para manipular los errores de las funciones de archivos y de la funcion send
* apuntadorAArchivoBinario que es un apuntador al archivo dataDogs.dat
* perroAux que es una estructura dogType donde se guardara la mascota de la posicion id y saber si alli hay un espacio vacio o no

Se abre el archivo dataDogs.dat en modo lectura y se verifica el error. Despues se posiciona el puntero apuntadorAArchivoBinario en la posicion del id por medio de la funcion fseek y se verifica el error. Luego se lee el dato en esta posicion por medio de fread y se guarda en perroAux, se verifica que el atributo edad sea diferente a -1, con esto se sabra si alli hay alguna mascota ingresada(FALSE) o no(TRUE). Se envia un 1 al cliente si alli no hay alguna mascota y un 0 si alli hay una mascota, asimismo se retorna el TRUE o FALSE correspondiente