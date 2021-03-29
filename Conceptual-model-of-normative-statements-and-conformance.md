# Conceptual model
The draft conceptual model is developed as an improvement and extension of the conceptual model in Annex B of ISO/DIS 19105 (2021). 

## Model
![Conceptual model of normative statements and conformance](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/Modified%20conceptual%20model%20with%20normative%20statements.png)

## Changes/improvements from the ISO 19105 model:
* Added navigability on associations
* Added multiplicities on associations
* Added role names on association ends
* Moved role names that were placed on the wrong association end
* Changed role names that were not NCNames

## Changes to the model since the first draft:
[See issue #2](https://github.com/ISO-TC211/AutomatedDocumentation/issues/2)

# Implementation
Note: The model is a conceptual model that may be implemented in several technologies.

## UML Profile
Implementation as a UML Profile has the advantage that conformance and normative statements can be modelled and maintained together with the main model for the specification. 
![UML Profile for normative statements and conformance](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/ISOTC%20211%20Conformance%20and%20testing%20Profile.png)

### Example specification based on the UML Profile
![Example specifiaction](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/Example%20specification.png)

![Example Conformance test](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/ExampleConformance.png)

## XML
An implementation in XML Schema can easily be derived from the conceptual model and may be used for implementation in XML files.

## OWL
An implementation as OWL Ontology can easily be derived from the conceptual model and may be used for implementation in RDF files.

