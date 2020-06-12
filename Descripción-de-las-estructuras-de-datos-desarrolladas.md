* VSPointer:

Se creara un nuevo tipo de dato denominado como VSPtr<T>, el cual tendra al menos un atributo de tipo T*. A parte de reservar la memoria para el VSPtr, tambien se reserva la memoria para el tipo de dato a almacenar. Para posteriormente, el programador poder almacenar el dato deseado.

* Lista enlazada:

Se utilizara una Lista enlazada que podra almacenar cualquier tipo de dato dado que se crea con un template. Esta es utilizada por el Garbage Collector. Esta cumple una funcion fundamental dado que las lista enlazadas, hay una que almacenara las estructuras de tipo VSpointer y otra almacenara las estructuras asociadas a las datos de las variables.

* Struct para los datos de los VSpointers:

Estructura utilizada por la lista enlazada, la cual ha sido creada con el fin de almacenar los datos de los VSpointer que se vayan creando. Esta tiene como atributos la direccion del VSPointer, el valor que valor del dato almacenado por este, el tipo de dato que almacena y su identificacion generada 

* Struct Para datos de las variables que apuntan los VSpointer:

Estructura utilizada por la lista enlazada, la cual ha sido creada con el fin de almacenar los datos de una variable en el heap, la cual tiene como atributos, la dirección de los datos, el numero de referencias asociado a el dato y el tipo de dato que es. 
