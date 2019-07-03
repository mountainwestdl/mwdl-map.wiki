|Element Label|format|
|:-----------|:---|
|Definition|The file format of the resource.|
|Required?|**Required**|
|Repeatable?|Yes|
|How to Use|Describe the file format of the resource using the Internet Media Type (IMT) scheme.  Use of the scheme will imply the software needed to display or operate the resource. <br><br>*Some examples*:<br>audio/mp4<br>image/jp2<br>application/pdf<br><br>Some digital objects may involve more than one format. For example, an oral history interview may consist of both an audio file (audio/mp4) and text transcription (application/pdf). In these cases, list both formats (audio/mp4; application/pdf;). <br><br>New media types and applications are always emerging. If the resource format being described is not yet part of the MIME type list, follow the MIME convention by selecting a broad category of object format (audio, video, application, etc.) for the first part of the MIME type. For the second half of the MIME type, use the file extension that is usually attached to files of this format. <br><br>Optionally, collection managers may describe file size and/or duration using the more refined **[extent](https://github.com/mountainwestdl/mwdl-map/wiki/Extent)** field.|
|Refines/Refinement|Refinement: **[extent](https://github.com/mountainwestdl/mwdl-map/wiki/Extent)**| 
|Schemes|[Internet Media Type (IMT)](https://www.iana.org/assignments/media-types/media-types.xhtml)<br>A commonly used subset of the entire IMT set of acceptable formats is [available for download on the MWDL website.](https://mwdl.org/docs/format_values.txt)|
|DC Mapping|**[dcterms:format](http://purl.org/dc/terms/format)**|
|MARC Mapping|340; 856 subfield q|
|MODS Mapping|internetMediaType ?|