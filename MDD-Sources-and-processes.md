# General remarks
Much information can be stored and derived from Enterprise Architect. However, three matters are important:
* We should not put information into the UML model that can be easier maintained elsewhere or try to use UML outside of its purpose. EA is a UML tool, not a word-processing tool.
* There needs to be a balance between the effort put into automated documentation and the output achieved. If it gets too complex to derive some part of the documentation, it may not be worth doing it automatically. 
* Automatization that depends heavily on specific EA functionality or specific EA XMI files should be avoided as far as possible, in order to be interoperable.  

***

# Normative references
The clause on normative references contains a formatted list of standards that the document in question have a normative reference to. 
## Source and processing
* A list of normative references based on dependencies in the UML model can be exported from EA. As a script that summarizes per main standards package in the HM, as an EA report, or Metanorma could extract the information from the UML model. 
* Manual editing will be required in addition. Some standards have normative references that cannot be expressed in UML.

CityGML: Written manually

***

# Terms and definitions
The clause on terms and definitions contains a formatted list of terms that are relevant for the document in question. The terms can be defined in the official ISO/TC 211 Term repository (MLGT), in other sources, or defined by the document in question. 
## Source and processing
Could the list of existing terms relevant for a specific standard be generated automatically? Based on an analysis of the terms used in the document.
TMG/Ribose plan to implement a vocabulary service for Geolexica that may be used. 

CityGML: Written manually

***

# Conformance and abstract test suite
The clauses on conformance and abstract test suite contain tables and/or lists of conformance classes and tests for evaluation. There is a close relationship between conformance and normative statements. 

## Source and processing
Can requirements and conformance classes be maintained in, e.g., XML files based on a schema derived from ISO 19105 and the requirements model? 
Note: there are significant differences between the form of requirements and conformance classes from standard to standard. Not everything can be related to the UML model. 

CityGML: Generated from scripts. Ref https://github.com/ISO-TC211/AutomatedDocumentation/tree/master/Examples/CityGML#shell-scripts-and-templates

**TODO**:
* Knut - Study CityGML scripts. 

***

***
# Normative statements
Requirements, recommendations, permissions. Ref https://github.com/orgs/ISO-TC211/teams/adhoc-automated-documentation/discussions/5

Questions/discussions: 
* Model for the statements
* How to prepare the statements according to the model? Cannot expect everyone to know XML editing
* How to insert statements in the final document? Scripts as for CityGML? 


# Model documentation
The model documentation is the main outcome of the UML model, with two main parts:
* Summary tables
* Data dictionary

## Source and processing
The source is the UML model. 
The documentation can be exported as reports based on EA templates, or Metanorma can link into XMI files. 

CityGML: Exported with EA templates + copy-paste into the main document. Worked fine. Not direct links as illustrated for Metanorma in https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Documentation%20tools/20200820-iso-tc211-model-based-authoring.pdf?

* CityGML EA Template for summary tables: https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Examples/CityGML/Summary-Tables.xml
* CityGML EA Template for data dictionary: https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Examples/CityGML/CityGML-Data-Dictionary.xml

Other solutions: 
* ShapeChange (similar result as with EA Templates)
* Metanorma

**Questions**: 
* How to combine with written text? CityGML: Copy-paste.
* Order of packages and elements? CityGML: Came out alphabetically, manual editing. 

**TODO**:
* Ron - Study EA Templates and compare to Metanorma. 

***

# Supporting documentation
Not every aspect of a standard is fit for describing in UML. Some extra documentation will mostly be needed. Written in AsciiDoc, Word or other tools and combined with the derived model documentation.
See also opportunities in EA for linking to written text: https://github.com/orgs/ISO-TC211/teams/adhoc-automated-documentation/discussions/7/comments/2