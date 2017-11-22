Esta funcion sirve para recibir el numero de registros existentes del archivo dataDogs.dat por medio del servidor. Para ello, se espera a que el servidor haga un send con el valor del numero de registros existentes en el archivo, el cual se recibe con un recv y se almacena en nRegistrosExistentes. Mas tarde, se verifica el error y se retorna nRegistrosExistentes. Este es su codigo:


long nRegistrosExistentes(int clienteDesc){

		int returned;

		long nRegistrosExistentes=0;

		returned=recv(clienteDesc,&nRegistrosExistentes,sizeof(nRegistrosExistentes),0);

		if(returned==-1){

			perror("Error en nRegistrosExistentes: recv(nRegistrosExistentes)");

			exit(-1);	

		}

		return nRegistrosExistentes;
}