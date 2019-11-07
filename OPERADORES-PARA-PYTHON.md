# OPERADORES ARITMÉTICOS

Los valores numéricos son además el resultado de una serie de operadores aritméticos y matemáticos:

**Operador Suma**

El operador + suma los valores de tipo de datos numéricos.

>>> 3 + 2
5

**Operador Resta**
El operador - resta los valores de tipo de datos numéricos.

>>> 4 - 7
-3

**Operador Negación**
El operador - asigna un valor negativo a un tipo de datos numéricos.

>>> -7
-7

**Operador Multiplicación**
El operador * multiplica los valores de tipo de datos numéricos.

>>> 2 * 6
12

 **Operador Exponente**
El operador ** calcula el exponente entre valores de tipo de datos numéricos.

>>> 2 ** 6
64

**Operador división**
El operador división el resultado que se devuelve es un número real.

>>> 3.5 / 2
1.75

** Operador división entera**
El operador división entera el resultado que se devuelve es solo la parte entera.

>>> 3.5 // 22
1.0
No obstante hay que tener en cuenta que si utilizamos dos operandos enteros, Python determinará que quiere que la variable resultado también sea un entero, por lo que el resultado de, por ejemplo, 3 / 2 y 3 // 2 sería el mismo: 1.

Si quisiéramos obtener los decimales necesitaríamos que al menos uno de los operandos fuera un número real, bien indicando los decimales:

r = 3.0 / 2
O bien utilizando la función float() para convertir a entero coma flotante o real:

r = float(3) / 2
Esto es así porque cuando se mezclan tipos de números, Python convierte todos los operandos al tipo más complejo de entre los tipos de los operandos.

**Operador Módulo**
El operador módulo no hace otra cosa que devolver el resto de la división entre los dos operandos. En el ejemplo, 7 / 2 sería 3, con 1 de resto, luego el módulo es 1.

>>> 7 % 2
1

 **Orden de precedencia**
El orden de precedencia de ejecución de los operadores aritméticos es:

Exponente: **
Negación: -
Multiplicación, División, División entera, Módulo: *, /, //, %
Suma, Resta: +, -
Eso quiere decir que se debe usar así:

>>> 2**1/12
0.16666666666666666
>>>
Más igualmente usted puede omitir este orden de precedencia de ejecución de los operadores aritméticos usando paréntesis () anidados entre cada nivel calculo, por ejemplo:

>>> 2**(1/12)
1.0594630943592953
>>>
**Ejemplos**

A continuación, se presentan algunos ejemplos de su uso:

Ejemplo de definir variables numéricas

a, b, c, d = 26, 11.3, 5, 3.5
Ejemplo de operador aritmético Suma, Añade valores a cada lado del operador.

print a + b
Ejemplo de operador aritmético Resta, Resta el operando de la derecha del operador del lado izquierdo.

print c - a
Ejemplo de operador aritmético Multiplicación, Multiplica los valores de ambos lados del operador.

print d * c
Ejemplo de operador aritmético Exponente, Realiza el cálculo exponencial (potencia) de los operadores.

print c ** 2
Ejemplo de operador aritmético División.

print float(c) / a
Ejemplo de operador aritmético División entera.

print 7 / 3
Ejemplo de operador aritmético Cociente de una división, la división de operandos que el resultado es el cociente en el cual se eliminan los dígitos después del punto decimal.

print a // c
Ejemplo de operador aritmético Módulo, el cual divide el operando de la izquierda por el operador del lado derecho y devuelve el resto.

print 7 % 3
## OPERADORES RELACIONALES
Los valores booleanos son además el resultado de expresiones que utilizan operadores relacionales (comparaciones entre valores):

**Operador ==**
El operador == evalua que los valores sean iguales para varios tipos de datos.

>>> 5 == 3
False
>>> 5 == 5
True
>>> "Plone" == 5
False
>>> "Plone" == "Plone"
True
>>> type("Plone") == str
True

**Operador !=**
El operador != evalua si los valores son distintos.

>>> 5 != 3
True
>>> "Plone" != 5
True
>>> "Plone" != False
True

** Operador <**
El operador < evalua si el valor del lado izquierdo es menor que el valor del lado derecho.

>>> 5 < 3
False

**Operador >**
El operador > evalua si el valor del lado izquierdo es mayor que el valor del lado derecho.

>>> 5 > 3
True

**Operador <=**
El operador <= evalua si el valor del lado izquierdo es menor o igual que el valor del lado derecho.

>>> 5 <= 3
False

**Operador >=**
El operador >= evalua si el valor del lado izquierdo es mayor o igual que el valor del lado derecho.

>>> 5 >= 3
True

**Ejemplos**
A continuación, se presentan algunos ejemplos de su uso:

Ejemplo de definir variables numéricas

a, b, a1, b1, c1 = 5, 5, 7, 3, 3
cadena1, cadena2 = 'Hola', 'Adiós'
lista1, lista2 = [1, 'Lista Python', 23], [11, 'Lista Python', 23]
Ejemplo de operador relacional Igual

c = a == b
print c

cadenas = cadena1 == cadena2
print cadenas

listas = lista1 == lista2
print listas
Ejemplo de operador relacional Diferente

d = a1 != b
print d

cadena0 = cadena1 != cadena2
print cadena0
Ejemplo de operador relacional Menor que

f = b1 < a1
print f
Ejemplo de operador relacional Mayor que

e = a1 > b1
print e
Ejemplo de operador relacional Menor o igual que

h = b1 <= c1
print h
Ejemplo de operador relacional Mayor o igual que

g = b1 >= c1
print g

### OPERADORES LÓGICOS
Estos son los distintos tipos de operadores con los que puede trabajar con valores booleanos, los llamados operadores lógicos o condicionales:

**Operador and**
El operador and evalúa si el valor del lado izquierdo y el lado derecho se cumple.

>>> True and False
False

**Operador or**
El operador or evalúa si el valor del lado izquierdo o el lado derecho se cumple.

>>> True or False
True

**Operador not**
El operador not devuelve el valor opuesto la valor booleano.

>>> not True
False
Si la expresión es True el valor devuelto es False, de lo contrario si la expresión es False el valor devuelto es True.

>>> not False
True

 **Ejemplos**
A continuación, se presentan algunos ejemplos de su uso:

Definir variables usadas en los siguientes ejemplos:

a, b = 10, 20
Ejemplo de operador lógico and:

if (a and b):
   print "Las variables 'a' y 'b' son VERDADERO."
else:
   print "O bien la variable 'a' no es VERDADERO " + \
   "o la variable 'b' no es VERDADERO."
Ejemplo de operador lógico or:

if (a or b):
   print "O bien la variable 'a' es VERDADERA " + \
   "o la variable 'b' es VERDADERA " + \
   "o ambas variables son VERDADERAS."
else:
   print "Ni la variable 'a' es VERDADERA ni " + \
   "la variable 'b' es VERDADERA."
Ejemplo de operador lógico not:

if not(a and b):
   print "Ni la variable 'a' NO es VERDADERA " + \
   "o la variable 'b' NO es VERDADERA."
else:
   print "Las variables 'a' y 'b' son VERDADERAS."

Recuperado de: https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion3/operadores_aritmeticos.html

Recuperado de: https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion4/operadores_logicos.html

recuperado de: https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion3/operadores_relacionales.html