Esta funcion retorna TRUE si hay por lo menos un registro existente en el archivo dataDogs.dat y FALSE si no hay nisiquiera un registro existente. Para ello, se tiene que comunicar con el servidor que envia 2(FALSE) si no hay ningun registro y 1(TRUE) si hay por lo menos uno. La respuesta se recibe por medio de un recv y se verifica el error correspondiente usando la variable entera returned. Este es su codigo:

bool existenRegistros(int clienteDesc,char buffer[128]){	

		int returned,recibido=-1;

		returned=recv(clienteDesc,&recibido,sizeof(recibido),0);

		if(returned==-1){

			perror("Error en existenRegistros: recv(buffer)");

			exit(-1);	

		}

		if(recibido==2){

			return false;

		}else if(recibido==1){

			return true;

		}else{

			return true;	

		}

}