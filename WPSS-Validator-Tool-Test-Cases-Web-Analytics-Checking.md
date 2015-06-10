# Web Analytics
The Web analytics checking module of the WPSS Validation Tool performs a number 
of checks on the encoding of Web pages. The Validation Tool uses a profile of te
st cases to determine which checks to perform and report on.    

## Web Analytics Profiles
The WPSS Validation Tool uses a profile to specify the list of test cases to che
ck and report on. 
The profiles referred to are:
* TBS Web Analytics - Standard on Privacy and Web Analytics test cases.
* None - no web analytics checking

A list of test cases is outlined in the following pages. 
TBS Web Analytics - Standard on Privacy and Web Analytics test cases 
This profile contains test cases for the Standard on Privacy and Web Analytics.

### WA_GA
|||
|----------------|---------------|
| Description | Google Analytics
| Checks For | The presence of Google web analytics code.

### WA_ID
|||
|----------------|---------------|
| Description | Web Analytics De-Identification
| Checks For | The use of the anonymize IP feature of Google web analytics on Web pages that use Google web analytics.
| Does Not Check | Other web analytics packages.

