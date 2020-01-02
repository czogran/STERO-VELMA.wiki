## TASK
The goal of this project was to make program for Velma robot which can grab a thing from one table and put it on another. A can of beer was used a an object. It was placed on one table and Velma was grabbing it and putting on another table. A localisation of first and second table( so also a beer) wasn't alowed to be hardcoded it should be able in all allowed configurations. It means the beer can be put in any surface where Velma can grab. It is important to note that a the beer is always on the same height.


## HOW TO LAUNCH
To launch a project following commands should be launched in console:   
* staring ROS:   
`roscore`
* launching system with world beer1.world- this world where all the tests were made.    
`roslaunch stero_velma velma_system_stero.launch world_name:=worlds/beer1.world`
* gazebo client for visualisation purposes:   
 `roslaunch stero_velma gazebo_client.launch`
* staring planner which is used to exectute moves in joint mode:   
`roslaunch velma_ros_plugin velma_planner.launch`
* a localistion of beer is published by gazebo, no complicated alghoritms are made to detect object localistaion.    
`roslaunch rcprg_gazebo_utils gazebo_publish_ros_tf_object.launch link_name:=beer::link frame_id:=beer`

* localisation of second table:     
`roslaunch rcprg_gazebo_utils gazebo_publish_ros_tf_object.launch link_name:=table_0::link frame_id:=table`
* starting a which publishes offline map. Map was done once because it takes a lot of CPU to make one and it can be reused when world hasn't changed.   
`rosrun octomap_server octomap_server_node mapBeer.bt`
* enabling motors     
`rosrun velma_task_cs_ros_interface initialize_robot.py`
* starting simultion with:     
 `rosrun stero_velma start.py'



## HOW DOES IT WORK
A project was decomposed to some steps which can be tested independently. Also two scripts were made which implements movement of Velma in two modes. First is  for movement in joint mode. There are hardoceded positions for Velma and function which executes movement. In second there are functions which execute movement of Velma in impedance mode.  
There are following steps of Velma behaviour execute task:   
* going to start position
* turning wrist in the direction of a beer
* turning torso in direction of beer
* going for beer step one
* adjusting wrist angle
* going for beer two
* grabbing beer
* going to start position
* turning in direction of second table
* moving hand in direction of centre of second table
* putting beer on table
* going back to start position


## EXAMPLE
Initial pose after launching gazebo.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj1.jpg)

Velma in start position.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj2.jpg)


Opening hand. At fist it was close before due fact planner doesn't count's finger tips so they can hit a table.
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj3.jpg)


Wrist angle adjusting.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj4.jpg)


Moving torso in direction of the beer.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj5.jpg)


Movig hand in direction of the beer.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj6.jpg)


Moving closer to the beer.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj7.jpg)


Grabbing the beer.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj8.jpg)


Going to start position.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj9.jpg)

Robot in start position, holding the beer.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj10.jpg)

Turning torso in direction of second table.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj11.jpg)

Robot turned in direction of second table.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj12.jpg)


Moving hand in direction of second table center.   
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj13.jpg)


Velma open's her hand.    
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj14.jpg)


Unfortunately the beer stays in hand even if hand is open.     
![](https://github.com/PW-EITI-STERO-19Z/velma_STERO-19Z-Pawel-Rawicki/blob/master/docs/PROJ1/proj15.jpg)



