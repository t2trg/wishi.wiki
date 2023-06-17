This Wiki page is for collecting known implementations of relevant technologies for WISHI. Specifically:

* Implementations that use concepts from semantic interoperability
* Machine readable interfaces to metadata

***
## CoAP

### Generic implementations

See: http://coap.technology/impls.html

### Implementations with Resource Directory

* [aiocoap -- The Python CoAP library](https://github.com/chrysn/aiocoap)
* [Californium](https://github.com/eclipse/californium) (Java)
* [libcoap](https://libcoap.net/) (C)
* [CoAP Ruby gem](https://github.com/nning/coap)

***

## One Data Model

* [Toolkit for converting between IPSO/LwM2M schema files and OneDM SDF](https://github.com/EricssonResearch/ipso-odm)


*** 
## OMA LightweightM2M

Title         | URL
------------- | ------------------------------------------------------------------------------------------------------
Specification | [OMA-TS-LightweightM2M-V1_1_1-20190617-A Core](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_1_1-20190617-A.html)
Registry      | [http://www.openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html](http://www.openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html)
Editor        | [http://devtoolkit.openmobilealliance.org/OEditor/](http://devtoolkit.openmobilealliance.org/OEditor/)
Schema        | [lwm2m.xsd](http://www.openmobilealliance.org/tech/profiles/LWM2M.xsd)
Registry API  | [https://wiki.openmobilealliance.org/display/TOOL/Registry+API](https://wiki.openmobilealliance.org/display/TOOL/Registry+API)
Guidelines    | [Guidelines Creation Registration of LwM2M Objects & Resources](http://member.openmobilealliance.org/ftp/Public_documents/DM/Permanent_documents/OMA-ORG-Guidelines_Creation_Registration_LwM2M_Objects_Resources-V1_0-20170913-D.zip)
Contact       | [Joaquin Prado](mailto:jprado@omaorg.org)

Known LwM2M open source implementations in alphabetical order (with descriptions mostly copy-pasted from the web sites / readme files):

* [Anjay](https://github.com/AVSystem/Anjay) is a C library that aims to be the reference implementation of the OMA LwM2M device management protocol

* [ARM mbed](https://www.mbed.com/en/) is a development tool for embedded devices with library support for OMA LWM2M. Mbed also has a cloud based directory and proxy service based on OMA LWM2M

* [Awa LwM2M](https://github.com/ConnectivityFoundry/AwaLWM2M) is an implementation of the OMA Lightweight M2M protocol in C.

* [coap-shepherd](https://github.com/PeterEB/coap-shepherd): coap-shepherd, coap-node and lwm2m-bs-server modules aim to provide a simple way to build and manage a LWM2M network.

* [Contiki LwM2M standalone](https://github.com/contiki-ng/example-lwm2m-standalone) is an example of how to use the Contiki-NG's LWM2M stack on native posix without dependencies on having the whole Contiki-NG source tree involved.

* [LwM2M Protocol Gateway for EMQ X](https://docs.emqx.io/en/enterprise/latest/modules/lwm2m_protocol.html). EMQ is Erlang/Enterprise/Elastic MQTT Broker and it has support for LwM2M as a gateway module.

* [Leshan](https://www.eclipse.org/leshan/) provides libraries that help people develop their own Lightweight M2M server and client (in Java).

* [Lua LwM2M](https://github.com/sbernard31/lualwm2m) is Lua binding of liblwm2m / wakaama library. A client implementation of OMA Lightweight M2M / LWM2M protocol.

* [LwM2M client in Python](https://github.com/aellwein/lwm2mclient) 

* [NodeJS LwM2M](https://www.npmjs.com/package/lwm2m) is implementation of LwM2M (in Node JS)

* [yplam LwM2M](https://github.com/yplam/lwm2m) A simple and lightweight (but not full feature) Go language lwm2m server aim to run on edge router.  

* [Wakaama](https://projects.eclipse.org/projects/technology.wakaama) LwM2M client is written in C and designed to be portable on POSIX compliant systems.


***
## W3C Web of Things: Thingweb
https://github.com/thingweb
Thingweb is an open source implementation of the work-in-progress Web of Things software contributed to Eclipse Foundation

https://github.com/thingweb/node-wot
Node-wot is the cross-proxy "servient" that implements exposed things, consumed things, and the scripting API 

https://github.com/thingweb/thingweb-directory
ThIng Directory is an implementation of a directory for discovery of connected things using the Web of Things "Thing Description" format.

***

## Constrained RESTful Application Language (CoRAL)

* [micrurus: CoRAL Python implementation](https://gitlab.com/chrysn/micrurus)

* [CoRAL on RIOT OS](https://github.com/leandrolanzieri/RIOT/tree/pr/sys-coral)

* See also https://github.com/core-wg/coral#implementation

***

## SenML

* List of implementations: https://github.com/core-wg/senml-spec/wiki/SenML-implementations

***
## Iotivity
https://www.iotivity.org/

Iotivity is an open source implementation of the OCF specification

There is a nodejs binding and API for iotivity
https://github.com/intel/iotivity-node

And there is an http proxy 
https://github.com/intel/iot-rest-api-server


