# Problemática

Para la conexión de diferentes clientes, el servidor crea un **hilo** diferente de procesamiento para cada cliente, permitiendo que los clientes no se solapen entre ellos. Sin embargo, encapsular los clientes en hilos diferentes nos lleva al siguiente problema:

&nbsp;&nbsp;Un cliente está borrando la mascota con identificación **32**, asimismo, otro cliente está buscando la mascota con la misma identificación. En el momento en que el segundo cliente quiera consultar la mascota número 32, y el primer proceso no haya terminado su borrado satisfactoriamente, el segundo cliente estará viendo información errónea de la lista de perros disponible. 

Como todos los perros están en un solo archivo, si un cliente accede al archivo para editar o borrar, entra a una zona crítica del programa, donde se debe utilizar alguna de las siguientes técnicas para sincronizar los hilos de procesamiento.

## Mutex 

La exclusión Mutex, o simplemente Mutex, es un mecanismo utilizado para no permitir que 2 procesos entren a una zona crítica del programa, cuando un hilo de procesamiento entra a la función **bloquea** la sección de código impidiendo que otro proceso entre. Cuando el primer proceso o hilo, pasa por el bloque y termina su ejecución utiliza una función que desbloquea el Mutex **permitiendo** que los hilos que están detenidos puedan continuar.

El siguiente diagrama evidencia lo explicado anteriormente.

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Mutex.png"/>
</p>

Como es natural, el mutex se debe crear en  la función **main** para ser inicializado con una variable global, o que pueda ser accedida desde todas las funciones que se necesiten.

Para usar mutex, se necesitan  las siguientes librerías:

`#include <pthread.h>`

**Definir variable global**

`pthread_mutex_t lock;`

Puede verse su utilización [aquí](https://github.com/ncampuzano/SO-Unal-WLJN/blob/a4d325cb1234670c9e9d9e009ab67b1dbfdd8835/All/src/server/server.h#L43)

**Iniciar el mutex**

Para la inicialización se necesita pasar por referencia, la variable creada previamente, y el se pasa como segundo parámetro un NULL. La utilización se puede ver [acá](https://github.com/ncampuzano/SO-Unal-WLJN/blob/a4d325cb1234670c9e9d9e009ab67b1dbfdd8835/All/src/server/main.c#L12)

`pthread_mutex_init(&lock,NULL)`

Esta función devuelve **0** en caso correcto.

**Bloquear\Desbloquear el Mutex**

Para esta función solo se necesita la referencia de la variable global, la cual tiene el mutex inicializado.

Bloquear el mutex: 
`pthread_mutex_lock(&lock);`

Desbloquear el mutex: 
`pthread_mutex_unlock(&lock);`

## Tuberías


## Semáforos
