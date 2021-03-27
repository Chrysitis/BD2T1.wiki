Integrantes:
- Christopher Acosta Gómez
- Adriana López Calderón
- Daniel Barrantes Esquivel

A continuación, se muestran algunas pruebas de funcionalidad y datos de prueba.

Podemos hacer GET, POST, PUT o DELETE de un local.
Locales:
>  GET: http://localhost:3000/Locales
>  POST: curl --data "nombreP=name&ubicacionP=ubi&telefonoP=#tel" http://localhost:3000/Locales

Donde los valores asignados a nombreP, ubicacionP y telefonoP son los atributos que obtendrá este nuevo objeto.

>  PUT: curl -X PUT -d "nombreP=newNombre" -d "ubicacionP=newUbi" -d "telefonoP=new#tel" http://localhost:3000/Locales/id

Por otro lado, podemos hacer un update de algún local al indicar el ID del local al final del URL. Podemos asignarle un nuevo nombre, ubicación y teléfono nuevo.

>  DELETE: curl -X "DELETE" http://localhost:3000/Locales/id

Al indicar el ID del local al final del URL, se ejecutará un delete sobre este.

Importante recordar que para ejecutar estos comandos, el servidor debe estar corriendo:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(132).png)

Una vez lo está, ejecutamos el siguiente comando:

>  curl --data "nombreP=Caribeñal&ubicacionP=Limón&telefonoP=50627767534" http://localhost:3000/Locales

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(131).png)

La aplicación nos devuelve el mensaje “Local added satisfactory” indicando que la inserción fue un éxito. Si nos dirigimos a la URL de locales, o la designada por los desarrolladores, podemos apreciar que fue agregada sin ningún inconveniente:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(133).png)

Al mismo tiempo, se puede tomar la decisión de modificarla, ya sea total o parcialmente, con el comando PUT. 
>  curl -X PUT -d "nombreP=New Caribeñal" -d "ubicacionP=New Centro" -d "telefonoP=+50627767534" http://localhost:3000/Locales/9

Si ejecutamos el comando anterior, podemos notar que la URL contiene un ID al final. Este ID pertenece al último local que agregamos, solo que esta vez estamos modificando su nombre y ubicación.

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(135).png)

La aplicación nos indica que el cambio no tuvo ningún problema. Y este es el resultado:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(136).png)

Donde el local con el ID 9 tomó los nuevos datos.

# Datos de prueba
Se puede agregar un nuevo local, probar a modificarlo y luego eliminarlo.

Nuevo:

> curl --data "nombreP=TestLocal&ubicacionP=Cartago&telefonoP=50687456475" http://localhost:3000/Locales

Modificación: Supongamos que queremos cambiar su nombre.

> curl -X PUT -d "nombreP=Local Cartago" -d "ubicacionP=Cartago" -d "telefonoP=50687456475" http://localhost:3000/Locales/id

Donde id es el identificador que se le fue asignado al momento de su creación.
Desafortunadamente el negocio no dejó ganancias y ya no era factible mantenerlo. Se tomó la dura decisión de eliminarlo:

> curl -X "DELETE" http://localhost:3000/Locales/id

Pasemos a trabajar en otras tablas con relaciones más complejas.
La tabla de Categorías tiene relación con la tabla de Productos, la cual tiene una relación con una tabla llamada ProductosLocales, que al mismo tiempo está relacionada con locales. Las operaciones, o comandos, respectivos de cada tabla son:

Categorias:

> POST: curl --data "categoria=categoria" http://localhost:3000/Categorias

Donde el valor asignado a categoría será el nombre de la misma.

> PUT: curl -X PUT -d "categoria=newCategoria" http://localhost:3000/Categorias/id

El valor asignado a categoría será el nuevo nombre de la categoría anterior con el identificador id.

> DELETE: curl -X "DELETE" http://localhost:3000/Categorias/id

Donde es únicamente necesario el identificador id de la categoría que se desea eliminar.
Como consecuencia de las relaciones con Productos y ProductosLocales, todos los objetos con referencia a la categoría eliminada serán eliminados automáticamente de sus propias tablas.

Productos

> POST: curl --data "idCategoriaP=idCat&productoP=produ&cantProductoP=cant&precioP=precio" http://localhost:3000/Productos

Donde los valores asignados a idCategoriaP, productoP, cantProductoP y precioP, son los atributos que tomarán los objetos de la tabla.

> PUT: curl -X PUT -d "idCategoriaP=idCat" -d "productoP=newProd" -d "cantProductoP=newCant" -d "precioP=newPrecio" http://localhost:3000/Productos/id

Como las anteriores, podemos asignar nuevos valores a un producto, indicando su identificador id al final del URL.

> DELETE: curl -X "DELETE" http://localhost:3000/Productos/id

