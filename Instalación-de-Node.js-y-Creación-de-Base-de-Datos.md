# Instalación de NodeJS
1. Utilizar “curl” y asegurarse de sustituir “14.x” por la versión más actual al momento de instalación. Esto devolverá la secuencia de comando de instalación de NodeJS.
>  curl -sL https://deb.nodesource.com/setup_14.x -o nodesource_setup.sh
2. Se procede a ejecutar la secuencia de comandos:
>  sudo bash nodesource_setup.sh
3. Ahora, la instalación:
> sudo apt install nodejs
4. Se tiene que verificar que se instaló correctamente la versión esperada:
>  sudo apt install nodejs

 Debería devolver: v14.2.0

 El paquete nodeJS de NodeSource contiene el binario de node y npm, de forma que no necesita instalar npm por separado.
NMP es básicamente el administrador de paquetes de node. Este ayuda con la instalación de varios paquetes y resuelve varias dependencias.

1. Hay que conectarse a la terminal de Postgresql con el comando:
>  psql postgres

 De esta forma se inicia  sesión como el super usuario.

 Nota: Los comandos de psql empiezan con “\”.

2. Verifique la conexión actual:
>  \conninfo


 Es importante conocer algunos comandos importantes,algunos de ellos son:

* **\q** para salir de la conexión psql.
* **\c** para conectar con una base de datos.
* **\dt** para listar todas las tablas.
* **\du** para listar todos los roles.
* **\list** para listar todas las bases de datos.

3. Se crea un rol en psql:
    > CREATE ROLE me WITH LOGIN PASSWORD 'password';

Donde “me” es el nombre del nuevo usuario con la contraseña “password”.

4. Seguidamente se procede a darle permisos a “me” de crear una base de datos.
>  ALTER ROLE me CREATEDB;

Puede correr **\du ** para ver todos los roles o usuarios.

 	
5. El siguiente procedimiento es crear una base de datos con el usuario “me”. Para eso, primero hay que salir de la conexión con el super usuario e iniciar sesión con el usuario “me”.
>  \q
 psql -d postgres -U me


6. Ahora, se crea una base de datos con el comando:
> CREATE DATABASE api;

 Con **\list**  se puede apreciar todas las bases de datos.
7. Luego, conectar con la base de datos:
>  \c api

8. Ahora hay que crear una pequeña tabla con la cual se trabajará.
    
        CREATE TABLE Locales (
 	      IDlocal		SERIAL PRIMARY KEY,
 	      nombre		VARCHAR(30) NOT NULL,
 	      ubicacion	VARCHAR(30) NOT NULL,
 	      telefono	VARCHAR(15) NOT NULL
        );

9. Se realizará dos entradas:

        INSERT INTO Locales(nombre, ubicacion, telefono) 
        VALUES (‘Caribe’, ‘Limón’, ‘81234345’), (‘Alto’, ‘Cartago’, ‘81745696);

10. Hacer un SELECT * para verificar que los datos se introdujeron:
>  SELECT * FROM Locales;