Every JLPTEI file that contains data follows the same basic format: A header which contains metadata about the file and its source, and the content portion which follows it.

This section describes the header and its container, the `tei:TEI` element, by example.

```xml
<tei:TEI 
    xmlns:tei="http://www.tei-c.org/ns/1.0"
    xmlns:j="http://jewishliturgy.org/ns/jlptei/1.0"
    xml:lang="he">
```

Every document is enclosed in a `tei:TEI` root element. The `xml:lang` parameter is required. It defines the main language of the document using the abbreviations in the ISO 639 language code list. 

```xml
    <tei:teiHeader>
```

The header is a required part of every document.

```xml
        <tei:fileDesc>
```

The file description is a required part of every document. It contains a `tei:titleStmt` that specifies the document title and responsibility information and a `tei:publicationStmt` that specifies information about this publication and licensing.

```xml
            <tei:titleStmt>
                <tei:title type="main" xml:lang="he">אִיּוֹב א</tei:title>
                <tei:title type="alt" xml:lang="en">Job 1</tei:title>
```

Each document may have one main title (`tei:title` with `type="main"`) and one subtitle (`tei:title` with `type="sub"`). The document may also have alternate titles, for example, translations or transliterations that will help in searching for the document (`tei:title` with `type="alt"` and `xml:lang` specifying the language of the translation), as shown in the example above. 

```xml
                <tei:respStmt>
                    <tei:resp key="trc">Transcribed by</tei:resp>
                    <tei:name ref="/data/user/Christopher.Kimball">Christopher Kimball</tei:name>
                </tei:respStmt>
```

The `tei:respStmt` elements are where responsibility is claimed for the content of the file. The `tei:resp/@key` attribute defines the type of responsibility being claimed, using codes defined by [LOC] (http://www.loc.gov/marc/relators/relacode.html). A text description of the code included. The `tei:name/@ref` attribute of responsibility claims always points to a contributor definition file. Unless responsibility is being assigned to a third party, an editor will usually not touch this, as editing responsibility is assigned automatically to the author. 

Note that when editing, previous assignments of responsibility cannot be removed.

```xml
            </tei:titleStmt>
            <tei:publicationStmt>
                <tei:availability status="free">
                    <tei:licence target="http://www.creativecommons.org/publicdomain/zero/1.0"/>
                </tei:availability>
```

The `tei:availability` element defines the licensing status of the document. `status="free"` is used for public domain and CC0 documents only, `status="restricted"` is used for all other licenses. `tei:licence` defines the license (British spelling, licence) that applies to the document. The `target` attribute may only have one of the following values:
 * CC0: http://creativecommons.org/publicdomain/zero/1.0
 * CC-BY: http://creativecommons.org/licenses/by/3.0
 * CC-BY-SA: http://creativecommons.org/licenses/by-sa/3.0 

A license applies to the entire document. At this time, you cannot mix different licenses in different documents. Changes to the license are allowed only by the original user who started the document, and only if no other user has contributed to the document.

```xml
                <tei:distributor>
                    <tei:ref target="http://opensiddur.org">Open Siddur Project</tei:ref>
                </tei:distributor>
```

The `tei:distributor` tag will usually reference Open Siddur.

```xml
                <tei:date>2013-05-26</tei:date>
```

The date of the file is the date it was started.

```xml
            </tei:publicationStmt>
            <tei:sourceDesc>
                <tei:link type="bibl" target="#text /data/sources/The%20Westminster%20Leningrad%20Codex"/>
```

The `tei:sourceDesc` is required, and it contains `tei:link` elements, with `type="bibl"` that point from a section of text within the document to a bibliographic source. 

```xml
            </tei:sourceDesc>
        </tei:fileDesc>
        <tei:revisionDesc>
```

The `tei:revisionDesc` section contains a log of who changed the document. It may not be edited manually.

```xml
            <tei:change type="created" when="2013-05-26+04:00">Document created from template</tei:change>
        </tei:revisionDesc>
    </tei:teiHeader>  
```

All other data goes below the header. The types of data are document-specific, and will be covered in future tutorials.

```xml
</tei:TEI>
```