## Story1: Persist and read Patient instance with flat attributes
  - **Requirement:** Implement REST API Create/Read Patient (FHIR Resource Patient) with all flat attributes (FHIR primitive data types)
    - Create a FHIR Patient instance in persist store (Splice Machine DB), patient instance with all the primitive (flat) attributes: active, gender, birthDate, deceased[x] {deceasedBoolean, deceasedDatetime}, multipleBirth[x] 
 {multipleBirthBoolean, multipleBirthInteger}, will be mapped to a row in database table: PATIENT, patient id is auto generated from sequence PATIENT_SEQ
    - Schema SQL scripts already exists
    - Retrieve a FHIR Patient instance from persist store given the patient ID
    - REST framework uses jersey, web.xml and JAX-RS Application already exists
    - OR mapping uses eclipselink - persistence.xml already exists
    - FHIR resource parser currently uses HAPI parser, it is used to parse and validate the patient instance received from a POST request body in the form of json, the derived HAPI Patient object is mapped to FRT Patient(JPA annotated entity), and persisted into underlying persist store. 
  - **Test Cases:**
    - Only need to unit test the mapping logic that involves flat attributes conversion from HAPI to FRT and vice versa since the REST service layer and persistence service are already there and assume they are tested and stable.
    - Test Case 1: Read a FHIR Patient resource in json format, invoke the mapper and check the result - only need to verify the flat attributes for this story.

## Story2: Persist and read Patient with attribute - identifier (FHIR type Identifier[])
  - **Requirement:** Implement Create/Read Patient (FHIR Resource Patient) with attribute: identifier: Identifier[]
    - Create Patient with attribute: identifier, contains 0..* FHIR Identifier instances, one patient can have 0 to many Identifier, identifier instances mapped to a separate table: PATIENT_IDENTIFIER (JPA join column = patient_id), PATIENT_IDENTIFIER primary key = identifier_id, auto generated, the sequence: PATIENT_IDENTIFIER_SEQ.
    - Retrieve a FHIR Patient instance with attribute: identifier from persist store given the patient ID
    - Implement PatientIdentifierMapper which carries out FRT PatientIdentifier to HAPI Identifier mapping and vice versa.
    - Provide JPA annotated entity POJO: PatientIdentifier.
  - **Test Cases:**
    - Unit test the mapping logic that maps HAPI Identifier to FRT PatientIdentifier and vice versa.
    - Test Case 1: Read a FHIR Patient (with no identifier attribute) resource in json format, invoke the mapper and check the result - verify the identifier attribute is correctly mapped.
    - Test Case 2: Read a FHIR Patient (with identifier attribute where 1 or 2 identifier instances present) resource in json format, invoke the mapper and check the result - verify the identifier attribute is correctly mapped.
  - **Open Issues:**
    - Saving JPA Entity with Clob attribute through Splice Machine JDBC throw error: EOFException. opened ticket with SP support.
    - Work around : configure eclipselink to Derby DB (for dev use until SP provide a fix)

  - Coding
    - [X] Integrate with Toplink framework changes
    - [X] PatientIdentifierMapper & JPA Entity Classes
    - [X] Patient.Identifier FRT Clob <--> HAPI Type marshall & Unmarshall
    - [X] Schema Changes
  - Debugging
    - [X] Debug Patient with Identifier(s) POST/GET <b>[ETA: EOB 12/03/2018]</b>
    - Clob fields commented out due to Splice Machine Clob insert exception.
  - Test Cases
    - [X] Junit Tests <b>[ETA: EOB 12/04/2018]</b>  

