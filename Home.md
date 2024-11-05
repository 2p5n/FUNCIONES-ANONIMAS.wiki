# Funciones anónimas - Scala 
## Concepto
Las funciones anónimas, también conocidas como funciones Lambda, son simples y de resolución rápida, surgen como una extension al paradigma de programación funcional por los años 1930 por el matemático Alonzo Church, dentro de su trabajo referido al cálculo Lambda, de ahi su nombre. Church creo este cálculo para expresar funciones sin necesidad de darles un nombre. Actualmente son un elemento clave en la programación, especialmente en funcional y multiparadigma.

Por su naturaleza tienen algunas características, tales estas:
1. **No tienen nombre**: al no tener un nombre no representan un espacio en el código.
2. **Concisa**: Regularmente son cortas y con un objetivo único, por lo que, son rápidas.
3. **Común**: Son usadas para pasar como un argumento a otras funciones o métodos en tiempo real. 

## Aplicación en Scala

Sintaxis de las funciones Lambda:

(Valor: Tipo del Valor) => Calculo
***
(x: Int, y: Int) => x + y
***
### Ejemplo - Producto

La siguiente función, puede ser transformada a una función lambda,

def product(n: Int) = (1 to n).product

A lo cual tendríamos,

val product = (n: Int) => (1 to n).product

## Conclusión

Las funciones lambda son más concisas que las funciones normales y son ideales para operaciones rápidas y específicas. Por ejemplo, en lugar de definir una función normal para sumar los números de 1 a n como 

* def sum(n: Int) = (1 to n).sum, 

una función lambda logra lo mismo de una forma más compacta: 

* val sum = (n: Int) => (1 to n).sum. Del mismo modo,

En resumen, las funciones lambdas permiten un código más breve y flexible, especialmente útil para tener operaciones puntuales.




