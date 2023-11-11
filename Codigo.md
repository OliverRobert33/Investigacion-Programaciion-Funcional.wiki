# Programación Funcional y Reactiva
**1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:**


*  El tipo de dato que devolverá la función integracion.

> La función integracion devolverá un valor numérico que representa la aproximación de la integral definida y será de tipo Double.

 * ¿Cuáles son los parámetros que recibe la función?

> Los parámetros que la función recibe son 3: "f" La función que se desea integrar y los límites inferior y superior de la integral definida "a y b".


***
# Codigo

`scala: def integracion(f: Double => Double, a:Double, b:Double): Double =
 (b-a) * (( f(a) + (4 * f((a+b)/2)) + f(b) )/6)
`

