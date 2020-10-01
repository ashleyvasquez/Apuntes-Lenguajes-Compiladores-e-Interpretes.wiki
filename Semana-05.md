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






