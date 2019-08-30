|Element Label|medium|
|:-----------|:---|
|Definition|The material or physical carrier of the original resource.|
|Describes|Original resource|
|Required?|Optional|
|Repeatable?|Yes|
|How to Use|Describe the nature of the original object (what it is, not what it is about) expressed in terms from a controlled vocabulary if possible.  An item described with the term “Photographs” is an actual photograph, not a book about photographs. Use a separate ***medium*** element for each different vocabulary and indicate the vocabulary in the label.   Note that the element label can be determined locally.  Example:<br><br><ul><li>Genre (AAT): **Color slides**</li> <li>Material Type.TGM: **Publicity photographs**</li> <li>Form‐LCGFT: **Western films**</li></ul> The ***medium*** element is optional and in addition to the required element **[type](https://github.com/mountainwestdl/mwdl-map/wiki/Type)** which uses the [DCMI Type vocabulary](http://www.dublincore.org/specifications/dublin-core/dcmi-type-vocabulary/).    |
|Refines/Refinement|dc:format| 
|Schemes|Strongly recommended to use established controlled vocabularies such as:<br><br><ul><li>**Art and Architecture Thesaurus (AAT)**:[http://www.getty.edu/research/conducting_research/vocabularies/aat/](http://www.getty.edu/research/conducting_research/vocabularies/aat/)</li><li>**Thesaurus for Graphic Materials (TGM)**:[http://www.loc.gov/pictures/collection/tgm/](http://www.loc.gov/pictures/collection/tgm/)</li><li>**Library of Congress Genre/Form Terms for Library and Archival Materials (LCGFT)**:[https://www.loc.gov/aba/publications/FreeLCGFT/freelcgft.html](https://www.loc.gov/aba/publications/FreeLCGFT/freelcgft.html)</li></ul> <br>A commonly used subset of AAT and TGM genre terms is available on the MWDL website.|
|DC Mapping|dcterms:medium|
|MARC Mapping|655 #7 subfield a (Index Term‐‐Genre/Form) plus subfield 2=local (for DCMI Type); =gmgpc (for Thesaurus for Graphic Materials); =aat (for Art & Architecture Thesaurus); =lcgft (Library of Congress Genre/Form Terms for Library and Archival Materials).|
|MODS Mapping|None|