The part of extraction where we focus on serialization and data model "normalization" issues.

* Extracting information from various serializations
* Lexical and structural extraction
* In general case have separate extraction and translation

## Basic constraints and considerations

A huge number of very constraint IoT devices are expected to be coming to the market. They are very constraint in terms of the MTU (sometimes as small as 10b per message) and energy efficiency (which is directly linked to the size of the payloads that need to be sent) as they are expected to be running many years without the need for external energy. For those devices JSON and even CBOR formats might be too wasteful in terms of payload size. The reality of the ecosystem is that currently a great number of applications use proprietary binary formats for exchanging information. A significant problem exists if those systems are to be interacting in a purely M2M fashion. While there are a number of possibilities to resolve those, due to the constraints it seems mandatory to have a way to extract and encode information from/to the binary payload and be able to annotate it with semantic metadata.

While binary formats can be rather complicated to parse and sometimes even context dependent (some entity needs to keep context in order to parse a message), for most cases a simple description format is sufficient.

A good solution should not be bounded to the output format. It should be a data modeling language like YANG that simply describes the structure of the obtained data and that allows different serialization formats afterwards.  