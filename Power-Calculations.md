# |6.| Power Calculations 
|SL.NO| Component |No of components |
|-----|-----------|-----------------|
|01|**DC Motor**|03|
|02|**Arduino**|01|
|03|**Relay**|03|
|04|**IR Sensor**|03|
|05|**LD**|01|
## TORQUE CALCULATIONS
### For DC Motor 
#### Mass of each drill bit (max mass i.e. mass of drill bit of 12mm) , m = 0.100g
#### Coefficient of friction between steel and acrylic sheet , μ = 0.45
#### Perpendicular distance for operation ,r = 3.5cm
#### Since Horizontal force , F = μ*m*g N or μ*m Kg
#### Here m=0.1*8+0.1=0.9 Kg
#### Therefore  Force , F = 0.45*0.9 Kg  = 0.405 Kg
#### Since Torque , τ = F*r/n =.405 * 3.5 / 0.9Kg-cm = 1.575 Kg-cm
#### Considering Factor Of Safety as 1.2 , New torque τFOS = 1.575 *1.2 Kg-cm = 1.89 Kg-cm
#### i.e. we require three DC motor of torque 1.89 Kg-cm
#### But next available DC motor is of torque 2 Kg-cm and that motor is  of 60 rpm.
#### Hence we decide to chose Three DC Motor of 60 rpm .

## POWER CALCULATIONS
|SL.NO|COMPONENTS|CURRENT(Milli Ampere)|VOLTAGE(Volts)|
|-----|----------|------------|---------------|
|01|Arduino|100mAmp|5V|
|02|DC motor * 3|350mAmp|5V|
|03|IR Sensors *3|40mAmp|5V|



## For 5V:-
Total current = 100+350 *3+40 *3

              = 1270 mAmp.

We require 1.5Amp 5V Adapter.

## For 12 V:-
Total current = 350*3

              = 1050 mAmp.

We require 1.5Amp 12V Adapter.


