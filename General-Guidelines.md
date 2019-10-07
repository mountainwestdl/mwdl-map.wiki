## Introduction

The Guidelines below were developed by the Metadata Task Force of the Utah Academic Library Consortium Digitization Committee in 2010-2011 as part of the revision of the MWDL Dublin Core Application Profile and revised in 2019 by the MWDL Metadata Application Profile Revision Taskforce. The Guidelines represent the current understanding of the Task Force and are subject to change. The Guidelines were developed to enhance the interoperability of digital collections within the Mountain West Digital Library.

To reference this document, please point to "the General Guidelines for Digital Metadata posted on Mountain West Digital Library MAP at [HERE].

Please contact Mountain West Digital Library at mountainwestdl@gmail.com with the subject "MWDL Metadata Guidelines”  if you have corrections or additions to these Guidelines.

## Mapping to Dublin Core

* Fields that are to be shared via OAI for harvesting should be mapped to Qualified Dublin Core (QDC) or simplified Dublin Core (DC). Mountain West Digital Library harvests QDC from servers where QDC is provided, and DC from other servers. Local fields that you do not wish to share for harvesting should be mapped to "None". 
* Multiple local fields may be mapped to the same QDC or DC field. These fields will be shared via OAI as distinct fields with the same DC/QDC tag. Keep in mind that the harvester may concatenate these distinct fields into one field in the harvested environment. Therefore, to avoid the values of those fields being run together illegibly, place a semicolon at the end of each entry.
* Instructions for doing this are on the MWDL website page on Open Archives Initiative (OAI) Queries. You can test compliance of your metadata by using the MWDL OAI Metadata Audit Tool found at: https://mwdlmetadata.tools.lib.utah.edu/ .

## Placeholder Data in Required Fields
It may happen that information necessary for required fields is not yet known or not yet included when a collection is first uploaded, or even published. In such a case, enter a placeholder to both fulfill the entry requirement and be able to find records for follow-up. The recommended placeholder is the word "Pending". Example:

Subject: Pending 

## Local field name vs. DC Mapping
Each collection can have its own local field names. The "labels" indicated in the MWDL Metadata Application Profile are just indicative, and you are free to name your fields as you wish. However, you have to map the fields correctly. Only the mapping matters when a collection is harvested. If a field is not mapped, it will not appear in the MWDL record. If it is mapped to the wrong "DC map", the metadata will appear in the wrong MWDL field. 

### Example:
The entity primarily responsible for making the resource has to be mapped to "Creator" (dc:creator). But the local name can be what you want: "Creator", "Artist", "Author", "Photographer", etc. If relevant to your collection, you may create several fields mapped to "Creator".

## Identifier
The value of the required field Identifier is the URI of the resource. This field is automatically created by your local system. You do not have to create this field and enter a value.
If you create additional Identifier fields in your collection, map them to "None", not to "Identifier". Only the automatically generated "reference URL" should be mapped to "Identifier".
