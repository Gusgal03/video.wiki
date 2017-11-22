# SERVIDOR
A continuación se mostrarán las funciones utilizadas para la implementación del servidor:
1. generarArchivoAleatorio():void [CLICK HERE](https://github.com/Gusgal03/video/wiki/generarArchivoAleatorio)
2. nRegistrosExistentes(int clienteDesc):long [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-nRegistrosExistentes)
3. noExistenRegistros(int clienteDesc):bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-noExistenRegistros)
4. existenRegistros(int clienteDesc): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-existenRegistros)
5. registroVacio(long id,int clienteDesc): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-registroVacio)
6. ingresar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-Ingresar)
7. borrar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-Borrar)
8. ver(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-Ver)
9. buscar(int clienteDesc,char buffer[128],struct sockaddr_in socketCliente): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Servidor:-Buscar)

# CLIENTE
A continuación se mostrarán las funciones utilizadas para la implementación del cliente:
1. imprimirMenu(): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-imprimirMenu)
2. imprimirError(char rangoMenor,char rangoMayor,char opcion): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-imprimirError)
3. nRegistrosExistentes(int clienteDesc): long [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-nRegistrosExistentes)
4. noExistenRegistros(int clienteDesc,char buffer[128]): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-noExistenRegistros)
5. existenRegistros(int clienteDesc,char buffer[128]): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-existenRegistros)
6. registroVacio(int clienteDesc,char buffer[128]): bool [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-registroVacio)
7. ingresar(int clienteDesc,char buffer[128]): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-Ingresar)
8. borrar(int clienteDesc,char buffer[128]): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-Borrar)
9. ver(int clienteDesc,char buffer[128]): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-Ver)
10. buscar(int clienteDesc): void [CLICK HERE](https://github.com/Gusgal03/video/wiki/Cliente:-Buscar)