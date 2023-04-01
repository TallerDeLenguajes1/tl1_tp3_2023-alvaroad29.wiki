# Diferencia entre memoria dinámica y estática
 La **memoria estática** se asigna en el tiempo de compilación, se guarda en lugar de la memoria llamado _stack_ son útiles cuando conozco de antemano la cantidad de espacio a utilizar, es de mas rápido acceso que la memorias dinámica, se libera automáticamente. 
 Mientras que la **memoria dinámica** se asigna durante el tiempo de ejecución, con la funciones `malloc( ) calloc y realloc( )` y luego se libera la memoria asignada con la función `free( )`, esto permite mas flexibilidad en nuestros programas.  La memoria dinámica se almacena en un lugar de la memoria llamada _heap_. Es útil cuando se requiere asignar una cantidad variable de memoria, su acceso es mas lento que la memoria estática ya que requiere asignar y liberar la memoria.








