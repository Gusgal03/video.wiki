 **Manual de uso**

Consideraciones:
* Al ejecutar el programa debe de hacerse en un entorno con sistema operativo linux
* Para ejecutar un cliente es necesario tener una terminal servidor en ejecución 
* La aplicación cuenta con diferentes funciones establecidas para que el usuario pueda interactuar con ellas

Ejecutando el Servidor:
* Debemos primero abrir la terminal de linux en el computador que deseamos que simule el servidor
* Localizamos el ejecutable "p2-dogServer" y lo ejecutamos escribiendo el comando ./p2-dogServer
* Aparecerá en la terminal el mensaje "Ejecutando servidor . . ." el cual nos esta informando el servidor esta listo para usarse!
* Si un usario se conecta la terminal nos mostrara el mensaje "Cliente (numero del cliente) esta en (Accion que esta ejecutando el cliente actalmente) . . ."

Ejecutando Clientes
* Deberá usarse un computador diferente al cual se esta usando como servidor, el cual tenga como SO linux
* Para ejecutar el cliente abrimos la terminal de linux
* Localizamos el ejectuble "p2-dogClient"  y lo ejecutamos escribiendo el comando ./p2-dogClient
* Si todo sale correctamente nos mostrara un MENU llamado Veterinaria, esto nos indica que la conexion entre el cliente el servidor y el cliente ha sido exitosa y esta listo para usarse.

Que podremos hacer con el cliente una vez esta conectado con el servidor?
* El MENU nos informara que tenemos las siguientes opciones, preguntando que desamos hacer
1. Ingresar registro
          - Se le pedirá al usuario una serie de datos para completar el registro, en caso de estar correctamente diligenciados se le enviara al servidor para su posterior guardado en la base de datos y se le informara al cliente que el registro fue creado exito
2. Ver registros (Historia Clínica)
          - Al ingresar se le informara el numero de registros existentes y se le preguntara que ID desea consultar
            se deberá ingresar el numero del registro y este consultara con el servidor si el registro existe y en caso de          
            encontrarlo no lo mostrara en pantalla y preguntara si queremos abrir la historia clínica de este registro
3. Borrar registro
          - Al ingresar se le informara el numero de registros existentes y se le preguntara que registro desea borrar, 
            siendo este seleccionado por el ingreso de su ID
4. Buscar registro (No. registros existentes)
          - Al ingresar se le pregunta al usuario que registros desea buscar, pidiéndole insertar el nombre del registro
            este enviara el nombre que desea consultar al servidor, y el servidor en caso de encontrar registros que concuerden con la búsqueda los retorna al cliente mostrando también su respectivo ID
5. Salir
          - Finalizara la ejecución 
* Para ingresar en cualquiera de las opciones deberemos escribir el numero de la opción que queremos ejecutar
