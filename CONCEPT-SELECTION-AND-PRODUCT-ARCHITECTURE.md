## Weights assigned to prioritized objectives

Objectives|Weightage|
-----|-------------|
Precision|8|
multicolored|6|
automation|4|
mobility|5|
Ease of use|5|


## PUGH Chart

Objectives|Weightage|Design Idea-1|Design Idea-2|Design Idea-3|Design Idea-4|
----|-----|---|-----|-----|-------|
precision|8|0|Datum|0|0|
multicolored|6|0|Datum|0|0|
automation|4|+|Datum|+|++|
mobility|5|0|Datum|0|++|
Ease of use|5|+|Datum|++|+|
+Score||9|0|14|23|
-Score||0|0|0|0|
Total||9|0|14|23|

## Justification of PUGH Chart
Design Idea No.|Objective|given score|justification|
----|----|---|------|
1.|precision|0|Because it has prestored designs|
||multicolored|0|Multi-colored designs can be drawn by both the design ideas|
||automation|+|Because in design idea 1 user interaction is not required|
||mobility|0|Both are static machines|
||Ease of use|+|In design idea 1 the rangoli is drawn at a stretch|
2.|precision|0|Datum|
||multicolored|0|Datum|
||automation|0|Datum|
||mobility|0|Datum|
||Ease of use|0|Datum|
3.|precision|0|Because in both the designs ideas, the designs are drawn through pen so both designs will be precised|
||multicolored|0|Multi-colored designs can be drawn by both the design ideas|
||automation|+|In design idea 2 there is a need of interaction between machine and the user to change color while drawing whereas in design 3 user interaction is not required.|
||mobility|0|Both are static machines|
||Ease of use|+|We can easily draw the pattern by changing the position of pen|
4.|precision|0|Because the pen is used in design idea 2,the drawing will be precised and in design idea 4 the rangoli is directly pored through holes so here also we will get precised drawing|
||multicolored|0|Multi-colored designs can be drawn by both the design ideas|
||automation|++|In design idea 2 there is a need of interaction between machine and the user to change color while drawing|
||mobility|++|Design idea 4 is mobile whereas design idea 2 is static|
||Ease of use|+|Design idea 4 is smaller in size and is portable|


## From PUGH chart the selected design is-Design Idea 4


![SD](https://user-images.githubusercontent.com/46927669/53039061-40536980-34a4-11e9-9775-3b1817c54514.jpg)

## Clustering of glassbox into Sub systems

![cluster](https://user-images.githubusercontent.com/46927669/53037628-b2c24a80-34a0-11e9-9e6f-d32fdba1bdc6.png)



## Product Hierarchy

![PH](https://user-images.githubusercontent.com/46927669/53040678-fd939080-34a7-11e9-8931-aec03132d94a.png)


### Identified List of subsystems

SL.NO|SUBSYSTEMS|Name|
----|---|--|
1.|Storage system|Basavaraj and Gangaram|
2.|Drawing System|Arpita and Apeksha|


 ### Sub System 1 (storage system)

  | | Sub system 2 (drawing system) | 
-------------------|--------------|
Energy Interaction |1|
Data Interaction  |0|
Material Interaction |1|
Spatial Interaction |1|

 ## Explanation
### Between subsystem 1 (storage system) and subsystem 2 (drawing system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli

### Sub system 2 (drawing system)

 | | Sub system 1 (storage system) | 
--|--|
Energy Interaction |1|
Data Interaction   |0|
Material Interaction |1|
Spatial Interaction |1|

## Explanation:
### Between subsystem 2(drawing system) and subsystem 1(storage system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli



