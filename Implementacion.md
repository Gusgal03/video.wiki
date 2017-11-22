# SERVIDOR
A continuación se explicarán las funciones utilizadas para la implementación del servidor:
1. generarArchivoAleatorio():void 
2. nRegistrosExistentes(int clienteDesc):long
3. noExistenRegistros(int clienteDesc):bool
4. existenRegistros(int clienteDesc): bool
5. registroVacio(long id,int clienteDesc): bool
6. ingresar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
7. borrar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
8. ver(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
9. buscar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void

# CLIENTE