# Subsystem 1 - Drawing unit
## Fabrication plan (Template)

Part | Off-the shelf part or custom-made or hand crafted part| Type of Material | Fabrication process needed |Approximate time needed for fabrication|
------|------------------------------|-------------------------------|--------------|----------| 
1.|Rangoli designed rollers |steel|--|--|
2.|Arm|Acrylic sheet|Laser cutting|15min|
3.|Stepper motor fixing part(D's)|Acrylic sheet|Laser cutting|15min|

## Interaction aspect details after building (Template)
### Sub System 1 (Drawing system)
| | Sub system 2 (moving system) | 
-----------|-----------|
Energy Interaction |1|
Data Interaction  |0|
Material Interaction |1|
Spatial Interaction |1|
## Explanation
### Between subsystem 1 (Drawing system) and subsystem 2 (moving system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli


## Program 

#include <Servo.h>

Servo servo1;

Servo servo2;

int pos1=0;

int pos2=90;

void setup()
 {
  
  Serial.begin(9600);

  servo1.attach(2);

servo2.attach(3);

Serial.print("Enter position, u for roller up and d for roller down,f for forward,b for backward,  l for left, r for right,s for stop:");

servo1.write(2);

servo2.write(83);

}

void loop()
 {

  char x=Serial.read();

   int Y=digitalRead(2);  

  char t=Serial.read();

if(t=='u')

{

 while(pos1<=78 && pos2>=0)

 {
   
    servo1.write(pos1);

    servo2.write(pos2);

    delay(30);   

    pos2--;

    pos1++;

  }

}

else if(t=='d')

{

 while(pos1>=5 && pos2<=83)

 {
  

   servo1.write(pos1);

    servo2.write(pos2);      

    delay(30);
 
    pos1--;

    pos2++;

 }

}
  
}
### Built Subsystem

![s1](https://user-images.githubusercontent.com/46927669/56500311-e9abef80-6527-11e9-818e-7d1164bfde5e.jpg)




