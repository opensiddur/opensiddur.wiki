Bibliographic entries are required for all new sources that are entered into the database. Bibliographic entries are accessible through the [`/api/data/sources`](http://dev.jewishliturgy.org/api/data/sources)  REST API.

The following is an example bibliographic entry for a book with multiple editors: 
```xml
<tei:biblStruct xmlns:tei="http://www.tei-c.org/ns/1.0">
  <tei:monogr>
    <tei:title>The Westminster Leningrad Codex</tei:title>
    <tei:editor>
      <tei:name>Shemu'el ben Ya'akov</tei:name>
    </tei:editor>
    <tei:editor>
      <tei:name>Aharon ben-Mosheh ben-Asher</tei:name>
    </tei:editor>
    <tei:editor>
      <tei:name>Stephen K. Salisbury</tei:name>
    </tei:editor>
    <tei:editor>
      <tei:name>Kirk E. Lowery</tei:name>
    </tei:editor>
    <tei:editor>
      <tei:name>Christopher V. Kimball</tei:name>
    </tei:editor>
    <tei:edition>v.4.16</tei:edition>
    <tei:imprint>
      <tei:publisher>
        J. Alan Groves Center for Advanced Biblical Research
      </tei:publisher>
      <tei:pubPlace>Glenside, PA</tei:pubPlace>
      <tei:date>30 Apr 2012</tei:date>
      <tei:distributor>
        Christopher V. Kimball
        <tei:ref type="url" target="http://www.tanach.us/Tanach.xml">via web site</tei:ref>
        <tei:date type="access">2012-06-07</tei:date>
      </tei:distributor>
    </tei:imprint>
  </tei:monogr>
  <tei:note type="copyright">
    The transcriber has released the text "without restriction." A copy of the license is in our
    <tei:ref type="url" target="https://github.com/opensiddur/opensiddur/blob/master/sources/tanach/WLC/License.html">source code repository</tei:ref>.
   </tei:note>
</tei:biblStruct>
```

Bibliographic entries may also include one or more authors (`tei:author`).

If a scan is available of the source, the bibliographic entry should include links to the scan. The form is:
```xml
<tei:relatedItem type="scan" target="http://link.to/main.page/of.book" targetPattern="http://link.to/book/getpage={$page}"/>
```

The `target` attribute references the entire book. The `targetPattern` URL gives a pattern for referencing individual pages. The `{$page}` string is automatically replaced by the page number and may appear anywhere in the `targetPattern` URL.