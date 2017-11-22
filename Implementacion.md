# SERVIDOR
A continuación se explicarán las funciones utilizadas para la implementación del servidor:
*generarArchivoAleatorio():void
*nRegistrosExistentes(int clienteDesc):long
*noExistenRegistros(int clienteDesc):bool
*existenRegistros(int clienteDesc): bool
*registroVacio(long id,int clienteDesc): bool
*ingresar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
*borrar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
*ver(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void
*buscar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void

# CLIENTE