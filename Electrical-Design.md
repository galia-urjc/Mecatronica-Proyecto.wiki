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

>>[Arduino con servo](https://www.youtube.com/watch?v=R6lrBZLINrw)

>>[Motores controlados con arduino y puente H ](https://www.youtube.com/watch?v=GPVC84D5ULw)

>>[Módulo bluetooth](https://www.youtube.com/watch?v=Q4GD3B1-BiQ)

Una vez entendiendo un poco de conocimientos sobre los componentes y su funcionamiento se empiezan a armar el circuito.

## Paso 1: Conexión de los motores 

Para poder realizar la conexión de los motores se necesita un puente H, con este componente se puede lograr que los motores puedan girar en sentido contrario y así conseguir la reversa del carro.
El punete H utilizado y ensamblado es el L298N, este puente ya está adaptado para únicamnete conectar tanto voltaje como tierra de cada motor, en caso de no encontrar ese puente H específicamente, se puede realizar con uno mucho más comercial como es el L293D que tiene el mismo funcionamiento pero con la diferencia de la conexión, a continuación se muestra como realizar dicha conexión en el siguiente gif

![Circuito de conexión de motores](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20motores.gif?raw=true)
[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/0oRqm4s6P3H-motores/editel?returnTo=%2Fdashboard&sharecode=NqH2FVQGLA_kbCOCKyKJ_2AiZI9S5n_lnjSjChBaazU "Circuito de conexión de motores con puente H")


![Servo que se encuentra en la parte de arriba del robot (cabeza)](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Servo_ultras%C3%B3nico.png?raw=true)
[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/4YPPUqaEThx-tremendous-gaaris-allis/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=4itRjPYl61w76xyEhKTsKvEAfeCglNNBd91AV7KZcS0)

![Conexión del funcionamiento de servo y la comunicación entre Arduinos](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20cmto_comun.png?raw=true)
[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/gYIw2ESgAGd-magnificent-gaaris/editel?returnTo=%2Fdashboard%3Ftype%3Dcircuits%26collection%3Ddesigns&sharecode=M8Dmk23TiZi3u8n2WFRo1ddFtCLscTU0FjVxQnGWPn0)

![Conexión módulo bluetooth](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Conexi%C3%B3n%20m%C3%B3dulo%20bluetooth.png?raw=true)
[Puedes acceder al archivo haciendo click aquí](https://www.tinkercad.com/things/e9eMJDyaFZp-copy-of-conexion-bloetooht-hc-06/editel?sharecode=vHAd2JxI0L3qfXvfgNp_mHIVhIbHkh7i6-HZQ8TKLIs)
***