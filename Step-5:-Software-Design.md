### English
# Step 5: Software Design
***
### Breakdown
The project is divided in multiple parts, as it has programming on the two separate Arduinos. One is based on C++ and the other one was made in OpenPLC as a further introduction to Ladder Logic (LL) for automation. The Arduino program was created as the core for the functions of the robot and LL was used to create the logic for the storage unit. In addition, it contains communication between both systems in order to get the proper functionality of the stoppage and storage mechanisms.

### Steps
Step 1: Download and install Arduino IDE - [How to install Arduino IDE.](https://youtu.be/2AZQfieHv9g?si=sSljWfEAx8T_d9DQ)  
Step 2: Familiarize with C++ language and Arduino environment - [Learn Arduino for begginers.](https://youtube.com/playlist?list=PLlzmd439B074hYEBYZ58mRbQ9QtpxPQ-w&si=THFEz_M_hc9D9O1E)  
Step 3: Understand sensor and line follower theory.  
Step 4: Understand the line follower code and flash it.  
Step 5: Download and install OpenPLC - [How to install OpenPLC.](https://youtu.be/QcP2dZATJ8Q?si=qeS_o9lIJoEAKe8o)  
Step 6: Familiarize with ladder language and OpenPLC environment - [OpenPLC with Arduino](https://youtu.be/d39Al4w1sL0?si=1dlleKx6HPrbqQ_a) - [Introduction to Ladder.](https://youtu.be/ZRkj4nGty74?si=kONc2EcewdO-o01V)  
Step 7: Understand container code and flash it.

### Arduino
For the development of the robot, we used the line tracking module in order to make the robot advance. This module enables the robot to autonomously follow predefined paths by detecting and interpreting lines on the surface. The other component is the H-bridge, that allows us to change the polarity and give power to the motors in order to make the robot advance. It contains as well the main logic of the project for the functionality.

### Line Follower Theory
The line follower module has three infrared sensors that give as an input three digital signals.Each sensor produces a digital signal in response to the color contrast between the line and its surroundings. To enhance adaptability, the module includes a potentiometer for sensitivity adjustment. This color-based line detection mechanism makes the module effective for applications like robotic systems or automated vehicles, ensuring reliable tracking along designated paths by responding to changes in surface color.

The line follower module operates on the concept of reflectance value, which is a measure of how much light is reflected by a surface. It comprises an Infrared (IR) LED and a photo diode for each sensor. The IR LED emits infrared light onto the surface, and the photo diode measures the amount of reflected light.

In the case of a white surface, which has a high reflectance value, more infrared light is bounced back to the photo diode, resulting in a stronger signal. Conversely, a black surface with a lower reflectance value absorbs more light, producing a weaker signal.

![image](https://github.com/galia-urjc/Mecatronica-Proyecto/assets/145765257/a6e6e39a-fc54-4fe0-ad05-ec1f87c9458f)  
IR sensor detection diagram

Here is the code that is used to program the robot:
```c++
//Line Tracking IO define
#define LT_R !digitalRead(10)
#define LT_M !digitalRead(4)
#define LT_L !digitalRead(2)

#define ENA 5
#define ENB 6
#define IN1 7
#define IN2 8
#define IN3 9
#define IN4 11

int irSense = 3;
int val = 0;

#define carSpeed 150

void forward(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  Serial.println("go forward!");
}

void back(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  Serial.println("go back!");
}

void left(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  Serial.println("go left!");
}

void right(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW); 
  Serial.println("go right!");
} 

void stop(){
   digitalWrite(ENA, LOW);
   digitalWrite(ENB, LOW);
   Serial.println("Stop!");
} 

void setup(){
  Serial.begin(9600);
  pinMode(10,INPUT);
  pinMode(4,INPUT);
  pinMode(2,INPUT);
  pinMode(irSense, INPUT);
}

void loop() {
  val = digitalRead(irSense);
  if(val == 0){
    stop();
  }
  else if(LT_M){
    forward();
  }
  else if(LT_R) { 
    right();
    //while(LT_R);                             
  }   
  else if(LT_L) {
    left();
    //while(LT_L);  
  }
}
```
The previous code is divided in 6 core components and features:
1. Definition of line tracking module sensors  
  LT_R, LT_M, LT_L are the variables that are going to receive the data coming from pins 10, 4 and 2 respectively, which is negated to make it so that the signals are HIGH when its out of the track.
2. Definition of motor controls  
  Defines the pin assignments for motor control, including motor speed (ENA and ENB for PWM), and four digital pins (IN1, IN2, IN3, IN4) for controlling the motor direction.
3. Definition of constants and variables  
  irSense: Represents the analog input pin for an infrared sensor.  
  val: Stores the digital value read from the infrared sensor.  
  carSpeed: Sets the motor speed.
4. Motor control functions  
  forward(), back(), left(), right(): Functions to control the robot's movement in different directions by adjusting motor speed and direction.  
  stop(): Stops the robot by setting motor control pins to LOW.
5. Setup function  
  Initializes serial communication and sets the pinMode as input pins.
6. Loop function (continuous logic)  
  Reads the digital value from the infrared sensor (irSense).  
  If the sensor detects a line (val == 0), the stop() function is called.  
  If the center sensor (LT_M) detects the line, the robot moves forward.  
  If the right sensor (LT_R) detects the line, the robot turns right.  
  If the left sensor (LT_L) detects the line, the robot turns left.

### OpenPLC
Regarding the functionality of this part, we use LL to create the logic and program the container from the car and to create the added learning functionality.

To begin programming, it is necessary to establish both outputs and inputs. The setup for this is shown in the table below.
![Inputs and Outputs Table](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Entradas_salidas%20open%20PLC.jpeg?raw=true)

Once the pins are set, programming begins. In the first line, the program involves the movement of a servo. The SET block allows accepting a value as the initial condition (20000), and upon detecting a change in the condition section, in this case, the detection of a sensor0, it switches to another predetermined value (65000). It is at this point that the servo rotates upon receiving the PWM signal. The values of the servo motor can range between 12000 and 65000; this is configured according to the needs of each project.

The second line simply represents a signal that activates upon detecting sensor1. This signal serves as communication between Arduinos.

![Programming in LL](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Programaci%C3%B3n%20LL%20compartimeinto.jpeg?raw=true)


******
### Español
# Paso 5: Diseño Software
***
### Desglose
El proyecto está dividido en múltiples partes, ya que involucra programación en dos Arduinos separados. Uno está basado en C++ y el otro fue creado en OpenPLC como una introducción adicional a la Lógica de Escalera (LL) para la automatización. El programa de Arduino se creó como el núcleo para las funciones del robot, y LL se utilizó para crear la lógica de la unidad de almacenamiento. Además, contiene comunicación entre ambos sistemas para lograr la funcionalidad adecuada de los mecanismos de parada y almacenamiento.

### Pasos
Paso 1: Descarga e instala Arduino IDE - [Cómo insralar Arduino IDE.](https://youtu.be/2AZQfieHv9g?si=sSljWfEAx8T_d9DQ)  
Paso 2: Familiarizarse con el lenguaje C++ y el entorno Arduino - [Aprende arduino para principiantes.](https://youtube.com/playlist?list=PLlzmd439B074hYEBYZ58mRbQ9QtpxPQ-w&si=THFEz_M_hc9D9O1E)  
Paso 3: Entender el Sensor y la Teoría del Seguidor de Línea.  
Paso 4: Entender el código del seguidor de línea y cargarlo.  
Paso 5: Descarga e instala OpenPLC - [Cómo descargar OpenPLC.](https://youtu.be/QcP2dZATJ8Q?si=qeS_o9lIJoEAKe8o)  
Paso 6: Familiarize with ladder language and OpenPLC environment - [OpenPLC con Arduino](https://youtu.be/d39Al4w1sL0?si=1dlleKx6HPrbqQ_a) - [Introducción a Ladder.](https://youtu.be/ZRkj4nGty74?si=kONc2EcewdO-o01V)  
Paso 7: Entender el código del contenedor y cargarlo.

### Arduino
Para el desarrollo del robot, utilizamos el módulo de seguimiento de línea para hacer que el robot avance. Este módulo permite que el robot siga de manera autónoma rutas predefinidas mediante la detección e interpretación de líneas en la superficie. El otro componente es el puente H, que nos permite cambiar la polaridad y suministrar energía a los motores para hacer que el robot avance. También contiene la lógica principal del proyecto para la funcionalidad.

### Teoría del Seguidor de Línea
El módulo seguidor de línea tiene tres sensores infrarrojos que dan como entrada tres señales digitales. Cada sensor produce una señal digital en respuesta al contraste de color entre la línea y su entorno. Para mejorar la adaptabilidad, el módulo incluye un potenciómetro para ajustar la sensibilidad. Este mecanismo de detección de línea basado en color hace que el módulo sea efectivo para aplicaciones como sistemas robóticos o vehículos automatizados, asegurando un seguimiento confiable a lo largo de rutas designadas al responder a cambios en el color de la superficie.

El módulo seguidor de línea opera en el concepto de valor de reflectancia, que es una medida de cuánta luz es reflejada por una superficie. Incluye un LED infrarrojo (IR) y un fotodiodo para cada sensor. El LED IR emite luz infrarroja sobre la superficie, y el fotodiodo mide la cantidad de luz reflejada.

En el caso de una superficie blanca, que tiene un alto valor de reflectancia, más luz infrarroja rebota hacia el fotodiodo, resultando en una señal más fuerte. Por el contrario, una superficie negra con un valor de reflectancia más bajo absorbe más luz, produciendo una señal más débil.

![imagen](https://github.com/galia-urjc/Mecatronica-Proyecto/assets/145765257/a6e6e39a-fc54-4fe0-ad05-ec1f87c9458f)  
Diagrama de detección del sensor IR

Aquí está el código que se utiliza para programar el robot:

```c++
//Definición de E/S de seguimiento de línea
#define LT_R !digitalRead(10)
#define LT_M !digitalRead(4)
#define LT_L !digitalRead(2)

#define ENA 5
#define ENB 6
#define IN1 7
#define IN2 8
#define IN3 9
#define IN4 11

int irSense = 3;
int val = 0;

#define carSpeed 150

void adelante(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  Serial.println("¡Ir hacia adelante!");
}

void atrás(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  Serial.println("¡Ir hacia atrás!");
}

void izquierda(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  Serial.println("¡Ir hacia la izquierda!");
}

void derecha(){
  analogWrite(ENA, carSpeed);
  analogWrite(ENB, carSpeed);
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW); 
  Serial.println("¡Ir hacia la derecha!");
} 

void detener(){
   digitalWrite(ENA, LOW);
   digitalWrite(ENB, LOW);
   Serial.println("¡Detener!");
} 

void setup(){
  Serial.begin(9600);
  pinMode(10,INPUT);
  pinMode(4,INPUT);
  pinMode(2,INPUT);
  pinMode(irSense, INPUT);
}

void loop() {
  val = digitalRead(irSense);
  if(val == 0){
    detener();
  }
  else if(LT_M){
    adelante();
  }
  else if(LT_R) { 
    derecha();
    //while(LT_R);                             
  }   
  else if(LT_L) {
    izquierda();
    //while(LT_L);  
  }
}
```
El código anterior se divide en 6 componentes principales y características:

1. Definición de sensores del módulo de seguimiento de línea  
   LT_R, LT_M, LT_L son las variables que van a recibir los datos provenientes de los pines 10, 4 y 2 respectivamente, los cuales se niegan para que las señales estén en ALTO cuando estén fuera de la pista.

2. Definición de controles de motor  
   Define las asignaciones de pines para el control del motor, incluida la velocidad del motor (ENA y ENB para PWM), y cuatro pines digitales (IN1, IN2, IN3, IN4) para controlar la dirección del motor.

3. Definición de constantes y variables  
   irSense: Representa el pin de entrada analógica para un sensor infrarrojo.  
   val: Almacena el valor digital leído del sensor infrarrojo.  
   carSpeed: Establece la velocidad del motor.

4. Funciones de control de motor  
   adelante(), atrás(), izquierda(), derecha(): Funciones para controlar el movimiento del robot en diferentes direcciones ajustando la velocidad y dirección del motor.  
   detener(): Detiene el robot estableciendo los pines de control del motor en BAJO.

5. Función de configuración  
   Inicializa la comunicación serial y establece el pinMode como pines de entrada.

6. Función de bucle (lógica continua)  
   Lee el valor digital del sensor infrarrojo (irSense).  
   Si el sensor detecta una línea (val == 0), se llama a la función detener().  
   Si el sensor central (LT_M) detecta la línea, el robot avanza.  
   Si el sensor derecho (LT_R) detecta la línea, el robot gira a la derecha.  
   Si el sensor izquierdo (LT_L) detecta la línea, el robot gira a la izquierda.

### OpenPLC
En cuanto a la funcionalidad de esta parte, utilizamos LL para crear la lógica y programar el contenedor del carro, así como para desarrollar la funcionalidad de aprendizaje adicional.

Para comenzar la programación, es necesario establecer tanto las salidas como las entradas. A continuación, se muestra este establecimiento en la tabla de abajo.
![Tabla de entradas y salidas](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Entradas_salidas%20open%20PLC.jpeg?raw=true)

Una vez teniendo pines establecidos, se empieza a programar, en la primera línea el programa consiste en el movimeinto de un servo, el bloque SET permite aceptar un valor como condición inicial (20000) y al detectar un cambio en el apartado de cambio de condición, en este caso la detección de un sensor0, cambia a otro valor establecido (65000), en este cambio es cuando el servo gira al recibir la señal PWM. Los valores del servo motor pueden ser entre 12000 y 65000, esto se configura de acuerdo a las necesidades de cada proyecto.

La segunda línea representa simplemente una señal que se activa al detectar el sensor1, es la señal de comunicación entre arduinos.

![Programación en LL](https://github.com/galia-urjc/Mecatronica-Proyecto/blob/main/Programaci%C3%B3n%20LL%20compartimeinto.jpeg?raw=true)
***