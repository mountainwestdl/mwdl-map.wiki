|Element Label|rights|
|:-----------|:---|
|Definition|Information about rights held in and over the resource. Rights information includes a statement about various property rights associated with the resource, including intellectual property rights.|
|Describes|Original resource|
|Required|Required|
|Repeatable|Yes|
|How to Use|Use Rights to describe the copyright status of the access file. Best practices for this field will include an applicable URI from the linked rights schemes. <br><br>Additional information such as copyright holder and contact information (if applicable), and physical ownership rights (if applicable) can be displayed in additional local field refinements. If it is not possible to use a creative commons or rightsstatement.org statement, a standardized string can also substitute.<br><br>See [General Guidelines for Digital Metadata](https://github.com/mountainwestdl/mwdl-map/wiki/General-Guidelines) under “Copyright” for more information applicable to all types of rights.|
|Refines/Refinement|Other specialized Dublin Core elements can refine rights but are not frequently used. These include: <br><br><ul><li>accessRights</li><li>license</li><li>rightsHolder</li></ul> Consult [DCMI Terms](http://www.dublincore.org/specifications/dublin-core/dcmi-terms/) for definitions| 
|Schemes|<ul><li>[Rightsstatement.org](https://rightsstatements.org/en/)</li><li>[Creative Commons](https://creativecommons.org/licenses/)</li></ul>|
|DC Mapping|[dcterms:rights](http://purl.org/dc/terms/rights)|
|MARC Mapping|540|
|MODS Mapping|[accessCondition](https://www.loc.gov/standards/mods/userguide/accesscondition.html)|