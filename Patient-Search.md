This page describes the incremental support scope of patient search.<br>

Sprint3 supports the following patient search parameters:<br>
&emsp;&emsp;&emsp;&emsp;Patient.id<br>
&emsp;&emsp;&emsp;&emsp;Patient.identifier<br>
&emsp;&emsp;&emsp;&emsp;Patient.active<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.city<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.country<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.postalCode<br>
&emsp;&emsp;&emsp;&emsp;Patient.address.state<br>
&emsp;&emsp;&emsp;&emsp;Patient.birthDate<br>
&emsp;&emsp;&emsp;&emsp;Patient.name.family<br>
&emsp;&emsp;&emsp;&emsp;Patient.name.given<br>
&emsp;&emsp;&emsp;&emsp;Patient.gender<br>
&emsp;&emsp;&emsp;&emsp;Patient.telecom.value<br>

* id<br> (done)
  GET [base]/Patient/id<br>
* _id<br>
 GET [base]/Patient?_id=1234<br>
* identifier<br>
  GET [base]/Patient?identifier=[base]/patient|2345<br>
* prefix<br>
* modifier<br>
* string<br>




