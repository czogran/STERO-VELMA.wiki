## DESCRIPTION
This task was about discavering environment with `octomap_server`.  
A WORLD with same obstacles has been loaded and during motion of robot some of the environment was discovered.
## HOW LAUNCH PROJECT
* `roscore`
* `roslaunch velma_common velma_system.launch`
* `rosrun rcprg_ros_utils run_rviz.sh`
* `roslaunch velma_common octomap_server.launch'
* `rosrun stero_velma lab1_task2.py`
* optionaly you can use to see which area is observed `roslaunch velma_common show_kinect_frustum.launch`
* after executing of script map can be saved for later usage: `rosrun octomap_server octomap_saver map_name.bt`



## HOW DOES IT WORK
Velma has a built in kinect which can be used for discovering environment. During motion of head and torso it discovers new part of environment. There are some phases of discovering world and program is written sequentially. Steps of executing discovering:    
* move to staring position (0,0)
* moving left
* head down max left
* head down  middle
* torso right
* head down max right
* head up max right
* head up middle 
* torso left
* head up max left
* head left maxt left
* head left middle
* torso right
* head middle max right   
Velma moves her head left and right few times. Try to move once left and right was unsuccessful. It was possible to discover more so  more moves were needed.

## EXAMPLE
### INITIAL CONFIGURATION
There was only a table visible by velma after start. And a pyramid discovered by laser was put off undiscovered points pool.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_start2.png)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_start.png)


### DISCOVERING ENVIRONMENT
Some of phases of Velma movement.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_1.png)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_2.png)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_3.png)

### ENVIRONMENT DISCOVERED
There are still some undiscovered places. Some of them was under a table so they weren't visible.   
Some of them were hidden by hands.    
And some are behind a beer which was lelf on a table.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_4.png)
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/EXCERCISE%201/task2_5.png)