Scratchpad for information and pointers for "link" information for data models, in particular for SDF

## Types of links

Links are a general concept that can be useful in SDF specifications
in many ways.

1. Links can be used at the SDF specification level to make the model
   more concise or to provide additional information.

   * A [unit][] specification is a rather specific kind of specification-level
     link.

     * We actually have also talked about a unit data type, this would be related, but clearly different.

   * [sdfRef][] uses a link for referencing an existing SDF definition
     in another place, enabling re-use (with potential extension) of
     that definition.

   * sdfRefFrom has been proposed to record similarities between SDF definitions 

[unit]: https://www.ietf.org/archive/id/draft-ietf-asdf-sdf-12.html#section-4.7-5.1.1

[sdfRef]: https://www.ietf.org/archive/id/draft-ietf-asdf-sdf-12.html#name-sdfref

2. Links can be data in the information model, used as input or
   output of specific interactions.  We still need to find out what
   kind of type information we want to specify for these link data.

   * "link data type" (or property), can contain values that can be interpreted as a link to e.g., other SDF / ecosystem model definitions, other resources (i.e., any URL), named items (e.g., URNs), etc.
   * A proposal for an sdfType "link" is at <https://www.ietf.org/archive/id/draft-bormann-asdf-sdftype-link-00.html>


* [sdfRelation](https://www.ietf.org/archive/id/draft-laari-asdf-relations-00.html)
appears to define a link data type, but then also claims it adds "ability to describe additional information on how different definitions relate to each other."  This needs to be clarified.

## LwM2M models and link resources

* [LwM2M CoRE Link and Object Link data types](https://www.openmobilealliance.org/release/LightweightM2M/V1_2-20201110-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_2-20201110-A.html#11-0-Appendix-C-Data-Types-Normative)

There are two types of link data types in LwM2M: CoRE links (RFC6690) and Object Links. CoRE link “is used to refer to Resources on a LWM2M Client and their attributes” and Object Link “is used to refer to an Instance of a given Object” (essentially a pair of Object and Object Instance IDs).

## OCF links

More like LwM2M CoRE links.

## DTDL Relationships

https://github.com/Azure/opendigitaltwins-dtdl/blob/master/DTDL/v2/DTDL.v2.md#relationship

## Thing models

Have a very flexible way to add specification level links.



## To do

1. How do specific ecosystems use or define links?

## Related resources

* https://github.com/t2trg/wishi/wiki/NOTE:-Relation-information-for-data-models

* https://github.com/mjkoster/ODM-Examples/blob/master/sdfRelation/Application%20examples%20for%20SDF%20links%20and%20relations.pdf



# Archive

This section contains information from earlier discussions that have concluded but information is kept here for future reference.

## Options for SDF "link data type"

(archived 3.4.2023)

The "link data type" links could be modeled in various different ways in SDF. More exploration is needed to determine best option.

Possibilities include:


### 1. Adding to the json-schema.org inspired type system, e.g.:

#### sdfFormat

New "sdfFormat" keyword with a value "link" (or more specific, like "core-link" and "obj-link") to indicate that a string value has certain format and semantics (similar to [JSO "format" keyword](https://json-schema.org/understanding-json-schema/reference/string.html#format) but with SDF specific values). Open question: should we support formats from namespaces, like "oma:objLink", or should those all be registered instead?

  ``` json
  {
   "sdfProperty": {
    "LinkToResource": {
     "type": "string",
     "sdfFormat": "core-link"
    } 
   }
  }
  ```

#### sdfType link

Adding new sdfType "link" (and/or "core-link" and "object-link"). Same registry / namespace considerations apply as for sdfFormat.


  ``` json
  {
   "sdfProperty": {
    "LinkToResource": {
     "type": "string",
     "sdfType": "core-link"
    } 
   }
  }
  ```

  These are essentially two syntactic ways to describe the same information.
  Whatever is chosen, sdfFormat and sdfType could include a registry for more detailed link types for ecosystems. For OMA models, we need a way to tell apart CoRE Links and Object Links for OMA models. The former may be a generic type but Object Link is likely an ecosystem specific representation (which should concern us at the information model level only in terms of limitations to what kinds of links can be represented).

#### Object type with sdfType link

`type` could be `object` allowing breaking down the link structure to separate components. CoRE target attributes registry could be used for reserved words (target attributes, etc.) like `href`, `rel`, etc. Gives also semantics for names. Could also use JSO to constrain parts, like rel (using enum?).

  ``` json
  {
   "sdfProperty": {
    "LinkToResource": {
     "type": "object",
     "sdfType": "core-link"
    } 
   }
  }
  ```

This enables to use common format for various serializations. For example 
``` json
{
 "href" : "coaps://dev.example.com/sensor", 
 "if" : "temp"
}
```

instead of ecosystem specific (in this case CoRE link format) `<coaps://dev.example.com/sensor>;if=temp`

#### Other considerations

   Note that in an sdfAction, a link is returned as a Location.
   There is currently no way to become more specific about the type of that link.
   Specifying an `sdfObject` for that resource is one way to provide information of this kind.
   This is useful or link data in general.

### 2. Extending sdfRelation to emulate "link data type"

  ``` json
  {
   "sdfRelation": {
    "LinkToResource": {
     "somethingspecialhere" : true
    } 
   }
  }
  ```

  As sdfRelation is not fully defined at this point, this is harder to relate to the SDF type system.