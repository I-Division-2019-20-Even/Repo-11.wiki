# PART 1(SUBSYSTEM 1):-LAUNCHING UNIT:


![Screenshot (462)](https://user-images.githubusercontent.com/60095899/82114677-dfd0dc00-977b-11ea-8d43-be6b9307ff48.png)


# PART 2(SUBSYSTEM 2):-AIMING UNIT:

![Screenshot (49)](https://user-images.githubusercontent.com/60041763/75840292-e690b980-5df0-11ea-9ec1-a36bdb788ab0.png)

# PART 3:DISK HOLDING PART WITH STEPPER MOTOR AS LOADING UNIT:

![Screenshot (51)](https://user-images.githubusercontent.com/60041763/75840530-79c9ef00-5df1-11ea-9430-1a12f1511f9f.png)

# PART 4:LOWERBASE:

![base](https://user-images.githubusercontent.com/60041763/75840856-3f148680-5df2-11ea-9633-ad37256d5c18.png)

# ASSEMBLED DISC THROWING MODEL:

![Screenshot (458)](https://user-images.githubusercontent.com/60095899/82115045-fed06d80-977d-11ea-91c3-c3b8f2ff85a6.png)


# _FLOWCHART OF DISC THROWING MACHINE:_
![Screenshot (126)](https://user-images.githubusercontent.com/60095899/79690239-13047600-8277-11ea-809f-31740403136d.png)




# **Flowchart to run stepper motor(LOADING UNIT WITH HOLDING)**:
![Screenshot (22)](https://user-images.githubusercontent.com/60095899/75842315-f78ff980-5df5-11ea-9b49-7d01b07d9a2c.png)

![](https://user-images.githubusercontent.com/60057098/79322262-3606f100-7f2a-11ea-997c-e50e61f51a1e.jpg)

# **flowchart to run dc motor(LAUNCHING UNIT)**:
![](https://user-images.githubusercontent.com/59835665/75813479-0b1b7000-5db6-11ea-88a0-2f61c53a2208.PNG)

![](https://user-images.githubusercontent.com/59835665/75813169-8b8da100-5db5-11ea-82d4-85942696fa9f.jpeg)

# **flowchart to run servo motor(AIMING UNIT):**
![](https://user-images.githubusercontent.com/59871026/79369805-2eb60680-7f6f-11ea-9904-d8a6a0b13c6d.PNG)

![](https://user-images.githubusercontent.com/59835665/75814714-3c953b00-5db8-11ea-95b3-013e2750a738.jpeg)

# 1) CIRCUIT DIAGRAM:
_**1.LAUNCHING UNIT:**_
![Screenshot (538)](https://user-images.githubusercontent.com/60095899/82305658-8c5cc900-99db-11ea-9937-9c605ad4b61e.png)
_**2.AIMING UNIT:**_
![ckt 2](https://user-images.githubusercontent.com/59991948/74926953-c2020e00-53fc-11ea-8573-0f9382898f6b.jpg)
_**3.LOADING UNIT WITH DISK HOLDER:**_![Screenshot (131)](https://user-images.githubusercontent.com/60095899/79715714-15f07c80-82f2-11ea-8c10-000205bc7ca1.png)


# CIRCUIT DIAGRAM FOR ENTIRE SYSTEM:
![Screenshot (128)](https://user-images.githubusercontent.com/60095899/79695776-5ae6c580-8296-11ea-934f-8d6b9ac436c2.png)





# 1)BILL OF MATERIALS:
|S.NO.|	PART NAME|	MATERIAL WITH WHICH THE PART IS MADE UP OF|	DESCRIPITION	|QUANTITY|	
|--|--|--|--|--|
|1|	Main body	|       Foam Sheet|	High density(10mm)|	1	|
|2|	DC Motor	|-	|12V 200rpm|	2	|
|3|	Servo	        |-	|SG 90	|1	|
|4|	Arduino	|    -    |	ARDUINO MEGA 2560|1	|
|5|      Disc	|   -     |  plastic| 5|
|6|	Wheel|	Rubber|	DIAMETER               12  CM	|1|
|7| Stepper motor with driver module ULN2003|  ---  |5 V |  1|
|8|	Bread Board	|-|	-|	1|	
|9|	Bluetooth module|-	|	HC05/06|	1|	
|10|	Jumper wire	|	-|Male to Female|	40|	
|11|	Balancing platform	|Acrylic sheet|	-|	|3|	
|12|	Support rods	|ALUMINIUM|	8MM|	4|
|13|Pan tilt mechanism| plastic or steel with servo motor|1|
|14|	Metal Servo	|-	|55g, 40.7 x 19.7 x 42.9 mm|	1|
|15|L-clamps|	Stainless steel	|---|-------|
|16|	U-Clamp|	Stainless steel|	Inner diameter=5.1cm|	1	|
|17|	2 Channel relay|	-	|2 channel 5V, 10A relay module|	1|		
|18|	NUTS and Bolts |	steel    |	 -       |		-        |
|19|	L-clamps	|Stainless steel|----------------|-----------------------|			
|20| WOODEN PIECE|  Wood|---------------|---------------|
## MATRIX
|Sl.NO|Subsystem Name|3D Model|Circuit|Flow chart|BOM|
|-----|--------------|--------|-------|----------|---|
|01|Loading mechanism|  Yes    |yes |   yes     |     Yes|
|02|Angle mechanism|Yes|Yes|Yes|Yes|
|03|Disk holding part|Yes|Yes|Yes|Yes|
|04|lower base|Yes|-|-|Yes|

# Motor sizing and Battery sizing:

## Stepper motor:

**i)Motor sizing:**

Calculated torque = 3.5280 Kg-cm

assumed Torque = 4.2Kg-cm

N = (Step angle in deg * Steps per second)/6 = (1.8 * 1)
= 1.8 rpm

**ii)Battery sizing:**

Power = (2 * pi * N * T)/60 = (2 * 3.14 * 1.8 * 4.2 * (10^-2))/60

= 0.7917 Watt

## DC motor:

**i)motor sizing:**

Weight of a ball = 2.7 * (10^-3)Kg

Weight of a wheel = 40 * (10^-3)Kg

Radius of a wheel = 4 cm

Force, F = (Weight of wheel + friction between wheel and ball) = (mg + μN)

= ((40 * 9.8 * (10^-3)) + 0.5 * 2.7 * (10^-3))

= 0.3934 N

Torque, T = F * r = 0.3934 * 4

= 1.5736 Kg-cm

(Torque) * (Safety factor)

= 1.5736 * 1.5

= 2.3604 Kg-cm

So, N=60 rpm

**ii)Battery sizing:**

Power = (2 * pi * N * T)/60 = (2 * 3.14 * 60 * 2.3604 * (10^-2))/60

= 0.1483 Watt

## Servo motor:

**i)Motor sizing:**

Torque = 9.4Kg-cm

Operating speed = 0.20sec/deg

N = 0.20*0.6

= 0.12 rpm

**ii)Battery sizing:**

Power = (2 *pi * N * T)/60 = (2 * 3.14 * 0.12 * 9.4 * (10^-2))/60

= 0.0012 Watt

**Total Power Consumption:**

P = 0.7917 + 0.1483 + 0.0012

= 0.9412 Watt

 