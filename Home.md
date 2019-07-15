### OMA LwM2M Developer ToolKit.

This wiki was created by OMA to support the development of OMA LightWeightM2M implementations, (LwM2M).
LwM2M is a device management protocol that allows the remote manipulation of constrained devices in the Internet of Things, IoT. LwM2M uses CoAP, Constrained Application Protocol as a transport mechanism.

![OMA LwM2M Logo](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/OMA-129%20Lightweight%20M2M%20Logo_RGB_short%20small.jpg)``

Standardized protocols are of paramount importance for creating a level-playing field on top of which developers can build their own applications.


The ToolKit defines a set of developers' tools. Some of these tools are created by OMA and others are created by the LwM2M Community.

#### Tools created by OMA

* **OMA LWM2M Protocol**
  * [OMA LightweightM2M Introduction v1.1](http://openmobilealliance.org/release/LightweightM2M/Lightweight_Machine_to_Machine-v1_1-OMASpecworks.pdf) is an overview of version 1.1 OMA LightweightM2M protocol.  
  * [OMA LwM2M v1.0 Specifications](http://www.openmobilealliance.org/release/LightweightM2M/), list of technical documents describing the LwM2M protocol.

* **LwM2M Technical Summary**
  * OMA LwM2M Technical Summary allows end-users to quickly gain a technical overview of LwM2M. 
    * [PNG](http://www.openmobilealliance.org/wp/Images/Technical_Summary_lwm2m.png)
      * 3 MB, zoom in to see details e.g. by clicking on the diagram (if display issues try clearing browser cache)
    * [Interactive PDF](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/admin/Technical_Summary_lwm2m.pdf) 
      * 2.4 MB, save PDF file (e.g. to local disk) and open with PDF viewer that supports interactive PDF files e.g. latest Adobe Acrobat Reader. Uses Flash file format.

* **Client Simulator, DevKit**
  * It allows end-users to interact with messages sent between the Client and the Server, [DevKit](https://github.com/OpenMobileAlliance/OMA-LWM2M-DevKit).

* **OMA LwM2M Issues in GitHub**
  * The [[Bugs/Issues|Issues in GitHub]] tab in this repository is used by the industry to submit bugs against OMA LwM2M specifications.

* **OMNA LwM2M Registry in GitHub**
  * The registration of OMA LwM2M Objects and Resources now is in GitHub, [OMNA LwM2M Registry](https://github.com/OpenMobileAlliance/lwm2m-registry). You can use the LwM2M Editor to start the registration process by submitting an [Issue](https://github.com/OpenMobileAlliance/lwm2m-registry/issues) with your registration.

* **Data Model**
  * OMA owns a register called OMNA, which is used to [register LwM2M Objects & Resources](http://www.openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html) created by OMA, other Standards Development Organizations (SDO), e.g. IPSO Alliance or private companies and individuals. OMNA provides an unique identifier for each of these Objects and Resources.

* **Object & Resource Editor**
  * OMA has developed an online [LwM2M Editor](http://devtoolkit.openmobilealliance.org/OEditor/default.aspx). The editor allows: create, update, import and export Objects/Resources. LwM2m data model is structured in Objects and Resources. This model is used to represent sensors connected to the LwM2M Client. This information is exposed to the LwM2M Server installed in the Cloud, which can remotely manipulate the sensors connected to the LwM2M Client.

* **OMA LwM2M TestFets & Workshops Events**
  * OMA organizes [TestFests](http://www.openmobilealliance.org/wp/testfest.html) to test LwM2M Client/Server implementations as well as [Hands-on Workshops](http://www.openmobilealliance.org/wp/testfest.html) to demo the installation of a LwM2M Client in specific hardware boards. 

* **Product Listing**
  * [[Product Listing | Product Listing]] is a list of companies and products that participated in previous OMA TestFest Events.

#### Tools created by the LwM2M Community:
The LwM2M Community is formed by OMA or non-OMA members that have an interest in LwM2M and are prepared to contribute to support the adoption of the LWM2M protocol. The current initiatives are:

* **AVSystem Anjay**
  * [Anjay LwM2M Library Code,](https://anjay.io/) a C library that aims to be the reference implementation of the OMA LwM2M device management protocol
  * [Anjay Documentation,](https://avsystem.github.io/Anjay-doc) welcome to Anjay LwM2M library documentation

* **Eclipse Foundation Open Source Code**
  * [Leshan Project](https://github.com/eclipse/leshan) that contains java source code for LwM2M Client/Server.
  * [Wakaama Project](https://github.com/eclipse/wakaama) that contains C source code for LwM2M Client/Server.

* **Eclipse Sandbox - Leshan Server**
  * [Leshan Server](https://github.com/eclipse/leshan#test-server-sandbox) is a test server used by LwM2M developers  to test their Client implementations.

* **LwM2M LabKit**
  * [[LabKit|LwM2M Lab Kit]] contains a list of platforms with sensors, IDE, libraries, that can be used with LwM2M.

* **LwM2M Demos**
  * [[Demo|LwM2M Demo]] pages are guidelines that describe step by step how to connect install a LwM2M Client in a hardware board and connect some sensors.

* **LwM2M Test Server**
  * LwM2M Test Server Nokia Device Certification Program based on OMA LwM2M. To access the LwM2M Test Server copy the following URL into a new browser window:<br/>`https://selftest.iot.nokia.com/`

* **Vorto**
  * The [OMA LwM2M Object and Resource Registry](http://www.openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html) and the [OMA online LwM2M Editor](http://devtoolkit.openmobilealliance.org/OEditor/default.aspx) include links to open objects as Function Block Models as described by the [Eclipse Vorto](http://www.eclipse.org/vorto/index.html) project.

* **Community**
  * OMA, non-OMA members or individual contributors can belong to the LwM2M Community.
  **OMA** is currently building this **Community**. [`Provide your feedback to Joaquin Prado`](http://openmobilealliance.org/contact-us/)

[[https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/blob/master/images/lwm2m_community.png]]

#### OMA LwM2M Events

* Seoul TestFest, Jul 09 2018
* [[Warsaw TestFest, Nov 17|2017 Nov TestFest Results]]
* [[Pittsburgh TestFest, May 17|2017 May TestFest Results]]
* [[Singapore TestFest, Oct 16|2016 October TestFest Results]]
* [[Edinburgh Workshop, May 16|2016 May IoT Platform Training (Workshop)]]
* [[San Diego TestFest, Jan 16|2016 January TestFest Results]]
* [[San Diego IoT Seminar, Jan 16|2016 January IoT Seminar Slides]]
* [[San Diego Workshop, Jan 16|2016 January Hands on IoT Training and Workshop]]
* [[Dusseldorf TestFest, Jan 15|TestFest Dusseldorf 26th to 29th Jan 2015]]
* [[Dusseldorf Workshop, Jan 15|Workshop Dusseldorf 28th Jan 2015]] 
* [OMA SlideShare Account](http://www.slideshare.net/OpenMobileAlliance/presentations)
* [Lightweight IoT Blog](https://www.omaspecworks.org/category/blog/)