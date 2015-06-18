Welcome to the PROYECTO_ARQUI wiki!

# INSTRUCCIONES NUEVAS UTILIZADAS

### Directiva DB (Define Byte)

Sintaxis: [nom_variable] DB expresión

* La directiva DB reserva memoria para datos de tipo byte (8 bits), o para una variable de este tipo, inicializando o no dicho byte y los posteriores.

* El nombre de la variable es opcional, y se asigna dicho nombre para el primer byte (recordar que el lenguaje máquina no entiende de variables, si no de direcciones de memoria. Una variable es una etiqueta o referencia para el compilador, el cual sustituye cada referencia a esta variable por la dirección de memoria correspondiente). 

* La expresión es el valor inicial de la variable, y puede ser:

1. Una constante numérica positiva o negativa con rango de byte (-128 a +127, ó de 0 a 255).
2. Una cadena de caracteres delimitada por comillas simples o dobles.
3. Un signo interrogante (?), que indica valor indefinido. Sólo reserva espacio en la memoria.
4. n DUP(expresión), que repite 'n' veces la 'expresión'.

Ejemplos:
 
 VALOR DB 111

 TEXTO DB "HOLA, SOY UN TEXTO"

 CALCULO DB 15*2

 RESERVA DB 15 DUP(?)


### Operador OFFSET

Sintaxis:
OFFSET <variable>
OFFSET <etiqueta>

• Devuelve el OFFSET (desplazamiento) de la variable o etiqueta especificada.
El desplazamiento es la posición desde el principio del segmento hasta la expresión indicada. 

• Ejemplo:
MOV DX,OFFSET TEXTO ; Mover a DX el desplazamiento ó  posición de la variable TEXTO



###INT 21H
Interrupción del DOS.

	###### Función 09H

Esta función despliega los caracteres, uno a uno, desde la dirección indicada en el registro DS:DX hasta encontrar un caracter $, que es interpretado como el final de la cadena.

	Registros de llamada:
 AH = 09H.

 DS:DX = Dirección de inicio de una cadena de caracteres.

	Registros de retorno:
Ninguno.

