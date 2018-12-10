* Story1: Persist and read flat attributes → Owner: Jim Fu (done)
* Story2: Persist and read patient_identifier → Owner: Jim Fu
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
* Story5: Persist and read patient_address → Jim Fu
  - Coding <b>[ETA: EOB 12/05/2018]</b>
    - [X] PatientAddressMapper & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [X] Create/Read Patient /w Address <b>[ETA: EOB 12/06/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/07/2018]</b>  
* Story6: Persist and read patient_codeableconcept → Jim Fu
  - Coding <b>[ETA: EOB 12/10/2018]</b>
    - [X] Mapper for CodeableConcept & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [ ] Create/Read PT /w CodeableConcept component <b>[ETA: EOB 12/11/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/11/2018]</b>  
* Story11: Persist and read patient_reference → Jim Fu
  - Coding <b>[ETA: EOB 12/12/1018]</b>
    - [X] Mapper for Reference & JPA Entity Classes
    - [X] Integration with framework
  - Debugging
    - [ ] Create/Read PT /w Reference component <b>[ETA: EOB 12/13/2018]</b>
  - Test Cases
    - [ ] Junit Tests <b>[ETA: EOB 12/13/2018]</b>  
