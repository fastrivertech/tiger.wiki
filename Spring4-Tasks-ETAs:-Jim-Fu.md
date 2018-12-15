## Story1: Persist and read Patient instance with flat attributes
  - **Requirement:** Implement REST API Create/Read Patient (FHIR Resource Patient) with all flat attributes (FHIR primitive data types)
    - Create a FHIR Patient instance in persist store (Splice Machine DB), patient instance with all the primitive (flat) attributes: active, gender, birthDate, deceased[x] {deceasedBoolean, deceasedDatetime}, multipleBirth[x] 
 {multipleBirthBoolean, multipleBirthInteger}, will be mapped to a row in database table: PATIENT
    - Schema SQL scripts already exists
    - Retrieve a FHIR Patient instance from persist store given the patient ID - Patient ID auto generated using sequence
    - REST framework uses jersey, web.xml and JAX-RS Application already exists
    - OR mapping uses eclipselink - persistence.xml already exists
    - FHIR resource parser currently uses HAPI parser, it is used to parse and validate the patient instance received from a POST request body in the form of json, the derived HAPI Patient object is mapped to FRT Patient(JPA annotated entity), and persisted into underlying persist store. 
  - **Test Cases:**
    - Only need to unit test the mapping logic that involves flat attributes conversion from HAPI to FRT and vice versa since the REST service layer and persistence service are already there and assume they are tested and stable.
    - Test Case 1: Read a FHIR Patient resource in json format, invoke the mapper and check the result - only need to verify the flat attributes for this story.

## Story2: Persist and read Patient with attribute - identifier (FHIR type Identifier[])
  - **Requirement:** Implement REST API Create/Read Patient (FHIR Resource Patient) with all flat attributes (FHIR primitive data types)
    - Create a FHIR Patient instance in persist store (Splice Machine DB), patient instance with all the primitive (flat) attributes: active, gender, birthDate, deceased[x] {deceasedBoolean, deceasedDatetime}, multipleBirth[x] 
 {multipleBirthBoolean, multipleBirthInteger}, will be mapped to a row in database table: PATIENT
    - Schema SQL scripts already exists
    - Retrieve a FHIR Patient instance from persist store given the patient ID - Patient ID auto generated using sequence
    - REST framework uses jersey, web.xml and JAX-RS Application already exists
    - OR mapping uses eclipselink - persistence.xml already exists
    - FHIR resource parser currently uses HAPI parser, it is used to parse and validate the patient instance received from a POST request body in the form of json, the derived HAPI Patient object is mapped to FRT Patient(JPA annotated entity), and persisted into underlying persist store. 
  - **Test Cases:**
    - Only need to unit test the mapping logic that involves flat attributes conversion from HAPI to FRT and vice versa since the REST service layer and persistence service are already there and assume they are tested and stable.
    - Test Case 1: Read a FHIR Patient resource in json format, invoke the mapper and check the result - only need to verify the flat attributes for this story.

  - Coding
    - [X] Integrate with Toplink framework changes
    - [X] PatientIdentifierMapper & JPA Entity Classes
    - [X] Patient.Identifier FRT Clob <--> HAPI Type marshall & Unmarshall
    - [X] Schema Changes
  - Debugging
    - [X] Debug Patient with Identifier(s) POST/GET <b>[ETA: EOB 12/03/2018]</b>
    - Clob fields commented out due to Splice Machine Clob insert exception.
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/04/2018]</b>  

## Story5: Persist and read Patient with attribute - address (FHIR type Address[]) 
  - Coding <b>[ETA: EOB 12/05/2018]</b>
    - [X] PatientAddressMapper & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read Patient /w Address <b>[ETA: EOB 12/06/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/07/2018]</b>  
## Story6: Persist and read patient with attribute - maritalStatus (FHIR type CodeableConcept)
  - Coding <b>[ETA: EOB 12/10/2018]</b>
    - [X] Mapper for CodeableConcept & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read PT /w CodeableConcept component <b>[ETA: EOB 12/11/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/11/2018]</b>  
## Story11: Persist and read patient with attribute - managingOrganization (FHIR type Reference(Organization))
  - Coding <b>[ETA: EOB 12/12/1018]</b>
    - [X] Mapper for Reference & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read PT /w Reference component <b>[ETA: EOB 12/13/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/13/2018]</b>  
