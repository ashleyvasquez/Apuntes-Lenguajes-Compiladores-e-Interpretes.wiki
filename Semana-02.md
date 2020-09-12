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
f. 
h.(0+1)+(0+1)^2+(0+1)^3

### 2.
a. a*b*c*
b. (a+b)*a*b*(a+b)*a*b*
c. (a+b)*(a+bb)


