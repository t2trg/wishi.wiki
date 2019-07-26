# Logistics

When: July 20th (9:00-22:00) and 21st (9:00-16:00), 2019.

Where: Fairmont Queen Elizabeth (IETF hotel)

Room: Centre Ville, Ground Floor 

Remote participation: https://meet.jit.si/t2trg-wishi-hackathon-ietf105

Notes: https://etherpad.tools.ietf.org/p/notes-t2trg-wishi-hackathon-ietf105

**Planned hacking topics**: see [hackathon planning page](https://github.com/t2trg/wishi/wiki/Preparation:-Hackathon-Planning#planned-hacking-topics)


# Proto setups

## IPSO to OneDM translator

A simple translator that can generate from [IPSO/LwM2M model schema files](https://github.com/OpenMobileAlliance/lwm2m-registry) OneDM [Simple Description Format](https://github.com/one-data-model/language/blob/master/sdf.md) (SDF) files. The translator is currently available as a web service where you can POST a LwM2M/IPSO XML schema file and it returns an SDF description (or error if translation failed).

For example:

  `curl --data-binary "@3308.xml" http://wishi.nomadiclab.com:8083/ipso2odm`

(assuming you have the [3308.xml](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/test/3308.xml) schema file in your current directory)

Note that the translator has not been yet updated for the latest SDF format and doesn't support all SDF/IPSO model features.

Code available in [Github](https://github.com/EricssonResearch/ipso-odm).
 

## LwM2M TD generator

Program generating [W3C WoT Thing Descriptions](https://w3c.github.io/wot-thing-description/) from information about LwM2M clients registered to [LwM2M management server](http://129.192.70.97:8081/). Updated to use the latest [TD CR](https://www.w3.org/TR/2019/CR-wot-thing-description-20190516/). 

Thing Description of of live demo LwM2M device: in [plain JSON](http://129.192.70.97:8082/tiny-tdir/properties/urn:dev:org:193-wishi-lwm2m-ak-foo) and [Pretty print JSON](https://jsonformatter.org/json-pretty-print/?url=http://129.192.70.97:8082/tiny-tdir/properties/urn:dev:org:193-wishi-lwm2m-ak-foo)

## CDDL tooling

* Converter from json-schema-org-04 to CDDL coming up
* CDDL JSON representation ("YIN" style)

To be made available in a "gem" like the existing CDDL tool.

## YOUPI

YOUPI is a way to add information to a yang model in order to be able to parse
binary information and to convert it to another type like JSON or CBOR. It is
possible to add semantic information as well, so that JSON-LD is generated.

To play with this, you can see the [example.json][1] file which contains base64 encoded binary data and base64 encoded yang model. Please
refer to [device.yang][2] for yang file example.

Example invocation:

```sh
curl -u ietf:t2trg --basic https://youpi-demo.acklio.app:8443/process -d @./examples/youpi/example.json
```

After the hackathon a [draft][3] was made to describe the YOUPI format. It is still quite new, but anyone interested in the idea can contribute there by creating issue or proposing changes.

[1]: https://github.com/Acklio/wishi/blob/add-youpi-examples/examples/youpi/example.json
[2]: https://github.com/Acklio/wishi/blob/add-youpi-examples/examples/youpi/device.yang
[3]: https://github.com/Acklio/youpi-draft

# Reference scenarios

[The Carrier Grade Coffee Machine](https://hackmd.io/tIHsVhd3Tmq2hWslugL5Bw?view)
  * [Hyper Text Coffee Pot Control over CoAP](https://hackmd.io/PPkqOpHmS1udf1mgy0h05A?view)

# Implementations

RIOT implementation of CoRAL: https://github.com/leandrolanzieri/RIOT/tree/pr/sys-coral

Python implementation of CoRAL: https://gitlab.com/chrysn/micrurus

IPSO to OneDM translator: https://github.com/EricssonResearch/ipso-odm

# Common resources & tools

For more common resources and tools from last hackathon, see the [IETF 104 hackathon page](https://github.com/t2trg/wishi/wiki/IETF-104-Hackathon#common-resources). 

# Background materials

## CoRAL & hypermedia
* [CoRAL at T2TRG IETF 104](https://datatracker.ietf.org/meeting/104/materials/slides-104-t2trg-t2trg-ietf-104-slides-00)
* [CoRAL at T2TRG IETF 103](https://datatracker.ietf.org/meeting/103/materials/slides-103-t2trg-ietf-103-consolidated-slides-01) (see slide 52 ->)

* [draft for reference](https://tools.ietf.org/html/draft-hartke-t2trg-coral-09)
* [collection of CoRAL documents and other companion materials](https://github.com/ektrah/coral)

## Data model convergence

* [OneDM SDF](https://github.com/one-data-model/language/blob/master/sdf.md)

# Possible goals and started activities

## CoRAL

* Have newcommer documentation
* Exchange data between implementations of the latest draft
  * There is an example coffee machine client application now at <https://gitlab.com/chrysn/micrurus/blob/master/contrib/coffee-mug.py>; it has successfully acted on CoRAL forms provided by a server. The code is a terrible layering violation in itself -- but that's part of figuring out where those layers actually run.
  * There's [nice incomprehensible graphs](https://github.com/t2trg/wishi/blob/master/examples/coffeemachine.pdf) to it