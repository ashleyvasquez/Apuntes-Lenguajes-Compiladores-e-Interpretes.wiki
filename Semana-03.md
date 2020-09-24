# 16/9/2020
## NFA a DFA
### Cierre de epsilon:
Poder moverse un estado sin necesidad de consumir la entrada.
Sirve para poder estar en varios estados a la vez.
Se utiliza una tabla de estados para transformar el NFA a DFA.

# 18/9/2020
## Análisis Sintáctico (Parsing)
* No pueden ser expresados completamente usando expresiones regulares o autómatas.
* El siguiente lenguaje está compuesto de un conjunto de parentesis balanceados.
* Toma la secuencia de tokens como entrada
* Produce un árbol de parseo del programa.

### Gramáticas libres de contexto
* No todas las hileras de tokens son programas válidos
* El parser debe distinguir entre las hileras de tokens válidas y las que no, y generar algún tipo de error.
* Es necesario un lenguaje para describir las hileras de tokens válidos.
* Los lenguajes de programación poseen estructuras recursivas.
* Las GLC son una notación natural para este tipo de estructura recursiva.
* Consiste en:
1. Un conjunto de terminales T
2. Un conjunto de No Terminales N
3. Un símbolo de inicio S 
4. Un conjunto de producciones P: Colección de terminales y/o No Terminales.
* Las producciones son reglas de sintaxis:
 - Donde sea que se utilice S podría ser reemplazado por el dato de más a la derecha, o sea ( S )  
 - Las producciones pueden ser leídas como reglas de reemplazo de tal manera que el valor de la derecha reemplaza al valor de la izquierda
* Los terminales son permanentes
*Un árbol de parseo tiene: terminales en las hojas y No Terminales en el interior de los nodos. Además muestra la asociación de las operaciones. 
* El árbol puede ser left-most(remplaza primero el terminal más a la izquierda) o right-most




