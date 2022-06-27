## 3-D Model:
[assembly.zip](https://github.com/M-division-2021-2022-even/repo-03/files/8989785/assembly.zip)

## Part1: Front door(display unit)
![photo1656317560](https://user-images.githubusercontent.com/96861418/175892789-db66c1ff-37be-4c4f-908b-82afae85f98f.jpeg)

## Part2: Roller cramp
![photo1656317560 (1)](https://user-images.githubusercontent.com/96861418/175892871-45cca06c-f194-4322-b4bc-06bb77ef38f9.jpeg)

## Part3: Inner body
![photo1656317560 (2)](https://user-images.githubusercontent.com/96861418/175892884-3efc5085-397a-455e-8845-da17ec259180.jpeg)

## Part4: Dispensing area
![photo1656317996](https://user-images.githubusercontent.com/96861418/175893639-de4d3b37-9125-4afe-bff7-ca0d0b4ed393.jpeg)

## Part5:
![photo1656318055](https://user-images.githubusercontent.com/96861418/175893858-fa6b36d5-2c9e-48a6-a1bf-bc828ac8dffb.jpeg)

## Part6:
![Screenshot (1)](https://user-images.githubusercontent.com/96861418/175898216-11c6fcda-9e29-4cf5-941d-7a0a9b90a9d5.png)

## Assembled 3-D Model:
![photo1656317210](https://user-images.githubusercontent.com/96861418/175892582-1e3ed02e-0dad-4160-840f-b4985cc30abf.jpeg)


## Sub-System-1: 
## Coin handling unit (Circuit diagram)
![Screenshot (20)](https://user-images.githubusercontent.com/96861418/175824298-fda05bcb-7f9d-42f4-9f13-f50defce8d78.png)

## Sub-System-2:
## Sanitary napkin dispensing unit (Circuit diagram)
![Screenshot (21)](https://user-images.githubusercontent.com/96861418/175824324-cec53cdc-4342-4ae3-980d-8c02d4294e1c.png)

## Sub-System-3:
## Indication unit (Circuit diagram)
![Screenshot (22)](https://user-images.githubusercontent.com/96861418/175824390-6d69ec26-fd76-4a87-a054-794bb4ab4dcb.png)

## Assembled System (Circuit diagram)
![Screenshot (23)](https://user-images.githubusercontent.com/96861418/175825920-3e7dc259-d5e1-4370-a5bf-ea7400e90076.png)

## Flow Chart:
![WhatsApp Image 2022-06-26 at 7 50 53 PM](https://user-images.githubusercontent.com/96861418/175820174-fa7d7c06-f36a-4f4e-b19c-3a41d67398d7.jpeg)

## Bill Of Material
|SL.no|Parts Name|Quantity|Price|
|-----|-----|----|------|
|01|NEMA17 4.2 torque Stepper Motor 12VDC|2|600|
|02|LCD Display 16x2|1|250|
|03|Aurdino  Mega 2560|1|1200|
|04|Coin Acceptor|1|850|
|05|Dial Pad 4x3|1|100|
|06|Steel Rods|4|100|
|07|LED-RGB Addressable, PTH, 5mm Diffused|3|
|08|MALE -FEMALE jumper wires pack|05|
|09|Bread Board|2|
|10|12V Battery|1|
|11|220 Ohm Resistor|2|
|12|Stepper Motor Driver|2|
|13|10K Ohm Resistor|1|
|14| IR Sensor|2|
|15|12V Adaptor|1|
|16|Relay Module|1|
|17|10K Potentiometer|1|


## Power sizing and Motor sizing
F=M*mu

where F: force

M: mass

T = F * D * Factor of safety

where T: torque

D: the perpendicular distance

F=0.050.59.8

=0.245 kg

T(1)=(D)(F)(factor of safety)

=0.245*10*1.5

=3.6kgcm
T(2)=(D)(F)(factor of safety)

=0.245*12.5*1.5

=4.59 kgcm 
T(3)=(D)(F)(factor of safety)

=0.245*12.5*1.5

=4.59 kg-cm 
### Therefore, we need a stepper motor providing us with the torque of 3.6 kg-cm and 4.59 kg-cm. We chose the NEMA17 4.2 torque Stepper Motor.

It requires about 240 mA of current.

I=(2403)(1.2)(factor of safety)

=864 mA

### Therefore, we require an adaptor of 5V and 1A specification