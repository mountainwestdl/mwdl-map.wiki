|Element Label|identifier|
|:-----------|:---|
|Definition|A unique reference that supports persistent access to the resource.|
|Required?|**Required**|
|Repeatable?|Yes|
|How to Use|Multiple identifier fields may be created as needed for local use, such as call number, filename, etc. <br><br>However, only the identifier that contains the URI leading back to the resource should be mapped to dcterms:identifier because of the possibility of confusion for harvesters. Handle these additional identifiers one of three ways: map the field to “None”; map it to some other field besides dcterms:identifier; or begin the value of the field with something other than a URI scheme.<br><br>Digital asset management systems (DAMS) may format identifier differently; these are examples from various systems used in the MWDL community as of this writing:<br><br><ul><li>Islandora: https://libarchive.slcc.edu/islandora/object/admin%3A964</li><li>CONTENTdm: http://images.archives.utah.gov/cdm/ref/collection/540/id/171</li><li>Knowvation: https://digitallibrary.utah.gov/awweb/guest.jsp?smd=1&cl=all_lib&lb_document_id=74962</li><li>Solphal: https://collections.lib.utah.edu/details?id=408352</li></ul> |
|Refines/Refinement|None| 
|Schemes|URI Uniform Resource Identifier [http://www.ietf.org/rfc/rfc2396.txt](http://www.ietf.org/rfc/rfc2396.txt)|
|DC Mapping|**[dcterms:identifier](http://purl.org/dc/terms/identifier)**|
|MARC Mapping|856 40 subfield u (Electronic Location and Access/URI) Only use for mapping the main URI that refers to the resource and begins with “http.”|
|MODS Mapping|[identifier](https://www.loc.gov/standards/mods/mods-outline.html#identifier)|