
### 1. EclipseLink SEQUENCE
EclipseLink creates a SEQUENCE table automatically for any database that supports. But that mechanism does not work with SP.   A user is responsible to create a SEQUENCE table and add a SEQ entry. 

A global SEQUENCE table for all sequences is the solution of EclipseLink, this is not an efficient solution for massive insertions, many locks and unlocks will be required. Even, EclipseLink provides a way to tune sequence connection pools. This is still not a good solution. We need a better solution.

### 2. JDBC insert row with Clob throws Exception
java.sql.SQLException: Splice Engine exception: unexpected exception
	at com.splicemachine.db.client.am.SQLExceptionFactory40.getSQLException(SQLExceptionFactory40.java:103)
	at com.splicemachine.db.client.am.SqlException.getSQLException(SqlException.java:368)
	at com.splicemachine.db.client.am.PreparedStatement.executeUpdate(PreparedStatement.java:413)
	at com.frt.fhir.parser.TestClob.insertRecordIntoTable(TestClob.java:51)
	at com.frt.fhir.parser.TestClob.main(TestClob.java:24)
Caused by: com.splicemachine.db.client.am.SqlException: Splice Engine exception: unexpected exception
	at com.splicemachine.db.client.am.Statement.completeExecute(Statement.java:1612)
	at com.splicemachine.db.client.net.NetStatementReply.parseEXCSQLSTTreply(NetStatementReply.java:324)
	at com.splicemachine.db.client.net.NetStatementReply.readExecute(NetStatementReply.java:73)
	at com.splicemachine.db.client.net.StatementReply.readExecute(StatementReply.java:59)
	at com.splicemachine.db.client.net.NetPreparedStatement.readExecute_(NetPreparedStatement.java:187)
	at com.splicemachine.db.client.am.PreparedStatement.readExecute(PreparedStatement.java:1871)
	at com.splicemachine.db.client.am.PreparedStatement.flowExecute(PreparedStatement.java:2166)
	at com.splicemachine.db.client.am.PreparedStatement.executeUpdateX(PreparedStatement.java:418)
	at com.splicemachine.db.client.am.PreparedStatement.executeUpdate(PreparedStatement.java:404)
	... 2 more
Splice Engine exception: unexpected exception
Caused by: com.splicemachine.db.client.am.SqlException: Java exception: ': java.io.EOFException'.
	... 11 more
**code snippet:**

`       Connection dbConnection = null;
	PreparedStatement preparedStatement = null;
	String insertTableSQL = "INSERT INTO TEST_CLOB"
				+ "(ID, PERIOD) VALUES"
				+ "(?,?)";
	try {
		dbConnection = getDBConnection();
		preparedStatement = dbConnection.prepareStatement(insertTableSQL);
		preparedStatement.setLong(1, 11);
		preparedStatement.setClob(2, SqlHelper.toClob("TEST OF CLOB INSERT...", dbConnection));
		preparedStatement.executeUpdate();
`
Same code works on MySQL, posted on Splice Machine forum.
<b>
** FYI: Submitted Request To Splice Machine:
Request Details
Request #3447 JDBC insert CLOB **
</b>

WORK AROUND: Before Splice Machine provide a patch for the issue, a work around would be using derby as JPA persist store for developing and testing code that involve Clob persistence.
ETA: Per Ken Lam, a patch will be available in 2 weeks time.

### 3. EclipseLink/JPA JoinColumn or JoinTable with Filter 
EclipseLink/JPA supports multiple JoinColumns but does not support filter or condition.

### 4. Map Hapi Resource to/from Jpa Entity 
Need to find an efficient and good way to map Hapi resource to jpa entity, e.g., hapi.patient to/from frt.patient. 

RESOLVED (TO BE MEASURED FOR PERFORMANCE):

In BaseMapper added below methods:

* public <T extends org.hl7.fhir.dstu3.model.Type> T parseComplexType(Class<T> type, String message)
* public <T extends org.hl7.fhir.dstu3.model.Type> List<T> parseComplexTypeArray(Class<T> type, String message) {

### 5. Returned Element Extension Format  Not Expected 
"_birthDate": {
"extension": [
  {
"url": "http://hl7.org/fhir/StructureDefinition/patient-birthTime",
**"valueString": "2017-05-09T17:11:00+01:00"**
**}**
],
},

### 6. HAPI parser does not deserialize contained resources, Need to investigate:
// HAPI bug? jp below missing DomainResource.contained
String jp = this.parser.encodeResourceToString(hapiPatient);

In the above code, hapiPatient.getContained() return a list of Resource, however, the string resulted from encodeResourceToString(...) does not have "contained" : [.....], not sure if it is a HAPI parser bug or it has to do with the patient resource instance (e.g. if no reference into those contained resources then they will be trimmed?). 

RESOLVED: It's a feature, orphan removal: when deserialize a HAPI POJO to json, if the containing resource does not reference a contained resource then the contained resource will not participate in the deserialization.

### 7. domain resource extension
Need to move patient extension to domain resource extension in logical level, in physical level still using PATIENT_EXTENSION instead of DOMAIN_ExTENSION

### 8. EclipseLink does not support joining on two primary keys for inheritance association
Instead,  use a foreign key of superclass for the primary key of subclass; 
Also, it needs a DTYPE(customizable) column in superclass table. DTYPE shall be removed.
SEQ Generator in the subclass will cause Resource insert does not accept NULL error.

### 9. Patient.generalPractitioners (Patient -> PatientReference OneToMany) and Patient.managingOrganization (Patient -> PatientReference OneToOne) when read Patient instance back, the values for generalPractitioners and managingOrganization mixed up (the default query into PATIENT_REFERENCE table does not include PATH field as a filter, hence the entity manager can not distinguish those records with PATH="Patient.generalPractitioner" vs those with PATH="Patient.managingOrganization").

RESOLVED: use eclipselink @Customizer at Patient entity, refer to com.frt.dr.model.base.PTCustomizer for detail.
BTW: Customizer might be used on PATIENT_EXTENSION for similar reason.


