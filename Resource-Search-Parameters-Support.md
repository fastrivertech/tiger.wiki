# Overview

Searching for resources is fundamental to the mechanics of FHIR standards. Search operations traverse through an existing set of resources filtering by parameters supplied to the search operation, the core of the search is based on a set of search parameters that a resource consumer can leverage to acquire the exact information about the resources interested, FHIR provides a full list of search parameters as part of the standard each version, here is the search parameters list for FHIR V4.0: Defined Search Parameters (https://www.hl7.org/fhir/searchparameter-registry.html). 

# Highlights

FRT Resource Search Service (FRSS) provides key functionalities such that resource manipulation and search operations be performed in a manner that is FHIR compliance and efficient.

FRSS Core Functionalities:

1. Map of FHIR Search Expression to SQL Search Expression
2. Query Expression Injection to ORM EntityManager
3. Map of FRT Resources and HAPI Resources
4. Map of FRT Resource and FRT FHIR Schema Tables
5. FHIR Resource & Message Validation
6. FHIR Search Parameters Dictionary

# Implementation Considerations

1. Use FHIR artifacts such as xml schema, json schema, descriptors in xml / json etc. (usually tagged with a specific FHIR version, e.g. FHIR v3.2.0, FHIR v4.0.0) to make the service engine FHIR aware, and desirably can adapt to version evolution quickly – with a little or even no code changes.
2. Use open format and technologies to avoid reinventing wheels and reduce coding efforts
3. Provide alternative meta data loading strategies, e.g. lazy loading resource specific meta data to reduce run time memory foot print 
4. Write generic code that fits maximum use cases

# Architecture Outline

## System Composition:

* FHIR Artifacts (Meta Data) Required: search_parameters.json / search_parameters.xml / fhir.schema.json.zip
  * Packaged as java resource
  * Support multiple FHIR versions
* ResourceDictionary: 
  * Registry of FRT / HAPI mappers – lookup FRT vs HAPI POJO mappers
  * Dictionary of FHIR Search Parameters – JSON load from search_parameters.json
    * Provide info that is essential for search parameter validation and search expression generation
  * Dictionary of FHIR Resource Structure Definition (xsd, or json descriptors)
    * Provide info that is essential for grammar guided resource POJO ↔ JSON marshal/unmarshal
* ResourceDictionaryBuilder
  * Load FHIR Artifacts resource structure schema & search parameters definition in their original form, build the corresponding registries in ResourceDictionary for fast lookup
* SearchAndMapExpressionGenerator
  * Based on meta data (provisioned through ResourceDictionary), validate search parameters
  * Based on meta data (provisioned through ResourceDictionary), generate logical expression to be consumed by SearchAndMapExpressionCustomizer for ORM layer SQL select criteria injection
* SearchAndMapExpressionCustomizer (ORM eclipselink specific)
  * Invoke SearchAndMapExpressionGenerator to generate search (or entity map) expression concerning the current resource (e.g. Patient), inject the expression as ORM layer SQL select criteria
* ORM: ECLIPSELINK @Customizer – Provide Search & Map Expression Injection
  * Annotate FRT Resource e.g. Patient, Practitioner, Claim, Organization with @Customizer(SearchAndMapExpressionCustomizer.class)
  * Hook up each resource with SearchAndMapExpressionCustomizer by annotating its JPA POJO with @Customizer(SearchAndMapExpressionCustomizer.class)

## Diagram:
see original size (larger) click and choose to view in new tab
![System Diagram for FRT Search Parameters Support](images/FRT_SEARCH_SUPPORT_DIAGRAM.jpg)
## Sequence Diagram:
see original size (larger) click and choose to view in new tab
![Sequence Diagram for FRT Search Parameters Support](images/Search_Param_Support_Diagram.jpg)
