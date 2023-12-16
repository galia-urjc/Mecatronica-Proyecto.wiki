### English
# Electrical Design
***
***

******
### Español
# Diseño Eléctrico
***
Las conexiones eléctricas son vitales para el suministro de energía, la transmisión de datos y la interconexión entre componentes electrónicos, motores y sensores. Facilitan la comunicación de datos desde y hacia el sistema de control, permiten el control preciso de motores y actuadores, y posibilitan la integración electromecánica al conectar eficientemente componentes mecánicos y electrónicos. Un diseño cuidadoso de las conexiones eléctricas también ayuda a evitar interferencias electromagnéticas y ruido que podrían afectar el rendimiento del sistema, garantizando así un funcionamiento robusto y eficiente del proyecto mecatrónico.

Para la realización de esta práctica, se utilizaron componentes fáciles de conseguir y utilizar que se muestran el la siguiente lista:

## Componentes electrónicos utilizados:
* Arduino
* Servo
* Módulo bluetooth
* Sensor ultrasónico
* Motor DC

Así como todo, antes de empezar con la práctica primero se necesita entender la teoría, por lo tanto, a continuación con ayuda de algunos videos entenderemos conceptos que ayudarán a poder modificar cualquier conexión en caso de necesitarlo o quererlo.

[Arduino con servo](https://www.youtube.com/watch?v=R6lrBZLINrw)

[Motores controlados con arduino y puente H ](https://www.youtube.com/watch?v=GPVC84D5ULw)

[Módulo bluetooth](https://www.youtube.com/watch?v=Q4GD3B1-BiQ)

Una vez entendiendo un poco de conocimientos sobre los componentes y su funcionamiento se empiezan a armar el circuito.

## Paso 1: Conexión de los motores 

Para realizar la conexión de los motores, es esencial contar con un puente H, ya que este componente permite que los motores giren en sentido contrario, posibilitando así la marcha atrás del carro. El puente H seleccionado y ensamblado para este propósito es el L298N. Este puente está diseñado para simplificar la conexión de voltaje y tierra de cada motor. En caso de no disponer del L298N, se puede optar por una alternativa más común, como el L293D, que cumple la misma función con diferencias mínimas en la disposición de las conexiones. A continuación, se presenta un gif que ilustra cómo realizar dicha conexión.

![Circuito de conexión de motores](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20motores.gif?raw=true)

Para modificaciones y pruebas se deja el archivo en el link de abajo

[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/0oRqm4s6P3H-motores/editel?returnTo=%2Fdashboard&sharecode=NqH2FVQGLA_kbCOCKyKJ_2AiZI9S5n_lnjSjChBaazU)

## Paso 2: Conexión del compartimiento trasero y sensores(bote)
Para las conexiones en esta sección, se realizarán de acuerdo con el esquema de programación establecido. En dicho esquema se definen tanto los pines de salida como los de entrada. En este contexto, se observa que la señal del servo se conecta al pin 11 del Arduino, seleccionado por su disponibilidad y capacidad de señal PWM. Este servo operará para abrir y cerrar el bote. Las salidas de los dos sensores infrarrojos se vinculan a los pines 3 y 6, ya que son entradas digitales y se encuentran disponibles. Es imperativo recordar que cada componente debe recibir la alimentación adecuada (voltaje y tierra). En este caso, los sensores se alimentan con 3.3V, mientras que el servo requiere 5V.

En la imagen se aprecian dos Arduinos; uno de ellos se destina al funcionamiento del bote, mientras que el segundo aloja toda la programación del carro. Para integrar estos mecanismos y lograr una coordinación eficiente, se establece una conexión entre ambos Arduinos mediante el cable amarillo que se puede apreciar en la imagen. Este enlace facilita la comunicación entre los dispositivos, permitiendo la sincronización y colaboración necesarias para el correcto funcionamiento conjunto del bote y del carro.

![Conexión del funcionamiento de servo y la comunicación entre Arduinos](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20cmto_comun.png?raw=true)

Para modificaciones y pruebas se deja el archivo en el link de abajo

[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/gYIw2ESgAGd-magnificent-gaaris/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=M8Dmk23TiZi3u8n2WFRo1ddFtCLscTU0FjVxQnGWPn0)

## Paso 3 (Opcional): Ojos del carro (servo en la parte de arriba)

Este aparato tiene muchas formas de ser útil. El sensor ultrasónico, que mide distancias sin tocar nada usando ondas de sonido, puede ser como los ojos de un juguete y por lo tanto más atractivo para un niño. Aunque aquí no lo usamos al igual que el servo (una especie de motor), puedes conectarlos si quieres o si se requiere. En una foto se muestra como hacer las conexiones por si decides añadirlos más adelante al proyecto.

![Servo que se encuentra en la parte de arriba del robot (cabeza)](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Servo_ultras%C3%B3nico.png?raw=true)

Para modificaciones y pruebas se deja el archivo en el link de abajo

[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/4YPPUqaEThx-tremendous-gaaris-allis/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=4itRjPYl61w76xyEhKTsKvEAfeCglNNBd91AV7KZcS0)


## Paso 4 (Opcional): Conexión módulo bluetooth

Un módulo Bluetooth es un dispositivo que desempeña un papel esencial en el ámbito de la comunicación inalámbrica entre dispositivos electrónicos. Este componente es particularmente útil en aplicaciones prácticas, como el control remoto de un carro desde un teléfono móvil.

La utilidad del módulo Bluetooth se refleja en su capacidad para simplificar la experiencia del usuario. Al conectar el módulo al carro, se establece una comunicación inalámbrica que permite al usuario ejercer control desde su teléfono móvil. El proceso es intuitivo y fácil de usar; basta con asegurar una conexión estable entre los dispositivos. Para ilustrar este proceso, se proporciona un ejemplo que demuestra cómo encender el módulo, destacando la accesibilidad y simplicidad que caracterizan a esta tecnología.

![Conexión módulo bluetooth](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20m%C3%B3dulo%20bluetooth.png?raw=true)

Para modificaciones y pruebas se deja el archivo en el link de abajo

[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/e9eMJDyaFZp-copy-of-conexion-bloetooht-hc-06/editel?sharecode=vHAd2JxI0L3qfXvfgNp_mHIVhIbHkh7i6-HZQ8TKLIs)

**¡FELICIDADES, HAZ TERMINADO DE REALIZAR LA CONEXIÓN ELÉCTRICA, AHORA ESTAS LISTO PARA EL SIGUIENTE PASO.
SUERTE, DISFRÚTALO!**
***