Con tan solo indicar el identificador id, se elimina el producto y los objetos que lo referencian en ProductosLocales.

ProductosLocales:

> POST: curl --data "IDproductoP=idProd&IDLocalP=idLoc" http://localhost:3000/LocalesProductos

Donde los valores asignados a IDproductoP e IDLocalP, son los atributos que tomarán los objetos de la tabla.

Intentemos agregar una nueva categoría: granos.

> curl --data "categoria=granos" http://localhost:3000/Categorias

Tendremos como resultado:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(138).png)

Si nos dirigimos a la URL de categorías, nos encontraremos con los resultados:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(139).png)

Donde se agregó la categoría “granos” con identificador 11.
Siguiente, agregar productos a esta categoría:

> curl --data "idCategoriaP=11&productoP=arroz&cantProductoP=19&precioP=750" http://localhost:3000/Productos

> curl --data "idCategoriaP=11&productoP=maiz&cantProductoP=27&precioP=450" http://localhost:3000/Productos

> curl --data "idCategoriaP=11&productoP=frijoles&cantProductoP=39&precioP=870" http://localhost:3000/Productos

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(140).png)

¡Insercion exitosa!
Revisemos nuestros resultados:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(141).png)

Adicionalmente, podemos agregar estos productos a ciertos locales. Deseamos agregar arroz y frijoles al local 2 y maíz al local 5:

> curl --data "IDproductoP=28&IDLocalP=2" http://localhost:3000/LocalesProductos

> curl --data "IDproductoP=30&IDLocalP=2" http://localhost:3000/LocalesProductos

> curl --data "IDproductoP=29&IDLocalP=5" http://localhost:3000/LocalesProductos

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(142).png)

Parece estar todo bien. 
La forma en que se maneja la cantidad o existencias de los productos con estas relaciones es un misterio incluso para los desarrolladores, pero por ahorita es lo de menos.

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(143).png)

Como podemos observar, en la fila 15 y 16 tenemos que el producto con identificador 28, arroz, y el producto con identificador 30, frijoles, están presente en el local con identificador 2. El producto 30, maíz, está presente en el local 5. 
¡Tal y como esperábamos!

Muchas relaciones y todo, ¿pero qué sucede si de repente se elimina un producto de la tabla de Productos? O peor aún, ¿qué pasa si cierta categoría deja de existir? ¿Qué pasa con todas las tablas en las que sus llaves primarias están presente como llaves foráneas en otras tablas?
Al usar el limitador “ON DELETE CASCADE”, una tabla puede crear un tipo de dependencia que da vueltas sobre el atributo en el que se aplicó el delimitador.
En código, esto se ve de la siguiente forma:

CREATE TABLE Categorias (

	IDcategoria 	SERIAL PRIMARY KEY,

	category 	VARCHAR(25) NOT NULL

);

CREATE TABLE Productos (

	IDproducto 	SERIAL PRIMARY KEY,

	IDcategoria 	SERIAL REFERENCES Categorias ON DELETE CASCADE,

	producto 	VARCHAR(25) NOT NULL,

	cantProducto 	INTEGER NOT NULL,

	precio 		NUMERIC NOT NULL

);

CREATE TABLE ProductosLocales (

	IDproducto	SERIAL REFERENCES Productos ON DELETE CASCADE,

	IDlocal		SERIAL REFERENCES Locales ON DELETE CASCADE

);

Donde se pueden identificar el tipo de relación claramente.
En otra palabras, si eliminamos un producto de la tabla Producto, todos los objetos de ProductosLocales que tiene una referencia al producto eliminado serán eliminados de la tabla automáticamente. Si subimos aún más y eliminamos una categoría, todos los productos pertenecientes a esta categoría son eliminados junto a los objetos que lo referencian en ProductosLocales. 

Probemos a eliminar la categoría que recientemente creamos:

> DELETE: curl -X "DELETE" http://localhost:3000/Categorias/11

Tenemos claro que el identificador de granos era el 11.

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(144).png)

¡Éxito!
Nuestros resultados:

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(145).png)

Ya no aparece nuestra categoría de granos.

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(146).png)

Ni tampoco los productos que agregamos a esta categoría.

