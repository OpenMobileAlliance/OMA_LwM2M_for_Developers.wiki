# OMA LWM2M Enabler

LightWeightM2M  (LWM2M) Enabler is based on efficient, secure IETF standards:  **CoAP** and **DTLS** with **UPD** and **SMS** bindings.

OMA LWM2M Enabler exchanges messages between Client and Server:

**LWM2M Client**
* Client exposes application configuration to the Server via Objects.

**LWM2M Server**
* The Server performs remote operations on the Client Objects.

The data structure is provided by Objects & Resources

**LWM2M Object & Resources**

Objects are data structures that contain Client information. These Objects are created by OMA and registered in [`OMNA`](http://technical.openmobilealliance.org/Technical/technical-information/omna/lightweight-m2m-lwm2m-object-registry). OMA has created a tool to design these Objects, [`OMA LwM2M Object & Resources Editor`](https://github.com/OpenMobileAlliance/OMA-LwM2M-Public-Review/wiki/OMA-LwM2M-Object-Resource-Editor).

Pieces of information (Resources) are logically organized into Objects.
