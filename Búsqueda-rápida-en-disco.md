# Problemática
Debido a la cantidad de registros que se necesitan guardar y las busquedas constantes si se implementase una busqueda que recorriese todos los registros buscando las coincidencias tomaria demasiado tiempo cada busqueda, es por esto que se implemento una tabla hash para asi poder reducir el espacio de busqueda de todos los registros.
# Implementacion
Para implentarlo fue necesario agregar dos atributos a cada registro de una mascota nextPet y prevPet que ayudaran a crear una lista enlazada de aquellas mascotas que tengan el mismo valor hash, asi mismo se guarda en el array "allHashPets" solo el numero de registro de la cabeza de la lista.
ahora se describira el uso que se le da la tabla hash en cada una de las funciones en las que se usa:

## Crear Mascota

Al crear un nuevo registro se calcula el valor del hash del nombre, la funcion hash puede verse [aqui](https://github.com/ncampuzano/SO-Unal-WLJN/blob/a4d325cb1234670c9e9d9e009ab67b1dbfdd8835/All/src/server/hash.c#L4)
,existen dos posibilidades:
* La posicion del arreglo allHashPets no tenga registrado un indice -1, lo que indica que no hay ninguna mascota con ese hash, en este caso se coloca en la posicion del hash el numero de registro nuevo, y en el registro los campos de nexpet y prevpet se guardan con valor -1 
* La posicion del arreglo allHashPets tenga ya un registro, en este caso se reemplaza el numero de registro por el del nuevo, en este caso se coloca el nuevo registro como el prevpet del registro ya existinte, y en el nuevo registro se coloca como nextPet el registro antiguo, como se parecia en la imagen:

## Borrar Mascota

Al borrar una mascota se tienen que actualizar los registros afectados en la tabla hash correspondiente, la funcion puede verse [aqui](https://github.com/ncampuzano/SO-Unal-WLJN/blob/a4d325cb1234670c9e9d9e009ab67b1dbfdd8835/All/src/server/removePet.c#L4), existen cuartro posibles escenarios al borrar una mascota, En los ejemplos borramos un registro con id 57 que cumple con el escenario correspondiente:
* El registro es la cabeza de la lista y no existen mas registros con un mismo valor hash, en este caso la posicion del arreglo allHashPets se sobreescribe con un -1.

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Ejemplo 1.JPG"/>
</p>

* El registro es la cabeza de la lista por tanto no tiene un prevPet, pero tiene un nextPet, asi que al eliminar el resgistro el siguiente pasa a ser la cabeza y se actualiza el campo prevPet de este registro a -1 y se actualiza la tabla hash

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Ejemplo 3.JPG"/>
</p>

* El registro no es la cabeza de la lista ni tiene nextPet, con lo cual se actualiza el registro al que apunta el prevPet del registro a borrar, se cambia su nextPet a -1.

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Ejemplo 2.JPG"/>
</p>

* El registro tiene tanto un nextPet como un prevPet, en este caso los registros a los que apuntan se enlazan como se muestra en la imagen:

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Ejemplo 4.JPG"/>
</p>

## Buscar mascota
Al buscar una resgistro, a la cadena a buscar se le aplica la funcion hash para poder reducir el espacio de busqueda, luego se recorre la lista que este asignada al valor del hash por coincidencias en el nombre, la funcion puede verse  [aqui](https://github.com/ncampuzano/SO-Unal-WLJN/blob/a4d325cb1234670c9e9d9e009ab67b1dbfdd8835/All/src/server/findPet.c#L4)