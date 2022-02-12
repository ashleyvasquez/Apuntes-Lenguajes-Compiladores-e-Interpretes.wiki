
# Compiladores e interpretes
# 2/9/2020
## Historia
* Lenguajes de programación: C++, Ruby, Javascript..
* Lenguaje máquina: 1 y 0
* Grace Hopper: Propuso la idea del compilador porque el lenguaje máquina era muy sin sentido.
* La máquina de Von Neumann:
Tiene 3 niveles: 
1. Lenguaje máquina: 1s y 0s
2. Lenguaje ensamblador: Load, Add, Store...
3. Lenguaje de alto nivel.  
* 1954 - Tarjetas perforadas.
* John Backus - ForTran: Primer lenguaje de alto nivel.
* Se crean los conceptos de Front End y Back End que dividía en dos el proceso de compilación.
* Gramaticas de Libre Cotexto: Reglas que permiten que se escriba el código fuente.
* 1993 C -> C++ programación orientada a objetos 
* 1987 Unix 
### 5ta era
* 1991 Python 
* 1991 Visual Basic
* 1992 Ruby 
* 1995: php,Java, Java script 
 Video: https://youtu.be/TrzZ7YQyXbs

## Conceptos
### Interprete: 
Es como una caja negra, que recibe el código fuente de un programa y los datos, está conformado por etapas/fases que validan que el código fuente esté correcto sintáxicamente y semánticamente, si todo está bien ejecuta una salida/resultado.
### Compilador: 
Es como una caja negra que recibe el programa, hace una revisión de semántica y sintaxis y en caso de que esté correcto hace una generación de código/ejecutable para poder utilizarlo cuantas veces queramos de forma que reciba los datos y de la salida/resultado. A diferencia del interprete si genera un objeto que es el ejecutable y generalmente es escrito en código máquina. Se hace una traducción de un código de alto nivel a un código de bajo nivel que es interpretado por la máquina.
### Máquina Abstracta: 
Máquina de Turing

# 4/9/2020
## Proceso de compilación
Etapas:
1. **Análisis Léxico:** Scanning o Análisis lineal.

->Su salida son pares de la palabra y su clasificación

Objetivos: Reconocer palabras y clasificar palabras.

Retos: Identificar donde empieza y termina cada palabra y determinar que clasificación tiene cada palabra entre palabras comunes, palabras reservadas, identificador, números, operadores...
* Divide el texto del programa en "palabras" o "tokens"
* Debe poder hacer la distinción entre = y ==. 
* Cada token representa una secuencia lógica de caracteres.
* La secuencia de caracteres formando un token se llama el "lexema" para el token
* Una tabla de símbolos es una estructura de datos conteniendo un registro para cada identificador y sus atributos.

2. **Parsing:** Análisis sintáctico o Análisis jerárquicos

->Recibe los pares que envía el análisis léxico y retorna un árbol de parseo

* Diagramas(árboles)
* Entender la estructura de la secuencia
* Diagramar secuencias
 

3. **Análisis Semántico**

-> Recibe el árbol de prseo (AST)

* Verifica que la sentencia tenga un sentido "lógico" y "correcto" por ejemplo asignar un string como un int.
* Es una tarea complicada
* Tener cuidado con las ambigüedades

4. **Optimización:**

* La meta es modificar el programa de tal manera que sea capaz de utilizar menos recursos.
* Automáticamente se modifican los programas de tal manera que se ejecuten de forma más rápida y más eficiente y que use menos memoria.
* Puede dividirse en Optimización de código intermedio y Optimización de código final

5. **Generación de Código:**
* Generalmente produce código ensamblador 
* Una traducción a otro lenguaje
* Similar a la forma de traducir en un lenguaje natural.
* Hace la traducción a partir de un lenguaje natural.
* Puede dividirse en Generación de código intermedio y final

## Análisis Léxico

* Empieza a barrer cada uno de los símbolos del código.

**Token:** Componente léxico, es una cadena de caracteres que posee un significado coherente en un lenguaje.

**Lexema:** Secuencia de caracteres que tiene una correspondencia con el patrón para un token determinado.

**Alfabeto(Σ):** Se refiere a algún conjunto finito de símbolos.

**Hilera vacía(ε):** hilera de símbolos que no tiene ningún símbolo " ". 

**Lenguaje:** Se refiere a algún conjunto de hileras generado en base a algún alfabeto.

**Hilera(string):** Secuencia finita de símbolos.

**Clase de token:** La forma en la que clasificamos cada una de las palabras en el análisis léxico.

* Que condiciones debe cumplir la palabra para que cumpla con la clase de token.

* Identificadores, enteros, keywords, espacios en blanco...
### El análisis léxico debe cumplir con dos elementos:
* Reconocer substrings correspondiete a los tokens => lexemas
* Identificar token class de cada lexema => **<token class, lexema>**

**Dificultades**
* Una de las metas de los diseladores de sistemas léxicos es minimizar la cantidad de look ahead (mirar hacia adelante para revisar si tiene sentido lo que se está analizando).
* EL lenguaje PL tiene pocas restricciones.
* Los keywords no son reservados 
* Conflicto con templates anidados en c++
















