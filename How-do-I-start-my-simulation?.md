* for the simulations we use Docker containers to run ROS. For further explanation please read [COMAS FAB](https://gramaziokohler.github.io/compas_fab/latest/backends/ros.html?highlight=docker)
* open your fabtory_fabrication_control folder in Visual Studio Code.
* **docker -> ros-systems** already stores predefined **docker containers** which prevents you to build an own docker image.

### How do I start my virtual simulation in RobotStudio?

* To make your virtual simulation run select the **moveit_simulation_and_virtual_controller** and compose the **docker-comopose-yml** with a right-click up. 

![image](https://user-images.githubusercontent.com/56023780/159043699-e52a8439-2463-4808-b9f1-b4f66ff3836e.png)

* With the running containers you can then access the graphic user interface.
* Make sure that your robot model is loaded in your grasshopper file. If you are correctly connected to ROS your **ros_client** would be set as **True**
![image](https://user-images.githubusercontent.com/56023780/159047112-7864e0e7-2296-4513-b73e-2f5716c0a076.png)

### How do I start my real simulation with the robot?

* to connect to the real controller of the ABB robot compose the **moveit_simulation_and_real_controller -> docker-comopose-yml** with a right-click up. 
* plug in the ethernet cable to access the real controller
* in RobotStudio connect with the real controller via **Controller -> Add Controller -> One Click Connect**. Now you will have another station being added to your Controller Tab, your real controller (6700-127534) and the virtual controller (v6700-127534)

![image](https://user-images.githubusercontent.com/56023780/159048571-b6dbb6a7-daec-4c59-8313-ecb5d6233249.png)

* Make sure you update your end effector tool in the real controller with the same one you have in your virtual controller

### How do I stop docker?
