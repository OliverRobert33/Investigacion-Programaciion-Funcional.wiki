# La regla de Simpson

La regla de Simpson es un método de integración numérica. En otras palabras, es la aproximación numérica de integrales definidas.

La regla de Simpson es la siguiente:

En ella,

* f(x) es llamado el integrand.

* a = es el límite inferior de integración.

* b = es el límite superior de integración.


## Actividad
**1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:**


*  El tipo de dato que devolverá la función integracion.

> La función integracion devolverá un valor numérico que representa la aproximación de la integral definida y será de tipo Double.

 * ¿Cuáles son los parámetros que recibe la función?

> Los parámetros que la función recibe son 3: "f" La función que se desea integrar y los límites inferior y superior de la integral definida "a y b".

## Explicación del Código


![image](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/b4e7cfec-2af0-468d-9017-57e7712d695b)

`scala: def integracion(f: Double => Double, a:Double, b:Double): Double =
 (b-a) * (( f(a) + (4 * f((a+b)/2)) + f(b) )/6)
`

Primero definimos la función de integración que tiene como objetivo aproximar el valor de una integral definida utilizando el método de Simpson. f: Representa la función que se desea integrar. Es una función que toma un Double como entrada y devuelve un Double. "a" es el límite inferior y "b" es el limite superior del intervalo de integración. 
* **(b - a):** Multiplica la diferencia entre los límites superior e inferior por el resultado de la fórmula para obtener la aproximación final.

* **f(a):** Evalúa la función en el límite inferior a.


* **4 * f((a + b) / 2):** Evalúa la función en el punto medio entre a y b, multiplicado por 4.

* **f(b):** Evalúa la función en el límite superior b.

* **((f(a) + 4 * f((a + b) / 2) + f(b)) / 6):** Calcula la suma ponderada de los valores evaluados y la divide por 6, de acuerdo con la fórmula del método de Simpson.

* **(b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6):** Multiplica esta suma ponderada por la longitud del intervalo (la diferencia entre b y a), lo que da la aproximación final de la integral definida.

### Referencias
* https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/
* https://es.wikipedia.org/wiki/Regla_de_Simpson 











