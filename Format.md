|Element Label|format|
|:-----------|:---|
|Definition|The file format of the digital resource.|
|Describes|Digital object|
|Required?|**Required**|
|Repeatable?|Yes|
|How to Use|Describe the file format of the resource using the Internet Media Type (MIME) scheme. <br><br>*Some examples*:<br>audio/mp4<br>image/jp2<br>application/pdf<br><br>Some digital objects may involve more than one format. For example, an oral history interview may consist of both an audio file (audio/mp4) and text transcription (application/pdf). In these cases, list both formats (audio/mp4; application/pdf;). <br><br>Optionally, collection managers may describe file size and/or duration using the more refined **[dcterms:extent](https://github.com/mountainwestdl/mwdl-map/wiki/Extent)** field.|
|Refines/Refinement|Refinement: **[dcterms:extent](https://github.com/mountainwestdl/mwdl-map/wiki/Extent)**| 
|Schemes|[Internet Media Type (MIME)](https://www.iana.org/assignments/media-types/media-types.xhtml)<br>A commonly used subset of the entire MIME set of acceptable formats is [available for download on the MWDL website.](https://mwdl.org/docs/format_values.txt)|
|DC Mapping|**[dcterms:format](http://purl.org/dc/terms/format)**|
|MARC Mapping|856 subfield q|
|MODS Mapping|[physicalDescription/internetMediaType](https://www.loc.gov/standards/mods/mods-outline.html#physicalDescription)|