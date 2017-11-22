## **Requerimientos de Negocio**
* Se desarrolla un sistema cliente servidor para una veterninaria que puede funcionar en una red LAN o internet.
* La interfaz del cliente es simple y por consola.
* Hacer uso de las funciones: insertar, leer, borrar y buscar registros.
* Crear un programa servidor, el cuál no mostrará ningún menú ni mensaje alguno. El servidor se limitará a gestionar las operaciones con los clientes y a guardar en un archivo llamado serverDogs.log un log de las operaciones que se estén realizando.
* Crear un programa cliente, el cuál mostrará un menú con las funciones: insertar, leer, borrar y buscar registros.
* Agrupar la información de un registro en la estructura dogT ype.
* Hacer uso de punteros y de memoria dinámica (malloc() - free() ).
* Por cada opción ejecutada, siempre se debe dar un mensaje de confirmación y solicitar cualquier tecla para continuar, antes de volver al menú.
* Las operaciones del sistema no requieren un extenso tiempo de respuesta, para ello se hace el uso de tabla hash.
* Los datos ingresados siempre son almacenados en un archivo llamado dataDogs.dat que reside en la carpeta desde donde se ejecute el programa.
* El número máximo de clientes que se pueden conectar al servidor es de 32.

## **Requerimientos de Usuario**

* Contar con uno o varios computador/es para trabajar.
* Solicitar y contar con todos los datos correspondientes, cuando desee ingresar una mascota.
* Contar con una conección a red (lan o internet) con el servidor.
* El ingreso a una historia clinica previamente pedida por el usuario.
