## PROBLEM DEFINITON
A boy  wants to show his talent by drawing rangoli in an upcoming rangoli competition with a robot which should be automatic and user-friendly with maximum weight 3 kg,which should have good mobility and the size of the machine should be 1.5 feet * 1.5 feet. The rangoli drawn should be precise. The cost of the machine must not exceed Rs.4000. The machine should draw minimum 4 rangoli designs. The rangoli design should occupy size of 2 feet * 2 feet. It should store the rangoli and draw different designs of rangoli and according to the design selected by the user. It should indicate the process of completion.The rangoli design at the end should be precise and multicolored.

## List the input and output of the system and represent black box model:

![black box](https://user-images.githubusercontent.com/46916740/52460530-c8766c80-2b90-11e9-8a04-905c7ad0f93e.png)

      Fig. Black box representation

## List the main functions of the system:

1. Movement

2. Storage

3. Pattern selection

4. Drawing rangoli and indication of process completion

## User Interaction- System Behaviour Table:

User action | system behavior|
----------- |----------------|
Switch on the button | system starts |
Enters design | system reads the design |
 | | it stores the design |              
 | | it starts drawing rangoli using the instructions given |              
 | | after drawing ,the machine indicates the process of completion |
Off the machine | system stops |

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
2.|Gives instruction to draw|Rangoli powder is released by small amount as per the design selected|

## 3.Pattern selection
slno.|User action|System behaviour|
--|--|--|
1.|Selection of the pattern to be drawn|Analyses the pattern
  | | | Verify's the pattern with prestored design|
2.| |Starts drawing according to pattern selected|

## 4. Drawing rangoli and indication of process completion
sl.no|User action|System behaviour|
---|---|---|
1.|Gives instruction to draw|Rangoli powder is released by small amount as per the design selected|
2.| |System indicates the process completion|
 
## Glass box representation:

![glass box](https://user-images.githubusercontent.com/46916740/52461381-c4e4e480-2b94-11e9-81d3-e390ef1c8861.png)

    Fig. Glass Box

## Morphological Chart:

Functions|Mean 1|Mean 2|Mean 3|
----|---|----|--|
1.Movement|Wheel|Rolling|Scrolling|
2.Storing rangoli powder|Funnel|Box|cone|
3.Pattern selection|User draws|Selecting the prestored design|
4.Color Changing|by user|via button|
5.Indication of process completion|Light|Sound|Vibration|

