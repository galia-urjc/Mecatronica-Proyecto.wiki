### English
# Step 3: Software Design
***
### Breakdown
The project is divided in multiple parts, as it has programming on the two separate Arduinos. One is based on C++ and the other one was made in OpenPLC as a further introduction to Ladder Logic (LL) for automation. The Arduino program was created as the core for the functions of the robot and LL was used to create the logic for the storage unit. In addition, it contains communication between both systems in order to get the proper functionality of the stoppage and storage mechanisms.

### Arduino
For the development of the robot, we used the line tracking module in order to make the robot advance. This module enables the robot to autonomously follow predefined paths by detecting and interpreting lines on the surface. The other component is the H-bridge, that allows us to change the polarity and give power to the motors in order to make the robot advance. It contains as well the main logic of the project for the functionality.

### Line Follower Theory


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

### OpenPLC
AQUI DICE GALIA COMO SE PROGRAMA

Regarding the functionality of this part, 

******
### Español
# Paso 3: Diseño Software
***



***