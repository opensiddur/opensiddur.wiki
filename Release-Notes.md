# Installation
Interested developers should follow the instructions at [[Building]] to download the source code from git. More information about how to read the source is being compiled at [[Intro to hacking]], along with the other Intro to hacking-style documents (see [[Home]]).
You may also try the demo as a service at https://app.opensiddur.org/api

# Server version 0.14.0
Version 0.13.4 is a server-only release. The available user interfaces are:
 * the [opensiddur-compiler](https://github.com/opensiddur/opensiddur-compiler) project, which implements a UI for viewing and compiling documents in the Open Siddur server.
 * the [opensiddur-client] (https://github.com/opensiddur/opensiddur-client) project, which implements a minimum editing and compiling client. (*deprecated*)
 * the [transliteration demo] (https://app.opensiddur.org/apps/opensiddur-demos/translit/index.html). 

Please help us develop a user interface that supports our full feature set. We need your help to make it happen faster!

API documentation is in the source code at `opensiddur-server/src/api`. The function documentation is also available online. See below.

### New in 0.14.0 (Production)
* Upgrade to eXist 6.0.1, bringing the backend database to the current released version.
* Some bug fixes 
* New command line client [`./python/os.py`](https://github.com/opensiddur/opensiddur/blob/develop/python/os.py). 
  * Can operate most of the Open Siddur server APIs from the command line. To see options, use `./python/os.py -h`.
  * Defaults operations to the pre-production (dev) server.
* Change to schema: `tei:anchor` elements can:
  * only be referenced externally if declared as `type=external`
  * only be referenced once unless declared as `type=canonical`

# Server version 0.13.4

### New in 0.13.4
* Fix log4j vulnerability in eXist by upgrading to 4.8.0 and in testing by upgrading log4j directly (#227)

### New in 0.13.3

Maintenance:
* Logging should always show the instance name in the log
* Install from master-branch should automatically create ssh keys, otherwise, it will get stuck (bug fix)

### New in 0.13.2

New features:
* Translation linkages API that allows finding what translations exist and which documents they link to.

Maintenance:
* Alerting for failed consistency checks (backups)
* Removal of stale ssh keys from Google Cloud whenever a release is made
* Running VMs now auto-update

### New in 0.13.1
This is a maintenance release, where most of the changes were internal.

New features:
* A new validation API has been added, allowing REST POST requests to be used to validate a document as if it had been PUT or POSTed into the database.

RTB changes:
* CI/CD has been changed from Travis CI to Github actions.
* All tests have been consolidated from the 3 prior test suites (Legacy XML, XQSuite, Scala) to the Scala testing framework.

### New in 0.13.0 
This version includes all fixes originally scheduled for [v0.12.2](https://github.com/opensiddur/opensiddur/milestone/24?closed=1) in addition to major changes for [v0.13.0](https://github.com/opensiddur/opensiddur/milestone/26?closed=1).

Notable are these major changes:
* Runs on eXist 4.7.1 (the latest in the 4.x series)
* XQuery and XUpdate requests will no longer be allowed via the REST interface in production servers (#179)
* The internal naming scheme of resources has changed significantly and is now more consistent between all data types (#173)
* There is a new document index to speed up document lookups by name and translations between API names of resources and resource names.
* Code testing is now moving to a new framework based on ScalaTest. This avoids a number of issues with both on-database testing frameworks, including non-extensibility and issues where certain errors would cause test failures to be unreported. Most, but not all, tests have been migrated.
* There are breaking schema changes. The UI app at [app.opensiddur.org](https://app.opensiddur.org) will no longer be supported.
A new (read-only, for now) [compiler](https://github.com/opensiddur/opensiddur-compiler) is coming soon.

### New in 0.12.1

This is a maintenance release, which includes:
 * Upgrade to eXist 4.6.1
 * Daily backup of the entire database to Google Cloud Storage (issue #186)

### New in 0.12.0
 * Releases are now controlled by a CI/CD pipeline using [Travis CI](http://travis-ci.com) and deploying to [Google Cloud](http://cloud.google.com). See [Project:CICD tickets](https://github.com/opensiddur/opensiddur/labels/Project%3ACICD)
 * We are now in a transition to a somewhat different format of JLPTEI `streamText`s that does not rely on segmentation. The changes so far do not introduce backwards incompatibility. See [Project:JLPTEI2 tickets](https://github.com/opensiddur/opensiddur/labels/Project%3AJLPTEI2)

### New in 0.11.1
 * This release adds some new annotation APIs that allow POSTing (adding or editing) individual notes to an annotation file without editing the entire file.

### New in 0.11.0
 * This release is to upgrade the eXist backend to v4.3.1 from v2.2.0 and to upgrade other backend libraries such as Hebmorph. The code is not backwards compatible to older versions of the database.
 * For an important issue with testing, see issue #156
 * Change server defaults to use HTTPS instead of HTTP

### New in 0.10.2
 * Outlining feature schema and API. Outlining allows you to select which files will be included in other files, then automatically generate the hierarchy including files by "executing" the outline.

### New in 0.10.1
 * Bug fixes for #74, #148, and #150
 * Transliterator integration with the `opensiddur:transliteration` feature controlling whether transliteration is active and what table should be used.

### New in 0.10.0
* Bibliography API to find which pages of a source have already been transcribed: `/api/data/sources/{SOURCE}/pages`
  * `tei:extent`/`tei:measure` added to the sources schema
* New conditional definitions search API to find conditional definitions specifically by type or name
* Documents can now declare their status
* Introduce a new type of `tei:ptr` in streamText elements with `@type=inline`. Inline ptrs request inclusion of the streamText from another document without the hierarchy.
* Backwards incompatible schema changes:
  * `@status` removed from the schema, replaced with `@j:docStatus`
  
### New in 0.9.0

* Force notes files to be named according to their annotation type. Remove the `tei:idno` element in annotations that defines the annotation type (backwards incompatible)
* Bug fixes:
  * Make saving without a title illegal in the schema
  * Do not consider non-fatal schematron errors (warnings) to be fatal errors
  * Only consider `tei:titleStmt/tei:title` when sorting documents in lists
  * Correct error where `flatten:display()` would only remove links to set annotations. 
   
### New in 0.8.1

* In sources documents, `tei:relatedItem` has been removed. Instead, scan locations are identified by `tei:idno`, where `@type` indicates the archive that the ID belongs to. `archive.org` and `books.google.com` are supported archives. Generic archives can be pointed to by using `type="uri"` and `{page}` replaces the page number. 

### New in 0.8.0

* Support for background compilation using a POST query to `/api/data/original/.../combined`, which returns a background job id.
* Support for a new jobs status API which allows searching over running and completed jobs and returns the current status of a job, given its id.
* Improved search speed
* Multiple bug fixes involving URIs with special characters. Requires renaming files within the database.
* New support for generic responsibilities (tei:respStmt/tei:resp) in bibliographies.

### New in 0.7.6

* Support for selecting a style in the transform
* New API to find changes by type, contributor, and date
* Bug fix for compiling of documents with some types of inclusions that would fail in in 0.7.5 and below.

### New in 0.7.5

* Support for compiling and linking annotation documents
* Non-backwards compatible schema changes: 
  * The `@status` attribute has been removed from `tei:availability`. It is redundant with the license link.
  * The layout of `tei:sourceDesc` has been changed. It is now also valid vanilla TEI. It also has a straightforward way to point to transcription sources.

### New in 0.7.4

* Processing of settings and conditionals
* Improved processing of parallel texts

### New in 0.7.3

* Processing of parallel text linkages in the original data API.
* Upgrade path between releases

### New in 0.7.2

* Some bugfixes required for our client to work correctly. All tests now pass, including the long-time known failure from version 0.6.3. This paves the way for the use of the reference index in future releases.
* The contributor API now supports querying access rights
* A new compilation step in the TEI to HTML transform that adds licensing, contributor information, and bibliography. 

### New in 0.7.1
There were major changes in the directory structure and build system between 0.7.0 and 0.7.1.
There have also been changes to the expected HTTP paths for the APIs. If the API is not behind a reverse proxy, it is now accessible at `/exist/restxq/api`. Using a reverse proxy is recommended.

* The original texts API supports a reverse transform to convert flattened-form JLPTEI to valid concurrent-form JLPTEI. To use it, HTTP PUT to `/api/data/original/$name/flat`.

### New in 0.7.0
If you are upgrading pre-0.6.4 existing sources, note that were two changes in one of our dependencies (TEI) that require action on your part:

 1. If you do not have an installation of LaTeX, you need to symbolic link `lib/fake_xelatex` to `/usr/local/bin/xelatex` (or another place in the path). Open Siddur's use of TEI Roma does not currently require LaTeX as a dependency, but TEI Roma checks for its presence anyway and refuses to run if it does not find a `xelatex` executable. 
 1. Roma2 needs to be in the path. Symbolic link `lib/tei/Roma/roma2.sh` into a directory in the path, such as `/usr/local/bin`. 

* The original texts API at `/api/data/original` supports a number of new outputs for the resource `$name`:
    * `/api/data/original/$name/flat` returns an XML structure with concurrent hierarchies flattened
    * `/api/data/original/$name/combined?transclude=false` returns an XML structure with concurrent hierarchies combined into one XML hierarchy and no other resources transcluded
    * `/api/data/original/$name/combined?transclude=true` returns an XML structure with concurrent hierarchies combined into one XML hierarchy and other resources that are referenced are transcluded in place
    * Calling `/api/data/original/$name/combined?transclude=true` with an `Accept` header that requests `application/xhtml+xml` or `text/html` (at a higher priority than `application/xml` or 'text/xml`) should return an HTML5 version of the combined hierarchies, however, due to [an incomplete feature in eXist-db](http://sourceforge.net/mailarchive/message.php?msg_id=30646766), a temporary (and otherwise undocumented) API is being provided at `/api/data/original/$name/html` for HTML output. 

Note that these transformations do take a considerable amount of time, particularly if `transclude=true` is used. The results are aggressively cached, so future calls that require the same documents will not require as long of a wait.

A future version will schedule caching of resources at save time. 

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
* Access to the eXist 2.0 dashboard and online documentation pages: To generate the documentation in your local installation, go to http://localhost:8080/apps/dashboard/index.html and log in using the username "admin" and the admin password you selected at installation. Then, go to the "Function documentation" app and press "regenerate" ; You can also see the documentation at https://app.opensiddur.org/apps/fundocs . The modules with URIs beginning http://jewishliturgy.org/api are the API modules.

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

# Develop branch (next release, in progress)
* Upgrade to eXist 4.40, closes #162