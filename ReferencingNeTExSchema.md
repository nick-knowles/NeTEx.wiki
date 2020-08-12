An NeTEx XML document contains data marked up with XML tags that conform  with a given version of the NeTEx schema.

The schema to use to validate the document is given by the __xsi:schemaLocation__ attribute in the document header. 
For example , _publication.xsd_ in the following excerpt.


        <?xml version="1.0" encoding="UTF-8"?>
        <PublicationDelivery xmlns="http://www.netex.org.uk/netex" 
                             xmlns:gml="http://www.opengis.net/gml/3.2" 
                             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                             xmlns:siri="http://www.siri.org.uk/siri" version="1.0" 
                  xsi:schemaLocation="http://www.netex.org.uk/netex ../../../xsd/NeTEx_publication.xsd">  
	    <PublicationTimestamp>20209-12-17T09:30:46.0Z</PublicationTimestamp>
	    <ParticipantRef>SYS001</ParticipantRef>
	    <dataObjects>
		<CompositeFrame version="any" id="op:10000">
		     ::::: contents				
		</CompositeFrame>
	    </dataObjects>
        </PublicationDelivery>

## Schema locations
The schema location may be 
1. Relative to the documents location - as above.
2. An absolute reference (Eg _http://mystuff.eu/schemas_),
3. Mediated by an XML catalogue or other tool configuration mechanism to resolve schema references.
  