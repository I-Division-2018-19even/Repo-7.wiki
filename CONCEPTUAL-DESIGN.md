## PROBLEM DEFINITON
A boy  wants to show his talent by drawing rangoli in an upcoming rangoli competition with a robot which should be automatic and user-friendly with maximum weight 3 kg,which should have good mobility and the size of the machine should be 1.5 feet * 1.5 feet. The rangoli drawn should be precise. The cost of the machine must not exceed Rs.4000. The machine should draw minimum 4 rangoli designs. The rangoli design should occupy size of 2 feet * 2 feet. It should store the rangoli and draw different designs of rangoli and according to the design selected by the user. It should indicate the process of completion.The rangoli design at the end should be precise and multicolored.

## List the input and output of the system and represent black box model:

![black box](https://user-images.githubusercontent.com/46927669/52560108-451d7b00-2e1d-11e9-9efb-c4ace8872222.png)

      Fig. Black box representation

## List the main functions of the system:

1. Movement

2. Storage

3. Pattern selection

4. Color changing.

4. Drawing rangoli and indication of process completion

## 1.Movement
sl.no|User action|System behaviour|
---|---|--|
1.|Instruct machine to move left|Moves Left|
2.|Instruct machine to move right|Moves Right|
3.|Instruct machine to move forward|Moves forward|
4.|Instruct machine to move backward|Moves backward|

## 2.Storage
sl.no.|User action|System behaviour|
---|---|--|
1.|Gives rangoli powder to store|Holds rangoli in the container of the machine |

## 3.Pattern selection
slno.|User action|System behaviour|
--|--|--|
1.|Selection of the pattern to be drawn|Reads the pattern
  | | | Verify's the pattern with prestored design|
  | | |Starts drawing according to pattern selected|

## 4.Color changing
sl.no.|User action|System behaviour|
--|--|--|
1.|Selection of rangoli color|Reads the color|
 | | |Verify the color with prestored color|
 | | |Starts drawing according to color selected|

## 5. Drawing rangoli and indication of process completion
sl.no|User action|System behaviour|
---|---|---|
1.|Gives instruction to draw|Draws rangoli according to the instruction given by the user|
  | | |System indicates the process completion via light or buzz|


## FUNCTIONAL TREE 

![ft](https://user-images.githubusercontent.com/46927669/52684654-fa127d80-2f6c-11e9-8d62-ad432b9271ff.png)


                             Fig. Functional tree
 
## Glass box representation:

![glass box](https://user-images.githubusercontent.com/46927669/52682872-f7ad2500-2f66-11e9-85bf-9ee32473b8f0.png)

    Fig. Glass Box

## Morphological Chart:

sl.no|Functions|Mean1|Mean2|Mean3|Mean4|
---|---|----|----|----|---|
1.|Movement|Wheel|Rolling|Linkage|Slider(XY Plotter)|
2.|Storing rangoli powder|Funnel|Box|cone|pen|
3.|Pattern selection|Button|By user|Voice command|Via mobile app|
4.|Color Changing|By user|Button|Via mobile app|voice command|
5.|Indication of process completion|Light|Sound|Vibration|Mobile notification|

## Conceptual Designs:

### Design Idea 1:

![design1](https://user-images.githubusercontent.com/46916740/52634269-cb54c280-2eec-11e9-80ab-0f27259bcbf2.jpg)

                                                  Fig. Design 1

* Movement - Wheels
* Storage - Funnels
* Changing rangoli color - By user
* Indication of process completion - Light

### Design Idea 2:

![design2.](https://user-images.githubusercontent.com/46916740/52635673-82067200-2ef0-11e9-80b7-7b7e38a9f6bb.jpg)

                                                  Fig. Design 2

* Movement - Slider(XY-plotter)
* Storage - Pen
* Changing rangoli color - By user


### Design Idea 3:

![design3](https://user-images.githubusercontent.com/46927669/52650134-a887d580-2f0f-11e9-9cf4-e5095ee99b35.jpg)

                                                  Fig. Design 3

* Movement - Linkage 
* Storage - Pen
* Changing pattern -By user 
* Indication of process completion -light

### Design Idea 4:
                                              
![concept4](https://user-images.githubusercontent.com/46927669/52655305-df62e900-2f19-11e9-91da-e16b1834ef86.jpg)

                                           Fig. Design 4

* Movement - Roller
* Storage - Cone
* Changing rangoli color -By button/mobile app
* Indication of process completion -sound
