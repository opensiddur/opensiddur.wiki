This section describes documents that are called "original texts", and are accessible through [`/api/data/original`] (http://dev.jewishliturgy.org/api/data/original). 

An "original text" contains the actual text and its structure from any source: it may be a thousand year old text, the text of a translation, or a newly composed prayer. The original text document does not store the segment-level linkages between a text and any other. For example, if the document has the text of a translation, it will simply contain the translated text, but not say what text translates what parts of another text.

In general, documents are organized by parts of the service. Unless they are substantially different, different versions of a prayer from different sources should be combined in the same document. How to do that will be specified in a later tutorial.

The features of an original text are shown, by example, below:
```xml
<tei:TEI 
  xmlns:tei="http://www.tei-c.org/ns/1.0"
  xmlns:j="http://jewishliturgy.org/ns/jlptei/1.0"
  xml:lang="en"
  >
  <tei:teiHeader>
```

The full header is as described in [[part 3|JLPTEI 101: 03: File outline]].

```xml
  </tei:teiHeader>
  <tei:text>
    <j:streamText xml:id="stream">
```

The `j:streamText` element contains a minimally structured stream of text. An `xml:id` attribute is recommended so the entire stream can be referenced externally.

```xml
      <tei:seg xml:id="seg1">This is a segment of text.</tei:seg>
      <tei:seg xml:id="seg2">
        <tei:w xml:id="seg2w1">A</tei:w>
        <tei:w xml:id="seg2w2">segment</tei:w>
        <tei:w xml:id="seg2w3">broken</tei:w>
        <tei:w xml:id="seg2w4">up</tei:w>
        <tei:w xml:id="seg2w5">by</tei:w>
        <tei:w xml:id="seg2w6">words</tei:w>
        <tei:pc xml:id="seg2pc7">-</tei:pc>
        <tei:w xml:id="seg2w8">and</tei:w>
        <tei:w xml:id="seg2w9">punctuation</tei:w>
        <tei:pc xml:id="seg2pc10">.</tei:pc>
      </tei:seg>
```

The segment (`tei:seg`) is the basic unit of text in Open Siddur. Splitting text into segments is something of an art. In general, one segment should contain a minimal unit of meaningful text, which may be as small as one word. It will only rarely exceed ten words. In the biblical text, which is parsed into segments automatically according to its cantillation, the average number of words per segment is 3.4. The 25th percentile is 3 and the 75th percentile is 4.  

An `xml:id` attribute is required for all elements that are children of `j:streamText`, to assure that the elements can be referenced internally and externally. 

```xml
      <tei:seg xml:id="seg3">
        This segment has a choice between
        <tei:choice>
          <j:written>ktiv</j:written>
          <j:read>kri</j:read>
        </tei:choice>
        .
      </tei:seg>
```

Segments may contain small units of structure, such as different options for read/written, as appears in Tanach, represented by the `j:read` and `j:written` children of the `tei:choice` element.

```xml
      <tei:ptr xml:id="ptr1" target="#seg5"/>
      <tei:ptr xml:id="ptr2" target="#range(seg3,seg5)"/>
      <tei:ptr xml:id="ptr3" target="/data/original/Genesis%201#seg7"/>
      <tei:ptr xml:id="ptr3" target="/data/original/Genesis%201#range(seg10,seg30)"/>
```

The `tei:ptr` element indicates that text from another location should be transcluded at its position. Four examples are provided here. 

In the first, a segment from the same file (the segment with `xml:id="seg5"`) is transcluded, such that its text will appear at that location. 

In the second, a `range` reference is made to indicate that the text and structure from `seg3` to `seg5`, inclusive should be included at that location. 

The third and fourth references are external references to other documents. The reference must be a valid URI, so, for example, spaces and other special characters must be escaped (eg, the space is `%20`). The paths to the other documents are the API paths without the `/api` prefix.

```xml
      <tei:milestone xml:id="ms1"/>
```

The `tei:milestone` element marks a position with its `xml:id` attribute and contains no text. It is recommended, but not required, that range references be anchored at milestone positions. 

```xml
    </j:streamText>
  </tei:text>
</tei:TEI>
```