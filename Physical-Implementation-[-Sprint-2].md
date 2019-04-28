# Subsystem 2 - Moving unit
## Fabrication plan (Template)

Part | Off-the shelf part or custom-made or hand crafted part| Type of Material | Fabrication process needed |Approximate time needed for fabrication|
------|------------------------------|-------------------------------|--------------|----------| 
1.|Housing of all electronic components|Acrylic sheet |Laser cutting|10min|

## Interaction aspect details after building (Template)
### Sub system 2 (Moving system)

 | | Sub system 1 (Drawing system) | 
--|--|
Energy Interaction |1|
Data Interaction   |0|
Material Interaction |1|
Spatial Interaction |1|

## Explanation:
### Between subsystem 2(Moving system) and subsystem 1(drawing system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli

## Program:
#include <Servo.h>

Servo servo1;

Servo servo2;

int pos1=0;

int pos2=90;


void setup() 
{
  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(8,INPUT);

 pinMode(9,OUTPUT);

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

  else if(x=='g' || x=='f')

  {

      digitalWrite(4,HIGH);

      digitalWrite(5,LOW);

      digitalWrite(6,HIGH);

      digitalWrite(7,LOW);

  }

  else if(x=='b')

  {

      digitalWrite(4,LOW);

      digitalWrite(5,HIGH);

      digitalWrite(6,LOW);

      digitalWrite(7,HIGH);

      
  }

  else if(x=='r')

  {

      digitalWrite(4,LOW);

      digitalWrite(5,LOW);

      digitalWrite(6,HIGH);

      digitalWrite(7,LOW);

  }

  else if(x=='l')
  {

      digitalWrite(4,HIGH);

      digitalWrite(5,LOW);

      digitalWrite(6,LOW);

      digitalWrite(7,LOW);

  }

  else if(x=='s')

  {

      digitalWrite(4,LOW);

      digitalWrite(5,LOW);

      digitalWrite(6,LOW);

      digitalWrite(7,LOW);

  }

else if(Y==HIGH)

{

 digitalWrite(9,LOW);

}

else if(Y==LOW)

{

 digitalWrite(9,HIGH);

}

}
## Built Subsystem:

![s2](https://user-images.githubusercontent.com/46927669/56500593-23312a80-6529-11e9-975f-7c0a50844bba.jpg)