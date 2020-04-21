# INTERFACE PERFORMANCE SPECIFICATION:
## SUB-SYSTEMS IDENTIFIED:
## 1)Aiming(Angle changing capability)Unit.
## 2)Loading  with holding Unit. 
## 3)Launching unit.

|AIMING(Angle changing capability) UNIT |LOADING WITH HOLDING UNIT |  LAUNCHING UNIT    |
|-------------------|-------------|--------------------|
|Material interaction|	 ❌      |          ✔       |
|Data interaction   |    ❌ 	  |           ✔        |
|Spatial interaction|	 ✔	  |          ❌      |
 
|LOADING  WITH HOLDING UNIT       |  LAUNCHING  UNIT |  AIMING(Angle changing capability) UNIT  |
|-------------------|-------------|--------------------|
|Material interaction|	 ✔       |           ✔        |
|Data interaction   |    ✔       |           ❌      |
|Spatial interaction|	 ✔	  |           ✔       |

|LAUNCHING UNIT     |LOADING WITH HOLDING UNIT |	AIMING(Angle changing capability) UNIT    |
|-------------------|-------------|--------------------|
|Material interaction|	 ✔      |           ✔      |
|Data interaction   |    ✔	  |          ✔      |
|Spatial interaction|	 ✔	  |         ❌     |

_**Interface performance specifications:**_
|Loading with holding unit	         |                Launching unit	             |           Aiming(Angle changing capability) unit             |
|------------------------|---------------------------------------------------|------------------------------------|
|Material interaction	|Material: Disc(6 CM diameter, 3 mm  thickness).Disc is pushed into the launching unit.|Material: Disc(6 CM diameter, 3 mm thickness).Disc is loaded from Disc holder below which the pan tilt servo tilts the disc table to certain angle.|
|Data interaction|	sends launcher position data (digital)|---------------------------------------------------|
|Spatial interaction|	Degrees of freedom: 1 (linear motion of disc).Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|Degrees of freedom: 1 (linear motion of disc).Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|                                                
                                                                        
_**Interface performance specifications:**_
|Launching unit	|Loading  with holding unit|	Aiming(Angle changing capability)unit|
|---------------|------------|---------------|
|Material interaction	|Material: Disc(6 CM diameter, 3 mm thickness).Disc is pushed into the launching unit form the disk holder through stepper motor.|The disk launching is done as when the pan tilt servo tilts the base table to certain angle.|
|Data interaction|	receives launcher position data (digital)|	receives availability of disc data (digital)|
|Spatial interaction|	Degrees of freedom: 1 (linear motion of disc).Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|Degrees of freedom: 0.Sub systems are connected to each other with no degrees of freedom|

_**Interface performance specifications:**_
|Aiming(Angle changing capability)unit	|Loading  with holding unit	|Launching unit|
|---------------------------------------|-------------------------------|--------------|
|Material interaction|------------------|Material: Disc(6 CM diameter, 3 mm thickness). Disc is pushed into launching unit from disk holder by tilting the disk table through pan tilt servo. |
|Data interaction|----------------------| sends availability of disc data (digital)|
|Spatial interaction| Degrees of freedom: 1 (linear motion of disc).Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|Degrees of freedom: 0.Sub systems are connected to each other with no degrees of freedom|