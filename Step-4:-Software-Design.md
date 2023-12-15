### English
# Step 4: Software Design
***
### Breakdown
The project is divided in multiple parts, as it has programming on the two separate Arduinos. One is based on C++ and the other one was made in OpenPLC as a further introduction to Ladder Logic (LL) for automation. The Arduino program was created as the core for the functions of the robot and LL was used to create the logic for the storage unit. In addition, it contains communication between both systems in order to get the proper functionality of the stoppage and storage mechanisms.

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
AQUI DICE GALIA COMO SE PROGRAMA

Regarding the functionality of this part, 

******
### Español
# Paso 4: Diseño Software
***



***