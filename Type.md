|Element Label|type|
|:-----------|:---|
|Definition|The nature or genre of the resource|
|Describes|Original resource|
|Required|Required|
|Repeatable|Yes|
|How to Use|Must have at least one type field containing appropriate type(s) from DCMI Type vocabulary.<br><br> <ul><li>If a resource is an image of text (such as a scan of a printed article), use the term **Text**.</li><li>Images may be refined with a second term, either StillImage or MovingImage (i.e., use Image;StillImage,  Image;MovingImage, Image/StillImage, or Image/MovingImage). Note that these combined terms contain no space after the delimiter and that both words in the second term are capitalized.</li><li>If the resource consists of more than one type (e.g., an interview with sound and text files), use multiple type terms as needed to describe, separating them with a semicolon and a space (e.g., **Sound; Text**).</li></ul><br>To describe the nature or genre of the original object, use the optional element [_medium_](https://github.com/mountainwestdl/mwdl-map/wiki/Medium).|
|Refines/Refinement|None| 
|Schemes|[DCMI Type Vocabulary](http://dublincore.org/specifications/dublin-core/dcmi-type-vocabulary/#H7)|
|DC Mapping|[dcterms:type](http://purl.org/dc/terms/type)|
|MARC Mapping|655 #7 subfield a (Index Term‐‐Genre/Form) plus subfield 2=local (for DCMI Type)|
|MODS Mapping|[typeOfResource](https://www.loc.gov/standards/mods/userguide/typeofresource.html)|