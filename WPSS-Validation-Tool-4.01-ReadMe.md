The WPSS Validation Tool provides web developers and quality assurance testers the ability to perform a number of web site and web page validation tasks at one time. The tool crawls a site to find all of the documents then analyses each document with a number of validation tools.

Version 4.0.1 contains the following updates and additions

* An Open Data tool is now included to check dataset, resource and dictionary files for compliance. For information on using the Open Data Tool, see the Open Data Tool User Guide.
* Case insensitive checks on titles to find matching HTML and PDF versions of a document.
* Allows binary data in CSV files. For example, new-line in cell content.
* Report interoperability failure for web feeds that do not parse properly. (SWI_B)
* Check for table headers that reference undefined headers or headers outside the current table (WCAG_2.0-H43)
* Check for all language markers to determine if a page is archived or not. It also handles the case where the wrong language message is used.
* Encode text that is written to results tabs, eliminating garbled French characters.
* Check that Python version is not 3.0 or greater. The feed validator does not work with Python version 3.0.
* Report unknown mime-type documents as non-HTML primary format.
* Accept the enter key in the URL List tab to move to the next input line.
* Added additional French archived web page notice.
* Check for very long, over 500 character, title and heading text (WCAG_2.0-H25, WCAG_2.0-H42)
* Do not report zoom failures for fixed size fonts (WCAG_2.0-G142)
* Decode HTML entities before checking the length of titles and headings to eliminate the length of the HTML code from the actual text length.

**Note:** The WPSS Tool DOES NOT validate HTML5 markup.

**See Also:**
* [System Requirements/Install Instructions](https://github.com/wet-boew/wet-boew-wpss/wiki/System-Requirements-Install-Instructions-(4.01))
* [Uninstall Instructions](https://github.com/wet-boew/wet-boew-wpss/wiki/Uninstall-Instructions)
* [WPSS Validation Tools Page](https://github.com/wet-boew/wet-boew-wpss/wiki/PWGSC-WPSS-Validation-Tools)