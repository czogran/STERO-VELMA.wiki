## TASK
Thee task of this excercise was to make a program that's allows VELMA to open a door of cabinet. It shouldn't be hardcoded and VELMA should be able to open cabinets wherever it is on a table.      
But there were some general assumtions to make task doable:   
* Cabinet's height is constant.
* There is no extra obstacles
* It works only in certain range of cabinet's rotation
* Cabinet  handle is ind range of Velma hand- no need to push/ pull cabinet


## HOW TO LAUNCH
To run the system see breif. More details are in description section.   
## BRIEF
You have to have packages for VELME, to obtain them, there are on subject website:   
[WUT VELMA](https://www.robotyka.ia.pw.edu.pl/redmine/projects/sterowania-i-symulacja-robotow-students-wiki/wiki/B1p_18Z)

* clone repo to `src` of your working directory
* in your working directory: `source devel/setup.bash`
* `roslaunch stero_velma proj2.launch`-staring robot
* `rosrun velma_task_cs_ros_interface initialize_robot.py` -homing motors
* `rosrun stero_velma proj2` - starting project scripts

## DESCRIPTION
There was written a launch file `[proj2.launch](https://github.com/czogran/STERO-VELMA/blob/master/launch/proj2.launch)` to make it easier to launch every time without a need to open a dozen of new terminals. This launch file includes:
* Cleanup of shared memory communication channels
* Running the simulated system with predefinied world
* Running Gazebo Client
* Running planner
* Octomap with offline, made previusly map
* Position of cabinet and cabinet's door   
User also have to home motors after a `proj2.launch` finishes launching it's components.  
And after homotor's are homed with success a script `proj2` can be launched.


## HOW DOES IT WORKS


## EXAMPLE
In this point there are two examples how systems works. You can see a offline map in rviz in default configuration.    
First example shows how robot behaves in defaulr situation.   
Second presents how robot behaves when cabinet is moved to another location. This example shows that solution wasn't hardcoded only for one specific solution but can also run in many cases.
### POSITION AFTER LAUNCH
Position of Velma and location of table and cabinet after running default launch file.   
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_0.png)

### DEFAULT CONFIGURATION
Pictures below presents how Velma behaves during opening a cabinet   

***
Configuratio after launch
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_1.png)    

Going to start position- hardcoded, only torso angle depends from cabinet location.
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_2.png)   

Hand is going to cabinet. Finger touches surface of cabint's door.   
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_3.png)  

Hand moves along cabinet's door to grab a handle.  
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_4.png)  

Hand grabs a handle.   
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_5.png)

Pulling door.
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_6.png)
  
Changing wrist angle to enable further movement.
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_7.png)

Doors open and hand goes away from doors.
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_8.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_9.png)



### ANOTHER CONFIGURATION

![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_10.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_11.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_12.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_13.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_14.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_15.png)
![](https://github.com/czogran/STERO-VELMA/blob/master/docs/PROJ2/proj2_16.png)
