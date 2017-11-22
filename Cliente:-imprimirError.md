Esta funcion se usa para saber si el usuario ingreso un valor(char opcion) entre los rangos [rangoMenor,rangoMayor] dados a la funcion. Para ello se revisa primero si lo ingresado es un salto de linea(10) o un @(64) que pueden ser enviados por el getchar() y se retorna TRUE porque se debe imprimir un error, si la opcion esta fuera de los rangos se retorna TRUE y ademas se escribe que el usuario ingrese de nuevo un valor. En otro caso se retorna FALSE. Este es el codigo:


bool imprimirError(char rangoMenor,char rangoMayor,char opcion){

	if((int)opcion==10 || (int)opcion==64){

		return true;

	}else if((int)opcion<(int)rangoMenor || (int)opcion>(int)rangoMayor){

		clear();

		printf("-----------------------------------------------");

		printf("\nError con opcion ingresada. Intentelo de nuevo\n\n");

		return true;

	}else{

		return false;

	}
}