* VSPointer:

Se creara un nuevo tipo de dato denominado como VSPtr<T>, el cual actuara como un puntero para visual studio, y aceptara cualquier tipo de dato, dado que es implementado mediante templates. Este tendrá al menos un atributo de tipo T*. A la hora de instanciarse,a parte de reservar la memoria para el VSPtr, también se reserva la memoria para el tipo de dato a almacenar. Para posteriormente, el programador poder almacenar el dato deseado.

* Lista enlazada:

Se utilizará una Lista enlazada que podrá almacenar cualquier tipo de dato, dado que se crea con un template. Esta es utilizada por el Garbage Collector. Esta cumple una funcion fundamental dado que hay una lista enlazada que almacenará las estructuras de tipo VSpointer y otra almacenará las estructuras asociadas a las datos de las variables.

* Struct para los datos de los VSpointers:

Estructura utilizada por la lista enlazada, la cual ha sido creada con el fin de almacenar los datos de los VSpointer que se vayan creando. Esta tiene como atributos la dirección del VSPointer, el valor del dato almacenado por este, el tipo de dato que almacena y su identificacion. 

* Struct Para datos de las variables que apuntan los VSpointer:

Estructura utilizada por la lista enlazada, la cual ha sido creada con el fin de almacenar los datos de una variable en el heap, la cual tiene como atributos, la dirección de los datos, el número de referencias asociado a el dato y el tipo de dato que es. 
