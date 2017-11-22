# SERVIDOR
A continuación se mostrarán las funciones utilizadas para la implementación del servidor:
1. generarArchivoAleatorio():void [click here](https://github.com/Gusgal03/video/wiki/generarArchivoAleatorio)
2. nRegistrosExistentes(int clienteDesc):long
3. noExistenRegistros(int clienteDesc):bool
4. existenRegistros(int clienteDesc): bool
5. registroVacio(long id,int clienteDesc): bool
6. ingresar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
7. borrar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
8. ver(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
9. buscar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void

# CLIENTE
A continuación se mostrarán las funciones utilizadas para la implementación del cliente:
1. imprimirMenu(): void
2. imprimirError(char rangoMenor,char rangoMayor,char opcion): bool
3. nRegistrosExistentes(int clienteDesc): long
4. noExistenRegistros(int clienteDesc,char buffer[128]): bool
5. existenRegistros(int clienteDesc,char buffer[128]): bool
6. registroVacio(int clienteDesc,char buffer[128]): bool
7. ingresar(int clienteDesc,char buffer[128]): void
8. borrar(int clienteDesc,char buffer[128]): void
9. ver(int clienteDesc,char buffer[128]): void
10. buscar(int clienteDesc): void