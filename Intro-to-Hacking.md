This page introduces the interested programmer to the Open Siddur code base.  This document assumes interest in the source code behind the Open Siddur technology and familiarity with common programming terms.  If you're interested in transcribing texts.

**Note: This document is in a very rough state.  The information in it should be correct, but following it may not be smooth sailing.  If you see something blatantly wrong, please complain!**

#Joining the project

Optionally, you may fill out [our survey form] (http://opensiddur.org/contribute/join-us) and/or [join the opensiddur-tech email list] (http://groups.google.com/group/opensiddur-tech/).  A second email list, [opensiddur-dev] (http://groups.google.com/group/opensiddur-dev/), sends automated messages after each code commit.

#Trying it out

To familiarize yourself with the (user-facing) work that has been done already, check out our [[demos]].

#Obtaining and building the source

To obtain the source code and build a local copy of the database and software, see [[Building]].

#Project structure

To learn what components are in the Open Siddur and locate their source code, see [[Architecture]]. The issue tracker serves as a TODO list. Note that the order of feature development listed on the milestones page is not set in stone. If you have a particular interest in any aspect of the project, please let us know.

A number of projects are marked with the [independent tag] (https://github.com/opensiddur/opensiddur/issues?labels=Independent&milestone=&page=1&state=open). These projects do not require delving deeply into the source code, and may be good jumping-off points. They also have a smaller learning curve.

#Technologies

The following are helpful links for learning about the technologies we use:

##XSLT 2.0
* The [XSLT 2.0](http://www.w3.org/TR/xslt20/) specification.
* The [XPath 2.0 Functions and Operators] (http://www.w3.org/TR/xpath-functions/) specification

##XQuery 1.0 and 3.0
* The [XQuery Wikibook] (http://en.wikibooks.org/wiki/XQuery).
* The [XQuery 1.0] (http://www.w3.org/TR/xquery/) specification
* The [XQuery 3.0] (http://www.w3.org/TR/xquery-30/) specification
* The [XPath 2.0 Functions and Operators] (http://www.w3.org/TR/xpath-functions/) specification

##XForms 1.1
* Micah Dubinko's [XForms Essentials] (http://xformsinstitute.com/essentials/browse/book.php).
* The [XForms Wikibook] (http://en.wikibooks.org/wiki/XForms).
* The [XRX Wikibook] (http://en.wikibooks.org/wiki/XRX).
* The [XForms 1.1] (http://www.w3.org/TR/xforms11/) specification.

##TEI/JLPTEI XML
* The [TEI P5 Guidelines] (http://www.tei-c.org/release/doc/tei-p5-doc/en/html/index.html).
* [TEI By Example] (http://tbe.kantl.be/TBE/)
* The JLPTEI extension specification (currently undergoing review, documentation location will be updated).

##eXist
* The main [eXist documentation] (http://exist-db.org/documentation.html) page.
* Searchable [eXist functions reference] (http://demo.exist-db.org/xquery/functions.xql).

There are also projects available that require Java or Python skills.

#Coding style and documentation
A copy of the generated code documentation is available [http://jewishliturgy.org/doc/code online]. The online documentation usually lags behind the current head revision on git by a few revisions.

If you're interested in coding XSLT for the project, check out our '''draft''' [[XSLT Coding Conventions|coding conventions]].

Some parts of the project code are separable and usable on their own.  These include:
* the [automated transliterator] (http://dev.jewishliturgy.org:8080/code/apps/translit/translit.xql)
* the [XSLT Grammar Parser] (correct-this-link-when-the-docs-move)
* a [script] (https://github.com/opensiddur/opensiddur/tree/master/setup/makedb.py) to turn any directory in a filesystem into a "backup" that can be "restored" into the [http://www.exist-db.org eXist database], with control over excluded files and user and group ownership and permissions.

#Web applications

Development on the web applications is in the early stages. In order to participate, you will want to have your own development copy of the database.

We are actively looking for user interface coders. If you are interested, talk to us!
