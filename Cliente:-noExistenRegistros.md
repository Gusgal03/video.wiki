Esta funcion retorna TRUE si no hay un espacio vacio en el archivo dataDogs.dat y FALSE si hay por lo menos un espacio vacio. Para ello, tiene que esperar a que el servidor haga los calculos y recibe un 0 para FALSE y un 1 para TRUE que es recibido del servidor por medio de un recv. Usa los parametros de clienteDesc para saber el servidor y  buffer para guardar el '0' o el '1'. Este es su codigo:
{
bool noExistenRegistros(int clienteDesc,char buffer[128]){

		int returned;

		returned=recv(clienteDesc,buffer,128,0);

		if(returned==-1){

			perror("Error en noExistenRegistros: recv(buffer)");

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

}}