![](https://github.com/Chrysitis/BD2T1/blob/main/wikiScreens/Screenshot%20(147).png)

Y, naturalmente, no está la presencia de los productos 28 y 30 en el local 2 ni el producto 29 en el local 5.

Otras relaciones:

Empleados tienen una relación de dependencia con el campo de género, así que si se elimina un género, se eliminan todos los empleados con este género.
Una relación muy parecida a Categorías - Productos - ProductosLocales es la de Locales - Empleados - LocalesEmpleados, las cuales funciona de la misma manera que la ya explicada.


# Más datos de pruebas
Agregar un empleado y enlazarlo a un local:

> curl --data "IDgeneroP=6&nombreP=Roberto&apellidoP=Sedinho&salarioP=895670" http://localhost:3000/Empleados

> curl --data "IDempleadoP=id&IDLocalP=5" http://localhost:3000/LocalesEmpleados

No se sabe el identificador id de Roberto hasta que este sea agregado. Este es asignado al local 5, pero pueden ser asignado a otro de los locales presente en la tabla o a uno nuevo con:

> curl --data "nombreP=Nuevo Local&ubicacionP=Turrialba&telefonoP=50684568609" http://localhost:3000/Locales

Ese mismo empleado se puede eliminar y este será eliminado tanto de la tabla Empleados como de la tabla LocalesEmpleados:

> curl -X "DELETE" http://localhost:3000/Empleados/id

Donde id es el identificador que se le asignó a Roberto al momento de su inserción.

Agregar más productos a una nueva categoría o a una ya existente:

> curl --data "idCategoriaP=9&productoP=Repollo&cantProductoP=64&precioP=650" http://localhost:3000/Productos

> curl --data "idCategoriaP=9&productoP=Rabano&cantProductoP=26&precioP=425" http://localhost:3000/Productos

> curl --data "idCategoriaP=4&productoP=Jabon en Polvo&cantProductoP=31&precioP=850" http://localhost:3000/Productos

> curl --data "idCategoriaP=8&productoP=Powerade&cantProductoP=58&precioP=825" http://localhost:3000/Productos

Hay varios productos en la categoría de bebidas, entonces para notar un gran cambio se puede eliminar esta misma y ver como desaparecen los productos pertenecientes a esta categoría y en ProductosLocales.

> curl -X "DELETE" http://localhost:3000/Categorias/8

Podemos modificar un local. En este caso, el local con el ID 4.

> curl -X PUT -d "nombreP=NewName" -d "ubicacionP=NewLoc" -d "telefonoP=New#" http://localhost:3000/Locales/4

El local 4 tiene una cantidad de empleados y productos relacionados con él, entonces para ver como estos desaparecen junto al local si es eliminado, realizamos:

> curl -X "DELETE" http://localhost:3000/Locales/4

Con esto, podríamos observar como desaparecen los empleados y productos que están relacionados con el local 4.

# Comandos de cada operación respectiva de cada tabla

Locales
> GET: http://localhost:3000/Locales

> POST: curl --data "nombreP=yourAtrib&ubicacionP=yourAtrib&telefonoP=your#" http://localhost:3000/Locales

> PUT: curl -X PUT -d "nombreP=yourAtrib" -d "ubicacionP=yourAtrib" -d "telefonoP=your#" http://localhost:3000/Locales/yourId

> DELETE: curl -X "DELETE" http://localhost:3000/Locales/yourId

Categorias
> GET: http://localhost:3000/Categorias

> POST: curl --data "categoria=yourAtrib" http://localhost:3000/Categorias

> PUT: curl -X PUT -d "categoria=yourAtrib" http://localhost:3000/Categorias/yourId

> DELETE: curl -X "DELETE" http://localhost:3000/Categorias/yourId

Productos
> GET: http://localhost:3000/Productos

> POST: curl --data "idCategoriaP=yourId&productoP=yourAtrib&cantProductoP=yourCant&precioP=yourPrice" http://localhost:3000/Productos

> PUT: curl -X PUT -d "idCategoriaP=yourId" -d "productoP=yourAtrib" -d "cantProductoP=yourCant" -d "precioP=yourPrice" http://localhost:3000/Productos/yourId

> DELETE: curl -X "DELETE" http://localhost:3000/Productos/15

ProductosLocales
> GET: http://localhost:3000/LocalesProductos

> POST: curl --data "IDproductoP=yourId&IDLocalP=yourId" http://localhost:3000/LocalesProductos

Generos
> GET: http://localhost:3000/Generos

> POST: curl --data "generoP=yourAtrib" http://localhost:3000/Generos

> PUT: curl -X PUT -d "generoP=X" http://localhost:3000/Generos/yourId

> DELETE: curl -X "DELETE" http://localhost:3000/Generos/yourId

Empleados
> GET: http://localhost:3000/Empleados

> POST: curl --data "IDgeneroP=yourId&nombreP=yourAtrib&apellidoP=yourAtrib&salarioP=yourSal#" http://localhost:3000/Empleados

> PUT: curl -X PUT -d "IDgeneroP=yourId" -d "nombreP=yourAtrib" -d "apellidoP=yourAtrib" -d "salarioP=yourSal#" http://localhost:3000/Empleados/yourId

> DELETE: curl -X "DELETE" http://localhost:3000/Empleados/yourId

LocalesEmpleados
> GET: http://localhost:3000/LocalesEmpleados

> POST: curl --data "IDempleadoP=yourId&IDLocalP=yourId" http://localhost:3000/LocalesEmpleados
