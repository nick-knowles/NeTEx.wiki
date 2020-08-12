An ecology of tools that use NeTEx XML  is being developed,  with both both  open source and commercial products 

[THIS NEEDs EXPANDING - there is a lot out there!]

 * [Entur](https://en-tur.no/)   has developed a set of open source tools available on GitHub (https://github.com/entur) that manage and use public transport data for all modes for all of Norwa, including journey planning applications.

***

## Data editors 
### Open source
 * [Choutte](http://www.chouette.mobi/en) An open source Stop and Timetable data management package.
###  Commercial
  Most leading European Software providers   (MDV, HaCon, Trapeze, Hogia, Init, PTV, Itoworld, etc) are adding a capability to produce  NeTEx Files in order to support the EC ITS directive for [[National Access Points| NationalAccessPoint]].
 * [Mentz Diva](https://www.mentz.net/en/solutions/efa/data-integration/#funktionen_tab2)
 * [Trapeze](https://trapezegroup.co.uk/passenger-information/)
 * [Hogia](https://www.hogia.com/solutions/public-transport/cost-control)

***

## Validators - A validator checks teh contents of a documet are well formed, complete and coherent.
### General
 * Any normal XML validator  (e.g. Xerxes) can be used to validate a NeTEx document against the NeTEx Schema. This will check data types, tags and tag order,  and referential integrity.
### Specific
 * Additional validators can apply  more specific semantic rules on the use of content.
[ADD HERE]

***

## Bindings - A Binding provides a ready made interface for a specific programming language
  * ENtur Java Bindings](https://github.com/entur/netex-java-model) 
  * [ADD MORE - C#]

***

## Profiles - A profile specifies how NeTEx should be used for a specific purpose with a specific data set.
A number of National profiles have been defined for Eropean countries
  * ch [Swiss profile](https://transportdatamanagement.ch/en/standards/)
  * de [German Profile](https://www.vdv.de/oepnv-datenmodell.en.aspx)
     * [VDV462] (https://www.vdv.de/vdv-462-netex-recommendation-v00-22-english.pdfx)
  * dk [Denmark: Nordic Profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile) 
  * fi [Finland: Nordic Profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile) 
  * fr [FrenchProfile](http://www.normes-donnees-tc.org/format-dechange/donnees-theoriques/netex/
     * [Common Profile specification](http://www.normes-donnees-tc.org/wp-content/uploads/2019/11/NF_Profil-NeTEx-%C3%A9l%C3%A9ments-communsF-v2.1.pdff)
     * [Stop Profile specification](http://www.normes-donnees-tc.org/wp-content/uploads/2014/05/NF_Profil_NeTEx_pour_les_arrets-_F-_-_v2.pdf)
     * [Network Profile specification](http://www.normes-donnees-tc.org/wp-content/uploads/2019/11/NF_Profil-NeTEx-pour-les-R%C3%A9seauxF-v2.1.pdf)
     * [Timetable Profile specification](http://www.normes-donnees-tc.org/wp-content/uploads/2019/11/NF_Profil-NeTEx-pour-les-HorairesF-v2.1.pdf)
  * ie [Irish Profile](http://netex.ie/)
     * [Profile Elements](http://netex.uk/netexie/doc/EIRE_NP/NTA-NeTEx-1-Spec-2020.08.12-v0.22.pdf)
     * [Profile Data Mappings](http://netex.uk/netexie/doc/EIRE_NP/NTA-NeTEx-2-Mappings-2020.08.06-v0.22.pdf)
  * nl [Netherlands profile](https://bison.dova.nu/standaarden/nederlands-netex-profiel)
     * [Profile specification](https://bison.dova.nu/sites/default/files/tmi9_netex_nl_profiel_v9.1.0.1_release.pdf)
     * [Bison Fares](https://bison.dova.nu/sites/default/files/bison_prijzen_producten_en_tarieven_v8.1.3.0_release.pdf)
  * no [Norway: Nordic Profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile) 
  * se [Sweden: Nordic Profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile) 
  * uk [UK Profile (FareExchange](http://netex.uk/farexchange/)
     * [Introduction](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-1-Fares-Intro-2019.06.17-v0.09.pdf)
     * [Stops and Timetables](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-2-Base_Spec-2019.06.30-v0.14.pdf)
     * [Fares](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-3-Fares_Spec-2019.06.17-v0.17.pdf)
***
## Converters: a Converter translates data from one format top another
### Open Source
  * [Hastus to NeTEx conversion ](https://github.com/skinkie/hastus)
  * GTFS to NeTEx converter  [ADD Here ]
### Commercial  

***
## Analysis - tools to process
   [TO ADD]
