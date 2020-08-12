It is generally highly desirable that new versions of software should be  "Backwards compatible", that is still work on old data artefacts such as XML documents created under a previous version.  NeTEx scheme  evolution strives to support compatibility with previous versions.

In the context of XML schema 

## The following changes break compatibility of XML documents
* Changing the order of existing tags.
* Changing the names of existing tags.
* Changing the values of existing enumerations.
* Deleting an existing tag.
* Deleting an existing attribute.
* Reducing the  cardinality of an existing element.
* Making an optional element mandatory.
* Making  the definitions of a data type stricter (for example that a name must begin with "'X').

## The following changes do not break compatibility of XML documents (but may require a new binding)
* Adding new tags or elements.
* Adding new enumeration values to an existing element.
* Changing comments on elements.
* Adding an XML Group to organise elements in the existing sequence.
* Increasing the  cardinality of an existing element.
* Making a mandatory element optional (unles this introduces ambiguity)
* Replacing a choice with an element whose substitution group covers all the choice elements. 

       

