|Element Label|spatial (Display label: Location)|
|:-----------|:---|
|Definition|The spatial topic of the resource, the spatial applicability of the resource, or the jurisdiction under which the resource is relevant.|
|Describes|Original Resource, Digital Object|
|Required|Optional|
|Repeatable|Yes|
|How to Use|Use to state the place or area that is described or represented by the resource. May name a place or specify geographic coordinates. A jurisdiction may be a named administrative entity or a geographic place to which the resource applies. For example, Salt Lake City, UT: <br><br><ul><li>Salt Lake City, Salt Lake County, Utah, United States, http://sws.geonames.org/5780993/</li></ul><br>Consult [Best Practices](https://github.com/mountainwestdl/mwdl-map/wiki/Best-Practices-for-Creating-Metadata) for more guidance and examples.|
|Refines/Refinement|Refines [dcterms:coverage](http://purl.org/dc/terms/coverage)| 
|Schemes|Use of [GeoNames.org](https://www.geonames.org/) is strongly preferred. Some additional possibilities:<br><br><ul><li>[Library of Congress Subject Headings (LCSH)](https://authorities.loc.gov/cgi-bin/Pwebrecon.cgi?DB=local&PAGE=First)</li><li>[Thesaurus of Geographic Names (TGN)](http://www.getty.edu/research/conducting_research/vocabularies/tgn/)</li><li>[U.S. Geological Survey (USGS)](http://geonames.usgs.gov/)</li></ul>|
|DC Mapping|[dcterms:spatial](http://purl.org/dc/terms/spatial)|
|MARC Mapping|651 #0 (for LCSH place names) or #7 with the specific vocabulary source provided in subfield 2 (TGN, for example)|
|MODS Mapping|[location](https://www.loc.gov/standards/mods/userguide/location.html) | 