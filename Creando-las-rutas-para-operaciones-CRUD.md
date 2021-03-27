# Creando las rutas para operaciones CRUD
	
Ahora, se van a crear seis funciones para 4 rutas con las operaciones de GET, POST, PUT y DELETE.
Primero, se debe  crear todas las funciones para cada ruta. Luego, exportar las funciones para que sean accesibles:

      GET — /users |getLocales()
      POST — users | createLocales()
      PUT — /users/:id | updateLocales()
      DELETE — /users/:id | deleteLocales()

En index.js, se crea un app.get () para el punto final (endpoint) raíz con una función en él. Luego, en queries.js, se crearán puntos finales para mostrar a todos los locales, crear un nuevo local, actualizar un local existente y eliminar  un local.

**GET** Locales

El  primer punto final será una solicitud GET. Dentro de pool.query () se puede poner el SQL sin formato que tocará la base de datos de la API. Se seleccionará a todos los locales y se mostrará de la siguiente manera.

      const getLocales =(request, response) => {
        pool.query('SELECT * FROM Locales', (error, results) => {
         if (error) {**
          throw error**
         }
        response.status(200).json(results.rows)
       })
      }

**POST** un nuevo local

CreateLocales

La API llevará una solicitud GET y POST al punto final / Locales. En la solicitud POST, se agrega un nuevo local. En esta función, se extraen  las propiedades: nombre, ubicación, telefono del request.body y se insertan (INSERT) los valores.

     const createLocales= (request, response) => {**
      const {nombreP, ubicacionP, telefonoP} = request.body**

      pool.query('INSERT INTO Locales(nombre, ubicacion, telefono) VALUES (,,)', [nombreP, ubicacionP, telefonoP], (error, results) => {**
      if (error) {**
       throw error**
      }
     response.status(201).send(`Local added satisfactory.`)**
     })
    }

**PUT** actualiza los datos de un Local existente

UpdateLocales
Para esta consulta  haremos un put sobre el endpoint /Locales/:id para así poder modificar un local en específico.
Para esta consulta,se combinarán el GET y POST para usar la cláusula UPDATE.


      const updateLocales = (request, response) => {
         const IDlocalP= parseInt(request.params.id)
         const {nombreP, ubicacionP, telefonoP} = request.body
         pool.query(
          'UPDATE Locales SET nombre = $1, ubicacion = $2, telefono = $3 WHERE IDlocal = $4',
          [nombreP, ubicacionP, telefonoP, IDlocalP],
          (error, results) => {
             if (error) {
                throw error
              }
              response.status(200).send(`User modified with ID: ${IDlocalP}`)
          }
        )
      }

**DELETE** Locales

Ya para terminar finalmente haremos un delete sobre el endpoint /Locales/:id para borrar un local en específico.

     const deleteLocales = (request, response) => {
      const IDlocal= parseInt(request.params.id)
	
      pool.query('DELETE FROM Locales WHERE IDlocal = $1', [IDlocal], (error, results) => {
        if (error) {
          throw error
        }
        response.status(200).send(`User deleted with ID: ${IDlocal}`)
      })
    }