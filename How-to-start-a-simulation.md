* for the simulations we use Docker containers to run ROS. For further explanation please read [COMAS FAB](https://gramaziokohler.github.io/compas_fab/latest/backends/ros.html?highlight=docker)
* open your fabtory_fabrication_control folder in Visual Studio Code.
* **docker -> ros-systems** already stores predefined **docker containers** which prevents you to build an own docker image.


### How to start my virtual simulation in RobotStudio

* To make your virtual simulation run select the **moveit_simulation_and_virtual_controller** and compose the **docker-comopose-yml** with a right-click **up**. 

<img src="https://user-images.githubusercontent.com/56023780/159050178-53fc4ed4-6b6d-430a-afe2-2fc3fb6b0ca3.png" width=80% height=80%>


* With the running containers you can then access the graphic user interface.
* Make sure that your robot model is loaded in your grasshopper file. If you are correctly connected to ROS your **ros_client** would be set as **True**
<img src="https://user-images.githubusercontent.com/56023780/159047112-7864e0e7-2296-4513-b73e-2f5716c0a076.png" width=80% height=80%>

* in RobotStudio load your FlexPendant and start the simulation:

<img src="https://user-images.githubusercontent.com/56023780/159921427-300a8665-7572-4cc8-9f24-bebc9e5eda84.png" width=50% height=50%>, <img src="https://user-images.githubusercontent.com/56023780/159921520-12651c31-b334-4c9e-826c-d776b9d72275.png" width=50% height=50%> 


#### Run the Test Text File in RobotStudio

* in Visual Studio Code you find the `welcome_fabtory.py` via `fabtory_fabrication_control > tests > welcome_fabtory.py`

<img src="https://user-images.githubusercontent.com/56023780/159919993-a9df9637-1c70-47ef-b4a6-58d7d2e3ba11.png" width=40% height=40%> 

* Run the Code. Your Virtual Controller is sending

`T_ROB1 -> RRC Main`

`T_CTRL -> RRC Main`

`T_RX -> RRC Main`

`T_TX -> RRC Main`

`T_CTRL ->  RRC Connected`

 `T_ROB1 -> Welcome TUM to RRC ;)`

* Message Output in RobotStudio looks as following:

<img src="https://user-images.githubusercontent.com/56023780/159920639-e25c8255-53d6-4d35-82c9-9dd9412419a2.png" width=70% height=70%>



### How to start my real simulation with the robot

* to connect to the real controller of the ABB robot compose the **moveit_simulation_and_real_controller -> docker-comopose-yml** with a right-click **up**. 

<img src="https://user-images.githubusercontent.com/56023780/159747085-80e27149-dd65-4786-b960-6dadfd588267.png" width=80% height=80%>


* plug in the ethernet cable to access the real controller
* in RobotStudio connect with the real controller via **Controller -> Add Controller -> One Click Connect**. Now you will have another station being added to your Controller Tab, your real controller (6700-127534) and the virtual controller (v6700-127534)

<img src="https://user-images.githubusercontent.com/56023780/159747330-35603d3e-b076-4777-8cfb-3915a7332758.png" width=50% height=50%>


* Make sure you update your end effector tool in the real controller with the same one you have in your virtual controller
* for further information also see section [How do I set up a new end effector tool](https://github.com/augmentedfabricationlab/fabtory_fabrication_control/wiki/How-to-set-up-a-new-end-effector-tool)

<img src="https://user-images.githubusercontent.com/56023780/159050504-ec97dce7-618d-407b-a63d-613506a8d842.png" width=100% height=100%>


### How to stop docker

* open your fabtory_fabrication_control folder in Visual Studio Code.
* select the **moveit_simulation_and_virtual_controller** or the **moveit_simulation_and_real_controller** and compose the **docker-comopose-yml** with a right-click **down**. 

<img src="https://user-images.githubusercontent.com/56023780/159050406-3e841f4f-ae43-4ecf-820e-43f701b328de.png" width=80% height=80%>

### How to troubleshoot failing connectivity to the virtual / real controller

* You can send the same text file to test if your connection to the real controller works. Please check the section above. [Run the text test file](https://github.com/augmentedfabricationlab/fabtory_fabrication_control/wiki/How-to-start-a-simulation#run-the-test-text-file-in-robotstudio)

* If your physical teach pendant doesn't give you any feedback on the sent code attach a shell to the correct docker container in VSC to show your communication with ROS-Bridge

<img src="https://user-images.githubusercontent.com/56023780/159923254-6b02833c-a333-4ecd-93d0-2fd54e42e22a.png" width=80% height=80%>

`root@833ac27874c7:~/catkin_ws/src# cd ..`

`root@833ac27874c7:~/catkin_ws# source devel/setup.bash`

`root@833ac27874c7:~/catkin_ws# rostopic list`

* example: check if you are connected to the ROS Client, select `rostopic echo /connected clients` from the rostopic list. This should give you the same IP back which you use for your ROS Client in your grasshopper file: `172.28.0.1`

<img src="https://user-images.githubusercontent.com/56023780/159941543-fac6e6fa-fbaf-440a-a8c0-112d340ec5cc.png" width=50% height=50%>


