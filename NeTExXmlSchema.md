# NeTEx XML Schema 
NeTEx is provided as a [W3C XML schema](https://www.w3.org/standards/xml/schema), defined with .xsd files. The schema can be used both to validate NeTEx conformant XML documents and to automatically build bindings to [[software tools that use NeTEx data. |NeTExSoftware]]. 

* The NeTex schema is modularised into small W3C .xsd files, each corresponding to a package in the NeTEx UML design Model.
* The  [[Directory Structure|NeTExDirectoryStructure]] uses folders to organise the packages according  to the design model parts.
* If you wish to browse or edit the NeTEAx Schema we recommend the use of a fully featured [[XML editor|XmlEditors]] that can integrate the separate subfiles into a visualisation. 
 
A NeTEx conformant  XML document must [[contain a reference to the schema root .xsd file | ReferencingNeTExSchema]] (usually __netex_publication.xsd__).
