### OMA LwM2M Developer ToolKit.

This wiki was created by OMA to support the development of OMA LightWeighM2M implementations, (LwM2M).
LwM2M is a device management protocol that allows the remote manipulation of constrained devices in the Internet of Things, IoT. LwM2M uses Constrained Applications Protocol (CoAP) as a transport mechanism.

Standard protocols are of paramount importance for creating a level-playing field on top of which developers can build their own applications.


The ToolKit is a repository of developers' tools, some of these tools are created by OMA and others are created by the LwM2M Community.

####Tools created by OMA

* **OMA LWM2M Protocol**
  * [OMA LightweightM2M Whitepaper](http://openmobilealliance.hs-sites.com/free-m2m-whitepaper-from-oma) is an introduction to OMA LightweightM2M protocol.  
  * [OMA LWM2M v1.0 Specifications](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0), list of technical documents describing the LwM2M protocol.

* **LwM2M Technical Summary**
  * [OMA LwM2M Technical Summary](http://dev_devtoolkit.openmobilealliance.org/IoT/LWM2M10/Interactive_LWM2M_Technical_Tutorial.pdf) allows end-users to quickly gain a technical overview of LwM2M. 

* **Client Simulator, DevKit**
  * It allows end-users to interact with messages sent between the Client and the Server, [DevKit](https://github.com/OpenMobileAlliance/OMA-LWM2M-DevKit).

* **OMA LwM2M Issues in GitHub**
  * The [Issues](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/issues) tab in this repository is used by the industry to submit bugs against OMA LwM2M specifications.

* **Objects & Resources Register**
  * OMA owns a register called OMNA, which is used to [**register LwM2M Objects & Resources**](http://technical.openmobilealliance.org/Technical/technical-information/omna/lightweight-m2m-lwm2m-object-registry) created by OMA, other 

Standards Developement Organizations (SDO), or private companies and individuals. OMNA provides unique identifier for these Objects and resources.

* **Object & Resource Editor**
  * OMA has developed an online [LwM2M Editor](). The editor allows: create, update, import and export objects/resources. Objects and Resources is the data model used by LwM2M to represent sensors connected to the LwM2M Client. These 

objects/resources are exposed remotely to the LwM2M Server in the Cloud for its manipulation.

####Tools created by the LwM2M Community:
The LwM2M Community is formed by companies, OMA members or non-OMA members that have an interest in LwM2M and is prepared to contribute and support the adoption of the LWM2M protocol. The current initiatives are:

* **Eclipse Foundation Open Source Code**
  * [**`Leshan` Project**](http://projects.eclipse.org/projects/iot.leshan) that contains java source code for LwM2M Client/Server.
  * [**`Wakaama` Project - in GitHub**](https://github.com/eclipse/wakaama) that contains C source code for LwM2M Client/Server.
* **Sandbox Server**
  * [**`Leshan` - sandbox**](http://leshan.eclipse.org/#/clients) is a test server used by end-users to test their Clients implementations.

* **LwM2M LabKit**
  * [[LabKit|LwM2M LabKit]]contain a list of platforms with sensors, IDE, libraries, that can be used LwM2M.

* **LwM2 Demos**
  * [[Demo|LwM2M Demo]] step by steps guidelines with references to libraries on how to connect a LwM2M platform (sensors: Temperature, Humidity, Microphone, Buttons, LEDs, GPIO ) via Bluetooth to a: 
     *  Remote Server
     *  PC
     *  Mobile Phone

* **Community**

[[images/introduction_image2.png]]

_OMA Developper Tool Kit tools_