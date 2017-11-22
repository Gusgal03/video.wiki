## PARTE I-nombreMascotas.txt:

[Codigo1](https://github.com/Gusgal03/video/blob/master/usr/GenerarArchivoAleatorio1.png)

Al analizar el archivo de texto nombreMascotas.txt se pueden ver 1719 nombres digitados, de máximo 32 caracteres. Por esta razón se crea una matriz de tipo char de dimensiones 1719x32 que guardara en cada fila un nombre con un maximo de 32 caracteres. Asimismo, para poder crear razas y tipos aleatorios se crean dos matrices de tipo char que tengan en cada fila un tipo y una raza correspondiente.

[Codigo2](https://github.com/Gusgal03/video/blob/master/usr/GenerarArchivoAleatorio2.png)

Después, se hace un bucle while en el cual se llena la matriz de dimensiones 1719x32 con los nombres dados en el archivo de texto nombreMascotas.txt. Después, se cierra el fichero y se abre crea el archivo binario dataDogs.dat

## PARTE II-dataDogs.dat:

[Codigo3](https://github.com/Gusgal03/video/blob/master/usr/GenerarArchivoAleatorio3.png)

[Codigo4](https://github.com/Gusgal03/video/blob/master/usr/GenerarArchivoAleatorio4.png)

Se hace un for  10.000.000 veces que crea en cada iteracion una estructura aleatoria, escogiendo con la funcion rand() una posicion de cada una de las tres matrices para crear diferentes combinaciones entre razas, tipos, nombres, sexos, edades y pesos. Cada estructura es guardada en el archivo dataDogs.dat