#### Requirements

* Download [Arduino IDE](https://docs.arduino.cc/software/ide-v2)

* Pull the [extruder_control repository](https://github.com/augmentedfabricationlab/extruder_control)

#### Setup for the Arduino

* Import the .ino files stored in the source folder 

* Load the missing libraries from `Tools -> Manage Libraries`, they are named `#include <xyz.h>` in your main tab

* Change the IP settings if necessary

![image](https://user-images.githubusercontent.com/56023780/161026646-853fa853-56c4-41f5-90a8-4959f2910866.png)

* In Tools you also select the right Arduino Board, in this current state we use Arduino Mega 2560. Select the right Processor and the port when you are connected to your Arduino Board.

* Save the file and compile! 

#### Setup for the Igus Dryve D1

* The Igus Dryve displays its own IP address as soon as you turn it on or you plug in an ethernet cable which is connected to your laptop

* Open the GUI with the IP adress in your browser and make sure that your own IP address match with that one from the Dryve.

* In `Communication` you can change the IP adress of the Dryve if you need to. This may happen if you want to have everything working within the same network. Since the ABB Robot has the IP `192.187.125.1` we stay in `192.187.125.xx`. Don't forget to restart the Dryve afterwards to refresh your settings.

* Select the right motor ID and motor type in the <Motor> settings. You find this on your stepper motor which is connected to the Dryve.

![image](https://user-images.githubusercontent.com/56023780/161753415-5350d454-a831-47eb-8ae3-c74f374e93de.png)

* To test if the concrete extruder rotates, change your settings in your `Drive Profile` to Binary. Select one of the modes and hit `Start`

![image](https://user-images.githubusercontent.com/56023780/161754002-0ea0cf05-5e64-4dde-943a-e68410c6769f.png)

* To send commands via the arduino, change your `Drive Profile` to `Step / Direction`

* **Note!** To change your motor settings you have to **disable** your `Digital Input DI 7`, to run any of your drive profiles **enable** your `Digital Input DI 7`.

#### Setup for the Extruder Control

* Open your `extruder_control.ghx` file in your extruder_control repository

* Change your IP address to the same you use in your Arduino `extruder_control.ino` and `ping`. 

![image](https://user-images.githubusercontent.com/56023780/161756417-c25a29c3-554c-4ba4-ba4b-7141fd809ec6.png)

* Change the IP addresses in your `extruderclient.py

* Make sure the pins are plugged in correctly. 

![image](https://user-images.githubusercontent.com/56023780/161760205-fcfaec62-61b6-4fb2-b15b-193e274bffb9.png)

* Recompute your grasshopper file and run the script.

![image](https://user-images.githubusercontent.com/56023780/161758001-a9cfc63d-7182-4bf4-8983-244a3c71ec35.png)


**Have fun extruding!**



