`void generarArchivoAleatorio(){
	printf("GENERANDO ARCHIVO ALEATORIO . . .\n\n");
	//Se crean arreglos que tengan las posibles casillas de una estructura
	char tipo[7][32]={{"Canino@"},{"Felino@"},{"Pez@"},{"Ave@"},{"Hamnster@"},{"Conejo@"},{"Tortuga@"}};
	char raza[28][32]={{"Beagle@"},{"BullDog@"},{"Pug@"},{"PitBull@"},                                //0-3 perros
			{"Siames@"},{"Persa@"},{"Bengala@"},{"Abisinio@"},                                 //4-7 gatos
			{"Dorado@"},{"Gato@"},{"Angel@"},{"Guppy@"},                                       //8-11 peces
			{"Perico@"},{"Canario@"},{"Cacatua@"},{"Loro@"},                                   //12-15 Aves
			{"Angora@"},{"Chino@"},{"Albino@"},{"Dorado@"},                                    //16-19 Hamnsters
			{"Lionhead@"},{"Ingles@"},{"Holandes@"},{"Blanco@"},                               //20-23 Conejos
			{"Florida@"},{"Pintada@"},{"China@"},{"Rusa@"}                                     //24-27 Tortugas
			};
                    
	//1719 nombres en el archivo de texto de 32(maximo) caracteres cada uno
	char nombres[1719][32];
	int returned;
	//Se abre el archivo nombreMascotas.txt para obtener los nombres de las mascotas
	char caracterASCII;
	int contadorNombre=0,contadorLetras=0;
	bool primero=true;
	FILE *apuntadorAArchivoTexto;

	apuntadorAArchivoTexto= fopen("nombresMascotas.txt","r");     
	if(apuntadorAArchivoTexto==NULL){
		perror("Error en generarArchivoAleatorio: fopen(nombresMascotas.txt) en modo r");
		exit(-1);
	}
     
	while(caracterASCII!=EOF){
		//Ejecuta este while hasta que se acabe el archivo de texto
		caracterASCII=fgetc(apuntadorAArchivoTexto);
		if((int)caracterASCII>64 && (int)caracterASCII<91){
			//Entra aca si el caracter leido es una mayuscula
			if(primero){
				//Se usa el bool primero para no desperdiciar el espacio 0 de la matriz
				caracterASCII=toupper(caracterASCII);
				primero=false;
				nombres[contadorNombre][contadorLetras]=caracterASCII;
				contadorLetras++;
			}else{
				//Si se obtiene una mayuscula y no es la mayuscula del primerNombre   
				caracterASCII=toupper(caracterASCII);
				nombres[contadorNombre][contadorLetras]=(char)64;
				contadorNombre++;
				contadorLetras=0;
				nombres[contadorNombre][contadorLetras]=caracterASCII;
				contadorLetras++;
			}
		}else if((int)caracterASCII>96){
			//Entra aca si el caracter leido es una minuscula
			caracterASCII=toupper(caracterASCII);
			nombres[contadorNombre][contadorLetras]=caracterASCII;
			contadorLetras++;
		}
	}

	//Poner la ultima letra del ultimo nombre en @
	nombres[contadorNombre][contadorLetras]=(char)64;               
	returned=fclose(apuntadorAArchivoTexto);
	if(returned!=0){
		perror("Error en generarArchivoAleatorio: fclose(apuntadorAArchivoTexto)");
		exit(-1);
	}

	//Creación de las estructuras aleatorias
	FILE *apuntadorAArchivoBinario;
	apuntadorAArchivoBinario=fopen("dataDogs.dat","wb");
	if(apuntadorAArchivoBinario==NULL){
		perror("Error en generarArchivoAleatorio: fopen(dataDogs.dat) en modo wb");
		exit(-1);
	}
	long int i=0;
	int j=0;
	srand (time(NULL));  
	for(i=0;i<10000000;i++){
		//Este for se ejecuta 10000000 veces para crear el archivo binario aleatorio    
		struct dogType perroAux;
		int aleatorio = rand() % 1719;
		bool flag=false;
		//flag es un bool que indica cuando se llega al final del nombre (es decir un @)
		for(j=0;j<32;j++){
			if(flag){
				//Se rellena el resto del char[32] con @
				perroAux.nombre[j]=(char)64;
			}else if(nombres[aleatorio][j]==(char)64){
				//Cuando se llega al final del nombre flag se vuelve true 
				//y se empieza a rellenar el resto de char[32] con @
				perroAux.nombre[j]=nombres[aleatorio][j];
				flag=true;
			}else{
				//Entra aca si el nombre se sigue leyendo(no se ha finalizado de leer) 
				//y se asigna el caracter correspondiente a la estructura
				perroAux.nombre[j]=nombres[aleatorio][j];
			}
		}
	
		//Se vuelve flag falsa para aplicar el mismo procedimiento de nombre con tipo
		flag=false;
		aleatorio=rand()%7;
		for(j=0;j<32;j++){
			if(flag){
				//Se entra aca para rellenar el resto del char[32] con @
				perroAux.tipo[j]=(char)64;     
			}else if(tipo[aleatorio][j]==(char)64){
				//Se entra aca si se acabó el nombre (aparición de @) 
				//Se notifica con flag=true y se empieza a rellenar con @ el resto del char[32]
				perroAux.tipo[j]=tipo[aleatorio][j];
				flag=true;
			}else{
				//Se entra acá si todavia no se ha terminado de leer el nombre
				//Se asigna el caracter correspondiente a la estructura creada
				perroAux.tipo[j]=tipo[aleatorio][j];
			}
		}
        
		//Se vuelve flag falsa para aplicar el mismo procedimiento para el arreglo de raza
        	flag=false;
		int suma=rand()%4;
		aleatorio=(4*aleatorio)+suma;
		for(j=0;j<16;j++){
			if(flag){
				//Se entra aca si ya se termino de leer el nombre
				//Se rellena el resto del array con @
				perroAux.raza[j]=(char)64;
			}else if(raza[aleatorio][j]==(char)64){
				//Se entra aca si se leyo el final del nombre (aparicion de @)
				//Se notifica con flag= true para que el resto del array se rellene con @
				perroAux.raza[j]=raza[aleatorio][j];
				flag=true;
			}else{
				//Se entra acá si no se ha terminado de leer el nombre
				//Se asigna el caracter correspondiente a la estructura creada
				perroAux.raza[j]=raza[aleatorio][j];
			}
		}
		//La edad queda siendo un numero entre 1 y 14
		perroAux.edad=(rand()%15)+1;    
		//La estatura es un numero entre 20 y 119         
		perroAux.estatura=(rand()%100) +20;
		//El peso es un numero entre 1 y 15
		aleatorio=(rand()%15)+1;
		perroAux.peso=aleatorio;
		//0=Hembra 1=Macho
		aleatorio=rand()%2;
		if(aleatorio==0){
			perroAux.sexo='H';
		}else{
			perroAux.sexo='M';
		}
		//Se escribe la estructura en el archivo binario
		returned=fwrite(&perroAux,sizeof(struct dogType),1,apuntadorAArchivoBinario);
		if(returned==-1){
			perror("Error en generarArchivoAleatorio: fwrite(perroAux)");
			exit(-1);
		}
	}
	returned=fclose(apuntadorAArchivoBinario);
	if(returned!=0){
		perror("Error en generarArchivoAleatorio: fclose(apuntadorAArchivoBinario)");
		exit(-1);
	}
	printf("Archivo aleatorio generado\n\n");
}`