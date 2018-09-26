Welcome to the miMuseo wiki!
Si al bajar el código, no se puede ejecutar por: "Please select Android SDK", entonces es necesario hacer: 
1) File->Invalidate Caches/Restart...
2)cerrar el proyecto
3)quitar el proyecto de la ventana de inicio de AS
4)cerrar AS
5)volver a abrirlo todo

Si el fallo se produce en el emulador para versiones inferiores a la 24, entonces hay que verificar que está deshabilitado instant run:
1)File->Settings
2)Settings->Build,execution,deployment
3)instant run->disable (desmarcar el check box)
