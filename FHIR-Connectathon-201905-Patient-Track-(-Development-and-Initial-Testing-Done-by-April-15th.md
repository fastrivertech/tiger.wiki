Patient Track 201901: http://wiki.hl7.org/index.php?title=201901_Patient_Track<br>

<b>Pre-Requisites</b>
1)  Code Refactoring (done partially)
2)  FHIR R4 (3 days)
3)  Recommended testing server: http://wiki.hl7.org/index.php?title=Publicly_Available_FHIR_Servers_for_testing
4)  JSON format only
5)  FHIR server SHALL support the capabilities interaction: http://build.fhir.org/http.html#capabilities (4 days)
6)  FHIR server SHALL support Bundle resource (done)
7)  FHIR server SHALL support the history of a resource (5 days: transaction table (done) + transaction manager)
8)  FHIR server SHALL support the versioning of a resource (level 2) (refer to 7)
9)  FHIR server SHALL support a soft deletion (2 days: resource extension)
10) SHALL use TestScript resources to test FHIR server: https://touchstone.aegis.net/touchstone (level 2) (5 days)
11) FHIR server SHALL support profile (?) (level 2)

<b>Level 1</b>
1) Register a new patient (2 days) <br> 
&emsp;&diams; Action: The patient resource logical Id is unique and can be assigned by either a client or the server.<br> 
&emsp;&diams; Bonus Point #1: The patient resource has an extension(s). => does not say whether a child object needs to be extended.  
2) Update a patient (3 days) <br> 
&emsp;&diams; Action: Retrieve the patient by its logical Id, then update it.<br>
&emsp;&diams; Bonus Point #1: Update a patient that has extensions, but leaving the extension untouched<br>  
&emsp;&diams; Bonus Point #2: Update a patient that has extensions, but updating the extension also  
3) Retrieve patient history (2 days) <br>
&emsp;&diams; Action: Search the history of a patient<br> 
&emsp;&diams; Bonus Point #1: The UI allows the user to display previous versions of the patient. => need to understand more    
4) Search for a patient on name (3 days) <br> 
&emsp;&diams; Action: Search for patients with a given name   
5) Delete a patient (1 day) <br> 
&emsp;&diams; Action: Delete the patient with a given logical id, failed to search for the patient by its id. 

<b>Level 2</b><br>
&emsp;<b>Pre-Requisites</b><br>
&emsp;1) Use a single TestScript to test FHIR server

1) Register/Create a patient<br>
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 201 (Created), (b) returned format matches sent format (?), (c) patient can be retrieved and HTTP status 200 (OK) is returned, (d) retrieved patient format matches sent format (?) and (e) conforms to base FHIR Patient profile => need to support profile?
2) Modify/Update a patient<br>
&emsp;&diams; Action: Update an existing patient on the FHIR server with a new birth date<br>
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 200 (OK), (b) HTTP Header Content-Type is returned with correct value, (c) updated patient can be retrieved and HTTP status 200 (OK) is returned, (d) retrieved patient conforms to base FHIR Patient profile => need to support profile?
3) Read a patient<br>
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 200 (OK), (b) HTTP Header Content-Type is returned with correct value, (c) retrieved patient conforms to base FHIR Patient profile => need to support profile?
4) Read patient history<br>
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 200 (OK), (b) HTTP Header Content-Type is returned with correct value, (c) returned resource type is Bundle, (d) the returned Bundle conforms to the base FHIR Bundle profile, (e) the Bundle type is history, (f) the Bundle contains at least 2 entries and (g) the Bundle total value matches the number of entries
5) Read patient version<br>
&emsp;&diams; Criteria: Pass all assertions and validations for both versions of the patient which include (a) HTTP status returned is 200 (OK), (b) HTTP Header Content-Type is returned with correct value, (c) returned resource conforms to base FHIR Patient profile => need to support profile?
6) Search patient with multiple criteria<br>
&emsp;&diams; Action: Search for patients by identifier, given and family name
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 200 (OK), (b) HTTP Header Content-Type is returned with correct value, (c) returned resource type is Bundle, (d) the returned Bundle conforms to the base FHIR Bundle profile, (e) the Bundle type is searchset, and (f) the Bundle total value matches the number of entries.
7) Delete/Remove a patient<br>
&emsp;&diams; Criteria: Pass all assertions and validations which include (a) HTTP status returned is 204 (No Content), (b) after attempting to read patient an HTTP status 410 (Gone) is returned, and (c) after attempting to search patient an HTTP status 200 (OK) is returned, the HTTP Content-Type is returned with the correct value, returned resource type is Bundle, and the returned Bundle contains no entries.
8) Non-versioning patient operation with a single TestScript execution<br>
&emsp;&diams; Action: Perform all of the test scenarios listed above on the FHIR server which include (1) create a patient, (2) update the patients birth date, (3) retrieve the current patient, (4) search for the patient by identifier, given and family name and (5) delete the patient
9) All patient operation with a single TestScript execution<br> 
&emsp;&diams; Action: Perform all of the test scenarios listed above on the FHIR server which include (1) create a patient, (2) update the patients birth date, (3) retrieve the current patient, (4) retrieve the patient history, (5) retrieve each version of the patient, (6) search for the patient by identifier, given and family name and (7) delete the patient.


