
## Gathering pertinent information
### The Excavation bot project proposes to develop a platforms suitable for undertaking scientific exploration in different environment.Excavation is process of removing soil,digging out and loading it.The bot is also controlled by the versatile,open source arduino microprocesser and carry half kilogram of payload.Bot keep running on the battery therefore power management is a important factor.There are two types of machines in general,rotatory and cyclic.The work here is intended for automation of cyclic excavating machine.
![](http://www.q-bot.co/img/technology/spraybot.png)
***
### Excavation bot depends on following factors:
### 1)The bucket can only have a fixed volume of soil or sand sample(V_max).
### 2)Driving separation of the bot can travel just constrained separation.
### 3)Approach edge of burrowing depth predominantly relies upon condition.
### 4)This mechanism can cope with all type digging and collecting soil sample.
### 5)Monitoring the performance of the bot.
### 6)Moving back and lowering the bucket for haulage.
### References:
[1]https://www.researchgate.net/publication/221786415_Robotic_Excavation
[2]https://pdfs.semanticscholar.org/3997/4fe2768b13b70f35ed7644944f6fefb41d3a.pdf
[3]https://create.arduino.cc/projecthub/andriy-baranov/smartphone-controlled-arduino-4wd-robot-car-14d239
[4]https://www.researchgate.net/publication/220474424_Feasibility_Study_on_an_Excavation-Type_Demining_Robot



###  Designers: Komal,Ashritha.
###  Client: Miss Jyothi Gadad.
###  Users: Mallikarjun,Naveen.
|                               Questions such as                                                           |
|-----------------------------------------------------------------------------------------------------------|
1.What purpose should excavation bot serve?
(digging,drilling)
2.How much load it has to carry?
(500-600gm)
3.What should be the weight of excavation bot?
(1.5-2Kg)
4.What is your budget?
(2000-3000Rs)
5.What is the time duration to build excavation bot?
(2-3 months)
6.What should be the dimensions of excavation bot?
(20-30cm)
7.Where you are going to operate the bot?
(all kinds of Terran)
8.From what device do you want to operate?
(remote controller, bluetooth controller )
9.Do you need a sensor to detect the object ?
(yes)
10.Whether the excavation bot should be fully automated or semi-automated?

## Identify the client's objectives
## Step 1 :Prepare a list of design objective
| SI.NO   |     Objective           |
|---------|-------------------------|                                                                                                               
|    01   |Portable    |
|    02   | It is semi automated    |
|    03   | It should have carrying capacity|
|    04   | Remotelly control        |

## 1.2 prioritize the identified design objectives.
## priority among various objectives is set through a technique called pair-wise comparison chart(PCC)
|Objectives|Portibility|semi-automated|Remotely control|Carrying capacity|Total score|
|---------|------|-------------|----------------|-----------------|-----------|
|Portibility|xxxx|0   |          0             |        0          |  0|
|Semi-automated|  1| xxxx| 1           |   0    |        2            |
|Remotely control|      1   |      0   |       xxxx    |0        |      1          |
|Carrying capacity|  1   |       1      |  1          |xxxx           |         3      |


## Rank the objectives in order of decreasing value of importance and the list is: 
### 1.Carrying capacity. 
### 2.semi-automated.
### 3.Remotely  control.
### 4.portable.
###  Based on the information gathered through interaction with client,initial survey and completing phase 
## The problem definition is formulated as fallow:
## problem definition version 1.1:
### Design a excavation bot which has carrying capacity,should be semi automated,controlled by remote must be portables with wheels. 
## 1.3 Identify constraints:
### 1.The cost should be 3000 rupees.
### 2.The weight of bot should not exceed 2 kg.
### 3.The bot should be completed within 2 months.
### 4.The dimensions should be 30*25 cm.
### 5.Movement of the bot should be through wheels.
### 6.It should carry up to 500 grams.
## Problem definition version 1.2:
### Design a excavation bot which has carrying capacity,semi-automated,controlled by remote and must be portable by wheels.It should cost 3000 rupees, weigh about 2 kg,dimensions should be 30*25 cm ,should possess the tracked wheels for movement,should be ready within 2 months.  
## 1.3 Establish functions:
### 1.Forward and backward movement.
### 2.Digging.
### 3.It carries and put offs the load.
### 4.It will sense the nearby object.
### 5.It rotates 180 degree.
## Problem definition version 1.3
### Design a excavation which has carrying capacity,should be semi-automated,controlled by remote and must be portable with wheels.It should cost 3000 rupees ,weigh about 2kg,dimensions should be 30*25 cm,should possess traced wheel for movement and should be ready within 2 months.The function of bot is digging,it will sense the near objects,forward and backward movement,carries and put offs the load,rotates 180 degree.
## Template for conceptual design
## Task 2.2: List the input, output of the system and represent black box model
|input       |output           |
|-------------|-----------------|
|1. Power source |     1. Mechanical energy  |
|2. Soil  |    2.  Loaded soil|
|3. Data (Control signal)| 3. Notification |
## Black box representation
![black box4](https://user-images.githubusercontent.com/47190503/52833675-ee0cf400-3103-11e9-8a83-026dc88c2c3a.PNG)







## Task 2.3:List the functions of the system.
### 1.Forward and backward movement.
### 2.Digging.
### 3.Convey the sample.
### 4.Dispensing the load.
![tree2](https://user-images.githubusercontent.com/46952076/52834123-30373500-3106-11e9-8cee-3a3034c6f990.PNG)


## 2.3.2 write the glass box representation of the system in terms of functional blocks (requirements in the system with respect to user actions)
<img width="528" alt="glass box2" src="https://user-images.githubusercontent.com/46956130/52833573-5f987280-3103-11e9-8cef-ceee8ecd2559.PNG">





          
### Task 2.4:Complete the morphological chart by exploring the alternative means of achieving the functions.
|function         |   Mean1     |   Mean2         |        Mean3     |          mean4           |
|-----------------|-------------|-----------------|------------------|--------------------------|
|1.Gather the sample|Mud bucket |  Rock bucket    |   Loader bucket  |   Trapezoidal bucket     |
|2.Movement  | Compact track | Continuous track | Wheel |    |
|3.Arm movement|  Hydraulic system | Input with link  | Gear |
|4.User access| Bluetooth | Remote |  cable     |    |

## Conceptual Design

## Design idea 1
![WhatsApp Image 2019-03-10 at 9 06 15 PM](https://user-images.githubusercontent.com/47190503/54087393-720b7200-4378-11e9-89ab-fbb9becf2ff1.jpeg)

### This prototype consist of digging bucket, 2 DC bucket, 1 servo motor and mainly hydraulic mechanism which is used in linkage parts IR sensor, buzzer nuts and screw shaft, LED light the uses of the parts is digging bucket is used for digging the mud with help of teeth which are present at front of bucket and the mud will temporarily store in bucket and 2 DC motor to rotate the wheel for movement of bot and servo motor helps for 180 rotation. hydraulic mechanism is for movement of arms and buzzers are used for notification after completion of work and IR sensor is for sense the objects which are in front of our excavation bot.

### Design idea 2
![IMG_20190309_061622](https://user-images.githubusercontent.com/46952076/54063654-e1c41480-4233-11e9-81f9-62876c03a0d7.jpg)
## Compact track loaders have high-flotation rubber track to work in poor underfoot conditions on sensitive surfaces.compact track have rollers and driving sprockets.The arm is hydraulic.The boom is connected to loader bucket which dig the soil more efficiently.Robotic arm have built-in pressure sensors that indicates how  hard the robot is carrying the load.IR sensor  is attached to sense the obstacles.DC motor,battery, stepper motor are used to built this compact excavator bot. 


### Design idea 3
![]( ![whatsapp image 2019-02-27 at 10 30 13 pm](https://user-images.githubusercontent.com/46956676/53515191-72417d00-3aef-11e9-9299-e5fb9177cab8.jpeg))
### A bucket wheel excavator is proposed,which has the capability of continuous excavation.The bucket wheel excavator is relatively simple,compared to hydraulic excavator.The power management is important factor in this design.
### It also has the advantage that excavation force are principally horizontal rather than vertical,which minimize the need for excavator mass.It is mainly based on internal conveyor mechanism.Where prototype is continuing on the details of transfer of material from the wheel to an internal conveyor mechanism.
# Design idea 4
 ## This prototype fully based on hydraulic mechanism that is,this part enables them to move on ground.This part holds component such as a drivers seal, an engine and so on.. However a hydraulic excavator moves by changing the force from the engine into hydraulic power.Here we are going to use digger bucket, Sensor(IR) toy servo motor , nuts and screw shaft, high rpm servo motor , led light , DC motor. Digger bucket which is helpful for digging and carrying a load IR sensor which is for notification purpose. And buzzer will be fixed which also for notification and this should be cost for 5000-6000 rupees.


### Assign weightage for the stated objectives.
|Objective  |   Weightage  |
|-----------|--------------|
|Carrying  capacity|  9    |
|Portability       |  7    |
|Semi-automated    |  6    |
|Remotely control  |  4    |

 ### PUGH Chat

|Objective  |   Weightage  |Design Idea 1 | Design Idea 2 | Design Idea 3 | Design Idea 4 |
|-----------|--------------|--------------|---------------|---------------|---------------|
|Carrying  capacity|  9    |  Datum       |  +   |++|+|
|Portability       |  7    |  Datum       |  0   |+ |+|
|Semi-automated    |  6    |  Datum       |  +   |+ |0|
|Remotely control  |  4    |  Datum       |  0   |+ |-|
|+ score |   ---    | 0 |  15   | 35  | 16  |
|- score |  ---     | 0 |  0    | 0   | 4   |
|Total |   ---      | 0 | 15    |  35  |  12 |
### Justifications:
|Design idea no  | Objective  | Score given |   Justification    |
|---------------|-------------|-------------|---------------------|
| 1.| Carrying  capacity| Datum   | ------|
|1. |Portability       |  Datum   | ------|
|1.|Semi-automated    |  Datum    | ------|
|1.|Remotely control  |  Datum    | ------|
|2.|Carrying  capacity|  9    |In this prototype we will using rock bucket which has sharp edged.|
|2.|Portability       |  0    |The continuous track is used for movement which is not suitable for muddy area.|
|2.|Semi-automated    |  6   |360 degree rotation is mainly based on the semi-automated.|
|2.|Remotely control  |  0    |Here we are using hydraulic mechanism which is bit difficult  to control.|
|3.|Carrying  capacity|  18   |In this prototype here we are using wheel bucket which has a capability of continuous excavation.We will use storage container.|
|3.|Portability       |  7    |Here we are using wheels for movement which is helpful for forward and backward movement.|
|3.|Semi-automated    |  6    |We are using belt conveyor mechanism.Which will helpful for inclination.|
|3.|Remotely control  |  4    |To vary inclination of boom remotely control is more suitable.|
|4.|Carrying  capacity|  9    |In this prototype using the hydraulic mechanism which has a very torque.which can carry high load.|
|4.|Portability       |  7    |Here we are using wheel for movement which is helpful for forward and forward and backward movement.|
|4.|Semi-automated    |  0   |In this prototype it is restricted to only one direction.|
|4.|Remotely control  |  -4   |Which is not suitable control by remote here we using hydraulic mechanism.|

## Selected design
### Design 3 is selected design because capability of continuous excavation.So we will use storage container.The may range from 5000 to 6000Rs. And prototype is based on internal conveyor mechanism. It also has the advantage that excavation force are principally horizontal rather than vertical,which minimize the need for excavator mass.

## Identify sub functions 
|Sl.NO |sub system name|
|-------|-------------|
|1.     |movement|
|2.|     carrying capacity|
|3.|      Gathering the sample|
|4.|    notification|

## sub system 1
|             |sub system 2|sub system 3|sub system 4|
|-------------|-------------|--------|--------------|
|energy interaction|wrong| wrong |  right|
|data interaction|right |wrong|right|
|material interaction|wrong|wrong |wrong|
|spacial interaction|wrong  |wrong |right |



|energy flows between speed shift and notification
in data interaction signal flows from speed shift to carrying the sample and notification
there is special interaction between speed shift and notification|



## sub system 2
|             |sub system 1|   sub system 3| sub system 4|
|-------------|------------|-------------|-----------|
|energy interaction |wrong |right |wrong |
|data interaction |right |wrong |wrong |
|material interaction |wrong |right |wrong |
|spacial interaction |wrong |right |wrong|

|After movement the energy flow through gather the sample. The data flow through carrying in the sample and notification. arm movement is constraint of carrying the sample|



## sub system 3
|              |sub system 1|   sub system 2| sub system 4|
|-------------|------------|-------------|-----------|
|energy interaction |right  |right |wrong            |
|data interaction |right| right|wrong |
|material interaction |wrong|right |wrong |
|spacial interaction |wrong |right |wrong|

|energy flow after carrying the sample through seed shift and arm movement. data flow between speed shift and arm movement. material interaction between arm movement and carrying the sample. spacial interaction betwwen the carrying the sample and gather the sample|


## sub system 4 
 
 |              |sub system 1|   sub system 2| sub system 3|
|-------------|------------|-------------|-----------|
|energy interaction | right|wrong|wrong|
|data interaction |right|wrong|right|
|material interaction |wrong|wrong|wrong|
|spacial interaction |right|wrong|wrong|

|energy flow between notification and speed shift.data flow between 1 and 3 after complete the task.the notification is constraint of speed shift|
## Functional tree vs Component hierarchy
![function](https://user-images.githubusercontent.com/46952076/54063001-a45d8800-422f-11e9-883b-e9d4735f5a0a.PNG)
                                         

![compponent](https://user-images.githubusercontent.com/46956130/54038845-83714480-41e7-11e9-8492-6e2b57f27010.PNG)

