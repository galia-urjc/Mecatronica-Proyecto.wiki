### English
# Step 2: Electrical Design
***
Electrical connections are crucial for power supply, data transmission, and interconnection among electronic components, motors, and sensors. They facilitate data communication to and from the control system, enable precise control of motors and actuators, and allow electromechanical integration by efficiently connecting mechanical and electronic components. Thoughtful design of electrical connections also helps prevent electromagnetic interference and noise that could affect system performance, ensuring robust and efficient operation of the mechatronic project.

For the execution of this practice, easily obtainable and user-friendly components were employed, as listed below.

## Used Electronic Components:
* Arduino
* Servo
* Bluetooth Module
* Ultrasonic Sensor
* DC Motor

Before diving into the practical aspect, it's essential to comprehend the theory. Therefore, with the aid of some videos, we will explore concepts that will assist in modifying any connection if needed or desired.

[Arduino with Servo](https://www.youtube.com/watch?v=R6lrBZLINrw)

[Motors Controlled with Arduino and H-Bridge](https://www.youtube.com/watch?v=GPVC84D5ULw)

[Bluetooth Module](https://www.youtube.com/watch?v=Q4GD3B1-BiQ)

Once a basic understanding of the components and their functionality is gained, the circuit assembly begins.

## Step 1: Motor Connections

To connect the motors, it is essential to have an H-bridge, as this component allows the motors to rotate in the opposite direction, enabling the car to move backward. The chosen and assembled H-bridge for this purpose is the L298N. This bridge is designed to simplify the connection of voltage and ground for each motor. If the L298N is not available, a more common alternative like the L293D can be chosen, performing the same function with minimal differences in connection arrangement. Below is a gif illustrating how to make this connection.

![Motor Connection Circuit](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20motores.gif?raw=true)

For modifications and testing, the file is provided in the link below.

[Access the file by clicking here](https://www.tinkercad.com/things/0oRqm4s6P3H-motores/editel?returnTo=%2Fdashboard&sharecode=NqH2FVQGLA_kbCOCKyKJ_2AiZI9S5n_lnjSjChBaazU)

## Step 2: Connection of the Rear Compartment and Sensors (Compartment)

For the connections in this section, they will be made according to the established programming scheme. In this scheme, both output and input pins are defined. In this context, it is observed that the servo signal is connected to pin 11 of the Arduino, selected for its availability and PWM signal capability. This servo will operate to open and close the compartment. The outputs of the two infrared sensors are linked to pins 3 and 6, as they are digital inputs and are available. It is imperative to remember that each component must receive the correct power supply (voltage and ground). In this case, the sensors are powered with 3.3V, while the servo requires 5V.

The image shows two Arduinos; one is dedicated to the compartment's operation, while the second hosts all the car's programming. To integrate these mechanisms and achieve efficient coordination, a connection is established between both Arduinos using the yellow cable shown in the image. This link facilitates communication between the devices, allowing the necessary synchronization and collaboration for the correct joint operation of the compartment and the car.

![Connection of servo operation and communication between Arduinos](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20cmto_comun.png?raw=true)

For modifications and testing, the file is provided in the link below.

[Access the file by clicking here](https://www.tinkercad.com/things/gYIw2ESgAGd-magnificent-gaaris/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=M8Dmk23TiZi3u8n2WFRo1ddFtCLscTU0FjVxQnGWPn0)

## Step 3 (Optional): Car Eyes (Top Servo)

This device has many ways to be useful. The ultrasonic sensor, which measures distances without touching anything using sound waves, can act as the eyes of a toy and be more appealing to a child. Although we do not use it here, just like the servo (a type of motor), you can connect them if you want or if required. A photo shows how to make the connections in case you decide to add them later to the project.

![Servo located at the top of the robot (head)](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Servo_ultras%C3%B3nico.png?raw=true)

For modifications and testing, the file is provided in the link below.

[Access the file by clicking here](https://www.tinkercad.com/things/4YPPUqaEThx-tremendous-gaaris-allis/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=4itRjPYl61w76xyEhKTsKvEAfeCglNNBd91AV7KZcS0)

## Step 4 (Optional): Bluetooth Module Connection

A Bluetooth module is a device that plays an essential role in wireless communication between electronic devices. This component is particularly useful in practical applications, such as remote control of a car from a mobile phone.

The utility of the Bluetooth module is reflected in its ability to simplify the user experience. By connecting the module to the car, a wireless communication is established, allowing the user to take control from their mobile phone. The process is intuitive and easy to use; just ensure a stable connection between the devices. An example is provided to illustrate this process, highlighting the accessibility and simplicity characteristic of this technology.

![Bluetooth module connection](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20m%C3%B3dulo%20bluetooth.png?raw=true)

For modifications and testing, the file is provided in the link below.

[Access the file by clicking here](https://www.tinkercad.com/things/e9eMJDyaFZp-copy-of-conexion-bloetooht-hc-06/editel?sharecode=vHAd2JxI0L3qfXvfgNp_mHIVhIbHkh7i6-HZQ8TKLIs)

**CONGRATULATIONS, YOU HAVE FINISHED THE ELECTRICAL CONNECTION. NOW YOU ARE READY FOR THE NEXT STEP. GOOD LUCK, EN
***
******
### Español
# Paso 2: Diseño Eléctrico
***
Las conexiones eléctricas son vitales para el suministro de energía, la transmisión de datos y la interconexión entre componentes electrónicos, motores y sensores. Facilitan la comunicación de datos desde y hacia el sistema de control, permiten el control preciso de motores y actuadores, y posibilitan la integración electromecánica al conectar eficientemente componentes mecánicos y electrónicos. Un diseño cuidadoso de las conexiones eléctricas también ayuda a evitar interferencias electromagnéticas y ruido que podrían afectar el rendimiento del sistema, garantizando así un funcionamiento robusto y eficiente del proyecto mecatrónico.

Para la realización de esta práctica, se utilizaron componentes fáciles de conseguir y utilizar que se muestran el la siguiente lista.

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