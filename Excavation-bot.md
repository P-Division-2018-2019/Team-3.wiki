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
## Problem definitionversion 1.3
### Design a excavation which has carrying capacity,should be semi-automated,controlled by remote and must be portable with wheels.It should cost 3000 rupees ,weigh about 2kg,dimensions should be 30*25 cm,should possess traced wheel for movement and should be ready within 2 months.The function of bot is digging,it will sense the near objects,forward and backward movement,carries and put offs the load,rotates 180 degree.
## Task 2.3:List the functions of the system.
### 1.Forward and backward movement.
### 2.Digging.
### 3.Convey the sample.
### 4.Dispensing the load.

![new doc 2019-02-12 21 22 53_1](https://user-images.githubusercontent.com/46952076/52685608-6347c000-2f70-11e9-81f7-b5ef9b975dca.jpg)
2.3.2 write the glass box representation of the system in terms of functional blocks (requirements in the system with respect to user actions)
![new doc 2019-02-12 21 22 53_2](https://user-images.githubusercontent.com/46956130/52686005-dbfb4c00-2f71-11e9-9097-6b67b4fff02a.jpg)




          
### Task 2.4:Complete the morphological chart by exploring the alternative means of achieving the functions.
|function         |   Mean1     |   Mean2         |        Mean3     |          mean4           |
|-----------------|-------------|-----------------|------------------|--------------------------|
|1.Gather the sample|Mud bucket |  Rock bucket    |   Loader bucket  |   Trapezoidal bucket     |
|2.speed shift  |Continuous track  | Compact track  | Wheel|       |
|3.Arm movement|  cyclic | rotatory   |     |     |
|4.Buzzer| Piezo buzzer |  Buzz around | Rectangular buzzer|    |


## Template for conceptual design

### problem definition
Design a excavation which has carrying capacity,should be semi-automated,controlled by remote and must be portable with wheels.It should cost 3000 rupees ,weigh about 2kg,dimensions should be 30*25 cm,should possess traced wheel for movement and should be ready within 2 months.The function of bot is digging,it will sense the near objects,forward and backward movement,carries and put offs the load,rotates 180 degree.

## Task 2.2: List the input, output of the system and represent black box model
|input       |output           |
|-------------|-----------------|
|1. source |     1. Heat energy  |
|2. Material  |    2.  Dispense soil|
|3. Control signal| 3. Sound waves|


## Black box representation
![black box](https://user-images.githubusercontent.com/47190503/52692412-dc9fdc80-2f89-11e9-8cf2-ac90e70639ce.PNG)



