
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
## Conceptos
### Interprete: 
Es como una caja negra, que recibe el código fuente de un programa y los datos, está conformado por etapas/fases que validan que el código fuente esté correcto sintáxicamente y semánticamente, si todo está bien ejecuta una salida/resultado.
### Compilador: 
Es como una caja negra que recibe el programa, hace una revisión de semántica y sintaxis y en caso de que esté correcto hace una generación de código/ejecutable para poder utilizarlo cuantas veces queramos de forma que reciba los datos y de la salida/resultado. A diferencia del interprete si genera un objeto que es el ejecutable y generalmente es escrito en código máquina. Se hace una traducción de un código de alto nivel a un código de bajo nivel que es interpretado por la máquina.
### Máquina Abstracta: 
Máquina de Turing

## Proceso de compilación
Etapas:
1. **Análisis Léxico:** Scanning o Análisis lineal.

Objetivos: Reconocer palabras y clasificar palabras.

Retos: Identificar donde empieza y termina cada palabra y determinar que clasificación tiene cada palabra entre palabras comunes, palabras reservadas, identificador, números, operadores...

Debe poder hacer la distinción entre = y ==. 
Cada token representa una secuencia lógica de caracteres.

2. **Parsing:**
3. **Análisis Semántico**
4. **Optimización:**
5. **Generación de Código:**