## Story5: Persist and read Patient with attribute - address (FHIR type Address[]) 
  - **Requirement:** Implement Create/Read Patient (FHIR Resource Patient) with attribute: address: Address[]
    - Create Patient with attribute: address, contains 0..* FHIR Address instances, one patient can have 0 to many Address, address mapped to a separate table: PATIENT_ADDRESS (JPA join column = patient_id), PATIENT_ADDRESS primary key = address_id, auto generated, the sequence: PATIENT_ADDRESS_SEQ.
    - Retrieve a FHIR Patient instance with attribute: address from persist store given the patient ID
    - Implement PatientAddressMapper which carries out FRT PatientAddress to HAPI Address mapping and vice versa.
    - Provide JPA annotated entity POJO: PatientAddress.
  - **Test Cases:**
    - Unit test the mapping logic that maps HAPI Address to FRT PatientAddress and vice versa.
    - Test Case 1: Read a FHIR Patient (with no address attribute) resource in json format, invoke the mapper and check the result - verify the identifier attribute is correctly mapped.
    - Test Case 2: Read a FHIR Patient (with address attribute where 1 or 2 address instances present) resource in json format, invoke the mapper and check the result - verify the address attribute is correctly mapped.

  - Coding <b>[ETA: EOB 12/05/2018]</b>
    - [X] PatientAddressMapper & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read Patient /w Address <b>[ETA: EOB 12/06/2018]</b>
  - Test Cases
    - [X] Junit Tests <b>[ETA: EOB 12/07/2018]</b>  
## Story6: Persist and read patient with attribute - maritalStatus (FHIR type CodeableConcept)
  - **Requirement:** Implement Create/Read Patient (FHIR Resource Patient) with attribute: maritalStatus 
    - Create Patient with attribute: maritalStatus, one patient can have 0 to 1 maritalStatus, maritalStatus value mapped to a separate table: PATIENT_CODEABLECONCEPT (JPA join column = patient_id), PATIENT_CODEABLECONCEPT primary key = codeableconcept_id, auto generated, the sequence: PATIENT_CODEABLECONCEPT_SEQ.
    - Retrieve a FHIR Patient instance with 'maritalStatus' from persist store given the patient ID
    - Implement PatientCodeableConceptMapper which carries out FRT PatientCodeableConcept to HAPI CodeableConcept mapping and vice versa.
    - Provide JPA annotated entity POJO: PatientCodeableConcept.

  - **Test Cases:**
    - Unit test the mapping logic that maps HAPI CodeableConcept to FRT PatientCodeableConcept and vice versa.
    - Test Case 1: Read a FHIR Patient (with no 'maritalStatus') resource in json format, invoke the mapper and check the result - verify the maritalStatus is correctly mapped.
    - Test Case 2: Read a FHIR Patient (with maritalStatus present) resource in json format, invoke the mapper and check the result - verify the maritalStatus is correctly mapped.

  - Coding <b>[ETA: EOB 12/10/2018]</b>
    - [X] Mapper for CodeableConcept & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read PT /w CodeableConcept component <b>[ETA: EOB 12/11/2018]</b>
  - Test Cases
    - [X] Junit Tests <b>[ETA: EOB 12/11/2018]</b>  
## Story11: Persist and read patient with attribute - managingOrganization (FHIR type Reference(Organization))
  - **Requirement:** Implement Create/Read Patient (FHIR Resource Patient) with attribute: managingOrganization
    - Create Patient with attribute: managingOrganization, one patient can have 0 to 1 managingOrganization, managingOrganization value mapped to a separate table: PATIENT_REFERENCE (JPA join column = patient_id), PATIENT_REFERENCE primary key = reference_id, auto generated, the sequence: PATIENT_REFERENCE_SEQ.
    - Retrieve a FHIR Patient instance with 'managingOrganization' from persist store given the patient ID
    - Implement PatientReferenceMapper which carries out FRT PatientReference to HAPI Reference mapping and vice versa.
    - Provide JPA annotated entity POJO: PatientReference.

  - **Test Cases:**
    - Unit test the mapping logic that maps HAPI Reference to FRT PatientReference and vice versa.
    - Test Case 1: Read a FHIR Patient (with no 'managingOrganization') resource in json format, invoke the mapper and check the result - verify 'managingOrganization' is correctly mapped.
    - Test Case 2: Read a FHIR Patient (with managingOrganization present) resource in json format, invoke the mapper and check the result - verify the managingOrganization is correctly mapped.
  - Coding <b>[ETA: EOB 12/12/1018]</b>
    - [X] Mapper for Reference & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read PT /w Reference component <b>[ETA: EOB 12/13/2018]</b>
  - Test Cases
    - [X] Junit Tests <b>[ETA: EOB 12/13/2018]</b>  

One Junit Test added which covers all newly added mappers for FHIR composite types in resource Patient.