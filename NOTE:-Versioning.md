Collecting learnings from versioning (data models)

Slides from WISHI calls:
* https://github.com/t2trg/wishi/blob/master/slides/2019-11-07-versions.pdf
* https://github.com/t2trg/wishi/blob/master/slides/2020-02-20-versions-numbers.pdf
* https://github.com/t2trg/wishi/blob/master/slides/2019-12-17%20Data%20Model%20Evolution%20and%20Versioning.pdf

## Reasons for versioning

There different reasons that may bring the need to version data models:

- Evolution of the needs for the models. For example, a new feature is needed for an existing model.
- Errors in the original published models. These can be of different category: from simple typos in descriptions to features that are not good design / efficient (e.g., using string format for numeric values when a numeric type exists), to broken models (e.g., two qualities give conflicting information)
- Need to merge models from different sources