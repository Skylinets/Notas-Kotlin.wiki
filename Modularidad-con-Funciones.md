
Aunque la Modularidad es un tema amplio en donde podemos hablar de muchos principios de diseño de software, esta vez nos concentraremos en cómo podemos hacer nuestro código más limpio solo con Funciones.



Como hemos visto en el curso, nuestras funciones deben ser diseñadas en medida que hagan una sola cosa.

Haciendo esto nuestro código comenzará a verse en varios bloques en lugar de un solo bloque largo, justo como estaba nuestra función main al inicio.



Cuando tienes varios bloques de código dónde cada uno hace una sola cosa, reutilizarlos para armar cosas nuevas se vuelve muy mágico casi como si estuvieras jugando con Legos.


![image](https://user-images.githubusercontent.com/90219206/221185371-761f3864-2eff-4f23-97dd-da5cabdca8eb.png)



La clave para que esto se dé así es que tus funciones siempre tengan una responsabilidad, no las satures, son como adolescentes, no quieren tantas responsabilidades 😉


### Modularizando Código
Aunque en el curso hemos estado aplicando y ejercitándo el principio de modularidad, veámos un ejemplo más cómo luce un código sin modularidad y uno con.



El siguiente código es legible pero muestra dos niveles de anidación por abstracción, queremos corregir esto usando Modularidad.


<div class="ud-component--base-components--code-block"><div><pre class="prettyprint linenums prettyprinted" role="presentation" style=""><ol class="linenums"><li class="L0"><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">isLoggedIn</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L1"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario está logueado"</span><span class="pun">)</span></li><li class="L2"><span class="pln">    </span><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">hasAddress</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L3"><span class="pln">        println</span><span class="pun">(</span><span class="str">"Mostrar lista de direcciones"</span><span class="pun">)</span></li><li class="L4"><span class="pln">    </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L5"><span class="pln">        println</span><span class="pun">(</span><span class="str">"El usuario no tiene direcciones"</span><span class="pun">)</span></li><li class="L6"><span class="pln">    </span><span class="pun">}</span></li><li class="L7"><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L8"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario no logueado"</span><span class="pun">)</span></li><li class="L9"><span class="pun">}</span></li></ol></pre></div></div>

Simplemente creando otra función que se lleve la responsabilidad de verificar si el usuario tiene una dirección, ya estamos aplicando dos cosas.

A. Desahogando nestra función de dos responsabilidades: 1. Comparar si el usuario está logeado y 2. Verificar si tiene una dirección

B. Modularizando



## El código sería más entendible de esta forma:

<div class="ud-component--base-components--code-block"><div><pre class="prettyprint linenums prettyprinted" role="presentation" style=""><ol class="linenums"><li class="L0"><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">isLoggedIn</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span></li><li class="L1"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario está logueado"</span><span class="pun">)</span><span class="pln"> </span></li><li class="L2"><span class="pln">    verifyIfHasAddress</span><span class="pun">()</span></li><li class="L3"><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span></li><li class="L4"><span class="pln">    println</span><span class="pun">(</span><span class="str">"Usuario no logueado"</span><span class="pun">)</span></li><li class="L5"><span class="pun">}</span></li></ol></pre></div></div>

No olvides usar un nivel de anidación por abstracción, esto te ayudará a distinguir responsabilidades y a modularizar.


