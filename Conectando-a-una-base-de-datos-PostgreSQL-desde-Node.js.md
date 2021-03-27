# Conectando a una base de datos PostgreSQL desde Node.js

Se necesita usar el módulo de node-postgres para crear un grupo de conexiones. De esta forma, no se tiene que abrir un cliente y cerrarlo cada vez que se realiza un query.

1. Crear un archivo llamado queria.js y prepara la configuración de tu conexión PostgreSQL.

          const Pool = require('pg').Pool
          const pool = new Pool({
                user: 'me',
                host: 'localhost',
                database: 'api',
                password: 'password',
                port: 5432,
         })
