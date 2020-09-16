XML schema may include constraints on the elements in the document to ensure that they have unique keys. In particular:

* **Key Uniqueness** : That a given identifier is unique within the document

* **Referential integrity** : that a given reference to another element is satisfied, that is, the referenced element is declared elsewhere in the document.

## Use of integrity rules in NeTEx
Referential integrity constraints are added in the root document  (For NeTEx i file netexPublciation.xsd .



### Key constraints
A key constraint is specified such that: 
  * Most first class NeTEx entities ] are within their Class (e.g. [[LINE| Line]], [[SCHEDULED STOP POINT | ScheduledStopPoint]], 
  * Certain first class Entities are unique within the superclass (TO DO ADD LIST]
  * Child entities | VersionedChild ]] are  unique within their Class and order  
*  NeTEx uses a uniform VersionRef  mechanism to reference 