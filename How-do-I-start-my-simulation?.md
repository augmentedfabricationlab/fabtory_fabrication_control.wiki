* for the simulations we use Docker containers to run ROS. For further explanation please read [COMAS FAB](https://gramaziokohler.github.io/compas_fab/latest/backends/ros.html?highlight=docker)
* open your fabtory_fabrication_control folder in Visual Studio Code.
* **docker -> ros-systems** already stores predefined **docker containers** which prevents you to build an own docker image.


### How do I start my virtual simulation in RobotStudio?

* To make your virtual simulation run select the **moveit_simulation_and_virtual_controller** and compose the **docker-comopose-yml** with a right-click **up**. 

<img src="https://user-images.githubusercontent.com/56023780/159050178-53fc4ed4-6b6d-430a-afe2-2fc3fb6b0ca3.png" width=80% height=80%>


* With the running containers you can then access the graphic user interface.
* Make sure that your robot model is loaded in your grasshopper file. If you are correctly connected to ROS your **ros_client** would be set as **True**
<img src="https://user-images.githubusercontent.com/56023780/159047112-7864e0e7-2296-4513-b73e-2f5716c0a076.png" width=80% height=80%>


### How do I start my real simulation with the robot?

* to connect to the real controller of the ABB robot compose the **moveit_simulation_and_real_controller -> docker-comopose-yml** with a right-click **up**. 

<img src="https://user-images.githubusercontent.com/56023780/159747085-80e27149-dd65-4786-b960-6dadfd588267.png" width=80% height=80%>


* plug in the ethernet cable to access the real controller
* in RobotStudio connect with the real controller via **Controller -> Add Controller -> One Click Connect**. Now you will have another station being added to your Controller Tab, your real controller (6700-127534) and the virtual controller (v6700-127534)

<img src="https://user-images.githubusercontent.com/56023780/159747330-35603d3e-b076-4777-8cfb-3915a7332758.png" width=50% height=50%>


* Make sure you update your end effector tool in the real controller with the same one you have in your virtual controller
* for further information also see section [How do I set up a new end effector tool](https://github.com/augmentedfabricationlab/fabtory_fabrication_control/wiki/How-do-I-set-up-a-new-end-effector-tool)

<img src="https://user-images.githubusercontent.com/56023780/159050504-ec97dce7-618d-407b-a63d-613506a8d842.png" width=100% height=100%>


### How do I stop docker?

* open your fabtory_fabrication_control folder in Visual Studio Code.
* select the **moveit_simulation_and_virtual_controller** or the **moveit_simulation_and_real_controller** and compose the **docker-comopose-yml** with a right-click **down**. 

<img src="https://user-images.githubusercontent.com/56023780/159050406-3e841f4f-ae43-4ecf-820e-43f701b328de.png" width=80% height=80%>

