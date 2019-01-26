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

* _id search (done)<br>
 GET [base]/Patient?_id=1234<br>

* identifier search (done)<br>
  GET [base]/Patient?identifier=[base]/patient|2345<br>

* string search (done)<br>
 GET [base]/Patient?given=eve<br>
 GET [base]/Patient?given=Allison&gender=female<br> 
 GET [base]/Patient?given=Allison&city=irvine<br>
 GET [base]/Patient?family=smith&given=stevie,elisha<br>

* prefix search (done)<br>
  GET [base]/Patient?birthDate=gt2010-10-01<br>
  only support gt<br>

* modifier search (done)<br>
  GET [base]/Patient?given:contains=eve<br>
  GET [base]/Patient?given:exact=Eve<br>
  onlye support contains or exact<br> 

### References
* HAPI Test Server: http://fhirtest.uhn.ca/
* Epic Test Server: https://open.epic.com/Interface/FHIR




