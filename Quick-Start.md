**SchemesAnalyzer** is a tool for analyzing XSD schema sets. This tool does not require the presence of the Internet, which is suitable for those users who work on the intranet.

SchemesAnalyzer has a pretty simple user interface where you should:
1. Click the `Select` button for choosing folder1.
2. Click on another `Select` for choosing folder2.
3. Click on the `Compare` button to start the process of comparing XSD schema sets.

![Application screenshot](https://github.com/vsushko/SchemesAnalyzer/blob/master/screenshots/img1.png)

For resetting the analysis click the `Reset` button.
For exiting the application click the `Exit` button.

Application features.

SchemesAnalyzer identifies following differences:
### 1. Difference between schemas Descriptions
### 2. Difference between schemas Imports
### 3. Difference between schemas SimpleTypes elements (including adding/deletion of them):
* * comparison of annotations
* * comparison of restrictions id
* * comparison of restrictions facets
* * when facets were added/removed/have difference

Changes in elements are in count:
* XmlSchemaEnumerationFacet
* XmlSchemaMaxExclusiveFacet
* XmlSchemaMaxInclusiveFacet
* XmlSchemaMinExclusiveFacet
* XmlSchemaMinInclusiveFacet
* XmlSchemaPatternFacet
* XmlSchemaWhiteSpaceFacet

And also XmlSchemaNumericFacet:
* XmlSchemaFractionDigitsFacet
* XmlSchemaLengthFacet
* XmlSchemaMaxLengthFacet
* XmlSchemaMinLengthFacet
* XmlSchemaTotalDigitsFacet

Application analyse the following Facet restrictions whose related to:
* enumerations
* exclusive restrictions
* inclusive restrictions
* fractionDigits
* length
* maxLength
* minLength
* totalDigits
* pattern
* whiteSpace

### 4. Difference between schemas ComplexTypes elements (including adding/deletion of them)
The following checks on elements are in count:
* ComplexTypeAnnotation (case without ComplexTypeAnnotations are covered)
* comparison of ContentModels:
* * XmlSchemaComplexContentExtension: 
* * * difference between extension sequences **elements** values:
* * * * description
* * * * type
* * * * minOccurs and maxOccurs were changed
* * * difference between extension **attributes** values:
* * * * fixed
* * * * name
* * * * prefix
* * * * type
* * * * use
* * * * description
* * * Choice elements changes (adding/removal/description was changed)
* Schema particles are covered (a local element declaration or reference to a global element declaration (element), a compositor (sequence, choice, or all), a reference to a named content model group (group), or an element wildcard (any))
* * adding or removing of elements
* * sequences elements comparison (with analysing of Choice elements)
