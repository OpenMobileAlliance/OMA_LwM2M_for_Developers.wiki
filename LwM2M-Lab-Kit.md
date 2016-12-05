### [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
**OMA LwM2M Client Running in a Raspberry Pi 3**

![](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/raspberryPi-Leshan.png) <br/>

**Components**

```1.``` [OMA LwM2M Object/Resource Editor](http://devtoolkit.openmobilealliance.org/OEditor/Legal?back=default.aspx)

```2.``` [IoTerop LwM2M Client](http://ioterop.com/)

```3.``` [Gateway Microsoft SDK](https://github.com/Azure/azure-iot-gateway-sdk)

```4.``` [Grove Digital Relay ](https://www.amazon.com/SEEED-STUDIOS-Grove-Relay-Module/dp/B008UV8E9K/ref=sr_1_1?ie=UTF8&qid=1466210710&sr=8-1&keywords=relay+GROVE)

```5.``` [Grove Temperature Sensor](https://www.amazon.com/SeeedStudio-Grove-Sensor-Source-BOOOLE/dp/B00VY9UZQU/ref=sr_1_1?ie=UTF8&qid=1467385185&sr=8-1&keywords=TEMP+SENSORS+GROVE)

```6.``` [Raspberry-PI-3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)

```7.``` [Leshan LwM2M Server](http://leshan.eclipse.org/#/clients)

```8.``` [Microsoft Azure IoT Hub](https://azure.microsoft.com/en-us/suites/iot-suite/)

```9.``` Local Leshan LwM2M Server

```10.``` [Binary (LwM2M Client + Sensors)]()

**LABKit**
* Implement LwM2M Client in a Raspberry Pi 3. ```6``` 
* The Raspberry Pi board is connected to two sensors: relay ```4``` & temperature ```5```.
* The value of these sensors are controlled and observed by the:
  * Option A
    * [LwM2M Leshan Server](http://leshan.eclipse.org/#/clients)
  * Option B
    * [Microsoft Azure IoT Hub](https://azure.microsoft.com/en-us/suites/iot-suite/)
      ```Note: this option is still under development ```

**Grove Sensors** ```4```, ```5```

 * The Grove sensors are very easy to use and well documented in terms of the interfacing with different platforms. Each sensor is given a unique ID; as defined by [IPSO Alliance](http://www.ipso-alliance.org/). 
 * The [IOTEROP](http://ioterop.com/) team has implemented all the [IPSO Alliance objects](https://github.com/IPSO-Alliance/pub) on their SDK and registered in the database of sensors. 

**Binary** ```10```

 * The binary contains (LwM2M Client + Relay sensor + Temperature sensor) code, is available [here]()

**Leshan LwM2M Server** ```7```

 * The LwM2M Server is provided by the [Eclipse Foundation](http://www.eclipse.org/), [Leshan LwM2M Server](http://leshan.eclipse.org/#/clients).

 * The code for these two sensors was integrated in the proprietary LwM2M SDK provided by [IOTEROP](http://ioterop.com/).

**LwM2M Objects/Resource Editor** ```1```

 * OMA has developed a LwM2M Editor for creating LwM2M Objects & Resources.
 * These objects are resources can be registered [OMNA LwM2M Registry]()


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
