Esta funcion retorna TRUE si dado un id enviado al servidor antes de esta funcion, alli hay un registro vacio(TRUE) o no(FALSE). Se espera a que el servidor haga los calculos y se recibe una cadena '1' en caso de TRUE o '0' en caso de FALSE, esta se guarda en un buffer dado como argumento en la funcion. Este es el codigo de la funcion:

bool registroVacio(int clienteDesc,char buffer[128]){

	int returned;

	returned=recv(clienteDesc,buffer,128,0);

	if(returned==-1){

		perror("Error en registroVacio: recv(buffer)");

		exit(-1);	

	}

	if(buffer[0]=='1'){

		return true;

	}else if(buffer[0]=='0'){

		return false;

	}else{

		printf("\n\nError!!!\n\n");

		return false;

	}

	
}