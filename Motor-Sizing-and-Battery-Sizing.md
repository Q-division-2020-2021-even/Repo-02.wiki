## MOTOR SIZING
|SL.No|OBJECT|MASS(in kg)|AREA(in m^2)|VOLUME(in m^3)|MATERIAL& ITS DENSITY|DIMENSIONS|
|-----|------|-----------|------------|--------------|---------------------|----------|
|1.|  White Cardboard|0.37206 |0.0216|0.00054|CARDBOARD(689KG/M^3)|(0.18m*0.12m*0.0025m)|
|2.|Ball|0.1095|1.5(r)|0.00001414|STEEL(7.75KG/M^3)|(radius=1.5cm)|

coefficient of friction between steel and cardboard=0.3

Total mass on the servomotor=0.48156kg

Torque=mass * radius 
      
=0.48156kg * 2

=0.96312kg-cm

FOS=1.5

**Therefore,TowerPro SG 90(60rpm) @4.8V is required.**

## BATTERY SIZING
|SL.No|OBJECT|QUANTITY|VOLTAGE|CURRENT|
|-----|------|--------|-------|-------|
|1.|SERVO MOTOR | 2 | 5V|1400mA|
|2.|LED RGB|1|5V|50mA|
|3.|Piezo speakers|1|5V|30mA|
|4.|Ardino uno|1|5V|100mA|
|5.|sensors|3|5v|30mA|

FOS=1.2
### TOTAL POWER REQUIRED=
5V->1610mA


### POWER SPECIFICATION:-
  5V->1610 * FOS =2415mA
   5V->2415mA
### ADAPTER SPECIFICATION:-
 5V-> 2.5A

**Battery Runtime = 8 hrs**
### BATTERY SPECIFICATION:-
5V-20Ah

