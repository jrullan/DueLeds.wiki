Welcome to the DueLeds wiki!

A brief explanation in spanish...

#Introducción
Este proyecto consistió de crear un display de LEDs que fuera visible desde cualquier posición a 360 grados para una actividad de promoción en Interphex 2014. Para el proyecto se usaron 8400 LEDs conectados en forma de matriz de 120 columnas x 64 filas. Se usaron dos controladores. El Arduino Due se utilizó para manejar los LEDs y se utilizó un Arduino Uno para detectar las bandas de frecuencias de sonido.

El proyecto fué inspirado y basado en la librería de Adafruit_NeoMatrix. 

#  Funcionalidad
La idea original era crear un display que se pudiera ver desde cualquier dirección en una actividad que sería al aire libre. La librería NeoMatrix de Adafruit ofrece varias funcionalidades tales como dibujar primitivos (lineas, circulos, rectangulos, triangulos, etc.) que serían utiles para crear algunas animaciones con las luces que reaccionaran a la música. El display debía proveer un refresh rate lo más cercano a 30 fps para permitir animaciones fluidas. Para que fuera efectivo debía ser cilíndrico. 

#  LEDs
Escogimos los LEDs WS2812B ya que eran soportados en la librería de Adafruit. Los WS2812B trabajan a 5V y proveen una frecuencia de transmisión de 800KHz.

La forma en que éstos funcionan es a través de un IC incorporado dentro de cada LED. Cada LED está conectado con el siguiente a través de la linea de datos. Un LED recibe la data a través de DIN y el IC setea el color del LED y luego reproduce el resto de la data que recibe a través de DOUT. La data se envía en paquetes de 24 bits. El formato de éstos 24 bits son GGGGGGGG-RRRRRRRR-BBBBBBBB donde el primer bit que recibe es el verde (G7). 

Byte verde: G7 G6 G5 G4 G3 G2 G1 G0

El primer paquete que recibe un LED lo consume para definir su color. El resto simplemente lo reenvía al próximo LED. Una vez todos los LEDs reciben un paquete se debe enviar una pausa mayor de 50uS (microsegundos). Cuando los ICs reciben esta pausa, entonces despliegan el color.

Cada bit se define en términos de una señal cuadrada, donde el duty cycle define si es un 1 o un 0 y el cycle time = 1.25uS, como se muestra en la gráfica abajo.

La ventaja más importante de estos LEDs es que se pueden controlar muchos de ellos utilizando una sola señal. Según el datasheet, son capaces de actualizar 1024 leds a un rate de 30fps teóricamente. Ésto estaba en línea con lo que queríamos hacer. Los que conseguimos venían en rollos de 4 metros. Éstos tienen una distancia entre cada LED de 16.7mm. Decidimos usar 2 metros de LEDS para la circunferencia lo que equivale a 120 LEDs.  La razón principal fue que de esta forma tendríamos 2 líneas con cada rollo de 4 metros y entonces reduciríamos la cantidad de empates y soldaduras requeridas.

Al considerar la separación de estos LEDs la altura nos dió aproximadamente 4 pies. Por esta razón escogimos 64 líneas (múltiplo de 8 más cercano). De esta forma podríamos tener grupos de 960 LEDs para mantenernos en los specs cerca de los 30fps.