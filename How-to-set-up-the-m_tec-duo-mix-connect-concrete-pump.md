### How to change the IP Address to access the pump

**The following steps are for informative porposes of setting up the concrete pump for operation**
* Plug-in the ethernet cable from the pump  
* The inital given IP Address of the concrete pump is `10.129.4.73`
* ping this IP in your cmd promt, but make sure you also changed your own IP address 

![image](https://user-images.githubusercontent.com/56023780/159755175-90525b3b-f3eb-4ba9-b5f8-97cc88809fdc.png)
 
* If this works, call the IP using your internet explorer
* This guides you to following Berghof Network Configuration Mask

![image](https://user-images.githubusercontent.com/56023780/159755685-c818f60f-dce9-4c88-a1c8-4ada5f5592c9.png)

* Using the user name `admin` and password `admin` allows you to change the current IP Address. The updated IP address of the pump is `192.168.125.10` Use your current static IP address `192.168.125.XX` to have the ABB robot and the pump in the same network.

![image](https://user-images.githubusercontent.com/56023780/159755872-4d55914f-3181-47f4-97bb-41ae50c628c0.png)

### How to access the M-Tec UPC-UA Tool

* activate the following packages in your windows features:

![image](https://user-images.githubusercontent.com/56023780/161808590-539b54ae-43be-41c2-9596-cee47e867f57.png)

* Add the ports: `netsh http add urlacl http://+:5050/ sddl=D:(A;;GX;;;S-1-1-0)`

* Remove the ports: `netsh http delete urlacl http://+:5050/`

* In the upc-ua server configuration provided by m-tec use `4840`for the port and the IP address for the pump and connect

![image](https://user-images.githubusercontent.com/56023780/161967241-90991307-a59a-4088-9017-93812e67caf3.png)

* With the localhost `http://localhost:54321/` you reach the GUI provided by m-tec

* Set your concrete pump now to remote control and press the green start button (this should give you a white light)

* Press the button for "Pump motor forward" and "Mixer motor" till they light up green

![image](https://user-images.githubusercontent.com/56023780/161968339-3fa24aa3-7189-4b92-95be-97d32ba372ac.jpg)


### How to operate with the concrete pump
#### Caution: The following steps do not protect against unauthorized action (neither the AFAB User Manual linked below)!
important reminders for you for first operation:
* make sure not to use the pump without any briefing from trained stuff
* never use the pump alone by yourself

* we provide you the [AFAB User Manual Concrete Pump](https://github.com/augmentedfabricationlab/fabtory_fabrication_control/files/8335159/220323.Quick.User.Manual.Concrete.Pump.pdf) for a quick step-by-step introduction for the use of the concrete pump. This is only intended to help you to get started




