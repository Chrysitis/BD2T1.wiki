# Configurando un servidor Express
1. Primero, crear un directorio donde reside el proyecto.

             mkdir node-api-postgres
             cd node-api-postgress
2. Puede correr ya sea: npm init -y para crear un archivo package.json o bien copiar el siguiente código en un archivo package.json

         {
            "name": "node-api-postgres",
            "version": "1.0.0",
            "description": "RESTful API with Node.js, Express, and PostgreSQL",
            "main": "index.js",
            "license": "MIT"
         }

3. Ahora instalar **Express.js** para el servidor y node-postgres (pg) para conectar con PostgreSQL.
     a. npm i express pg
	
     Ahora se tienen nuestras dependencias cargadas en node_modules y package.json.

4. Se crea un archivo llamado **index.js**, el cual se usará como punto de entrada para nuestro servidor. Como encabezado, se requiere el módulo de express, bodyParser que sirve como un puente entre bases de datos y una aplicación y por último configurar las variables de nuestra app y los puertos.

          const express = require('express')
          const bodyParser = require('body-parser')
          const app = express()
          const port = 3000

          app.use(bodyParser.json())
          app.use(
           bodyParser.urlencoded({
             extended: true,
           })
         )

5. Se tomará una ruta para solicitar un GET en la raíz “/” del URL y retornar JSON.

         app.get('/', (request, response) => {
  	    response.json({ info: 'Node.js, Express, and Postgres API' })
         })

6. Ahora, configurar la aplicación para que escuche en el puerto seleccionado anteriormente:

	    app.listen(port, () => {
  		    console.log(`App running on port ${port}.`)
            })

7. Desde la línea de comando,  iniciar el servidor con:

   a. node index.js

   La consola retorna: App running on port 3000

8. Dirigirse a http://localhost:3000 en nuestro navegador, y verás el JSON que configuramos anteriormente.