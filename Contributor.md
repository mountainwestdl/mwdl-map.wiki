|Element Label|contributor|
|:-----------|:---|
|Definition|An entity responsible for making contributions to the resource.|
|Describes|Digital Object, Original resources|
|Required?|Optional|
|Repeatable?|Yes|
|How to Use|Use for other people or entities who contributed to making the intellectual content of the resource, but who are not covered in the _[creator](https://github.com/mountainwestdl/mwdl-map/wiki/Creator)_ field.  Examples include illustrators, editors, translators, etc.<br> When possible, refined the contributor name by including the role of the person or entity played in contributing the resource. Prefer form of name as verified in the [Library of Congress Name Authority File (LCNAF)](http://id.loc.gov/authorities/names.html). If name is not listed there, given name in the following format: Last name, First name, Middle Initial wit period, year of birth and/or death if known, separated by a hyphen.  Add a comma and space, then the role of the person or entity in this work. <br> Some examples:<br><br>Dickens, Charles, 1812-1870, author;<br> Davies, Andrew W., 1936-, author of screenplay;<br>Cameron, Julia Margaret, 1815-1879, photographer;<br><br>For further help in formatting names not found in LCNAF, consult a cataloging resource such as the Anglo-American Cataloging Rules (AACR2), Resource Description and Access (RDA), and or Describing Archives: A Content Standard (DACS). <br><br> When adding a role, use a role term from MARC Relator Code list and use the spelled-out role rather than the code.  Example: **author of screenplay** not the code **aus**.|
|Refines/Refinement|May refine with *role* as described above.| 
|Schemes|[Library of Congress Name Authority File (LCNAF)](http://id.loc.gov/authorities/names.html) <br> [MARC Relator Codes]()|
|DC Mapping|**dcterms:contributor**|
|MARC Mapping|700, 710, 711, 720 (Added Entry - Personal name, Corporate name, Conference name, Uncontrolled name). Enter the role in subfield e.|