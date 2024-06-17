## Variables en Kotlin

- **val**: Variable de solo lectura.
- **var**: Variable de lectura y escritura.


## Tipos de Datos

### Any
- Clase padre de todas las clases en Kotlin.
- Ejemplo de uso:
  ```kotlin
  class MyClass : Any() {
  }

## Unit

`Unit` representa un tipo de dato "neutro" en Kotlin, lo que significa ausencia de un resultado tangible. No indica un error ni proporciona un resultado concreto.

### Ejemplo de uso:

```kotlin
fun myFun(): Unit {
    val a = 0
}
val onClick: () -> Unit = {
// Acción a realizar al hacer clic
}



### Modularidad con Funciones


Aunque la Modularidad es un tema amplio en donde podemos hablar de muchos principios de diseño de software, esta vez nos concentraremos en cómo podemos hacer nuestro código más limpio solo con Funciones.



Como hemos visto en el curso, nuestras funciones deben ser diseñadas en medida que hagan una sola cosa.

Haciendo esto nuestro código comenzará a verse en varios bloques en lugar de un solo bloque largo, justo como estaba nuestra función main al inicio.



Cuando tienes varios bloques de código dónde cada uno hace una sola cosa, reutilizarlos para armar cosas nuevas se vuelve muy mágico casi como si estuvieras jugando con Legos.


![image](https://user-images.githubusercontent.com/90219206/221185371-761f3864-2eff-4f23-97dd-da5cabdca8eb.png)



La clave para que esto se dé así es que tus funciones siempre tengan una responsabilidad, no las satures, son como adolescentes, no quieren tantas responsabilidades 😉


### Modularizando Código
Aunque en el curso hemos estado aplicando y ejercitando el principio de modularidad, veamos un ejemplo más cómo luce un código sin modularidad y uno con
el siguiente código es legible pero muestra dos niveles de anidación por abstracción, queremos corregir esto usando Modularidad.


<div class="ud-component--base-components--code-block"><div><pre class="prettyprint linenums prettyprinted" role="presentation" style=""><ol class="linenums"><li class="L0"><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">isLoggedIn</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L1"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario está logueado"</span><span class="pun">)</span></li><li class="L2"><span class="pln">    </span><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">hasAddress</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L3"><span class="pln">        println</span><span class="pun">(</span><span class="str">"Mostrar lista de direcciones"</span><span class="pun">)</span></li><li class="L4"><span class="pln">    </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L5"><span class="pln">        println</span><span class="pun">(</span><span class="str">"El usuario no tiene direcciones"</span><span class="pun">)</span></li><li class="L6"><span class="pln">    </span><span class="pun">}</span></li><li class="L7"><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L8"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario no logueado"</span><span class="pun">)</span></li><li class="L9"><span class="pun">}</span></li></ol></pre></div></div>

Simplemente creando otra función que se lleve la responsabilidad de verificar si el usuario tiene una dirección, ya estamos aplicando dos cosas.

A. Desahogando nuestra función de dos responsabilidades: 1. Comparar si el usuario está logueado y 2. Verificar si tiene una dirección

B. Modularizando



## El código sería más entendible de esta forma:

<div class="ud-component--base-components--code-block"><div><pre class="prettyprint linenums prettyprinted" role="presentation" style=""><ol class="linenums"><li class="L0"><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">isLoggedIn</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L1"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario está logueado"</span><span class="pun">)</span><span class="pln"> </span></li><li class="L2"><span class="pln">    verifyIfHasAddress</span><span class="pun">()</span></li><li class="L3"><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L4"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario no logueado"</span><span class="pun">)</span></li><li class="L5"><span class="pun">}</span></li></ol></pre></div></div>

No olvides usar un nivel de anidación por abstracción, esto te ayudará a distinguir responsabilidades y a modularizar.



### Pilares de la programación Funcional Kotlin

## ✳ Inmutabilidad
En Kotlin preferimos val en lugar de var.

Ten cuidado con las colecciones que a pesar de estar declaradas como val estas pueden ser mutables.



## ✳ Sistema de Tipos
 • Kotlin no es fuertemente tipado pero tampoco es débil. Lo que nos permite usar su sistema de tipos a nuestra conveniencia.



## ✳ Funciones de Orden Superior
 • Son las funciones que reciben otras como parámetro. Para pasarlas como parámetro usamos su versión simplificada: Lambdas.

 • Las colecciones tienen muchas funciones de orden superior que usamos todo el tiempo.



## ✳ Funciones Puras
 • Para conservar la pureza de nuestras funciones, evitaremos crear variables globales que sean usadas entre las funciones. Usar variables globales en funciones provoca efectos colaterales que dificultan predecir el comportamiento de una función.



## ✳ Recursividad
 • Una forma distinta de iteración. Esta diseñada para recorrer colecciones de datos complejas.




### Repasando Recursividad

## En Resumen:

• La Recursividad es una forma diferente de iteración.

• Siempre que podemos solemos resolver un problema iterativo usando un bucle for, cierto?

• Pero qué pasaría si te dijera que hay otra forma de iterar colecciones de datos


![image](https://user-images.githubusercontent.com/90219206/221184012-6a63e950-927d-4c78-809d-2f90f651774a.png)


👩‍🎤 La Recursividad es un arma muy secreta que tiene la programación para recorrer listas. 

🌿 Lo mejor es que puedes usarla para estructuras de datos más complejas como Árboles y Grafos.



## Analicemos nuestro algoritmo para obtener la suma total de edades de nuestra familia. 

✨ Una de las claves para saber que un problema podría resolverse usando Recursividad es detectar que un proceso se repite a lo largo de la estructura de datos hasta que se acabe.


![image](https://user-images.githubusercontent.com/90219206/221184060-0ebcd06b-f7a8-4aa4-9617-e20372b816c3.png)

![image](https://user-images.githubusercontent.com/90219206/221184079-68e7cc2d-4e6e-41e9-8960-8c5faa4d8ab1.png)

![image](https://user-images.githubusercontent.com/90219206/221184101-a6769600-117d-4bac-b337-5f7c16b637b4.png)



🧠 El proceso que se repite sería tu Caso Recursivo y la condición que dicta que la iteración terminó es tu Caso Base.





🔄 Para crear una iteración a la vez la Recursividad usa un Estructura de Datos que es su arma secreta

✨ Stack de Memoria ✨

Donde la primera iteración en registrarse es la primera que entra al Stack y la última en entrar es la primera en salir.



Comparar el gráfico con el código


