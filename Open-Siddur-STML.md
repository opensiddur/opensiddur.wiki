Open Siddur STML is a text markup language derived from [Sacred Texts Markup Language] (http://www.sacred-texts.com/volun.htm) used by the [Internet Sacred Text Archive] (http://sacred-texts.com). It may be used for text transcriptions, though it is being deprecated in favor of alternatives, such as MediaWiki markup in collaboration with [Wikisource] (http://en.wikisource.org).

***

First and foremost, when transcribing text make sure that the text corresponds exactly to what you see in the document image. 

**RULE #1: TRANSCRIBE EXACTLY WHAT YOU SEE.  (NEVER TRANSCRIBE "FROM MEMORY.")**

There are a lot of minor textual variants. We need to keep track of which ones come from which historical editions of any particular text, especially when transcribing Jewish liturgy.

All of the English transcriptions begin with text that was automatically recognized from the image by optical character recognition (OCR). The primary job of a transcriber of English text is to correct the OCR-ed text to conform to the text in the original page scan and to follow some simple conventions. For Hebrew transcriptions, we have not yet found OCR software that works reliably enough with voweled text to be usable. The transcriber must therefore type the on screen text into the wiki window.

Besides this overarching rule, there are some additional conventions we use to prepare transcriptions for encoding. While we suggest reading all of these rules before beginning your transcription, you can also consult these rules as you transcribe.

Rule #2: Use the most specific tag for the purpose. For example, if you see inline transliteration in _italics_, mark it up using `{translit ...}` instead of just `<i>...</i>`.

#Tags and Other Formatting Rules

Aside from the text itself, we use a small number of tags, which provides our automated processing software with the very important information on how to structure or format the text.  Most tags are enclosed in curly braces, and use the following syntax:
```
{''tag'' ''parameters'' ''text''}.  
```
(We use curly braces because they are very rarely found in the public domain books we are transcribing.)

Below is a summary list of the tags to use for indicating the structure and format of transcribed text.  More detailed instructions for each tag are included below.

When writing tags, be careful about the form of the tag and its proper positioning.  If a space is shown in the examples, use a space. If not, do not. The automated parsers are not tolerant of errors in the form of tags.

# Header
The header is now required. You can copy-paste it from here:
```
{stml "Language" doctype}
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
##The STML command:
`doctype` defines the document type of the current transcription: It may be one of: 
`original` or `translation "TranslationName"`

`Language` is the language code for the main text. Common codes are `en` (English) and `he` (Hebrew).

Examples:
```
{stml "he" original} <-- an original document in Hebrew
{stml "en" translation "Singer"} <--- the "Singer" translation in English
```
How to tell which `doctype` to use? If the document is intended to be linked line-by-line or paragraph-by-paragraph to another text, it is a translation. Otherwise, it is original.

##Bibliographic information

Provide only the relevant information. Some books do not have authors or editors. 

In `date`, `YYYY` indicates the Gregorian year of publication. If the month of publication is also known from the copyright page, indicate it as `YYYY-MM`.

The edition number (if known) should be written in such a way that it could be appended to the word "edition." For example:
```
{edition "1st"}
{edition "15th"}
```

The `page-images` and `page-ref` commands require that the page scans be uploaded to a public repository. We recommend [Wikimedia Commons] (http://commons.wikimedia.org). For the book, http://commons.wikimedia.org/wiki/File:Singer-Siddur-1915-IA.djvu , the page commands would look like:
```
{page-ref "http://upload.wikimedia.org/wikipedia/commons/7/7b/Singer-Siddur-1915-IA.djvu"}
{page-images "http://commons.wikimedia.org/w/index.php?title=File:Singer-Siddur-1915-IA.djvu&page={$page}"}
```
Most of the information was obtained from the "Use this file on the web" button. Note the use of `{$page}` in the `page-images` URL.

##Contributor information
A contributor is someone who put work into the digitization. For the purposes of STML, every contributor will be assumed to have the role of "transcriber". Authors and editors of externally-derived original works are not "contributors." They are listed in the bibliography section. You (the person reading this document) are likely a contributor. :-) 

`Handle` is a computer-parsable name for the contributor. It could be as simple as `Firstname.Lastname`. If you have a user name in the Open Siddur database, this is your username. If the contributor is only known by an IP address from Wikisource, use a handle like `IP-127.0.0.1`.

```
{name "Full Name"}
{organization "Organization Name"}
{email "address"}
{website "url"}
```
Are identifying information about the contributor. Technically, they are all optional, but if they are known, they can help us contact and give credit to(!) contributors.

```
{applies-to "FileShortName"...}
```
The system of files and short names is described below under the `file` command. This indicates what files the contributor worked on. Only the highest nesting level needs to be indicated here. Multiple files may be listed.

Each contributor must be listed in a separate `contributor` entry in the header.

#Content
Content begins just below the header.

## Files
All content is divided into files, so the first content command **must** be `file`:
```
{file "ShortName" "Title"}
content here
{/file "ShortName"}
```
All files have both a `ShortName` and a `Title`. The `Title` is the human-readable title that will also determine the file name in the database, and be displayed as a header. Titles should be monolingual and in the same language as the primary document.

Files may contain any STML tags below, including other `file` tags. If a `file` is declared inside a `file`, it is an indication that the inner file should be included in-place.

Every major division (eg, morning services, afternoon services), minor division (eg, Pesukei D'zimrah, Amidah), and independent unit (eg, piyyut) should be in its own file.

## Prose and Poetry modes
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

## Page breaks:
```
{p. N S} <-- a page number N, as listed in the text of the book and S, the page image number in the scan
{p. N} <-- a page number N, as listed in the text of the book (deprecated, please do not use!)
```
Each page break command should appear on its own line. 

## Paragraphs

At the end of each typographic paragraph, insert a blank line (the equivalent of pressing enter twice).

If a paragraph continues across a column, do not leave any additional space at the column break.

### Line breaks

It is not necessary to preserve the original line breaks, **unless the original line breaks have semantic meaning, such as the ends of poetic lines.**

In prose texts, removal of line breaks is not required, with the exception of the removal of the break in hyphenated words (see the next rule, below).  **In poetic texts**, where line breaks are significant (the entire book of Psalms, for example), both **retention of significant** line breaks and **removal of insignificant** line breaks are **required**.

###Em-dashes
Long dashes (—) should be converted into two hyphens (--).

###Broken words and hyphenation

It is **not** necessary to preserve broken words and hyphenation. The lines should be joined together and the hyphen removed.

###Special case: Hyphenation across a page break

If a word is hyphenated across a page break, **do not break up the word.** Leave the entire unbroken word on the page it begins.

There is one **exception** to this rule: If the word has a footnote, which is printed on the second page, the word, the footnote reference, and the footnote should all be on the second page in their entirety.

###Continuation: Special issues for paragraphs that continue across page breaks

Make sure to check the **preceding** page. 

If a new page begins with a paragraph that began on the previous page:
* For transcribing pages in books with **Hebrew text**, a `{cont}` continuation tag **must be included** at the beginning of the text.
* For transcribing non-Hebrew books:
    + if the first word on the page begins with a lowercase letter, no special action is necessary.
    + If the first word on the page begins with an Uppercase letter or the beginning of a new verse, insert a `{cont}` (continuation) tag just before the first text in the paragraph.

In other words, if the current page **continues** a paragraph from the previous page **and** begins with a capital letter or a new verse, add a `{cont}` (continuation) tag immediately before the first text on your page, and after any verse division commands.

Example:
```
{p. 967 967}
/2:3 {cont} As an apple-tree among the trees of the wood, 
So is my beloved among the sons. 
Under its shadow I delighted to sit, 
And its fruit was sweet to my taste.
```

###Hyphenation

If the current page ends with a hyphenated word:
* copy the remainder of the word to your page, and
* do not leave a hyphenated word cut off between pages.  

The only exception to this rule is when the dangling word has a footnote whose text is on the following page. If it does, remove the word from your page and copy the beginning of the word and its footnote reference to the next page.

###Guide words

Many books put guide words in the last line of a page that indicate the first word in the next column or on the next page. **Do not transcribe guide words.**

**Reviewed section ends here!**
#Quick reference



## File breaks:
* {file "_ShortName_" "_File title_"} The following texts goes into a new file, with the given title
* {/file "_ShortName_"} The file named "_ShortName_" ends here. Note: files may be nested.

## Sections:
* {poetry} sets following text as poetry
* {prose} sets following text as prose (the default)
* {section ''Text''} Open a new section, which closes at the beginning of the next section
* {named "_Name_"} Give a piece of text an internal name for later inclusion
* {/named "_Name_"} End the named text. Named texts may be nested and overlapping, but may not cross file boundaries. 

## Remarks:
* {rem _comment_} to make a personal comment to other transcribers. The comment will not be in the resulting transcription

## Credit:
 {contrib ''role'' "''Name1''" ... } to credit a particular transcriber or proofreader at the beginning of a page
TODO: change this.

## Instructions:
* {instruct "_Name_" _text_} Included instructions, which apply to the following text until {/instruct}
* {/instruct "_Name_"} end application of instructions

## Internal Reference tags:
<!--
 {bible "''book chapter:verse1-verse2''" } bible reference
 {bible block "''book chapter:verse1-verse2''"} an extended biblical quote as its own paragraph
-->
* {include "_UniqueName_"} to include an already named portion by reference
* {include block "_UniqueName_"} to include an an already named portion as its own paragraph

## Note formatting tags:
* {fr. _Symbol_} reference to a footnote within the text. 
* {fn. _Symbol_. _Text_} footnote text. The symbol must be page-unique
* {fp. _Number_} Page break inside footnote
* {note _Content of note_} Inline notation/comment

## Incidental Hebrew:
* {he _טקסט בעברית_} Hebrew text found in an English or other translation

## Corrections:
* {sic "_Incorrect text_" "_Correct text_"} misprints or typos

## Emphasis (in born-digital texts):
* {emph ''Text''} emphasize text

## Incidental transliteration:
* {translit _LanguageCode_ "_Text as written_"}
* {translit _LanguageCode_ "_Text as written_" "_Voweled Hebrew_"}

## Divine Name:
* {dn _Text_}

## Formatting 
(only for transcribed texts, not used in originally digital texts):
* $_text_/$  small text
* ~_text_/~  large text
* |_text_/|  indented text
* <_text_>   small caps text
* ~hr      horizontal line

## Escape Character: 
* \$, \/, \~, \<, \>, \~, \{, \}   type control characters after a \ (backslash)
 

More detailed tag usage and formatting rules are below.

=Tag details=

==Breaking files==

The file tag is used to break up a text into multiple files.  The content after a file tag is included in a file with the given name.  The file tag's syntax is:
 {file "''Title''" "''Filename''"}

The ''Title'' is a human-readable title of the whole file.  The ''Filename'' is a filename that describes the section. (no spaces, please!) Note that the filename should be considered a convenience for the encoder; the same filename may not be used to identify the database resource.

===When files should be split===

Files contain easily identifiable units of information. In many cases, paragraphs or units of small numbers of paragraphs that will likely be identified together are independent files. 

Examples:
* Each blessing in the Amidah should be contained in its own file. 
* The Amidah in itself is one file, but it should include its content '''by reference'''.
* Kiddush, while encompassing more than one paragraph, is an independent unit and should be contained in one file. It may indeed reference other files, each containing other independent units (Blessing over wine, Kiddush paragraph, Havadallah for festivals, etc.)

===Working with file contents===

Each file only contains what is between its starting file tag and the next file tag. In many cases, that will be insufficient to represent what you want. For instance, Shacharit will contain an Amidah, which will in turn contain individual blessings. In that case, to indicate that one contains the other, you must use include (or include block) tags in the containing file. For example:

 {file "Morning Prayers" "Shacharit.xml" }
 ... Other includes or text goes here ...
 {include block "Amidah.xml" }
 ... Other includes or text goes here ...
 
 {file "Standing Prayer" "Amidah.xml" }
 ... Other includes or text goes here ...
 {include block "Avot.xml" }
 ... Other includes or text goes here ... 
 
 {file "Patriarchs" "Avot.xml" }
 ... Text of the first blessing goes here ...

Note: to include only part of a file instead of the whole thing, see the documentation on the include tag below.

==Header==

Do not transcribe the header line on top of the page.

==Page numbers==

While transcribing printed works, at the '''beginning of each page''', include the code {p. N}, where N is the page number on the scan, on its own line (followed by an enter press). For example:

 {p. 1049}

The page number is the number from the original book.  For example, in the 1917 JPS, it is usually at the bottom of the page.  It is '''''not''''' the scan sequence number, which is the number in the page title on the wiki.

See below for [[#Special issues for paragraphs that continue across page breaks|special issues concerning paragraphs that continue across page breaks]].


===Misprints and Typos===

If you see a '''typographical error''' or '''misprint''' in the original text, mark it with `{sic "Incorrect text" "Correct text"}`.  Do not correct or regularize spelling (e.g., do not change American spelling to British spelling or vice versa) using sic.  If you're not sure if a word is misspelled or using archaic spelling, look it up in a [http://www.webster-dictionary.net/ dictionary].  sic should only be used to mark errors that were most likely not deliberate on the part of the original editor.  For example, if the original text says:

 The rain continued alll day.

then, you should mark it:

 The rain continued {sic "alll" "all"} day.

Note that '''only''' misprints and typographical errors should be indicated as sic.  Transcription is not the stage to impose corrections on the text from outside sources.

===Ligatures===

Ligatures are typographical single characters that represent more than one letter.  They are a typographical feature only, and require no special transcription.


==Poetry and prose==

If a section of text has a poetic layout (eg, ''piyyutim''), insert a {poetry} tag at the beginning of the text.

Inside the poetic text, insert line breaks at the end of each line, as printed in the book.

At the end of the poem, insert a {prose} tag.

==Section headings==

Section headings must be demarcated by a {section ''title''} tag, where ''title'' is the name of the section as given in the text.

For example:
 {section תפילת שחרית לשבת}

==Remarks==

Remarks are notes to other transcribers or encoders.  They contain only human-readable text, and their content is '''ignored''' by automated processing software.

A remark can be added by inserting a ''rem'' tag on its own line.  You may take up as many lines as you need.  Examples:
 {rem This section has some Hebrew in it and I don't know how to type in Hebrew, can someone else do it? }

==Instructions and Directions==

Instructional text forms a special type of inline note, and is inserted in-place using the ''instruct'' tag:

 {instruct Turn right, then left, .... }
 Remaining text here

==Biblical References==

If the work you are transcribing contains extended quotes from the bible (and is not in itself a bible!), there is no need to retype the text.
If the biblical quote occurs '''inside''' a paragraph, use the ''bible'' tag.  For example, to insert Psalms 1:1 in-place:
 
 {bible "Psalms 1:1"}

If the biblical quote occurs as its own paragraph, use the ''bible block'' tag.  To insert the entirety of Genesis 1:

 {bible block "Genesis 1"}

The ''bible block'' tags also allow ranges, and common book abbreviations:

 {bible block "Genesis 1:1-6"}
 {bible block "Ex. 15:1-16:2"}

Book names should be in English.  Chapter and verse numbers follow the Westminster Leningrad Codex.

'''One''' contiguous biblical range is allowed in each bible command.

==Liturgical References and Refrains==

If a section of text contains a repeated section, such as a poetic refrain, the refrain should be enclosed in a ''named'' tag as follows:
 {named "Name" ... }

The Name must:
* Be enclosed in " (double quote) characters
* Be one word with no spaces.  You may use CamelCase to join words, as in `LechaDodiRefrain`.
* Begin with a letter.  It may contain numbers, but it may not begin with a number. 
* Be unique within the file that will contain it.  Two refrains may not have the same name.

The text is then entered as usual, as in the following example:
 {named "LechaDodiRefrain" לְכָה דּוֹדִי לִקְרַאת כַּלָּה. פְּנֵי שַׁבָּת נְקַבְּלָה׃}

In order to reference the named section, insert an {include "#Name" } or {include block "#Name" } tag.  Use ''include'' tags for sections that should be included within the same paragraph.  Use ''include block'' tags for sections that should be their own paragraphs.  You must include the # character before the name!  In the example above, the refrain is included by typing:
 {include block "#LechaDodiRefrain"}

If the same poem spans many wiki pages, it is good practice to enter a comment, i.e., ''rem'' tag ({rem ...}) at the top of the following pages saying that they should be encoded together with the previous page.

===Referencing Text from Elsewhere in the Siddur===

You do not have to retype sections of text that have already been transcribed.  If you know that a section of text has already been transcribed completely, you may reference it inside an ''include'' tag.  (HOW DO YOU FIND THE URI!?)

You need to know the URI of the block to include.  If you don't, what to do?
 {include "Nehemiah001.xml#c1v23"}
 {include block "Nehemiah001.xml"}

==Assigning Credit==

If the transcription comes from work done by '''someone other than the person logged in,''' credit must be assigned.  Credit is assigned by adding a ''contrib'' tag just before a ''page'' tag (usually, this occurs at the very beginning of a wiki page).  '''Transcriber credit is automatically assigned to logged in users who edit a wiki page.''' However, if you are editing an STML file manually and not importing it through the wiki, you ''must'' add contrib tags manually before each page. Only if the file is from born-digital data that is not broken up by page, place the contrib tags immediately before the file commands.

The format of a contrib tag is:
 {contrib role "Name" }
where role describes why credit is being assigned.  It may be any of:
* author - the credit is being given for original authorship of the content
* editor - the credit is being assigned for previous editing
* transcriber - the credit is being assigned to a transcriber other than the person logged in

The Name (which must be enclosed in double quotes, as shown) is the contributor's WikiName, which also serves as the contributor's identifier.  If the contributor does not have a WikiName on our wiki, he/she may be assigned an identifier.  To search for existing contributors' names, see (INSERT LINK HERE) the contributor list viewer. To add a new name, use the [http://shell.jewishliturgy.org:8080/code/apps/contributors/edit.xql contributor list editor].

The ''contrib'' tag is used to assign credit for aspects of our workflow.  It is not used to hold bibliographic information (author, editor) about the work.

If more than one person is being assigned credit with the same role on the same block of text, include them all in the same ''contrib'' tag:
 {contrib transcriber "Efraim.feinstein" "Aharon"}
 {p. 5}
assigns both users Efraim.feinstein and Aharon as transcribers of page 5.

If a single wiki page covers more than one page of transcription broken by a page break tag (see below), the ''contrib'' tag must be repeated immediately before each subsequent page break tag.

==Footnote references==

When you see a '''reference to a footnote''' in the text, include a footnote reference using the `{fr. N}` tag, where N is number or symbol used in the text.

A line with a footnote reference is written as in this example:
 days of {fr. a} Joshua the son of Nun unto

==Footnotes==

Place '''footnotes''' where they appear at the bottom of the page.  Include the footnote in a `{fn. N text}` tag.  N is the same as the symbol used in the footnote reference.  In the example page, the footnote is entered as follows:
 {fn. a. Heb. &lt;I&gt;Jeshua.&lt;/I&gt;}

'''Note the use of the ''I'' tag for italics.'''

===Footnotes that cross pages===

If a footnote crosses a page boundary, insert an `{fp. N}` (footnote page break) tag at the position of the page break.  The same rules for hyphenation apply as for normal page breaks: if a word is hyphenated across a page break, leave the word unhyphenated on the page before the break.

==Commentary notations==

Commentary notations are marked with the `{note text}` tag. The note references the following block of text (verse, paragraph, or line group).
 {note This prayer is attributed to Rabbi Yitzchak Luria, 16th Century c.e.}

The note tag is only used for non-instructional inline notations in the original text. Out of line notations should be marked up using the footnote syntax described above. Instructional notations should be marked up using the instruct tag, also described above.

==Special Formatting==

===Emphasis===

Emphasized text is formatted as follows:
 {emph Emphasized text}

The emph tag is preferred over all other formatting tags if the formatting is clearly intended for emphasis.  It is not to be used as a substitute the italics command.

===Italics===

Italicized text is formatted as follows:
 &lt;I&gt;Italicized text&lt;/I&gt;

===Small font===

If the text is in a smaller font:
 $Small font text/$

===Big font===

If the text is in a larger font:
 ~Big font text/~

===Indented text===

If the text is indented:
 |indented text/|

(The vertical line is the "pipe character" and it is located as shift+\ on a US keyboard).

===Small caps===
Small capital text is formatted as:
 &lt;Small caps&gt;

The one exception to this rule is the word LORD or GOD capitalized in the 1917 JPS.


==Translations==

Below are a number of conventions to follow when specifically transcribing translated works, for example, Singer's Siddur or the 1917 JPS TaNaKh.

===Canonical Book Titles===

New book names should be separated from the text by two lines.  The Hebrew should be enclosed in a `{he}` tag and the title separated on its own line.  The remainder of the text should be separated by another two lines.  The following shows the title of the book of Nehemiah (on [[Page:38neh_0001-English.jpg]]).  Otherwise, these should be treated as section titles, as shown below:
 
 them had wives by whom they had children. 
  
 {section {he נחמיה}
 NEHEMIAH}
 
 /1:1 The words of Nehemiah the son of Hacaliah

===Verse numbers===

At the '''beginning of each verse''', include the chapter and verse number preceded by a slash '/'. See for example, the first 2 verses of the Book of Ruth:

 /1:1 AND it came to pass in the days when the judges judged, that there was
 a famine in the land. And a certain man of Beth-lehem in Judah went to
 sojourn in the field of Moab, he, and his wife, and his two sons. /1:2 And
 the name of the man was Elimelech, and the name of his wife Naomi, and the
 name of his two sons Mahlon and Chilion, Ephrathites of Beth-lehem in Judah.
 And they came into the field of Moab, and continued there.

"/1:2" means "Chapter 1, verse 2."

The /chapter:verse number should be followed by a '''single space'''.

'''Note: For odd numbered pages, the bold number at the top right of the header is the chapter and verse of the last verse contained on the page.  For even numbered pages, the bold number at the top left of the header is the chapter and verse of the first verse contained on the page.'''  (These numbers are useful for figuring out the chapter and verse where your transcription begins, but they should not be transcribed.)

===Chapter numbers===

It is not necessary to copy the large number indicating a new chapter division.  Simply begin a new paragraph (press enter twice) and start the verse numbering for the new chapter.

===Small capitals===

When the original text is formatted in small caps (the word "Lord" in the 1917 JPS), do not indicate the formatting.  Just transcribe it in CAPITAL LETTERS, as in "LORD."

===Incidental Hebrew Words===

This rule is specific to English texts where Hebrew only appears incidentally, e.g. the 1917 JPS.
Incidental Hebrew text is included inside `{he HEBREW TEXT }`.  These will usually be book titles ([[Transcription_Rules#Book_Titles|see above]]).

 {he טקסט בעברית}

Note that if Hebrew and English appear on the same line, the text box may display the characters in the wrong order instead of in the way you typed them.  This does not effect the quality of the transcription.  It is a quirk of the way mixed right-to-left and left-to-right texts are displayed by default.  Because of it, it may be helpful to transcribe incidental Hebrew after completing the English transcription.  Leaving a marker in the text that can be searched for (with ctrl-f or cmd-f), such as {he ***}, can be used as a way to find where the missing Hebrew should be filled in.

===Incidental Transliterated Words===

If words (other than the Divine Name, see below) are incidentally transliterated in the text that is being transcribed, they should be entered using the `translit` command. 
 {translit ''LanguageCode'' "''Text''"}

The ''LanguageCode'' is the ISO 639-x language code for the transliteration. For Hebrew transliterated into English characters, the language code is he-Latn.

If the correctly and fully voweled Hebrew text of the word is known, you should use the second form of the translit command:
 {translit ''LanguageCode'' "''Text''" "''Hebrew text''"}

Full example:
 {translit he-Latn "Teshuvah" "תְּשׁוּבָה"}

===Quotations===

The first verse on the page should be transcribed as follows:
 people, said unto all the people: `This day is holy unto the LORD your God; mourn not, nor weep.'

Note the use of the backtick (`) as an open quote mark, and the apostrope (') as a close quote mark

===The Divine Name===

Words representing the Divine Name (such as Lord, Adonai, YHVH) should be entered using the `dn` tag, as in the following example:
 {dn Lord}

==Proofread Your Work==

Although your work will be reviewed in a proofreading stage, you can help greatly by proofreading your work before submitting it. Proofread your own text and correct any errors you see.

==Help Improve this Documentation==

If you don't understand how to do something or it took you a long time to figure out how to do it, it's probably insufficiently (or incorrectly) documented.  If you know how to correct it, edit and correct the documentation.  If you're not sure, ask the [http://groups.google.com/group/opensiddur-talk mailing list] or file a [http://code.google.com/p/jewishliturgy/issues/list bug report].