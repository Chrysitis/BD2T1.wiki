# Exportación de las operaciones CRUD

Para acceder a estas funciones se necesita exportarlas, estas funciones se acceden desde index.js. Para esto se realizará lo siguiente en este archivo:

    module.exports = {
    getLocales,
    createLocales,
    updateLocales,
    deleteLocales,
    }
**Configurar funciones CRUD en una API REST**

Finalmente ahora que ya se tiene  todas nuestras consultas, lo último que se debe hacer es incluirlas en el archivo y crear las rutas de endPoint para todas las funciones de consulta que se crearon anteriormente en el archivo index.js

Para poder obtener todas las funciones exportadas que se crearon  anteriormente , se tiene que ir al archivo y seguidamente se le asignará  a una variable de la siguiente manera: 

    const db = require('./queries')

Ahora, para cada endPoint, se va configurar el método de solicitud HTTP, la ruta de la URL del endpoint y la función relevante.

    app.get('/users', db.getLocales)
    app.post('/users', db.createLocales)
    app.put('/users/:id', db.updateLocales)
    app.delete('/users/:id', db.deleteLocales)
