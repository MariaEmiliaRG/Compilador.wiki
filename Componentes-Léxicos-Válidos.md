<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-6e51153e-7fff-91b4-d339-c360a3b203a1">

Las características de cada uno de los componentes fueron acordadas por todos los alumnos del grupo 3 de compiladores. En la siguiente tabla se describen cada una de las clases y se incluye la expresión regular que utilizamos para su identificación. 

## Tabla de clases de los componentes léxicos

Clase | Descripción | Expresión Regular
-- | -- | --
0 | Palabras reservadas: Revisar tabla de palabras reservadas. | alternative\|big\|evaluate\|instead\|large\|loop\|make\|number\|other\|real\|repeat\|select\|small\|step\|stop\|symbol\|throw
1 | Identificadores: Iniciar con $ y le sigue al menos una letra minúscula o mayúscula. | \$[A-Za-z]+
2 | Constantes numéricas enteras: En base 10, secuencia de dígitos del 0 al 9, sin incluir 0 a la izquierda. En base 8, se inicia con O u o seguido de dígitos del 0 al 7. | 0\|([1-9][0-9]*)\|([Oo][1-7][0-7]*)
3 | Constantes numéricas reales: Siempre se debe incluir la parte decimal, y es opcional la parte entera. | ([1-9]*\|0?)\.[0-9]+
4 | Constantes cadenas: Encerrado entre comillas cualquier secuencia de más de un carácter que no contenga “ ni ‘. Para cadenas de un solo carácter, encerrado entre apóstrofo. La cadena de un apóstrofo debe ser encerrada por comillas. No se aceptan cadenas vacías. | \"[^\"]{0,100}\"
5 | Símbolos especiales: [ ] ( ) { } , : ; | [\[\]\(\)\{\},;:]
6 | Operadores aritméticos: - * / % \ ^ + | [-\+\*\\\^/%]
7 | Operadores relacionales: <  >  <=  >=  ==  != | [<>=!]=\|[<>]
8 | Operados de asignación: = | =

## Tabla de palabras reservadas

Valor | Palabra reservada | Equivalente en C 
-- | -- | -- 
0 | alternative | case 
1 | big | long 
2 | evaluate | if  
3 | instead | else 
4 | large | double  
5 | loop | while  
6 | make | do 
7 | number | int  
8 | other | default 
9 | real | float
10 | repeat | for
11 | select | switch
12 | small | short
13 | step | continue
14 | stop | break
15 | symbol | char
16 | throw | return

## Tabla operadores relacionales

Valor | Op. Relacional
-- | --
0 | <
1 | >
2 | <=
3 | >=
4 | ==
5 | !=


</div><!--EndFragment-->
</body>
</html>