# Power Calculations 
|SL.NO| Component |No of components |
|-----|----------|-----------------|
|01|**Servo Motor**|01|
|02|**Stepper Motor**|01|
## TORQUE CALCULATIONS
### For Servo Motor 
#### Mass of each drill bit (max mass i.e. mass of drill bit of 5mm) , m = 0.050g
#### Coefficient of friction between steel and acrylic sheet , μ = 0.45
#### Perpendicular distance for operation ,r = 12cm
#### Since Horizontal force , F = μ*m*g N or μ*m Kg
#### Therefore  Force , F = 0.045*0.050 Kg  = 0.0225 Kg
#### Since Torque , τ = F*r =.0225 *12 Kg-cm = 0.306 Kg-cm
#### Considering Factor Of Safety as 1.2 , New torque τFOS = 0.306*1.2 Kg-cm = 0.3672 Kg-cm
#### i.e. we require servo motor of torque 0.3672 Kg-cm
#### But next available servo motor is of torque 1.2 Kg-cm and that motor is   TOWER PRO SG-90 .
#### Hence we decide to chose TOWER PRO SG-90 .
#
### For stepper Motor
#### Total mass ,m = mass of stepper motor + mass of drill bit + mass of bird (holder)  
#### i.e. m = 0.010 + 0.050 +0.030 Kg = 0.090 Kg
#### Perpendicular distance for operation , r = 3.5 cm 
#### Since Vertical Force , F = m*g N or m Kg
#### Therefore Force , F = 0.090 Kg
#### Since Torque , τ = F*r =.090*3.5 Kg-cm = 0.315 Kg-cm
#### Considering Factor Of Safety as 1.2 , New torque τFOS = 0.315*1.2 Kg-cm = 0.378 Kg-cm
#### i.e. we require servo motor of torque 0.378 Kg-cm
#### But next available stepper motor is of torque        Kg-cm and that motor is 
#
## POWER CALCULATIONS
|SL.NO|COMPONENTS|CURRENT(Amp)|VOLTAGE(Volts)|
|-----|----------|------------|---------------|
|01|Arduino|100Amp|5V|
|02|IR Sensorx3|40Amp|5V|
|03|Servo motor|650Amp|5V|
|04|Stepper motor|    |12V|


## For 5V:-
Total current = 100+120+650.

              = 870Amp.

We require 1Amp 5V Adapter.

## For 12V:-
Total current = 


