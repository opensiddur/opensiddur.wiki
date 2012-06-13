#Server version 0.6.0

##Installation
Interested developers should follow the instructions at [[Building]] to download the source code from git. More information about how to read the source is being compiled at [[Intro to hacking]].
You may also try the demo as a service at http://dev.jewishliturgy.org:8080/api
##Upgrade path
Because this is a tech demo release, no upgrade path will be provided. It is recommended that you uninstall, then reinstall the database.
##User interfaces
Version 0.6.0 is a server-only release. The only available user interface is the [transliteration demo] (http://dev.jewishliturgy.org:8080/code/apps/translit/translit.xql).
##Supported APIs:
API documentation is in the source code at `code/api`.

### New in 0.6.0
* Original data editing, in JLPTEI with concurrent hierarchy layers
    + includes schema-based validation of input
    + URIs are now "cool" in the sense that they reflect the title of the document 

### From 0.5.1:
* Transliteration schema editing
* Transliteration demo
* User management
* Group management
* Session-based login

##Notes
* The JLPTEI schema has been redesigned to simplify editing. Because of that, all the transforms that worked in version 0.4.x no longer work. The 0.6 series intends to restore their functionality, and provide multiple paths for import and export. 
* A bug in the Jetty servlet container has been causing the database to fail with "Too many open files" errors after some time in operation. The bug was fixed in the latest version of Jetty shipped with eXist, so it should be fixed.