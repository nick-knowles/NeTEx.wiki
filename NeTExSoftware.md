An ecology of tools that use NeTEx XML  is being developed,  with both both  open source and commercial products 

[THIS NEEDs EXPANDING - there is a lot out there!]

 * [Entur](https://en-tur.no/)   has developed a set of open source tools available on GitHub (https://github.com/entur) that manage and use public transport data for all modes for all of Norway, including journey planning applications.

***

### Data editors & Data management tools : provide a means of creating, updating, storing and exchanging transport data.
#### Open source
 * [Choutte](http://www.chouette.mobi/en) An open source Stop and Timetable data management package. On [Github](https://github.com/afimb/chouette).
 * [Blicksem](https://plannerstack-docs.readthedocs.io/en/latest/bliksem/schedules/)
####  Commercial
  Most leading European Software providers of Public Transport data management software  (MDV,   Trapeze, Hogia, Init, PTV, Itoworld, etc) have already added or are adding a capability to produce  NeTEx Files in order to support the EC ITS directive for [[National Access Points| NationalAccessPoint]].

For example (in alphabetical order).
 * [Hogia](https://www.hogia.com/solutions/public-transport/cost-control) PT Data integration platform.
 * [Ito World](https://www.itoworld.com/ito-transit-hub/) PT Data integration platform.
 
 * [IVU pool](https://www.ivu.com/products-and-solutions/ivusuite/service-planning/ivupool.html)) used for the [German national NAP](https://www.ivu.com/news/news/article/delfi-successfully-migrates-to-ivucloud.html).
 * [Mentz Diva](https://www.mentz.net/en/solutions/efa/data-integration/#funktionen_tab2) PT Data integration platform.
 * [Trapeze](https://trapezegroup.co.uk/passenger-information/) PT Data integration platform.

***
### Validators - A validator checks the contents of a documet are well formed, complete and coherent.
#### General
 * Any normal XML validator  (e.g. Xerxes) can be used to validate a NeTEx document against the NeTEx Schema. This will check data types, tags and tag order,  and referential integrity.
 * All [[XML Editing tools |XmlEditors]] include a validator to check the content of documents against a schema.
#### Specific
 * Additional validators can apply  more specific semantic rules on the use of content.
[ADD HERE]
***
### Bindings - A Binding provides a ready made interface for a specific programming language
  * [ENtur Java Bindings](https://github.com/entur/netex-java-model) 
  * [ADD MORE - C#]  

***

###  Profiles  - A profile specifies how NeTEx should be used for a specific purpose with a specific data set.
  * [[National Profiles | NationalProfiles]]

***
### Converters: a Converter translates data from one format to  another.
#### Open Source
  * [Hastus to NeTEx conversion ](https://github.com/skinkie/hastus)
  * GTFS to NeTEx converter  [Choutte](https://github.com/afimb/chouette).
  * NeTEx to GTFS converter  [Choutte](https://github.com/afimb/chouette).
#### Commercial  

***
### Journey Planning Engines: Able to use NeTEx format data source as input
  * [OpenMove](https://www.openmove.com/technology/trip-planning/)
  * [OpenTripPlanner](http://docs.opentripplanner.org/en/latest/Deployments/)

***
#### Analysis - tools to process and analyse data.
   [TO ADD]
