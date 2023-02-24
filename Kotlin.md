
val =  Variable de solo lectura.

var = Variable de lectura y escritura.


### Tipos de datos
## Any : 

Clase padre de todas las clases en Kotlin

Class MyClass : Any() { }

Class MyClass() { }

## Unit : 

-Representa un tipo dato "neutro"
-Significa ausencia de un resultado

♦ No un error

♦ No un resultado tangible

fun myFun(): Unit {
 val a = 0
}


val onClick: () -> Unit = { }
