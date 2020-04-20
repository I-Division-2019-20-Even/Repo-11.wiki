# PART 1(SUBSYSTEM 1):-LAUNCHING UNIT:

![Screenshot (47)](https://user-images.githubusercontent.com/60041763/75839941-083d7100-5df0-11ea-97e8-099ab99c94b9.png)

# PART 2(SUBSYSTEM 2):-AIMING UNIT:

![Screenshot (49)](https://user-images.githubusercontent.com/60041763/75840292-e690b980-5df0-11ea-9ec1-a36bdb788ab0.png)

# PART 3:DISK HOLDING PART WITH STEPPER MOTOR AS LOADING UNIT:

![Screenshot (51)](https://user-images.githubusercontent.com/60041763/75840530-79c9ef00-5df1-11ea-9430-1a12f1511f9f.png)

# PART 4:LOWERBASE:

![base](https://user-images.githubusercontent.com/60041763/75840856-3f148680-5df2-11ea-9633-ad37256d5c18.png)

# ASSEMBLED DISC THROWING MODEL:

![final](https://user-images.githubusercontent.com/60041763/75839566-1ccd3980-5def-11ea-9bfe-40b20cb32e5d.png)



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
 ![Aurdino ckt](https://user-images.githubusercontent.com/59991948/74926286-a813fb80-53fb-11ea-8afe-fb8224c9f0c4.jpg)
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



## MATRIX
|Sl.NO|Subsystem Name|3D Model|Circuit|Flow chart|BOM|
|-----|--------------|--------|-------|----------|---|
|01|Loading mechanism|  Yes    |yes |   yes     |     Yes|
|02|Angle mechanism|Yes|Yes|Yes|Yes|
|03|Disk holding part|Yes|Yes|Yes|Yes|
|04|lower base|Yes|-|-|Yes|

#  Motor sizing for DC motor:
_T=mgD/2_
_T=5*0.02/2_
_T=0.05Nm._

**For DC motor there is no requirement of battery sizing since we don't use adapter.**

RPM of DC motor =1000 rpm.

# Motor sizing For stepper motor:
_F=0.6*0.5_
_f=0.3N_
_T=F*D/2_
_T=0.3*0.01/2_
_T=0.0015Nm._


