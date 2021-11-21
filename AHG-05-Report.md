ISO/TC 211 Geographic information/Geomatics
# ISO/TC 211 Ad Hoc Group 5 Report

Draft extended report: Knut Jetlund, 2021-11-21

[TOC]



------

# Abbreviations

| Abbreviation | Full name                  |
| ------------ | -------------------------- |
| MDD          | Model-driven documentation |
| MDA          | Model-driven architecture  |
| UML          | Unified Modelling Language |



------

# Introduction

## Background

This ad hoc group was established by CIB Resolution 2020-05 in June 2020:

_**Ad hoc group on automated documentation**_

_ISO/TC 211 resolves to establish an ad hoc group **to study machine-readable normative statements and model-driven documentation of standards**. The previous work from the ad hoc group on producing documentation from UML models (Resolution 633) shall be taken into consideration. The ISO/TC 211 appoints the HMMG Convenor to lead the ad hoc group. The ad hoc group shall present a report of their findings during the next plenary week at the Resources meeting._

## Members of AHG 05
| Role| Appointed by| Country| Salutation| Last name, First name |
|------|---------------|--------------|---|-------------------------|
| Convenor| ISO/TC 211| | Dr| Jetlund, Knut| 
| Convenor/Secretary Support Team| SIS| Sweden| Ms| Allansson, Christine| 
| Convenor/Secretary Support Team| SIS| Sweden| Mr| Åhlin, Mats| 
| Committee member| ANSI| United States| Mr| Heazel, Charles| 
| Committee member| ANSI| United States| Dr| Herring, John| 
| Committee member| ANSI| United States| Mr| Stolarz, David| 
| Committee member| DIN| Germany| Mr Dipl.-Phys.| Portele, Clemens| 
| Committee member| DS| Denmark| Ms| Vanparys, Heidi| 
| Committee member| JISC| Japan| Mr| Plews, Reese| 
| Committee member| KATS| Korea, Republic of| Dr| Heo, Min| 
| Committee member| KATS| Korea, Republic of| Dr| Kim, Eun-Hyung| 
| Committee member| KATS| Korea, Republic of| Mr| Kim, Kyung Min| 
| Committee member| KATS| Korea, Republic of| Mr| Lee, Jeong Eun| 
| Committee member| KATS| Korea, Republic of| Ms| Lee, Jin Hui| 
| Committee member| KATS| Korea, Republic of| Prof.| Lee, Yong Ho| 
| Committee member| KATS| Korea, Republic of| Ms| Oh, Min Young| 
| Committee member| NZSO| New Zealand| Mr| Gibb, Robert| 
| Committee member| SCC| Canada| Mr| Spears, Tobias| 
| Committee member| SIS| Sweden| Ms| Bengtsson, Lena| 
| Committee member| SIS| Sweden| Ms| Engberg, Agneta| 
| Committee member| SN| Norway| Mr| Karge, Magnus| 
| Liaison representative (organizations)| CalConnect| | Mr| Tse, Ronald Henry| 
| Liaison representative (organizations)| CalConnect| | Dr| Wong, Wait Kit| 
| Document monitor| AFNOR| France| Mme| Dégardin, Martine| 
| Document monitor| DIN| Germany| Mrs M. Sc.| Pfeifer, Sarah| 
| Document monitor| JISC| Japan| Mr| Noda, Takaaki| 
| Technical programme manager| ISO| | Mr.| Dryden, Andrew| 



------

