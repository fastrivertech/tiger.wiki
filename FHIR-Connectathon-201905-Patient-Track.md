
Patient Track 201901: http://wiki.hl7.org/index.php?title=201901_Patient_Track<br>

Pre-Requisites
1) FHIR server SHALL support the capabilities interaction: http://build.fhir.org/http.html#capabilities
2) Recommended testing server: http://wiki.hl7.org/index.php?title=Publicly_Available_FHIR_Servers_for_testing

Level 1
1) Register a new patient. 
* Action: The patient resource logical Id is unique and can be assigned by either a client or the server. 
* Bonus Point #1: The patient resource has an extension(s). => does not say whether a child object needs to be extended.  
2) Update a patient
* Action: Retrieve the patient by its logical Id, then update it.
* Bonus Point #1: Update a patient that has extensions, but leaving the extension untouched  
* Bonus Point #2: Update a patient that has extensions, but updating the extension also  
3) Retrieve patient history
* Action: Search the history of a patient 
* Bonus Point #1: The UI allows the user to display previous versions of the patient. => need to understand more    
4) 

Level 2
