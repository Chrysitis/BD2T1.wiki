# Instalación de la base de datos PostgreSQL

1. Se instala el paquete de psql con el siguiente comando:
> sudo apt install postgresql
2. Para verificar  que la instalación fue correcta, se corre el siguiente comando para observar el puerto por el que está escuchando por conecciones entrantes:
 > ss -nlt
3. Por defecto, psql se ejecuta automáticamente cada vez que inicias el sistema. Si se desea cambiar esto, se podría correr el siguiente comando:
 > sudo systemctl disable postgresql

Para volver a activar esta opción, solo se cambia “disable” por “enable”.
 
4. Ahora, se debe agregar la siguiente línea al archivo /etc/postgresql/12/main/pg_hba.conf, el cual permitirá conexiones de clientes entrantes a todas las bases de datos y usuarios. La opción “md5” especifica que los usuarios deben autenticarse con una contraseña. El comando agrega la línea al archivo de forma automática, así que no es necesario abrir el archivo con un editor.
> host    all          all            0.0.0.0/0  md5 >> /etc/postgresql/12/main/pg_hba.conf"