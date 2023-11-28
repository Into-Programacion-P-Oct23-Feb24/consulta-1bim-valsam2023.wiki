# Condicionales y Ciclos en Python
## Condicionales
Las condicionales que se estructuran en python son el "if", "elif", "if else", que permiten condicionar la ejecución de uno o varios bloques de sentencia al cumplimiento de una o varias variables.
El **"if"** permite que un programa ejecute unas instrucciones cuando se cumpla una condición. La condición se evalúa siempre si el resultado es True se ejecuta el bloque de sentencias, pero si el resultado es False no se ejecuta el bloque de sentencias. La sintaxis es la siguiente:

1. if condición:
      
      aquí van las ordenes que se ejecutan si la condición es cierta y se pueden ocupar varias lineas 

El **"elif"**  se pueden verificar varias condicionales al incluir una o varias verificaciones "elif" después de su declaración "if" inicial. Hay que tener en cuenta que solo se ejecutara una condición que se evalué como True.
1. if condición:

      bloque 1

2. elif condición:

      bloque 2

Si se cumple la condición 1, se ejecuta el bloque 1
Si no se cumple la condición 1 pero sí que se cumple la condición 2, se ejecuta el bloque 2

El **"if else"** es el caso contrario en la condición, esto quiere decir que si la primera condición del "if" no es cierta, pasa al "else" ya que es de lo contrario a la condición y se ejecuta lo que este dentro del else.

1. if condicion: 

      bloque 1

2. else:
 
      if condicion2:

        bloque2

## Ciclos en Python 
Python cuenta con dos tipos de bucles fundamentales: While, los que tienen un número indefinido de iteraciones, For, los que tienen un número definido de iteraciones.
**While:** Es una forma de iteración en Python que permite repetir la ejecución de un bloque de código siempre y cuando la condición del bucle sea verdadera. El código del cuerpo del bucle debe cambiar una o más variables hasta que la condición resulte falsa y el bucle termine. La sintaxis es la siguiente:

while (condición):
      
       <bloque de código>

Si no hay ninguna variable de iteración que determine cuántas veces tiene que ejecutar un bucle y la condición permanece verdadera, el mismo fragmento de código se repetirá para siempre, lo que producirá un bucle infinito.

**For:** Forma un bucle definido que recorre los elementos de una colección de datos o una secuencia ordenada como listas, diccionarios, tuplas, strings, etc. El bucle hará tantas iteraciones cuántos elementos hay en la secuencia. Tiene la siguiente sintaxis:

for (variable) in (secuencia):

     <bloque de código>

Igual que con el bucle while, se puede usar la sentencia else para agregar una acción adicional al finalizar el bucle.

## BIBLIOGRAFIA:

tecnología, E. b. (1 de Junio de 2023). Escuela británica de artes creativas y tecnología. Recuperado el 28 de Noviembre de 2023, de https://ebac.mx/blog/ciclos-en-python#:~:text=Python%20cuenta%20con%20dos%20tipos,un%20n%C3%BAmero%20definido%20de%20iteraciones.

González, J. D. (s.f.). ProgramarYa. Recuperado el 28 de Noviembre de 2023, de https://www.programarya.com/Cursos/Python/entrada-y-lectura-de-datos#:~:text=Leer%20datos%20por%20teclado%20en,para%20confirmar%20los%20datos%20ingresados.



      
       