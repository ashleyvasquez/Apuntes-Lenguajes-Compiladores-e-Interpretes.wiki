# 9/9/2020
# Análisis Léxico
## Expresiones regulares: Para identificar patrones
Los paréntesis son para agrupar
* Definir cada uno de los strings que pertenecen al token class
### Expresiones regulares básicas
1. String simple
2. Epsilon
### Expresiones regulares compuestas
1. Unión A+B   U
2. Concatenación AB  ^
3. Iteración A* A°  -> Clausula de Kleene: *

Afabeto compuesto por 0 y 1 
* 1*= '' + 1 + 111 + 1111...
Ninguna hilera o puede tener 1 o más unos.

* (1+0)1= {11,01}
 unión-concatenación

* 0* + 1*= 1s o 0s, pueden ser varios 1s o 0s pero no combinados 1s y 0s.

* (0+1)* = (0+1)^0 + (0+1)^1 + (0+1)^2... => epsilon + (0+1) + (0+1)(0+1).


(a+b)=(b+a)
ab =! ba

### Especificación léxica.
Letra = [a-zA-Z] => retorna un solo valor porque son uniones
Digito ='0'+'1'+'2'+'3'....+ '9'
Dígitos = Digito+ => DigitoDigito*
Fraccion = ('.' Dígitos)?

### Lexemas
Número: Digito+
Keyword: 'if' 'else'...
Identificador: letra(letra + Digito)* => letras o numeros la cantidad que sea 'variable1' cumple , 'xyz' cumple, '1999a' no cumple.
Parentesis: '('

### Ejercicios:
### 1. 
a. (0+1)(0+1)* o (0+1)+
b. 1(0+1)*1 + 1
c. (0+1)*00 
d.  (0+1)*1(0+1)*1(0+1)*1(0+1)*
e. (0+1)* 110 (0+1)*
f. (0+1)*1(0+1)^9
g.
h.(0+1)+(0+1)^2+(0+1)^3

### 2.
a. a*b*c*
b. (a+b+c)*a*b*(a+b+c)*a*b*(a+b+c)*
c. (a+b)*(a+bb)

## Autómatas Finitos
* Las expresiones regulares proveen la especificación
* Los autómatas finitos proveen la implementación, o sea hace la validación de la expresión regular.
### Componentes de un Autómata Finito:
* Alfabeto de entrada Σ
* Conjunto de estados S
* Un estado inicial n => **no olvidar**
* Un conjunto de estado de aceptación
* Un conjunto de transiciones
### Notación alternativa
* Un estado O
* El estado inicial ->O
* Un estado de aceptación: Dos circulos cocentricos
* Una transición O->0

**Reglas para determinar si una hilera es correcta**
1. Si se pudo validar la hilera completa
2. Si al final el estado actual es un estado de aceptación

**Transición** Para validar si cumple con las reglas de sintaxis.
S1->^aS2
* Otra clase de transición son los movimientos ε, no consume ningún valor de la hilera de entrada, está presente en los dos estados.
* Consumir una entrada(movimiento de la cabeza lectora)


### Autómatas de estado finito Determinístico
* Una transición por entrada por valor: todas las transición que salen de un estado deben ser de **diferente** valor
* No hay movimientos ε
* No hay dos posibles movimientos para la misma entrada
* Toma unicamente un camino
* Son más rápidos para ejecutar

### Autómatas de estado finito **No** Determinístico
* Puede tener múltiples transiciones con el mismo valor
* Si hay movimientos ε
* Generalmente son más pequeños en tamaño

### Proceso
Especificación Lexica => Expresiones Regulares =>NFA => DFA =>Implementación DFA

### ER a NFA
* Ver en la presentación









