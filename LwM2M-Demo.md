### Components ###

Hop Ubiquitous provides a platform that permits to any user deploy a BLE OMA sensor network. Components involved in the platform are as follows:

* HOP Core Device
* Gateway that can be installed in an Android mobile phone or a PC application
* OMA LwM2M Server

There are 3 different scenarios that can be deployed. The first one is **Lab 1**, where the gateway is a mobile phone. The second is  **Lab 2**, where the gateway is a PC application and the OMA LwM2M Server is allocated on the localhost. The last is **Lab 3**, where the gateway is a PC application and the OMA LwM2M Server is allocated on a remote host.

![Alt text](images/HOP_Lab_Kit_Demo_v2.png "OMA LwM2M Demo")

The following section explains how to install each component.

## Mobile LwM2M Server - Lab 1 ##
**Lab 1** components are a `HOP Core Platform`, `Mobile Ubibox Application` and `Leshan` as OMA LwM2M Server. 

Getting started:

1.	Install latest [`Hop Core Firmware`](https://github.com/davidfdezros/LwM2M-HOPCore).
2.	Install the [`Mobile App`](https://github.com/davidfdezros/LwM2M-Android-App).
3.	Install [`Leshan LWM2M server`](https://github.com/eclipse/leshan).
4.	Executes Leshan and follows the execution guide.
5.	Start Mobile App and follow execution guide.


## In Premises LwM2M Server - Lab 2 ##
**Lab 2** components are a `HOP Core Platform`, `JUbiboxOMA` and `Leshan` as OMA LwM2M Server.

Getting started:

1.	Install latest [`Hop Core Firmware`](https://github.com/davidfdezros/LwM2M-HOPCore).
2.	Install the [`JUbiboxOMA`](https://github.com/plopezm/JUbiboxOMA).
3.	Install [`Leshan`](https://github.com/eclipse/leshan) LwM2M server.
4.	Executes Leshan and follows the execution guide.
5.	Executes JUbiboxOMA and follows the [`execution guide`](https://github.com/plopezm/JUbiboxOMA/wiki/1.-Home) wiki.
  


## Remote LwM2M Server - Lab 3 ##
**Real M2M experience. The LwM2M Server is remote and provided by Mformation.

The OMA LwM2M Client is installed in a HOP Core Platform. The OMA LwM2M Client connects via Blueetooth to a Bluetooh Gateway, which in turn remotely connects to the Mformation LwM2M Server.
 
Mformation will made available their Remote LwM2M Server for adhoc testing very soon.

**Lab 3** components are a `HOP Core Platform`, `JUbiboxOMA` and `Mformation LwM2M Server`.

Getting started:

1.	Install latest [`Hop Core Firmware`](https://github.com/davidfdezros/LwM2M-HOPCore).
2.	Install the [`JUbiboxOMA`](https://github.com/plopezm/JUbiboxOMA).
3.	Connect to 'Mformation LwM2M Server`.
4.	Executes 'Mformation` on the remote LwM2M Server.
5.	Executes JUbiboxOMA with the remote `Mformation LwM2M Server` address.
