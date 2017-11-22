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

### Utilización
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

Para estas funciones solo se necesita la referencia de la variable global, la cual tiene el mutex inicializado.

Bloquear el mutex: 
`pthread_mutex_lock(&lock);`

Desbloquear el mutex: 
`pthread_mutex_unlock(&lock);`

## Tuberías

Las tuberías son un mecanismo utilizado para la comunicación entre procesos, ya sea no emparentados o emparentados. Igualmente, es utilizada para la sincronización de procesos ya que las funciones que utiliza, tanto **read** como **write** , son bloqueantes. Una función bloqueante, detiene el proceso y lo deja en un estado de bloqueo, el programa se queda esperando hasta que un evento o acción, desbloquee el programa.

Una tubería es bloqueada cuando:

* Llama la función Write y la tubería se encuentra llena.
* Llama la función Read y la tubería está vacía.

Apoyándonos en las propiedades de la tubería crearemos una tubería inicial, y escribiremos algún dato, normalmente utilizan el carácter 'T'. Cuando un proceso entra a la sección  crítica, éste leerá la tubería sacando al carácter 'T' así, cuando el otro proceso llegue a entrar a escribir la **tubería está vacía** y no podrá continuar hasta que se llene.
El primer proceso, luego de ejecutar su sección crítica, volverá a escribir el carácter 'T' para que los demás procesos puedan seguir.

En la siguiente figura, se representa el funcionamiento de la tubería para sincronizar procesos.

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Tuberia.png"/>
</p>

### Utilización

Para la utilización de las tuberías se necesita importar las siguientes librerías:

`#include <sys/types.h>`<br/>
`#include <unistd.h>`<br/>
`#include <stdio.h>`<br/>
`#include <stdlib.h>`<br/>

Se deben definir una variable para guardar el **testigo** o el carácter 'T', se debe definir un **id** para poder referirnos a la tubería y por último, se debe crear un **arreglo** de dos posiciones tipo int. 

`char witness; //Testigo, acá se guardar el carácter T`<br/>
`pid_t idPipe;`<br/>
`int pipefd[2]; //Se utiliza la posición 0 para escribir y la 1 para leer.`<br/>

En la función **main** declararemos la tubería, de la siguiente manera:

`pipe(pipefd);`<br/>

La llenamos con un testigo, esto indicará que solo 1 proceso estará a la vez en la sección crítica.

`witness = 'T';`<br/>
`write(pipefd[1],&witness, sizeof(char));`

 **Nota:** Si se quiere que más hilos ejecuten una sección crítica (no recomendado), se pueden escribir más testigos inicialmente.

De esta manera, en la sección crítica primero leemos la tubería y al finalizar, escribimos el testigo de nuevo.

**Leer\Escribir en una tubería**

`read(pipefd[0], &witness, sizeof(char));`<br/>
`write(pipefd[1], &witness, sizeof(char));`

Antes de terminar la ejecución del programa se debe destruir el mutex con la siguiente función

`pthread_mutex_destroy(&lock);`


## Semáforos

Los semáforos son un método muy parecido al método Mutex, y funcionan tal como un semáforo, pero con solo dos colores, la cuando el semáforo está en **"rojo"** los hilos no pueden pasar y cuando está en **"verde"** sí. Por defecto el semáforo se crea en **"verde"**. 

El semáforo tiene 2 funciones para controlar el "color" del semáforo, la primera es `sem_wait`, la cual vuelve el semáforo de "verde" -> "rojo" y deja pasar al hilo. En caso de que esté en "rojo", se queda bloqueado hasta que vuelva a ser "verde".

La segunda función es `sem_post`, la cual pasa de "rojo" -> "verde" y funciona para que los demás hilos que están esperando puedan desbloquearse. 

Con la siguiente gráfica, podemos evidenciar la utilización del semáforo.

<p align="center">
<img src  ="https://github.com/ncampuzano/SO-Unal-WLJN/blob/master/Documentacion/Semaforo.png"/>
</p>

### Utilización

Para inicializar  un semáforo se necesitan las siguientes librerías:

`#include <semaphore.h>`<br/>
`#include <fcntl.h>`<br/>
`#include <sys/stat.h>`<br/>

Declarar la variable global, para poder acceder al semáforo:

`sem_t *semaforo;`

Con la función OPEN el semáforo se crea:

`semaforo = sem_open("sema_dog", O_CREAT, 0700, 1);` <br/>
Como se ve en la instrucción, se guarda la referencia en la variable previamente definida. 

**Función Wait y Post**

Las funciones que nos permiten manejar "el color" del semáforo son las siguientes:

`sem_wait(semaforo);`<br/>
`sem_post(semaforo);`<br/>

**Borrar el semáforo**

Para borrar el semáforo, una vez terminada su utilización se usa: 

`sem_close(semaforo);`<br/>
`sem_unlink("sema_dog");`<br/>

**Aclaración**

Acabe aclarar que la analogía del color es para un mejor entendimiento del funcionamiento de los semáforos, sin embargo, estos funcionan es con incremento y decremento de una variable quién controla la cantidad de hilos que pueden ingresar a las zonas críticas del sistema. Cuando se quiere aceptar más de un hilo, la variable se incrementa o decrementa, hasta el tope que hemos puesto inicializado en el cuarto parámetro del semáforo.