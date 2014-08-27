# What is it?

The transforms comprise the chain of code that converts JLPTEI XML to other formats for editing or display. As of now, they are primarily geared toward converting the XML code into HTML for consumption by web browsers. Future transforms may be made to output TeX or PDF files. Transforms may also be used for output and input of intermediate forms that are conducive to editing.

# Prerequisites

This document assumes you have successfully cloned and built a copy of the source code, as described in [[Building]]. A general introduction to the technologies used is in [[Intro to Hacking]].

# Where's the code?

The Open Siddur transform code is located in the [`opensiddur-server/src/transforms`](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/transforms) directory. Transforms are stored in XQuery modules, which are usually named by the transform stage. Common functions are stored in shared modules in the [`opensiddur-server/src/modules`](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/modules) directory. The transforms are driven by the [`format.xqm` module](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/modules/format.xqm)

# Code structure

Most of the code is structured as **typeswitch transforms**, a pattern that looks something like this:
```XQuery
declare function ns:ts-transform(
    $nodes as node()*,
    $params as map
    ) as node()* {
    for $node in $nodes
    return
        typeswitch($node)
        case document-node() return document { ns:ts-transform($node/node(), $params) }
        (: do special processing for each element here :)
        case element(tei:example) return ns:process-tei-example($node, $params)
        (: ... other elements ... :)
        case text() return $node
        default return $node
}; 
``` 

The typeswitch transform pattern is discussed in the [XQuery Wikibook](http://en.wikibooks.org/wiki/XQuery/Typeswitch_Transformations).

The `$params` parameter is a map of parameters that operates similarly to tunneled parameters in XSLT. It allows contextual settings to be sent down to subsequent function calls that are more than one function call away. Conventionally, only a few (and preferably one!) functions will change the value of any parameter. Parameter names are prefixed with the namespace prefix of the module that manages them. For example, the parameter named `combine:settings` (and accessed in code as `$params("combine:settings")`) is used in [`combine.xqm`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/combine.xqm) to hold the current active settings from all `tei:link[@type="set"]` elements.

Every transform has a document entry point similar to this one from [`flatten.xqm`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/flatten.xqm):
```XQuery
declare function flatten:flatten-document(
    $doc as document-node(),
    $params as map
    ) as document-node() {
    common:apply-at(
        $doc,
        $doc//(j:concurrent|j:streamText),
        flatten:flatten#2,
        $params
     )
}; 
```
This is the entry point to the transform as called from `format.xqm`. It must always take a document node, and that document node, in general, is the result of the previous stage in the transform.

## A note on XSLT vs XQuery

You might ask why to go through all the trouble to use an XQuery solution for transformation, where XSLT seems more appropriate. In fact, the original version of the transforms (from the proof of concept and 0.4 series of the Open Siddur server) were written in XSLT. 

The XQuery solution is being used now for a number of reasons:
 * XQuery is natively supported in the database. XSLT goes through a third party application (Saxon). Every time an XSLT transform is called, in-memory copies are made, resulting in some inefficiencies.
 * XQuery functions written for the database are inaccessible in XSLT. That results in some duplication of code between the XSLT and XQuery variants.
 * XSLT can't do indexed database queries directly, at least not without the overhead of an HTTP call.
 * The hacks required to get around the above became hard to maintain. 

# Transform chain

The transform chain is controlled by [`format.xqm`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/modules/format.xqm). It is a multistage process, where each stage performs a discrete function and passes its results on to the next stage. The results of each stage are cached in `/db/cache`. If an up-to-date cached copy of the transformation exists, the transform is not run and the cached copy is returned. The chain consists of the following steps:

 1. **[`phony-layer`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/phony-layer.xqm)**: converts some stand-off markup, such as settings, conditionals, and annotations into concurrent layers. 
 1. **[`parallel-layer`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/parallel-layer.xqm)**: only runs on linkage documents. Converts a linkage document into two copies of the original document, with additional layers representing the parallelism. Each copy focuses on one side of the parallelism.
 1. **[`flatten`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/flatten.xqm)**: Convert the markup contained in each concurrent hierarchy into a flattened markup, where each element that contains content from the streamText is represented by (empty) start and ending markers.
 1. **[`merge`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/flatten.xqm)**: Merge and sort the flattened concurrent hierarchies together, forming one merged combination of all the flat hierarchies and references to the streamText.
 1. **[`resolve`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/flatten.xqm)**: resolve the references to the streamText in the merged hierarchies, replacing them with the content of the streamText. External references are not resolved.
 1. **[`unflatten`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/unflatten.xqm)**: Unflatten the resolved hierarchies, producing a new hierarchical XML tree that contains all of the concurrent hierarchies. 
 1. **[`combine`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/combine.xqm)**: Process through a file, expanding all external references and processing the stand-off markup that was expanded in the phony-layer stage, including annotations and conditionals.
 1. **[`compile`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/compile.xqm)**: Compile back matter lists from the combined file, including credit lists, bibliographies, and license statements.
 1. **[`html`](https://github.com/opensiddur/opensiddur/blob/develop/opensiddur-server/src/transforms/tohtml.xqm)**: Convert the compiled XML into HTML. Reorder elements when necessary.
