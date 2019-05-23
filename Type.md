|Element Name|type|
|:-----------|:---|
|Label|Type|
|DC Definition|The nature or genre of the resource.|
|Is Field Required?|****Required****|
|Is Field Repeatable?|Yes|
|How to Use|Must have at least one type field containing appropriate type(s) from DCMI Type vocabulary.<br><br> <ul><li>For images, refine with a second term, either **StillImage** or **MovingImage** (i.e., use **Image;StillImage** or **Image;MovingImage**). Note that these combined terms contain no space after the semicolon and that both words in the second term are capitalized.</li><li>If a resource is an image of text (such as a scan of a printed article), use the term **Text**.</li><li>If the resource consists of more than one type (e.g., an interview with sound and text files), use multiple type terms as needed to describe, separating them with a semicolon and a space (e.g., **Sound; Text**).</li></ul><br>To describe the nature or genre of the original object, use the optional local element _**genre**_.|
|Refines/Refinement|None.| 
|Schemes|[DCMI Type Vocabulary](http://dublincore.org/specifications/dublin-core/dcmi-type-vocabulary/#H7)|
|DC Mapping|**dcterms:type**|
|MARC Mapping|655 #7 subfield a (Index Term‐‐Genre/Form) plus subfield 2=local (for DCMI Type)|