#Server version 0.6.6

##Installation
Interested developers should follow the instructions at [[Building]] to download the source code from git. More information about how to read the source is being compiled at [[Intro to hacking]].
You may also try the demo as a service at http://dev.jewishliturgy.org/api
##Upgrade path
Because this is a tech demo release, no upgrade path will be provided. It is recommended that you uninstall, then reinstall the database.

If you are upgrading pre-0.6.4 existing sources, note that were two changes in one of our dependencies (TEI) that require action on your part:

 1. If you do not have an installation of LaTeX, you need to symbolic link `lib/fake_xelatex` to `/usr/local/bin/xelatex` (or another place in the path). Open Siddur's use of TEI Roma does not currently require LaTeX as a dependency, but TEI Roma checks for its presence anyway and refuses to run if it does not find a `xelatex` executable. 
 1. Roma2 needs to be in the path. Symbolic link `lib/tei/Roma/roma2.sh` into a directory in the path, such as `/usr/local/bin`. 

##User interfaces
Version 0.6.6 is a server-only release. The only available user interface is the [transliteration demo] (http://dev.jewishliturgy.org/code/apps/translit/translit.xql). Please help us develop a user interface that supports our feature set.

##Supported APIs:
API documentation is in the source code at `code/api`. The function documentation is also available online. See below.

### New in 0.6.6

* Dictionaries API and schema: a new API and schema for dictionaries (word-definition lists). 
* A longstanding bug, where the REST API would not work correctly under Firefox has now been fixed. This bug in eXist resulted in the transliterator malfunctioning on Firefox.
* Downgrade of hebmorph: An issue, described on the mailing list [here] (https://groups.google.com/forum/?fromgroups=#!topic/opensiddur-tech/4xkwWJJ-vGI) forced a downgrade of Hebmorph to an older commit. If you know how to handle the issue, please help.

### New in 0.6.5
* Styles API: new API for handling data and metadata for CSS styles. A TEI-like XML document holds the metadata and a JLPTEI-specific j:stylesheet element that holds the data. The format is extensible to other stylesheet languages, eg, if we decide to use XSL-FO in the future.
* Updated hebmorph to keep updated with upstream.

### New in 0.6.4
* Conditional data API: a new API and XML schema for documents that define the expression of conditions when text should be included or excluded.
* Additional code changes from 0.6.3 to account for changes to the eXist 2.0 function modules APIs.
* Using git flow for organizing the git repository/source control. 
* Access to the eXist 2.0 dashboard and online documentation pages: To generate the documentation in your local installation, go to http://localhost:8080/apps/dashboard/index.html and log in using the username "admin" and the admin password you selected at installation. Then, go to the "Function documentation" app and press "regenerate" ; You can also see the documentation at http://dev.jewishliturgy.org/apps/fundocs . The modules with URIs beginning http://jewishliturgy.org/api are the API modules.

### New in 0.6.3
* Translation Linkage API: a new API and XML schema for translation linkages/any parallel text.
    + Linkage documents are allowed free text in front and back matter
    + Linkage documents are expected to link text from any two original documents
* Major code refactor: A lot of repeated API code has been refactored. Many unused files have been removed (although some may return in the future).

#### Known test failure
* The new reference index module has 1 test failure. It is definitely caused by a bug in eXist, but I do not know yet how to make a test case for it. If you would like to help, send email to opensiddur-tech. The module is unused in this version, so the test failure can be safely ignored.

### From 0.6.2
* Annotation API: annotation data includes notes, interpretive categories, grammatical data, and cross references
    + Follows the same paradigm as the original data API

### From 0.6.1
* Bibliographic data editing
    + Follows the same paradigm as the original data API
* STML conversion service API at http://dev.jewishliturgy.org/api/demo/stml . Open Siddur STML has been rewritten, with new guidelines (see https://github.com/opensiddur/opensiddur/wiki/Open-Siddur-Guidelines-for-Transcription). There have also been some improvements to the XSLT and XQuery versions of the [[Grammar parser]], although it is quite slow, particularly on large text files. The conversion API will not (yet) introduce files directly into the database, but the files that are output should be able to be entered into the database (with the exception of annotation files, because the annotation files API will not be in the server until milestone 0.6.2).

### From 0.6.0
* Original data editing, in JLPTEI with concurrent hierarchy layers
    + includes schema-based validation of input
    + URIs are now "cool" in the sense that they reflect the title of the document 

#### Additional Notes
* The JLPTEI schema has been redesigned to simplify editing. Because of that, all the transforms that worked in version 0.4.x no longer work. The 0.6 and 0.7 series intends to restore their functionality, and provide multiple paths for import and export. 
* A bug in the Jetty servlet container has been causing the database to fail with "Too many open files" errors after some time in operation. The bug was fixed in the latest version of Jetty shipped with eXist, so it should be fixed as.

### From 0.5.1:
* Transliteration schema editing
* Transliteration demo
* User management
* Group management
* Session-based login