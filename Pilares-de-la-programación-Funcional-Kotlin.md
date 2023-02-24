## ✳ Inmutabilidad
En Kotlin preferimos val en lugar de var.

Ten cuidado con las colecciones que a pesar de estar declaradas como val estas pueden ser mutables.



## ✳ Sistema de Tipos
Kotlin no es fuertemente tipado pero tampoco es débil. Lo que nos permite usar su sistema de tipos a nuestra conveniencia.



## ✳ Funciones de Orden Superior
Son las funciones que reciben otras como parámetro. Para pasarlas como parámetro usamos su versión simplificada: Lambdas.

Las colecciones tienen muchas funciones de órden superior que usamos todo el tiempo.



## ✳ Funciones Puras
Para conservar la pureza de nuestras funciones, evitaremos crear variables globales que sean usadas entre las funciones. Usar variables globales en funciones proboca efectos colaterales que dificultan predecir el comportamiento de una función.



## ✳ Recursividad
Una forma distinta de iteración. Esta diseñada para recorrer colecciones de datos complejas.
