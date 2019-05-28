|Element Name|identifier|
|:-----------|:---|
|Label|Identifier|
|DC Definition|An unambiguous reference to the resource within a given context.|
|Is Field Required?|**Required**|
|Is Field Repeatable?|Yes|
|How to Use|Many digital asset management systems, such as CONTENTdm and bepress Digital Commons, automatically create, populate, and map the main identifier field. This main identifier is a URL for the resource. In CONTENTdm, for example, it has the format http://[domain]/u?[alias],[CONTENTdm number] and serves as the “Reference URL” of the resource. <br><br>Additional identifier fields may be created as needed for local use, such as call number, filename, etc. However, only the identifier that contains the URI leading back to the resource should be mapped to dcterms:identifier because of the possibility of confusion for harvesters. Handle these additional identifiers one of three ways: map the field to “None”; map it to some other field besides dcterms:identifier; or begin the value of the field with something other than a URI scheme.|
|Refines/Refinement|None| 
|Schemes|URI Uniform Resource Identifier [http://www.ietf.org/rfc/rfc2396.txt](http://www.ietf.org/rfc/rfc2396.txt)|
|DC Mapping|**dcterms:identifier**|
|MARC Mapping|856 40 subfield u (Electronic Location and Access/URI) Only use for mapping the main URI that refers to the resource and begins with “http.”|