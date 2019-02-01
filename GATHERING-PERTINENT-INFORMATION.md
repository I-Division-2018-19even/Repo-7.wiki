# GATHERING PERTINENT INFORMATION 

## INTRODUCTION:
 Rangoli is the root of most profound sense of being  through craftsmanship in India. 
Symmetry of the Rangoli brings unified consideration. Rangoli came into existence from two words Rang which means colour and Holi which implies festival of colours.

A robot is a machine—especially one programmable by a computer— capable of carrying out a complex series of actions automatically. Robots can be guided by an external control device or the control may be embedded within.

 Recent generations of robots has even more resemble to humans like drawing and artistic capacities as a hand drawn painting.

Many researchers designed interactive drawing robots that can mimic the complexity and style of human modelling of Rangoli by applying Computer Aided Rangoli mechanism.

Visual representation is an age old process where it is used for learning, teaching and expressing once mind or thinking to another person.  We can extend a very specific form of art i.e. Rangoli and scale it up to apply on any surface using machine particularly computer. 

## EXISTING SOLUTIONS TO THE PROBLEM:
1. Autopen:
This machine was designed by “John Isaac Hawkins” in 1803 which is very useful in duplicating signatures. An autopen or signing machine is a device used for the automatic signing of a signature or autograph. Many celebrities, politicians and public figures receive hundreds of letters a day, many of which request a personal reply; this leads to a situation in which either the individual must artificially reproduce their signature or heavily limit the number of recipients who receive a personal response.
    
