Scratchpad for information and pointers for "link" information for data models, in particular for SDF

## Types of links

There are different kind of information elements that can be called "links". 

* [sdfRef](https://www.ietf.org/archive/id/draft-ietf-asdf-sdf-12.html#name-sdfref) is a link for extending / re-using SDF definitions
* [sdfRelation](https://www.ietf.org/archive/id/draft-laari-asdf-relations-00.html) adds "ability to describe additional information on how different definitions relate to each other."
* "link data type" (or property), currently not explicitly specified for SDF, can contain values that can be interpreted as a link to e.g., other SDF / ecosystem model definitions, other resources (i.e., any URL), named items (e.g., URNs), etc.

## LwM2M models and link resources

* [LwM2M CoRE Link and Object Link data types](https://www.openmobilealliance.org/release/LightweightM2M/V1_2-20201110-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_2-20201110-A.html#11-0-Appendix-C-Data-Types-Normative)

There are two types of link data types in LwM2M: CoRE links (RFC6690) and Object Links. CoRE link “is used to refer to Resources on a LWM2M Client and their attributes” and Object Link “is used to refer to an Instance of a given Object” (essentially a pair of Object and Object Instance IDs).

## Options for SDF "link data type"

The "link data type" links could be modeled in various different ways in SDF. More exploration is needed to determine best option.

Possibilities include:

* New "sdfFormat" keyword with a value "link" (or more specific, like "coreLink" and "objLink") to indicate that a string value has certain format and semantics (similar to [JSO "format" keyword](https://json-schema.org/understanding-json-schema/reference/string.html#format) but with SDF specific values). Open question: should we support formats from namespaces, like "oma:objLink", or should those all be registered instead?

``` json
{
 "sdfProperty": {
  "LinkToResource": {
   "type": "string",
   "sdfFormat": "coreLink"
  } 
 }
}
```

* Adding new sdfType "link" (and/or "coreLink" and "objLink"). Same registry / namespace considerations apply as for sdfFormat.

``` json
{
 "sdfProperty": {
  "LinkToResource": {
   "type": "string",
   "sdfType": "link"
  } 
 }
}
```

* Extending sdfRelation to emulate "link data type"

``` json
{
 "sdfRelation": {
  "LinkToResource": {
   "somethingspecialhere" : true
  } 
 }
}
```

Both sdfFormat and sdfType could include a registry for more detailed link types for ecosystems. Also both need a way to tell apart CoRE Links and Object Links for OMA models. The former may be a generic type but Object Link is likely ecosystem specific.