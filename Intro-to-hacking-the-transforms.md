# What is it?

The transforms comprise the chain of code that converts JLPTEI XML to other formats for editing or display. As of now, they are primarily geared toward converting the XML code into HTML for consumption by web browsers. Future transforms may be made to output TeX or PDF files. Transforms may also be used for output and input of intermediate forms that are conducive to editing.

# Prerequisites

This document assumes you have successfully cloned and built a copy of the source code, as described in [[Building]]. A general introduction to the technologies used is in [[Intro to Hacking]].

# Where's the code?

The Open Siddur transform code is located in the [`opensiddur-server/src/transforms`](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/transforms) directory. Transforms are stored in XQuery modules, which are usually named by the transform stage. Common functions are stored in shared modules in the [`opensiddur-server/src/modules`](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/modules) directory. The transforms are driven by the [`format.xqm` module](https://github.com/opensiddur/opensiddur/tree/develop/opensiddur-server/src/modules/format.xqm)

# Code structure

TODO: say something here about typeswitch transforms

# Transform chain

TODO: describe the chain here