# Google Sheet Documentation

## Summary

The _pseudo-backend_ for this tool uses [Tabletop.js](https://github.com/jsoma/tabletop) to retrieve the data from a public [Google sheet](https://docs.google.com/spreadsheets/d/1nogRbK3sIbF0T2bUPar9YLqvKPUWwFaSk5jk_hGBq-g/edit#gid=1717312833). The Google sheet containing the standards datastore has restricted edit access, but is made view only for public access. Tabletop returns the spreadsheet as a JSON object.

## Data Structure

The datastore is organised as follows

| Name        | serial                          | url                             | title_full                     | abstract                     | date_published                          | tag0                                                                                                                            | tag1                                                                                                                                                                                                                                                  | tag2 | tag3 | tag4 | tag5 | tag6 | tag7 | organisation                                            | type                          | ICS                                             |
|-------------|---------------------------------|---------------------------------|--------------------------------|------------------------------|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|------|------|------|------|------|---------------------------------------------------------|-------------------------------|-------------------------------------------------|
| Description | The serial code of the standard | The url to the standard webpage | The full title of the standard | The abstract of the standard | The date of publication of the standard | The primary tag of the standard. This is selected from a dropdown menu which is restricted by the predetermined 'category tree' | The remaining seven tags are not restricted, these are the chosen to be the most useful tags or categories as possible. As many or as few tags can be entered as needed. More tag columns can be added if required, as long as they are named 'tag _' | ...  | ...  | ...  | ...  | ...  | ...  | The name of the organisation that produced the standard | Type of standard (deprecated) | International Classification for Standards code |

## Data Import

The data import code can be found in `src/api/spreadsheet.js`.

There are five key variables to note

* `rows` is an array of JSON objects containing each row of the spreadsheet. For example the first entry of `rows` may be:
```javascript
{ICS: "35.080, 35.240.01"
abstract: "HyperCat Specification: This PAS specifies a protocol whereby any compliant software client can automatically discover data that is stored within any compliant software server, without either the client or server having to be written to have been explicitly compatible with each other."
date_published: "30/11/2017"
organisation: "BSI"
serial: "PAS 212:2016"
tag0: "Internet of Things"
tag1: "Interoperability"
tag2: "Discovery"
tag3: ""
tag4: ""
tag5: ""
tag6: ""
tag7: ""
title_full: "PAS 212:2016 Automatic resource discovery for the Internet of Things"
type: "Specification"
url: "https://shop.bsigroup.com/forms/PASs/PAS-212-2016-download/}
```

* `tag0Unique` 
export let tagAllUnique;
export let filteredStandards = [];
export let filteredSubStandards=[];