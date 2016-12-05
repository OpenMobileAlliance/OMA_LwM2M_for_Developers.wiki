### [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
OMA LwM2M Client Running in a Raspberry Pi 3 



### [FRDM-K64F](https://developer.mbed.org/platforms/FRDM-K64F/)
See [FRDM-K64F presentation from May 2016 Workshop](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/wiki/2016-May-IoT-Platform-Training-%28Workshop%29)

![](https://cloud.githubusercontent.com/assets/10964397/14332668/71260d6e-fbff-11e5-9cb7-f14ff2914b0e.jpg) <br/>   

#### Getting Started
* Entry Point: https://www.mbed.com 
* Getting started guide:https://docs.mbed.com/docs/getting-started-mbed-os/en/latest/
* Running your first program (blinky): https://docs.mbed.com/docs/getting-started-mbed-os/en/latest/FirstProjectmbedOS/
* Mbed Client Example: https://github.com/ARMmbed/mbed-client-quickstart 
* ARM mbed Developer site (with mbed Classic Online IDE): https://developer.mbed.org/ 

Please familiarise with the following instructions:
* Setup Yotta. Tool to build software for C-family language: http://yottadocs.mbed.com/#installing 
* Get ready to build the code for the mbed client (using Yotta) https://github.com/ARMmbed/mbed-client-quickstart

### [Arduino Yun](https://www.arduino.cc/en/Main/ArduinoBoardYun)

![alt text](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/Arduino_Yun.png)

#### Arduino Yun Topology
![alt text](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/Arduino_Topology.png)

Two possibilities: see [Arduino Presentation from May 2016 Workshop](http://www.slideshare.net/OpenMobileAlliance/oma-lwm2m-in-arduino-yun-edinburgh-2016-workshop-with-arm) from May Workshop.


* Using an Arduino LwM2M library in the ATmega which manages a wakaama client executed in the AR9331. 
  * The Wakaama client is managed through a command line prompt
 
* Installing Wakaama LwM2M Client in the AR9331 using LininoIO to manage the peripherals. 
  * GPIO/ADC/PWM/I2C ports are connected directly to the ATmega.
 
Please refer to https://github.com/HOP-Ubiquitous/OMA-ArduinoYun to view the code and guidelines.

### [Seeeduino-Arch-Pro](http://developer.mbed.org/platforms/Seeeduino-Arch-Pro/)
![alt text](images/Seeeduino-Arch-Pro.png "Seeeduino-Arch-Pro")
![alt text](images/500px-BaseShield.jpg "Grove Base Shield") <br/> [Grove - Base Shield V1.3](http://www.seeedstudio.com/wiki/Grove_-_Base_Shield_V1.3) <br/> [Grove - Sensors](http://developer.mbed.org/components/cat/sensors/)

### HOP Family
#### HOP Extended Platform
![alt text](images/HOP_Extended_Sensor2.png "HOP Extended Sensor")

* Temperature sensor
* Humidity
* Noise
* Accelerometer
* Proximity
* Buzzer
* LEDs
* Buttons
* Rechargeable battery
* External antenna support
 
#### HOP Core Ptatform
![alt text](images/Hop_Core.png "HOP Core")

See [Demo](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/wiki/LwM2M-Demo) information.

Sensors:
* Temperature sensor
* Humidity
* Noise
* LEDs
* Buttons
* Bluetooth
* External antenna support
