# Why Not Wye
Esto es una traducción, el artículo original en: https://www.rane.com/note109.html

## Introducción:
Los cables en Y nunca deberían de haber sido creados. Con este cable, cualquier cosa que se pueda conectar mal, se conectará mal.

Un cable en Y usado para separar una señal en dos, está correctamente empleado. Sin embargo, un cable en Y usado para mezclar dos señales en una está abusando del equipo e incluso puede dañarlo.

La regla es la siguiente: las salidas son de baja impedancia y sólo deben conetarse a entradas de alta impedancia. Nunca conectar dos salidas juntas, nunca. Si lo haces, cada salida intentará llevar la otra salida a su mismo voltaje, y como son de baja impedancia circulará una alta corriente, forzando ambas salidas a su límite de corriente y pudiendo dañarlo. Como poco producirá una severa distorsión.


## Sumar dos señales (canal derecho y canal izquierdo) para reproducirlo en un pequeño equipo de un sólo altavoz.
En ocasiones, sólo instalamos un altavoz para poner música. Y la música es estéreo, y nuestro altavoz es mono.
Podemos usar una pequeña mesa de mezclas de dos canales. Pondremos en canal izquierdo en la entrada 1 de la mesa, y pondremos el canal derecho en la entrada 2 de la mesa. Pondremos los controles de PAN (panoramización) completamente centrados. Y los ajustes de ganancia idénticos en ambos canales. Y el fader de cada canal también en posición idéntica. Podremos usar cualquiera de las dos salidas de la mesa de mezclas (da igual la salida izquierda que la derecha). Este montaje no es complejo pero requiere tener una pequeña mesa de mezclas y colocar varios cables que puede ser engorroso cuando puede ser resuelto de una manera más sencilla, utilizando el montaje que se indica más abajo.

## Sumar dos señales para conseguir los subwoofers en mono
Uno de los ejemplos más comunes donde quieres juntar dos señales (un estéreo) a mono es para conseguir una señal mono para subwoofers.

Ya que las frecuencias por debajo de 100Hz tienen una longitud de onda tan larga (más de un metro), es muy difícil localizar en el espacio la procedencia de un sonido grave. Simplemente las percibimos como si viniesen en todas direcciones. Debido a este fenómeno, un sólo subwoofer es una manera popularmente eficiente para añadir subgrave a un sistema pequeño. Incluso en los sistemas grandes con varias cajas de subgrave, es útil y conveniente usarlo en mono.
Para realizar esta conexión, debes usar la solución detallada más abajo.


# Cajas de suma pasiva
## Caja de suma pasiva no balanceada
La figura 1 muestra el circuito requerido para sumar dos fuentes con salida no balanceada. Dos resistencias unen cada entrada y se juntan con una tercer resistencia que lo conecta a la masa común. Las dos señales juntas salen por un jack no balanceado. 
Según este diseño, la impedancia de entrada es de 1000 ohmios aproxiamadamente, y la impedancia de salida es de 250 ohmios aproximadamente. La impedancia de salida es suficientemente baja como para manejar tiradas largas de cable, incluso siendo un circuito pasivo. La impedancia de entrada de 1000 ohmios es bastante baja y requiere capacidad de trabajo a 600 ohmios por parte del dispositivo de salida, pero esto no debería ser problema para equipo moderno y menos aun para una salida de auriculares o similar.

Los anillos del jack están juntos unos a otros, como también lo están las mallas: sin embargo, los anillos y las mallas no están juntos eléctricamente. Dejar la salida flotante de esta manera hace la caja compatible con cables y sistemas balanceados o no balanceados. Usando cables mono simplemente juntan el anillo con la malla y ahora la caja funciona como una caja de suma no balanceada, mientras que usando cables balanceados adquieres los beneficios de usar el sistema flotante.

## Caja de suma estéreo a mono
La figura 2 muestra el circuito para combinar ambos canales del estéreo a una salida mono. Este montaje se puede realizar con conectores jack de 1/4 o de 1/8. Las apreciaciones respecto a la elección de las resistencias son las mismas que en la figura 1.