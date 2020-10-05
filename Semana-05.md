# 30/09/20

# Error handling
###  Tipos de errores
* Léxico
* Sintaxis
* Semántico
* Correctitud
### Debe
* Reportar los errores de una manera exacta y clara
* Recuperarse de un error de forma rápida
* No perjudicar la velocidad en la compilación
### Tipos de manejador de errores
* Modo pánico
* Producción de errores
* Corección automática local o global.
### Árbol de Sintaxis Abstracta AST
_Árbol de parseo podado_
* Un parseado determina la derivación de una secuencia de tokens, pero el resto del compilador necesita una representación estructural del programa. 
# Top Down Parsing (recursive descendent)
* El arbol de parseo es contruido:
 - Desde arriba
 -De izquierda a derecha
* En caso de no encontrar el camino correcto hace backtracking

**Left factoring**: Cuando dos producciones inician con el mismo token y genera ambiguedad. El top down no funciona correctamente en esos casos

# 02/10/2020

# Predictive Parsing
* Similar a "recursive descendent" pero el parseador puede "predecir" cual producción utilizar.
* look-ahead.
* No hace backtracking.
* Aceptan gramáticas LL(K) Left-to-right -> Left-most derivation -> K tokens lookahead.
* Puede generar ambigüedad
 ### Como mejorar el rpoblema de la ambiguedad
* Retardar la decisión sobre la producción a utilizar.
* La grmática Lefft-factored se utilizará para contruir la tabla de parseo (LL(1))
* En lugar de funciones recursivas se tiene una pila
* Tabla de predicción