![Fig.1.1.Autopen](https://geographicalimaginations.files.wordpress.com/2013/07/autopen.jpg)

   Fig.1.1. Autopen


2. Arduino CNC Drawing Machine:
The system is designed to perform traditional painting (drawing rangoli) using open source framework with contemporary tools to create human drawing environment like situation.

![Fig.1.2. Arduino CNC drawing machine](http://www.eyejayinstruments.com/axidraw/photos/axidraw_v3_t.jpg)

   Fig.1.2. Arduino CNC drawing machine


3. 3D Printing Machine:
3D printing is any of various processes in which material is joined or solidified under computer control to create a three-dimensional object, with material being added together (such as liquid molecules or powder grains being fused together), typically layer by layer.

![fig.1.3.3D printing machine](https://www.3dhubs.com/s3fs-public/styles/printer_main_picture/public/form-2-printer-three-quarters-hart1.jpg?itok=evETzP4p)

Fig.1.3. 3D Printing Machine


4. Rangoli Drawing Machine:
Rangoli drawing machine is used to draw rangoli on surfaces. It is used to reduce the human effort and draw fine rangoli designs as commanded by the user.

![Fig.1.4. Rangoli Drawing Machine](https://i.ytimg.com/vi/pk3Up3YNx2M/maxresdefault.jpg)

Fig.1.4. Rangoli Drawing Machine


# COMPONENTS AND SUBCOMPONENTS 
1. DC motors 
2. Servo motor
3. Stepper motor 
4. Microcontroller
5. IR sensors 
6. LED bulbs 
7. Arduino 
8. Potentiometer
9. Battery 
10. Breadboards 
11. Resistors 
12. Jumper wires 

Sl.no | components and subcomponents | Mechanism or working principle | links |
------|------------------------------|-------------------------------|--------------| 
 | | Electronics / Mechanical | Electronics / Mechanical | |
1.| DC Motors/Screws | When a current carrying conductor is placed in magnetic field,it experiences a force/Hold objects together | https://studyelectrical.com/2014/12/working-principle-of-dc-motor.html  |
2.| Servo Motors / Chassis | PWM (Pulse width modulation) principle-its angle of rotation is controlled by the duration of applied pulse to its Control PIN / For mobility | https://circuitdigest.com/article/servo-motor-basics |
3.| Stepper Motors | Electromagnetism |  ----- |
4.| Microcontrollers | It is a small computer on a single integrated circuit. It contains one or more CPU’s along with memory and programmable i/p or o/p peripherals | https://en.m.wikipedia.org/wiki/Microcontroller |
5.| Arduino | Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online | https://www.arduino.cc/en/guide/introduction |
6.| Resistors | Ohm's Law | ----- |
7.| Wires | Passes the current | ----- |
8.| LED Bulbs | Emits light when it is activated | ----- |
9.| Potentiometer | The potential dropped across a segment of a wire of uniform cross-section carrying a constant current is directly proportional to its length | https://en.m.wikipedia.org/wiki/Potentiometer_(measuring_instrument) |
10.| IR sensors | An IR sensor measures the heat of an object as well as detects the motion | https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/ |

# COMPONENTS
### 1. Arduino :
Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs and give outputs.(i/p: light on a sensor, a finger on a button and o/p:activating a motor, turning on an LED)
https://www.arduino.cc/en/guide/introduction
It is an open-source platform used for building electronics projects. It consists of both a physical programmable circuit board (often referred to as a micro controller) and a piece of software, or IDE (Integrated Development Environment) that runs on computer, used to write and upload computer code to the physical board.
https://learn.sparkfun.com/tutorials/what-is-an-arduino/all

![Arduino](https://cdn.sparkfun.com/assets/9/1/e/4/8/515b4656ce395f8a38000000.png)

### 2.DC Motor
A simple DC motor has a stationary set of magnets in the stator and an armature with one or more windings of insulated wire wrapped around a soft iron core that concentrates the magnetic field. The windings have multiple turns around the core, and in large motors there can be several parallel current paths.The ends of the wire winding are connected to a commutator. 
https://en.wikipedia.org/wiki/DC_motor
When armature windings are connected to a DC supply,current sets up in the winding. Magnetic field may be provided by field winding (electromagnetism) or by using permanent magnets. When armature windings are connected to a DC supply, current sets up in the winding. Magnetic field may be provided by field winding (electromagnetism) or by using permanent magnets.  
https://en.wikipedia.org/wiki/DC_motor
![DCmotor](https://www.robotshop.com/media/catalog/product/cache/image/900x900/9df78eab33525d08d6e5fb8d27136e95/1/2/12v-dc-motor-251rpm-encoder_1.jpg)

3.Servo Motor:
Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN. Basically servo motor is made up of DC motor which is controlled by a variable resistor (potentiometer) and some gears. Servo motor can be rotated from 0 to 180 degree, but it can go up to 210 degree, depending on the manufacturing. This degree of rotation can be controlled by applying the Electrical Pulse of proper width, to its Control pin.  
https://circuitdigest.com/article/servo-motor-basics 

Circuit diagram of servo motor control using arduino.-

 ![circuit](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/servo-motor-control-using-arduino-uno.png)         

### 4.Stepper Motor:
Stepper motors work on the principle of electromagnetism. A stepper motor is an electromechanical device it converts electrical power into mechanical power. Also it is a brushless, synchronous electric motor that can divide a full rotation into an expansive number of steps. The stepper motor uses the theory of operation for magnets to make the motor shaft turn a precise distance when a pulse of electricity is provided. 
https://www.elprocus.com/stepper-motor-types-advantages-applications/

![stepper](https://embedjournal.com/assets/posts/embedded/2013-07-21-stepper-motors-introduction-and-working-principle/stepper-motor.jpg)

### 5. Microcontroller: 
A microcontroller (MCU for microcontroller unit, or UC for μ-controller) is a small computer on a single integrated circuit.  A microcontroller can be considered a self-contained system with a processor, memory and peripherals and can be used as an embedded system.[25] The majority of microcontrollers in use today are embedded in other machinery, such as automobiles, telephones, appliances, and peripherals for computer systems.
A micro-controller is a single integrated circuit, commonly with the following features:
•	central processing unit – ranging from small and simple 4-bit processors to complex 32-bit or 64-bit processors
•	volatile memory (RAM) for data storage
•	ROM, EPROM, EEPROM or Flash memory for program and operating parameter storage
•	discrete input and output bits, allowing control or detection of the logic state of an individual package pin
•	serial input/output such as serial ports (UARTs)
•	other serial communications interfaces like I²C, Serial Peripheral Interface and Controller Area Network for 
        system interconnect
•	peripherals such as timers, event counters, PWM generators, and watchdog
•	clock generator – often an oscillator for a quartz timing crystal, resonator or RC circuit
•	many include analog-to-digital converters, some include digital-to-analog converters
•	in-circuit programming and in-circuit debugging support
https://en.wikipedia.org/wiki/Microcontroller

![8501Microcontroller](https://www.elprocus.com/wp-content/uploads/2013/02/12.jpg)

### IR sensors: 
An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor. Usually in the infrared spectrum, all the objects radiate some form of thermal radiations. These types of radiations are  invisible to our eyes, that can be detected by an infrared sensor.The emitter is simply an IR LED (Light Emitting Diode) and the detector is simply an IR photodiode which is sensitive to IR light of the same wavelength as that emitted by the IR LED. When IR light falls on the photodiode, The resistances and these output voltages, change in proportion to the magnitude of the IR light received.
https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/

![IRsensors](https://www.elprocus.com/wp-content/uploads/2015/01/ir-sensor.jpg)

