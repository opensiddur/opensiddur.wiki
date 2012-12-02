#Introduction

A goal of the Open Siddur Project is to serve Jewish liturgy and related work (translations, commentaries, etc.) from a database of freely-licensed and Public Domain content. To this end, we are involved in transcribing this content, proofreading transcriptions, marking-up any additional semantic data, and finally, encoding the work in a format that can be stored and retrieved from our database.

The collaborative transcription, proofreading, and tagging environment for our transcriptions is taking place at Wikisource. We have not yet formalized on a schema for marking-up semantic data using a standard set of Mediawiki tags and templates. Whatever schema we come up with should be an adaptation of the tagging features indicated below for our legacy text markup language, STML.

STRML is a text markup language derived from the [Sacred Texts Markup Language] (http://www.sacred-texts.com/volun.htm) used by the [Internet Sacred Text Archive] (http://sacred-texts.com). STML may still be used for text transcriptions. Until we have a standard MediaWiki macro set or have developed a UI, STML is still the best way to get data into Open Siddur. 


#General Rules of Transcription

## RULE #1: TRANSCRIBE EXACTLY WHAT YOU SEE.  (NEVER TRANSCRIBE "FROM MEMORY.")
First and foremost, when transcribing text make sure that the text corresponds exactly to what you see in the document image. 

There are a lot of minor textual variants. We need to keep track of which ones come from which historical editions of any particular text, especially when transcribing Jewish liturgy.

All of the English transcriptions begin with text that was automatically recognized from the image by optical character recognition (OCR). The primary job of a transcriber of English text is to correct the OCR-ed text to conform to the text in the original page scan and to follow some simple conventions. For Hebrew transcriptions, we have not yet found OCR software that works reliably enough with voweled text to be usable. The transcriber must therefore type the on screen text into the wiki window.

Besides this overarching rule, there are some additional conventions we use to prepare transcriptions for encoding. While we suggest reading all of these rules before beginning your transcription, you can also consult these rules as you transcribe.

## Rule #2: Use the most specific tag for the purpose. 

For example, if you see inline transliteration in _italics_, mark it up using `{translit ...}` instead of just `<i>...</i>`.

#Tags and Other Formatting Rules

Aside from the text itself, we use a small number of tags, which provides our automated processing software with the very important information on how to structure or format the text.  Most tags are enclosed in curly braces, and use the following syntax:
```text
{tag parameters text}.  
```
(We use curly braces because they are very rarely found in the public domain books we are transcribing.)

In the Quick Reference is an example usage of every possible tag or formatting mark. More detailed instructions for each tag are included below.

When writing tags, be careful about the form of the tag and its proper positioning. If a space is shown in the examples, use a space. If not, do not. The automated parsers are not tolerant of errors in the form of tags.

#Quick STML reference by example
```text
{stml language "en" license "cc-zero" original}
{bibl 
  {title "The title goes here"}
  {author "First Author"}
  {editor "First Editor"}
  {edition "1st"}
  {publisher "Example Publications"}
  {place "Nowhere, USA"}
  {date 2012} 
  {page-ref "http://example.com/books/all_tags_test.djvu"}
  {page-images "http://example.com/books/all_tags_test.djvu?page={$page}"}
}
{contributor "Somebody" 
  {name "Hasa Name"}
  {organization "Disorganized, Inc."}
  {email "name@disorganization.com"}
  {website "http://not.exist.com"}
  {applies-to "BigFile"}
}
{file "BigFile" "The entire example"}
{rem The actual text begins here:}
{p. 1 2}
{section Introduction}
{named "Beginning"}
Had this been a larger book, it would have had a {translit he-Latn "mavo" "מָבוֹא"}.
{/named "Beginning"}
Instead, it has a page break here.
{p. 2 3}
{cont} Despite the page break, the cont command makes this sentence in the same paragraph as the previous one.

Many; different, types! of... punctuation -- make. new? segments! 

This is a new paragraph that demonstrates STML formatting features, like
<i>italics</i>, $small fonts/$, ~BIG FONTS/~, and <small caps>. There is also semantic 
{emph emphasis} and
|indentation/|{fr. 1}.

Because of the STML commands, certain characters have to be escaped so this text will
not appear \$small\/\$ or \~big or \<small caps\>, and it can also have literal \~ twiddles 
\{and curly braces\} and periods\. that do not end sentences. 

{fn. 1. Many of these formatting features will not be recovered in XML. In print, 
{fp. 3} this footnote is continued on the next page.}
{file "InsideFile" "A file in a file"}
{p. 3 4}
Files are allowed inside files.

/1:1 And STML supports numbered Biblical verses. /1:2 In addition
to the normal types of text.

{named "Repeated"}
A section of text can be repeated elsewhere.
{/named "Repeated"}

{include "Repeated"}

{poetry}
While ordinarily 
single line breaks 
are not significant.

In poetry mode,
they denote broken up verse lines.
And double line breaks
denote both paragraphs and line groups.
{/poetry}

{instruct "AnInstruction" This section should be read aloud:}
{he וּצְרִיכִים לִקְרֹא אוֹתוֹ בְּעִבְרִית.}
{/instruct "AnInstruction"}

{note "JustANote" This note is about the lines until the end note command:}
This text has a {sic "tpographic" "typographic"} error!
{/note "JustANote"}

Oh {dn Divinity}! This {ref "http://www.example.com" example is hyperlinked}! 

Followed by a horizontal rule in its own "paragraph."

~hr
{/file "InsideFile"}
To read this again, go back to page {pr. 1 "Beginning"} or, equivalently {prr. 1 "Beginning"}.
{/file "BigFile"}
```

#Detailed Tag Reference
## Header
The header is now required as the first part of every STML file. You can copy-paste it from here:
```text
{stml language "Language" license "License" doctype}
{bibl 
  {title "Full title"}
  {author "Author's Name"}
  {author "Second Author's Name"}
  {editor "Editor's Name"}
  {editor "Second Editor's Name"}
  {edition "nth"}
  {publisher "Publisher's name"}
  {place "Location, State, Country"}
  {date YYYY} 
  {page-ref "url"}
  {page-images "url"}
}
{contributor "Handle" 
  {name "Full Name"}
  {organization "Organization Name"}
  {email "address"}
  {website "url"}
  {applies-to "FileShortName1" "FileShortName2"}
}
```
###The STML command:
Syntax:
```text
{stml language "Language" license "License" doctype}
```

Examples:
```text
{stml language "he" license "cc-by" original} <-- an original document in Hebrew licensed under CC-BY
{stml language "en" license "cc-zero" translation "Singer"} <--- the "Singer" translation in English licensed under Creative Commons Zero
```

`Language` is the language code for the main text. Common codes are `en` (English) and `he` (Hebrew).

`License` may be one of: `cc-zero` [Creative Commons Zero] (http://www.creativecommons.org/publicdomain/zero/1.0), `cc-by` [Creative Commons Attribution 3.0 Unported] (http://www.creativecommons.org/licenses/by/3.0), or `cc-by-sa` [Creative Commons Attribution-ShareAlike 3.0 Unported] (http://www.creativecommons.org/licenses/by-sa/3.0).

`doctype` defines the document type of the current transcription: It may be one of: 
`original` or `translation "TranslationName"`

How to tell which `doctype` to use? If the document is intended to be linked line-by-line or paragraph-by-paragraph to another text, it is a translation. Otherwise, it is original.

###Bibliographic information
Syntax:
```text
{bibl 
  {title "Full title"}
  {author "Author's Name"}
  {author "Second Author's Name"}
  {editor "Editor's Name"}
  {editor "Second Editor's Name"}
  {edition "nth"}
  {publisher "Publisher's name"}
  {place "Location, State, Country"}
  {date YYYY} 
  {page-ref "url"}
  {page-images "url"}
}
```

Bibliographic information can usually be found on the book's copyright page. Provide only the relevant information. Some books do not have authors or editors. 

The edition number (if known) should be written in such a way that it could be appended to the word "edition." For example:
```
{edition "1st"}
{edition "15th"}
```

In `date`, `YYYY` indicates the Gregorian year of publication. If the month of publication is also known from the copyright page, indicate it as `YYYY-MM`.

The `page-images` and `page-ref` commands require that the page scans be uploaded to a public repository. We recommend [Wikimedia Commons] (http://commons.wikimedia.org). For the book, http://commons.wikimedia.org/wiki/File:Singer-Siddur-1915-IA.djvu , the page commands would look like:
```
{page-ref "http://upload.wikimedia.org/wikipedia/commons/7/7b/Singer-Siddur-1915-IA.djvu"}
{page-images "http://commons.wikimedia.org/w/index.php?title=File:Singer-Siddur-1915-IA.djvu&page={$page}"}
```
Most of the information was obtained from the "Use this file on the web" button. Note the use of `{$page}` in the `page-images` URL.

###Contributor information
Syntax:
```text
{contributor "Handle" 
  {name "Full Name"}
  {organization "Organization Name"}
  {email "address"}
  {website "url"}
  {applies-to "FileShortName1" "FileShortName2"}
}
```
A **contributor** is someone who put work into the digitization of the work. For the purposes of STML, every contributor will be assumed to have the role of "transcriber". Authors and editors of externally-derived original works are not "contributors." They are listed in the bibliography section. You (the person reading this document) are likely a contributor. :-) 

`Handle` is a computer-parsable name for the contributor. It could be as simple as `Firstname.Lastname`. If you have a user name in the Open Siddur database, this is your username. If the contributor is only known by an IP address, as might be the case for a contributor from Wikisource or another wiki, use a handle like `IP-127.0.0.1`.

```text
{name "Full Name"}
{organization "Organization Name"}
{email "address"}
{website "url"}
```
Are identifying information about the contributor. Technically, they are all optional, but if they are known, they can help us contact and give proper credit to(!) contributors.

```text
{applies-to "FileShortName"...}
```
The system of files and short names is described below under the `file` command. This command indicates what files the contributor worked on. Multiple files may be listed, separated by spaces, where each file's short name is enclosed in quotes (").

Each contributor must be listed in a separate `contributor` entry in the header.

##About ShortNames

In a number of places in this document, we refer to _ShortName_s. A _ShortName_ is an internal identifier within a document, used to give a human-readable name to a block of text, such as a file or a named section. Each _ShortName_ must be unique within the file. The resulting XML file is not guaranteed to use the same identifier as the _ShortName_, and no reader of the document will ever see the _ShortName_. 

ShortNames should:
* Be enclosed in " (double quote) characters
* Be one word with no spaces. You may use CamelCase to join words, as in `LechaDodiRefrain`.
* Begin with a letter. They may contain numbers, but they may not begin with a number. 
* Be unique within the STML file. Two named sections may not have the same name.

The upshot: When choosing a ShortName, make it unique, short and meaningful to a reader of the STML.

##Remarks
Syntax:
```text
{rem comment}
```

Remarks are notes to other transcribers or encoders.  They contain only human-readable text, and their content is _ignored_ by automated processing software.

A remark can be added by inserting a `rem` tag on its own line. You may take up as many lines as you need. Example:
```text
{rem This section has some Hebrew in it and I don't know how to type in Hebrew, 
can someone else do it? }
```

Remarks are allowed inside `file` content. Remarks are not allowed in the header.

##Content
Content begins just below the header.

### Files
All content is divided into files, so the first content command **must** be `file`:
```
{file "ShortName" "Title"}
content here
{/file "ShortName"}
```
All files have both a `ShortName` and a `Title`. The `Title` is the human-readable title that will also determine the file name in the database, and be displayed as a header. Titles should be monolingual and in the same language as the primary document (the language that was declared in the `stml` command).

If the text assigns a `Title`, use the title from the text, otherwise use any reasonable title that describes the content.

Files may contain any STML tags below, including other `file` tags. If a `file` is declared inside a `file`, it is an indication that the inner file's content should be included in-place.

Every major division (eg, morning services, afternoon services), minor division (eg, Pesukei D'zimrah, Amidah), and independent unit (eg, piyyut) should be in its own file.

###Titled sections:
Syntax:
```text
{section Heading}
```

Generally, if a text section is large enough to warrant a title, it should be in its own file. However, there are exceptions, such as prose introductory material that belongs in one file but is broken up in the source into multiple sections with headings.

The section heading must be a heading line from the text (unlike `file` titles, which may not be).  

The section ends at the next `section` tag or at the end of the file, whichever comes first.

### Page breaks:
Syntax:
```text
{p. N S} <-- a page number N, as listed in the text of the book and S, the page image number in the scan
{p. N} <-- a page number N, as listed in the text of the book (deprecated, please do not use!)
```
Each page break command should appear on its own line. 

If a page break occurs at the end of a `file`, the `p` command should be placed after the `file` command that starts the new file.

### Paragraphs and text

At the end of each typographic paragraph, insert a blank line (the equivalent of pressing enter twice).

If a paragraph continues across a column, do not leave any additional space at the column break.

#### Line breaks

It is not necessary to preserve the original line breaks, **unless the original line breaks have semantic meaning, such as the ends of poetic lines.** (see the `poetry` command below)

In prose texts, removal of line breaks is not required, with the exception of the removal of the break in hyphenated words (see the next rule, below). **In poetic texts**, where line breaks are significant (the entire book of Psalms, for example), both **retention of significant** line breaks and **removal of insignificant** line breaks are **required**.

####Escape characters

Some characters are interpreted as commands. If you need to literally include the character that also names a command, use an escape character (a backslash followed by the character you want to type):
```text
\$ \/ \~ \< \> \~ \{ \}  \.
```

The `\.` escape indicates that the period should not be interpreted as the end of a sentence. Periods in abbrevations should be typed as `\.`.

####Em-dashes
Long dashes (—) should be converted into two hyphens (--).

####Broken words and hyphenation

It is **not** necessary to preserve broken words and hyphenation. The lines should be joined together and the hyphen removed.

####Special case: Hyphenation across a page break

If a word is hyphenated across a page break, **do not break up the word.** Leave the entire unbroken word on the page it begins.

There is one **exception** to this rule: If the word has a footnote, which is printed on the second page, the word, the footnote reference, and the footnote should all be on the second page in their entirety.

####Continuation: Special issues for paragraphs that continue across page breaks

Make sure to check the **preceding** page. 

If a new page begins with a paragraph that began on the previous page:
* For transcribing pages in books with **Hebrew text**, a `{cont}` continuation tag **must be included** at the beginning of the text.
* For transcribing non-Hebrew books:
    + if the first word on the page begins with a lowercase letter, no special action is necessary.
    + If the first word on the page begins with an Uppercase letter or the beginning of a new verse, insert a `{cont}` (continuation) tag just before the first text in the paragraph.

In other words, if the current page **continues** a paragraph from the previous page **and** begins with a capital letter or a new verse, add a `{cont}` (continuation) tag immediately before the first text on your page, and before any verse division commands.

Example:
```
{p. 967 967}
{cont} /2:3 As an apple-tree among the trees of the wood, 
So is my beloved among the sons. 
Under its shadow I delighted to sit, 
And its fruit was sweet to my taste.
```

####Hyphenation

If the current page ends with a hyphenated word:
* copy the remainder of the word to your page, and
* do not leave a hyphenated word cut off between pages.  

The only exception to this rule is when the dangling word has a footnote whose text is on the following page. If it does, remove the word from your page and copy the beginning of the word and its footnote reference to the next page.

####Guide words

Many books put guide words in the last line of a page that indicate the first word in the next column or on the next page. **Do not transcribe guide words.**

####Heading and footer lines

Do not transcribe heading lines at the top of a page.

####Misprints and Typos

If you see a **typographical error** or **misprint** in the original text, mark it with 
```text
{sic "Incorrect text" "Correct text"}
```

Do not correct or regularize spelling (e.g., do not change American spelling to British spelling or vice versa) using `sic`. If you're not sure if a word is misspelled or using archaic spelling, look it up in a [dictionary] (http://www.webster-dictionary.net/). `sic` should only be used to mark errors that were most likely not deliberate on the part of the original editor. For example, if the original text says:
```text
The rain continued alll day.
```

then, you should mark it:

```text
The rain continued {sic "alll" "all"} day.
```
Note that **only** misprints and typographical errors should be indicated as `sic`. Transcription is not the stage to impose corrections on the text from outside sources.

####Incidental Hebrew Words
Syntax:
```text
{he טקסט בעברית}
```

This rule is specific to English texts where Hebrew only appears incidentally, e.g. the 1917 JPS or the Singer Siddur.

Note that if Hebrew and English appear on the same line, the text box may display the characters in the wrong order instead of in the way you typed them. This does not effect the quality of the transcription.  It is a quirk of the way mixed right-to-left and left-to-right texts are displayed by default. Because of it, it may be helpful to transcribe incidental Hebrew after completing the English transcription. Leaving a marker in the text that can be searched for (with ctrl-f or cmd-f), such as {he ***}, can be used as a way to find where the missing Hebrew should be filled in.

You may also transcribe Hebrew on a separate line, since whitespace after the command is insignificant:
```text
{he
טקסט בעברית}
```

####Incidental Transliterated Words
Syntax:
```text
{translit "LanguageCode" "Text"}
{translit "LanguageCode" "Text" "Hebrew text"}
```

If words (other than the Divine Name, see below) are incidentally transliterated in the text that is being transcribed, they should be entered using the `translit` command. 

The `LanguageCode` is the ISO 639-x language code for the transliteration. For Hebrew transliterated into English characters, the language code is he-Latn.

If the correctly and fully voweled Hebrew text of the word is known, you should use the second form of the `translit` command.

Full example:
```text
{translit he-Latn "Teshuvah" "תְּשׁוּבָה"}
```

####Quotations
Quotations should be begun with a backtick (`) as an open quote mark, and the apostrope (') as a close quote mark, as in this example:
```text
`This day is holy unto the {\dn Lord} your God; mourn not, nor weep.'
```

####The Divine Name

Words representing the Divine Name (such as Lord, Adonai, YHVH) should be entered using the `dn` tag, as in the following example:
```text
{dn Lord}
```

This tag is preferred over formatting-specific commands, such as `CAPITAL LETTERS` or `<small caps>`.

#### Ligatures

Ligatures are typographical single characters that represent more than one letter.  They are a typographical feature only, and require no special transcription.

###Footnotes

Place footnotes where they appear at the bottom of the page.  Include the footnote in a `fn` tag:
```text
{fn. N. text}
```

`N` is the same as the symbol used in the footnote reference. 

####Footnote references

When you see a reference to a footnote in the text, include a footnote reference using the 
```text
{fr. N}
```

tag, where `N` is number or symbol used in the text.

####Footnotes that cross pages

If a footnote crosses a page boundary, insert a footnote page break
```text
{fp. N}
``` 

tag at the position of the page break inside the footnote. The same rules for hyphenation and continuation apply as for normal page breaks marked up with `p`.

###Inline notes
Syntax:
```text
{note "ShortName" Note text}
Text to which the note applies 
{/note "ShortName"}
```

Commentary notations are marked with the `note` tag. The note references the following block of text, ending at the `/note` tag. Note references cannot cross file boundaries.

The note tag is only used for non-instructional inline notations in the original text. Out of line notations should be marked up using the footnote syntax described above. Instructional notations should be marked up using the `instruct` tag, described below.

###Instructions and Directions
```text
{instruct "ShortName" Instructional text here}
Text to which the instruction applies.
{/instruct "ShortName"}
```

Instructional text forms a special type of inline note, and is inserted in-place using the `instruct` tag:

### Prose and Poetry modes
By default, texts are processed in "prose" mode. In prose mode, single line breaks are insignificant and segmentation is determined by the presence of pausal punctuation (period, comma, semicolon, colon). In "poetry" mode, line breaks are significant and indicate the end of lines of verse. Double line breaks indicate the ends of both paragraphs and verse-line groups.

Example:
```
{poetry}
Happy the man that hath not walked in the counsel of the wicked,
Nor stood in the way of sinners,
Nor sat in the seat of the scornful.

But his delight is in the law of the LORD;
And in His law doth he meditate day and night.

{/poetry}
```

###Repeated text and refrains

If a section of text contains a repeated section, such as a poetic refrain, the refrain should be enclosed in a `named` tag as follows:
```text
{named "ShortName"}
Text inside the named section
{/named "ShortName"}
```

In order to reference the named section, such that its text will appear in-place, insert an `include` tag, which may be one of:
```text
{include "ShortName" }
{include block "ShortName" }
```

Use `include` tags for sections that should be included within the same paragraph. Use `include block` tags for sections that should be their own paragraphs. 

###Verse numbers

In translations of Biblical text, verses may be assigned using an STML notation: At the **beginning of each verse**, include the chapter and verse number preceded by a slash '/'. See for example, the first 2 verses of the Book of Ruth:
```text
/1:1 AND it came to pass in the days when the judges judged, that there was
a famine in the land. And a certain man of Beth-lehem in Judah went to
sojourn in the field of Moab, he, and his wife, and his two sons. /1:2 And
the name of the man was Elimelech, and the name of his wife Naomi, and the
name of his two sons Mahlon and Chilion, Ephrathites of Beth-lehem in Judah.
And they came into the field of Moab, and continued there.
```
`/1:2` means "Chapter 1, verse 2."

The `/chapter:verse` number should be followed by a space.

####Chapter numbers

It is not necessary to copy the large number indicating a new chapter division. Simply begin a new paragraph (press enter twice) and start the verse numbering for the new chapter.

###Page references
Syntax
```text
{pr. N}
{prr. N}
```

In some books, you will see inline page references. These should be marked up using the `pr` or `prr` commands. `pr` and `prr` are identical, except that `prr` results in the word "page" being inserted before the number while `pr` inserts the number. `N` is the page number in the printed book, not the scan page number.

###Special Formatting

With the exception of Formatting commands are not preserved in the XML.

####Emphasis

Emphasized text is formatted as follows:
```text
 {emph Emphasized text}
```
The `emph` tag is preferred over all other formatting tags if the formatting is clearly intended for emphasis. It is not to be used as a substitute the italics command.

####Italics
Italicized text is formatted as follows:
```text
<I>Italicized text</I>
<i>Also italicized text</i>
```

If the text is italicized because it is transliterated Hebrew, use `translit` instead.

####Small font
If the text is in a smaller font:
```text
$Small font text/$
```

####Big font

If the text is in a larger font:
```text
~Big font text/~
```

####Indented text

If the text is indented:
```text
|indented text/|
```

(The vertical line is the "pipe character" and it is located as shift+\ on a US keyboard).

####Small caps
Small capital text is formatted as:
```text
<Small caps>
```

The one exception to this rule is the word LORD or GOD, as capitalized in the 1917 JPS. This should be marked up using the more specific `dn`.

####Horizontal Rule
The horizontal rule is formatted as:
```text
~hr
```

Note that the horizontal rule is automatically a paragraph break.

#Proofread Your Work

Although your work will be reviewed in a proofreading stage, you can help greatly by proofreading your work before submitting it. Proofread your own text and correct any errors you see.

#Help Improve this Documentation

If you don't understand how to do something or it took you a long time to figure out how to do it, it's probably insufficiently (or incorrectly) documented. If you know how to correct it, edit and correct this documentation. If you're not sure, ask the [tech mailing list] (http://groups.google.com/group/opensiddur-tech).