## Meetings
The work in AHG 5 has been based on a discussions in a series of ten meetings:
| Meeting #| Date | Main topics | Minutes |
|-----:|--------------:|--------------|------|
|1|2020-10-27|Experiences and prerequisites for MDD|[20201027 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/1st%20Virtual%2027%20Oct%202020/name.1603812224923)|
|2|2020-12-16|Sources and processing for MDD|[20201216 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/2nd%20Virtual%2016%20Dec%202020/Meeting%20%232%2C%202020%2012%2016)|
|3|2021-01-13|Sources and processing for MDD|[20210113 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/3rd%20Virtual%2013%20Jan%202021/name.1610546427930)|
|4|2021-02-23|Sources and processing for MDD<br />Model for normative statements|[20210223 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/4th%20Virtual%2023%20Feb%202021/name.1614090097912)|
|5|2021-03-16|Conceptual model of normative statements|[20210316 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/5th%20Virtual%2016%20Mar%202021/name)|
|6|2021-04-23|Conceptual model of normative statements|[20210423 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/6th%20Virtual%2023%20Apr%202021/name.1619181223896)|
|7|2021-05-20|Conceptual model of normative statements|[20210520 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/7th%20Virtual%2020%20May%202021/name.1621581659034)|
|8|2021-09-30|The conceptual model of a modular specification<br />Examples of MDD|[20210930 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/8th%20Virtual%2030%20Sep%202021/name)|
|9|2021-10-28|Towards a TC211 good practice on document style |[20210028 Minutes](https://sd.iso.org/documents/ui/#!/browse/iso/iso-tc-211/iso-tc-211-ahg-5/library/3/9th%20Virtual%2028%20Oct%202021/name.1635431379157)|
|10|2021-11-25|AHG Report|[20211125 Minutes]()|



------

# Draft conceptual model of a modular specification

## Model

### Fundamentals

The draft conceptual model of a modular specification is developed as an improvement and extension of the conceptual UML model for conformance and testing in Annex B of ISO/DIS 19105 (2021). 

NOTE: This is a draft model that need further development through a formal ISO/TC 211 project. Ref [Recommendations](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/AHG-05-Report#recomendations-to-the-isotc-211-plenary)

![Conceptual model of normative statements and conformance](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/Modified%20conceptual%20model%20with%20normative%20statements.png)

Figure 1: Draft conceptual UML model for a modular specification

### Improvements to the ISO 19105 model

The UML model in ISO 19105 is merely an illustration of the concepts in a modular specification. In order to prepare the model for implementation and MDD, we made the following improvements:

* Specified navigability on associations.
* Specified multiplicities on association ends.
* Defined role names for navigable association ends.
* Moved role names that were placed at the wrong association end.
* Changed role names that were not NCNames.
* Added attributes for identification and test descriptions.

### Model elements

#### IdentifiedObject

##### Definition

Abstract class that defines attributes for identifiers, for use in several classes in the model. The classes `ConformanceClass`, `RequirementsClass`, `AbstractTestCase`, `NormativeStatement` and `SpecificationTarget` are all subclasses of `IdentifiedObject`.

###### Properties

- URI (1) : The main identifier of the object. To be defined according to the [ISO/TC 211 URI Structure](https://committee.iso.org/sites/tc211/home/resolutions/isotc-211-good-practices/--structure-of-uris-in-isotc-211.html)
- name (1..1) : The local name (identifier) within the document. Can be a string (e.g., "multi-curve") or a number (Requirement 1). Implemented as the core property `name` in the UML profile.
- text (0..1) : Description of the object. Implemented as the core property `documentation` (`notes`) in the UML profile.

#### NormativeStatement with subclasses Requirement, Recommendation and Permission

##### Definition

Abstract class which is the superclass for the concrete classes `Requirement`, `Recommendation` and `Permission`. The class is a subtype of `IdentifiedObject`. A normative statement can be a hierarchy of sub statements.

##### Properties

- externalReference (0..*) : Link to an external reference for the normative statement.
- subStatement (0..*) : Reference to a sub statement for the normative statement.

#### SpecificationTarget

The specification target  for a requirement class.

#### ExternalSpecification

An external specification that a requirements class depends on.



## Implementation

### Technologies

The conceptual model may be implemented in several technologies. We tested a UML profile and an OWL Ontology in our work. 

A challenge for the practical use of the conceptual model may be how to get Project Teams to develop modular specifications as implementations of the model. Enterprise Architect and the UML profile has a user thershold, and so do tools for writing RDF according to the OWL Ontology. The suggested approach from the ad hoc group is that for now, we follow the UML profile approach, where the modular specification can be described together with the conceptual model of the specification in question. An RDF representation according to the OWL Ontology may be exported for further use. However, a specification described directly in RDF may be a better option in the future, depending on the modelling approach ISO/TC 211 will select to follow in general.

A template of a modular specification in EA may be useful for Project Teams. Besides, export and import to and from spreadsheets etc may also be useful for maintaining content.

### UML Profile

Implementation as a UML Profile has the advantage that conformance tests and normative statements can be modelled and maintained together with the main model for the specification. 

In our implementation, all UML classes from the conceptual model are implemented as extensions of the metaclass `Class`. Originally, several classes were implemented as UML packages. However, an implementation as classes gives the advantage that associations can be created from e.g. a requirements class to something else, e.g. to indicate the specification target of a requirements class. Which then again could make it possible to ask questions like "Which requirements classes standardize application schemas?". 

Tagged values in Enterprise Architect can only contain 255 characters, which proved to be an issue for requirement texts. Sparx has a [workaround](https://www.sparxsystems.com/enterprise_architect_user_guide/15.2/automation/taggedvalue.html). However, we consider that a better option is to use the `Notes` field (UML `documentation`) for implementation for the `text ` attribute. 

![UML Profile for a modular specification](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/ISOTC%20211%20Conformance%20and%20testing%20Profile.png)

Figure 2: Draft UML Profile implementation of the conceptual model.



![Example specification](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/Example%20specification.png)

Figure 3: Example specification based on the UML Profile. NOTE: This is based on the first edition, with implementation as UML Packages.



![Example Conformance test](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/ExampleConformance.png)

Figure 4: Example test case based on the UML Profile. 





### XML

An implementation in XML Schema can easily be derived from the conceptual model and may be used for implementation in XML files.



### OWL

An implementation as OWL Ontology can be derived from the conceptual model and may be used for implementation in RDF files. Some manual preparation may be needed. 

![OWL Ontology for a modular specification](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/Ontology.png)

Figure 5: Example OWL ontology representation of the conceptual model.



![OWL Ontology for a modular specification](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/RDF_Example_RC.png)

Figure 6: Example RDF implementation of the requirements class `content` in ISO 19131.



![OWL Ontology for a modular specification](https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Conceptual%20model/RDF_Example_Rq.png)

Figure 6: Example RDF implementation of the requirements `extent` in ISO 19131.





## Formalization of the model

### Possible formalizations

The conceptual models presented in this report is a draft model, discussed an tested briefly in the ad hoc group. The model should be further developed and tested, and then formalized for further use. There are several possible solutions for a formalization, and we consider three of these to be the most probable:

- Internal ISO/TC 211 document without any formal standardization.

- Addendum to, or revision of ISO 19105.

- Individual standardization project, as Technical Specification, Technical Report or International Standard.


### Arguments for some kind of standardization

The model may very well be used by other communities as well, not only internally in ISO/TC 211. For example, in national specifications. 

### Conclusion

No clear conclusion was reached, but the most likely approach would be to suggest a NWIP for a TR/TS. However, we recommend to gain some experiences with implementations of the draft model first.



------

# Sources and processing for MDD

## Overview

|Documentation part|UML (EA Documentation templates, ShapeChange, Derive from XMI ...)|Written text (MS Word, AsciiDoc etc)|Other|
|---------------------------------------------|---------------------------------------------|---------------------------------------------|----|
|[Normative references](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#normative-references)|A list of normative references based on dependencies in the UML model can be exported from EA.|Manual editing may be required in addition. Some standards have normative references that cannot be expressed in UML.|
|[Terms and definitions](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#terms-and-definitions)||Written text with new defintitions|Existing definitions could possibly be exported from Geolexica|
|[Conformance](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#conformance-and-abstract-test-suite)|Can be modelled in UML (Extended 19105 model)|Manual editing may be required in addition||
|[Model documentation](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#model-documentation)|Derived from UML |May need manual editing for combining with supporting documentation|
|[Normative statements](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#normative-statements)|Can be modelled in UML (Extended 19105 model)|Manual editing may be required in addition for combining with model documentation and supporting documentation|
|[Supporting documentation](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#supporting-documentation)||May need to be combined with derived documentation|
|[Abstract test suite](https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes#conformance-and-abstract-test-suite)|Can be modelled in UML (Extended 19105 model)|Manual editing may be required in addition|

## Towards a TC211 good practice on document style [#9](https://github.com/ISO-TC211/AutomatedDocumentation/discussions/9)

There was consensus in the group on these conclusions:

- URIs should be complete, not fragments.
- URIs should be resolvable URLs.
- URIs should lead to an address where the requirement is described. For example, for automated conformance testing: An error message could link to the requirement for further explanation.
- We believe that with an MA for resources, the requirements can be handled as suggested above.

Furthermore,

- Internal numbers can be added in addition to the URIs, but the URIs are mandatory and will be used for reference.
- Write the whole word "Requirement" or "Recommendation" in documents, not abbreviations.
- The word "Shall" must not be used outside of requirements. Except for the data dictionary, but then in constraints that are also specified as requirements.
- Each identified requirement should have one specified requirement. Several parts can be handled as linked requirements.
- There is a need for some way of separating the requirement text from the rest of the document.

## General remarks

Much information can be stored and derived from Enterprise Architect. However, three matters are important:

* We should not put information into the UML model that can be easier maintained elsewhere or try to use UML outside of its purpose. EA is a UML tool, not a word-processing tool.
* There needs to be a balance between the effort put into automated documentation and the output achieved. If it gets too complex to derive some part of the documentation, it may not be worth doing it automatically. 
* Automatization that depends heavily on specific EA functionality or specific EA XMI files should be avoided as far as possible, in order to be interoperable.  
* Early involvement with project teams is essential for implementation of MDD as a way of working. Showing the efforts and requirements.
* TODO: Describe the model requirements and the documentation process. Update the existing documentation (https://github.com/ISO-TC211/UML-Best-Practices/wiki/DocumentationOfUmlModels) & https://github.com/ISO-TC211/UML-Best-Practices/blob/master/DocumentationOfUMLModels/Automatic%20generation%20of%20documentation%20from%20UML%20models.docx based on findings from this group. Github only, not Word document.

***

## Normative references

The clause on normative references contains a formatted list of standards that the document in question have a normative reference to. 

### Source and processing

* A list of normative references based on dependencies in the UML model can be exported from EA. As a script that summarizes per main standards package in the HM, as an EA report, or Metanorma could extract the information from the UML model. 
* Manual editing will be required in addition. Some standards have normative references that cannot be expressed in UML.

CityGML: Written manually

### TODOs

* Develop scripts for documenting references in the HM

***

## Terms and definitions

The clause on terms and definitions contains a formatted list of terms that are relevant for the document in question. The terms can be defined in the official ISO/TC 211 Term repository (MLGT), in other sources, or defined by the document in question. 

### Source and processing

Could the list of existing terms relevant for a specific standard be generated automatically? Based on an analysis of the terms used in the document.
TMG/Ribose plan to implement a vocabulary service for Geolexica that may be used. 

CityGML: Written manually

***

## Conformance and abstract test suite

The clauses on conformance and abstract test suite contain tables and/or lists of conformance classes and tests for evaluation. There is a close relationship between conformance and normative statements. 

### Source and processing

* Could possibly be described as instances of the ISO 19105 Conceptual model, in XML or in UML Instance diagrams.  
  Note: there are significant differences between the form of requirements and conformance classes from standard to standard. Not everything can be related to the UML model. 
* Another option could be Requirements classes in EA - as described at https://sparxsystems.com/enterprise_architect_user_guide/15.2/model_domains/requirementsmanagement.html & https://sparxsystems.com/downloads/whitepapers/Requirements_Management_in_Enterprise_Architect.pdf
  (Not part of the UML metamodel)
* CityGML: Generated from scripts. Ref https://github.com/ISO-TC211/AutomatedDocumentation/tree/master/Examples/CityGML#shell-scripts-and-templates

### Questions

How should conformance classes and tests be prepared? 

* CityGML has used AsciiDoc templates: https://github.com/ISO-TC211/AutomatedDocumentation/tree/master/Examples/CityGML/Templates
* Other options: XML according to the model for normative statements

**We cannot expect everyone to know XML or AsciiDoc editing**

***

***

## Normative statements

Need to develop a conceptual model for requirements, recommendations, permissions. Ref https://github.com/orgs/ISO-TC211/teams/adhoc-automated-documentation/discussions/5

The terminology in the model needs to be according to the ISO terminology. The OGC model differs from the ISO terminology.

### Questions/discussions: 

* How to prepare the statements according to the model? Cannot expect everyone to know XML editing. Ref https://github.com/ISO-TC211/AutomatedDocumentation/wiki/MDD-Sources-and-processes/_edit#questions
* Instances of the conceptual model, implemented in XML or in UML Instance diagrams?
* Could be modelled as requirements classes in EA - as described at https://sparxsystems.com/enterprise_architect_user_guide/15.2/model_domains/requirementsmanagement.html & https://sparxsystems.com/downloads/whitepapers/Requirements_Management_in_Enterprise_Architect.pdf
  (Not part of the UML metamodel)
* Modelled as classes according to a UML Profile with stereotypes for requirements class, normative statements etc..., ref https://github.com/orgs/ISO-TC211/teams/adhoc-automated-documentation/discussions/5/comments/13 
* How to insert statements in the final document? Scripts as for CityGML, Metanorma? 

### TODOs

* Develop the conceptual model

## Model documentation

The model documentation is the main outcome of the UML model, with two main parts:

* Summary tables
* Data dictionary

### Source and processing

The source is the UML model. 
The documentation can be exported as reports based on EA templates, or Metanorma can link into XMI files. Further processing in Metanorma, Word, AsciiDoc

CityGML: Exported with EA templates (RTF) + copy-paste into the main document. Worked fine. Not direct links as illustrated for Metanorma in https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Documentation%20tools/20200820-iso-tc211-model-based-authoring.pdf?

* CityGML EA Template for summary tables: https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Examples/CityGML/Summary-Tables.xml
* CityGML EA Template for data dictionary: https://github.com/ISO-TC211/AutomatedDocumentation/blob/master/Examples/CityGML/CityGML-Data-Dictionary.xml

Other solutions: 

* ShapeChange (similar result as with EA Templates): https://miro.com/app/board/o9J_lSmkPKs=/
* Metanorma, accessing XMI files: https://user-images.githubusercontent.com/11865/108844260-d59b1280-7616-11eb-9b01-c1c106354e3d.png
* EA and ShapeChange approaches from the previous AdHoc Group: https://github.com/ISO-TC211/UML-Best-Practices/wiki/DocumentationOfUmlModels

TODO: Ribose will test Metanorma for deriving the CityGML documentation, and compare with the current documentation.

#### Questions 

* How to combine with written text? CityGML: Copy-paste. Save as AsciiDoc for inclusion in the final document. 
* Order of packages and elements? CityGML: Came out alphabetically, manual editing. 


***

### Supporting documentation

Not every aspect of a standard is fit for describing in UML. Some extra documentation will mostly be needed. Written in AsciiDoc, Word or other tools and combined with the derived model documentation.
See also opportunities in EA for linking to written text: https://github.com/orgs/ISO-TC211/teams/adhoc-automated-documentation/discussions/7/comments/2



------

# MDD Pilots and experiences

Ronald Tse presented the latest version of the tools for deriving documentation, with ISO 19170-1 and CityGML as examples. Some issues:

- Some challenges with file formats for diagrams. NOTE: ISO CS prefer separate EMF files, for translation. They accept PNG for UML diagrams, as we do not want them to be able to perform changes that may break the model. We have a good relation to ISO CS on this issue.
- Should the model-derived content in standards documents be purely machine-written, or can some content in between be manually written? This group suggest that manually written content should be avoided for the clauses in question.
- Structure of the tables for representing classes, attributes and associations: ISO/TC 211 standard have used many different layouts for those tables. We suggest to have only one layout, which can be derived from the UML model.
- For ISO 19170-1, each subpackage becomes a main clause in the document (6, 7, 8). For other standards, it may be better with only one main clause for the model documentation, with subclauses (6.1, 6.2, 6.3 ...). This can be configured.

Ronald Tse presented status and experiences from the work on automated documentation for OGC specifications and ISO standards. The final documentation of CityGML 3.0 was produced in a one-step process. Some experiences from CityGML and ISO 19170-1 should be taken into consideration as best practices, concerning how to structure the model for best possible automated documentation. The ISO online authoring tool will be tested in the ISO 19103 revision project. For the automated documentation process, we will need functionality for importing documents into the authoring tool. Metanorma supports the XML format that is used.

We also see that in some cases, documenting requirements in the notes field in a UML model is not sufficient, as discussed in issue [#8](https://github.com/ISO-TC211/AutomatedDocumentation/issues/8). A possible approach is to provide links to an extended description.



------

# Recomendations to the ISO/TC 211 plenary

- Update the existing documentation (https://github.com/ISO-TC211/UML-Best-Practices/wiki/DocumentationOfUmlModels) & [https://github.com/ISO-TC211/UML-Best-Practices/blob/master/DocumentationOfUMLModels/Automatic%20generation%20of%20documentation%20from%20UML%20models.docx](https://github.com/ISO-TC211/UML-Best-Practices/blob/master/DocumentationOfUMLModels/Automatic generation of documentation from UML models.docx) based on findings from this group. Github only, not Word document.
- Recommend the use of MDD for ISO/TC 211 standards
- NWIP for a conceptual model for normative statements
