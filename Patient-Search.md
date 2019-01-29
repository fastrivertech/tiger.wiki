This page describes the incremental support scope of patient search.<br>

### Sprint3 supports the following patient search parameters:<br>

&emsp;&emsp;&emsp;&emsp;Patient.id<br>
&emsp;&emsp;&emsp;&emsp;Patient.identifier<br>
&emsp;&emsp;&emsp;&emsp;Patient.active<br>
&emsp;&emsp;&emsp;&emsp;Patient.address<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.city<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.country<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.postalCode<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.state<br>
&emsp;&emsp;&emsp;&emsp;Patient.birthDate<br>
&emsp;&emsp;&emsp;&emsp;Patient.name<br>
&emsp;&emsp;&emsp;&emsp;Patient.name.family<br>
&emsp;&emsp;&emsp;&emsp;Patient.name.given<br>
&emsp;&emsp;&emsp;&emsp;Patient.gender<br>
&emsp;&emsp;&emsp;&emsp;Patient.telecom.value<br>
&emsp;&emsp;&emsp;&emsp;Patient.link TBD<br>

The search patterns are listed below:<br>
* id searh (done)<br>
  GET [base]/Patient/id<br>
  Retrieve patient with id = 'MBR20190101' (logical ID)<br>
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient/PARAM-TEST-0001<br>
* _id search (done)<br>
 GET [base]/Patient?_id=1234<br>
 **Example: Search for patient with ID = PARAM-TEST-0001**<br>
 GET http://localhost:8080/frt-fhir-rest/1.0/Patient?_id=PARAM-TEST-0001<br>
* identifier search (done)<br>
  GET [base]/Patient?identifier=[base]/patient|2345<br>

* Flat attribute search (done)<br>
  **Example: Search inactive patient whose birth date is not 1974-12-25**<br>
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient?active=false&birthdate=ne1974-12-25<br>
* Search the narrative of a resource<br>
  **Example: Search patients whose narrative (in parent Domain Resource) contains 'Chalmers'**<br>
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient?_text:contains=Chalmers<br>

* String search (done)<br>
 GET [base]/Patient?given=eve<br>
 GET [base]/Patient?given=Allison&gender=female<br> 
 GET [base]/Patient?given=Allison&city=irvine<br>
 GET [base]/Patient?family=smith&given=stevie,elisha<br>
 **Example: Search patient with "Chalmers" appear in its family, given, suffix, prefix, etc.**<br>
 GET http://localhost:8080/frt-fhir-rest/1.0/Patient?name=Chalmers<br>
 **Example: Search inactive patients in city Irvine District Orange State CA**<br>
 GET http://localhost:8080/frt-fhir-rest/1.0/Patient?active=false&address-city=Irvine&address-state=CA&address-district=Orange<br>

* prefix search (done)<br>
  GET [base]/Patient?birthDate=gt2010-10-01<br>
  only support gt<br>
  **Example: Search patients born before or on 2010-12-22.**<br>
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient?birthdate=le2010-12-22<br>
  **Example: Date range, search patients born between 2010-01-01 and 2013-01-01, and family name is exactly Chalmers003**<br> 
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient?birthdate=ge2010-01-01&birthdate=le2013-01-01&family:exact=Chalmers003<br>
* modifier search (done)<br>
  GET [base]/Patient?given:contains=eve<br>
  GET [base]/Patient?given:exact=Eve<br>
  onlye support contains or exact<br> 
  **Example: Find active patient(s) with Chalmers in its family name.**<br>
  GET http://localhost:8080/frt-fhir-rest/1.0/Patient?active=true&family:contains=Chalmers<br>

### Search support scope ###
* Support resource search parameters of primitive types: string, boolean, date, number (int, long, double, float, etc.)
* Support modifiers: EXACT/CONTAINS for string search
* Support comparator: GE, NE, LE, LT, GE, GT, EB (end before), SA (start after) for numeric quantities, and date as well, AP (aproximate) not supported
* Support resource search with predicates on complex type attributes e.g. Patient.name (FHIR type HumanName), Patient.address (FHIR type Address), Patient.identifier (FHIR type Identifier), Patient.telecom (ContactPoint), Patient.communication, Patient.contact.

Full search scope please refer to : https://www.hl7.org/fhir/search.html<br>

**Lower hanging features:**<br>
* _summary support
* _text, meta._Lastupdated (need to relax Resource.meta to VARCHAR)
* generally, in order to search into attributes of complex type, it requires that the corresponding database table columns be relaxed into VARCHAR type instead of CLOB type.


### References
* HAPI Test Server: http://fhirtest.uhn.ca/
* Epic Test Server: https://open.epic.com/Interface/FHIR




