Example: Using markdown to italicize text that already contains 1 or more underscores can result in display errors. 

Use HTML or HTML entities in Atom to fix this (previewing in GitHub does not work well).

---
Original text on [How to Get Your Open Data on Data.gov](https://www.digitalgov.gov/resources/how-to-get-your-open-data-on-data-gov/) ([Issue 192](https://github.com/GSA/digitalgov.gov/issues/192)):

> Metadata Recommendations Supporting Data Discovery and Use in Data.gov and GeoPlatform.gov (_add link when documented is updated at https://cms.geoplatform.gov/sites/default/files/document_library_)

With markdown applied to italicize text that contains an underscore, it incorrectly displays the 2 markdown underscores, and does not italicize the text. It will look like this: 

> (_add link when documented is updated at [https://cms.geoplatform.gov/sites/default/files/document_library_](https://cms.geoplatform.gov/sites/default/files/document_library_))

 -- which also changes the URL and link, and would lead to a 404 error for users.


I am having trouble testing and previewing in GitHub (as a Wiki or Issue). It is easier to see in Atom; there, we can use either HTML or the HTML Entity to represent the text underscore in the URL between _document_ and _library_ to remove the conflict and allow the markdown to work. 

To get: 

> (_add link when documented is updated at https://cms.geoplatform.gov/sites/default/files/document_library_)

1. In code view, first change the underscore in **document_library** to the HTML Entity equivalent: **document&#38;&#35;95&#59;library** 
(the HTML would be **&#38;UnderBar&#59;** or **&#38;lowbar&#59;**)

2. Then apply the italic markdown; either highlight the text and use the _**I**_ formatting button, or just add an underscore at both the beginning and at the end of the section to be italicized.

HTML Entities List: https://www.freeformatter.com/html-entities.html 
