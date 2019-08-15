## MARC mapping
MARC tags are provided in each table to clarify the type of data contained in an element as well as to
facilitate mapping data from MARC records to Dublin Core records.
## MODS mapping
MODS tags are provided in each table to clarify the type of data contained in an element as well as to
facilitate mapping data from MODS records to Dublin Core records.
## Requirement status
****Required****: Element must be included in record. There are six required elements fields:  
* date
* format
* identifier
* rights
* title
* type

****Recommended****: If the data is known, we strongly encourage it be included in records. There are four
recommended fields:
* conversionSpecifications
* creator
* description
* subject

****Optional****:  Inclusion of element is up to the discretion of the collection manager

## Adding local fields not covered by this profile
This profile does not prohibit collection managers/metadata creators from adding other fields to
their metadata records as needed to serve local needs. Some examples of fields needed locally may
include:
* fields for data specific to a particular discipline or user community
* tags needed for customized searching
* natural language date fields to display unformatted dates
* other optional Dublin Core elements such as audience or bibliographicCitation
* transcription: this optional field may contain full-text data mapped from MARC:520 or transcribed by the metadata creator. This type of data can be quite voluminous, so consider carefully before mapping it to any harvestable field (such as description). 

### Use of the term “resource”
This profile uses the term resource to refer to the digital resource provided for direct access by users
and described by the metadata record. This resource may be a born‐digital object, a digital object
converted from another digital format, or a digital object converted from a non‐digital format such
as text, taped recordings, slides, film, etc.

## Same field, multiple vocabularies
When an element uses two or more different controlled vocabularies (example: subject using both
Library of Congress Subject Headings and Medical Subject Headings), use a different field for each
vocabulary and identify the vocabulary in the field label ‐‐ e.g., SubjectLCSH or Subject (LCSH), and
SubjectMeSH or Subject (MeSH).

## Notes on format element
New media types and applications are always emerging. If the resource format being described is not yet part of the MIME type list, follow the MIME convention by selecting a broad category of object format (audio, video, application, etc.) for the first part of the MIME type. For the second half of the MIME type, use the file extension that is usually attached to files of this format. 

## Notes on URIs in elements
If a URI is included in an element, please position it last. For example: 
* PlaceName, PlaceCounty, Country; http://thisistheplace.org
* Don't steal this stuff.; http://rightsstatement.org/DSTS1-0

## Additional guidelines
For additional guidelines from the Metadata Task Force, see also the General Guidelines for Digital
Metadata available on the Mountain West Digital Library website at http://mwdl.org.




