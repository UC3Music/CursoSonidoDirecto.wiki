![](https://github.com/UC3Music/CursoSonidoDirecto/blob/master/FotosWiki/coaxialaudio.jpg)
# Why Not Wye
Esto es una traducción, el artículo original en: https://www.rane.com/note109.html
El artículo original lo han borrado del servidor de rane.com, ahora el documento se puede consultar aquí: https://web.archive.org/web/20140606043742/http://www.rane.com/pdf/ranenotes/Why_Not_Wye.pdf
Y la colección completa aquí: https://web.archive.org/web/20160112040747/http://www.rane.com/pdf/ranenotes/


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
![](https://github.com/UC3Music/CursoSonidoDirecto/blob/master/FotosWiki/SumaFigura1.jpg)

## Caja de suma estéreo a mono
La figura 2 muestra el circuito para combinar ambos canales del estéreo a una salida mono. Este montaje se puede realizar con conectores jack de 1/4 o de 1/8. Las apreciaciones respecto a la elección de las resistencias son las mismas que en la figura 1.
![](https://github.com/UC3Music/CursoSonidoDirecto/blob/master/FotosWiki/SumaFigura2.jpg)

## Caja de suma balanceada
Las figuras 3 y 4 muestran los circuitos y las partes requeridas para construir una caja de suma balanceada. El diseño es una extensión natural del diseño que aparece en la figura 1. Aquí, tanto el positivo (pin2, punta del jack), como el negativo (pin3, anillo del jack) se conectan entre sí a través de su respectiva resistencia. En este caso es muy importante usar resistencias de precisión para garantizar que las propiedades de rechazo de ruido (common-mode rejection) se mantienen.
![](https://github.com/UC3Music/CursoSonidoDirecto/blob/master/FotosWiki/SumaFigura3.jpg)
![](https://github.com/UC3Music/CursoSonidoDirecto/blob/master/FotosWiki/SumaFigura4.jpg)

# Más opciones para el circuito
Si además de la señal sumada, quieres obtener las señales sin sumar (aquí usaríamos un cable en Y de la manera tradicional para duplicar una señal) las cosas se complican un poco, pero se puede conseguir. Si lo único que quieres es utilizar la señal sumada, sáltate esta sección.

El problema que surge de usar las tres salidas (las dos originales y la nueva salida sumada) es que la separación de canales (crosstalk) no va a ser óptimo. Esto es que cuando pretendamos escuchar sólamente la copia del canal A, se colará un poco de la señal B. En un mundo perfecto donde las impedancias de salida fuesen idealmente cero, la separación de canales no se degradaría. Sin embargo, mientras tengamos que lidiar con condiciones del mundo real y con impedancias de salida no tan bajas (desde unos 50 ohmios que es lo normal, hasta 600 ohmios que es bastante alto), incluso una baja impedancia de salida de 47 ohmios produce una separación de canales de sólo 27dB. Esto es, la señal no deseada está 27dB por debajo de la señal deseada. (Hablando técnicamente: la señal no deseada, a través del circuito sumador, muestra una resistencia de 1011.3 ohmios intentando llevar una resistencia de 47 ohmios de la señal deseada, produciendo 27dB de crosstalk).

27dB puede parecer no muy problemático. Para tomar perspectiva, la separacion de canales de un sistema de reproducción de discos de vinilo más o menos tiene el mismo crosstalk. Es más o menos la separación de canales que tenían los equipos HiFi domésticos de los años 70.

Sin embargo para sistemas profesionales esto puede no ser suficiente. Incluso aunque aceptemos esta separación de canales, el sistema se podría mejorar si escalamos el valor de las resistencias en un factor de 10. La separación de canales mejoraría de 27 a 46dB. sin embargo, perderíamos la capacidad de manejar cables largos ya que aumenta la impedancia de salida del mezclador. Un límite realístico es que nuestro mezclador puede manejar hasta 3000pF de capacidad. Si usamos cable de 150pF/m, esto nos limitaría a un cable de máximo 20m. Si tu montaje se puede permitir usar cables cortos, considera aumentar los valores de las resistencias para conseguir mejor separación de canales.