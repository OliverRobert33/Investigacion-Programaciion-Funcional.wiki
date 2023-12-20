# Método Simpson 1/3

Es una técnica de integración numérica que se utiliza para aproximar el valor de una integral definida. La idea central del método de Simpson 1/3 es dividir el área bajo la curva de la función en segmentos pequeños y luego aproximar cada uno de estos segmentos con una parábola.

![imagen](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/c1662bb9-c514-4021-8034-890beb78ee6f)


La regla de Simpson es la siguiente:

![imagen](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/f28b5918-df4c-452b-912d-abb7ee02b204)

En ella,

* f(x) es llamado el integrando.

* a = es el límite inferior de integración.

* b = es el límite superior de integración.

Este método proporciona una aproximación más precisa de la integral definida en comparación con métodos más simples, como el método del trapecio, especialmente para funciones que pueden aproximarse bien con parábolas.

## Actividad

![imagen](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/f28b5918-df4c-452b-912d-abb7ee02b204)

**1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:**


*  El tipo de dato que devolverá la función integracion.

> La función integracion devolverá un valor numérico que representa la aproximación de la integral definida y será de tipo Double.

 * ¿Cuáles son los parámetros que recibe la función?

> Los parámetros que la función recibe son 3: "f" La función que se desea integrar y los límites inferior y superior de la integral definida "a" y "b".

## Explicación del Código

**Código**

`def integracion(f: Double => Double, a:Double, b:Double): Double =
 (b-a) * ( (f(a) + (4 * f((a+b)/2)) + f(b)) /6)
`

> **a)  def integracion(f: Double => Double, a: Double, b: Double): Double: =>**  Esta línea define una función llamada integracion que toma tres parámetros: una función f que toma un valor Double y devuelve un valor Double, y dos valores Double, a y b. La función devuelve un valor Double, que es la aproximación de la integral definida de f en el intervalo [a,b].

> **b)  (b−a) =>** Esto representa la longitud del intervalo [a,b]. Restar a de b da la longitud del intervalo.

> **c)  f(a) =>** Este término representa el valor de la función en el extremo izquierdo del intervalo (a).

> **d)  f((a+b)/2) =>** Este término representa el valor de la función en el punto medio del intervalo.

> **e)  (4 * f((a+b)/2)) =>** Se multiplica por 4 el valor de la función en el punto medio del intervalo. La regla de Simpson 1/3 asigna un peso de 4 al valor en el punto medio,este valor tiene una contribución significativamente mayor a la aproximación total.

> **f)  f(b) =>** Este término representa el valor de la función en el extremo derecho del intervalo (b).

> **g)  (f(a) + (4 * f((a+b)/2)) + f(b)) =>** Esta es la suma ponderada de los valores de la función en los extremos y en el punto medio del intervalo.

> **h)  ( (f(a) + (4 * f((a+b)/2)) + f(b)) /6) =>** Dividimos la suma ponderada por 6. Este paso escala la suma para ajustar la contribución total al resultado final de la aproximación de la integral.

> **i)  (b-a) * ( (f(a) + (4 * f((a+b)/2)) + f(b)) /6) =>**  Finalmente, multiplicamos la suma ponderada por la escala de longitud del intervalo. Esto da la aproximación de la integral definida.

**3.  Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:**

![imagen](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/c9618cf6-5fb7-4c90-9f80-7ed6a0f99b1b)

**Código**

`def calError(valorEsperado: Double, valorObtenido:Double): Double = math.abs(valorEsperado- valorObtenido)`

> La función calError está diseñada para calcular el error absoluto entre dos valores numéricos: Utilizando la función **math.abs,** que devuelve el valor absoluto de la diferencia entre estos dos valores **(valorEsperado)** y el resultado real obtenido **(valorObtenido)**.

### Referencias
* https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/
* https://es.wikipedia.org/wiki/Regla_de_Simpson 











