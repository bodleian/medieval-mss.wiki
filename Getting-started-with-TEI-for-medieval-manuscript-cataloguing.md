Full (draft) encoding guidelines can be found [here](https://bodleian.github.io/consolidated-tei-schema/msdesc.html). This page is intended as a high-level overview for cataloguers unfamiliar with TEI.

TEI has the same aim as a printed catalogue - to present information about the manuscript in a structured and consistent manner and to make that information discoverable. The different parts of a printed catalogue entry are typically indicated by labels and/or typographical clues (font size, italic, whitespace, etc.). The different parts of a TEI entry are indicated using **elements** and **attributes**. The entries of a printed catalogue are made discoverable via indices and tables; the entries in a TEI catalogue are made discoverable by processing the elements and attributes to create electronic indices.

Elements and attributes are part of the XML markup language: the TEI guidelines provide a [gentle introduction to XML](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/SG.html). An element usually comprises a start-tag and end-tag which enclose text, for example the element `incipit`: `<incipit>Lorem ipsum</incipit>`. An attribute typically characterizes an element in some way, for example the attribute `type`: `<incipit type="prologue">Lorem ipsum</incipit>`. Comments can be added like this: `<!-- this is a comment -->`.

Elements are usually part of a nested hierarchy or tree which expresses the relationships between them. In the following instance, for example, the incipit and explicit belong to the same manuscript item:
```
    <msItem>
        <incipit>Lorem ipsum</incipit>
        <explicit>id est laborum</explicit>
    </msItem>
```
To create valid XML you need to ensure: (1) that there is a single element enclosing the whole document (the root element); (2) that elements do not partially overlap one another; (3) that a tag marks the start and end of each element; (4) that reserved characters are avoided - thus the ampersand needs to be written `&amp;` and the opening and closing angle-brackets need to be written `&lt;`, `&gt;`. Valid TEI needs in addition to follow the rules of TEI! 

The quickest way to start creating a TEI record is to use a template. Be very careful, though, that you remove everything from the template that is not relevant, and that you do not accidentally carry over element or attribute that are irrelevant or incorrect in the context of your description. TEI documents must contain certain elements which describe the nature of the TEI record and those responsible for its creation - these are most easily adapted from a template.

Printed descriptions usually contain identifying information about a manuscript (its shelfmark) followed by three basic section - the textual content, the physical description, and the history (origin and provenance). These may be followed by bibliography or other administrative information. TEI uses the element `<msDesc>` to enclose a manuscript description. This element contains the elements `<msIdentifier>`, `<msContents>`, `<physDesc>`, `<history>`, and `<additional>` for these sections. They must appear in that order. Composite manuscripts use in addition the element `<msPart>` which is described more fully below.

## Manuscript identifier

The `<msIdentifier>` element contains the manuscript's current shelfmark and information relating to the holding institution. Former shelfmarks and other identifiers (e.g. reference numbers in works of reference) may also be included. A typical Bodleian library `<msIdentifier>` looks like this:
```
    <msIdentifier>
        <country>United Kingdom</country>
        <region type="county">Oxfordshire</region>
        <settlement>Oxford</settlement>
        <institution>University of Oxford</institution>
        <repository>Bodleian Library</repository>
        <idno type="shelfmark">MS. Laud Misc. 246</idno>
        <altIdentifier type="internal">
            <idno type="SCN">1303</idno>
         </altIdentifier>
     </msIdentifier>
```
## Manuscript contents

The `<msContents>` element describes the textual content of the manuscript. It may consist of one or more `<msItem>` elements; these can in turn contain further `<msItem>` elements. The `<msItem>` element will typically contain a selection from the following elements, whose names are mostly self-explanatory:
* `<locus>`: describes the folios or pages on which the item appears
* `<author>`: contains the name of an author
* `<title>`: contains a title
* `<rubric>`: contains a rubric
* `<incipit>`: contains an incipit
* `<explicit>`: an explicit
* `<finalRubric>`: contains a closing rubric
* `<colophon>`: contains a colophon
* `<note>`: contains a note of some kind
* `<bibl>`: contains a bibliographic reference.
The `@key` attribute should be used with the `<author>` and `<title>` elements to provide a link to relevant authority records. 

Here is an example of a simple `<msItem>`:
```
    <msItem xml:id="MS_Laud_Misc_246-item3" n="3">
        <locus from="5r" to="59v">(fols. 5r-59v)</locus>
        <author key="person_59875293">Bernard of Clairvaux</author>
        <title key="work_1050">Sermones XVII in Psalmum XC Qui habitat</title>
    </msItem>
```

Here is an example of a more complex item with nested content:
```
                <msItem xml:id="MS_Laud_Misc_246-item4" n="4">
                     <locus>(fols. 59v-107v)</locus>
                     <author key="person_59875293">Bernard of Clairvaux</author>
                     <title key="work_1054">Sermones per annum siue de tempore et de sanctis</title>
                     <note>(selection)</note>
                     <msItem>
                        <locus>(fol. 59v)</locus>
                        <note>In labore messis sermo 1 (Sermo de diversis 38)</note>
                     </msItem>
                     <msItem>
                        <locus>(fol. 62r)</locus>
                        <note>Sermo de altitudine et bassitudine cordis (Sermo de diversis 36)</note>
                     </msItem>
                     <msItem>
                        <locus>(fol. 64r)</locus>
                        <note>In labore messis sermo 3 (Sermo de diversis 37)</note>
                     </msItem>
                     <!-- etc -->                     
                  </msItem>
```
## Physical description

The `<physDesc>` element contains the physical description of the manuscript. It contains the following elements, which must appear in this order:
* `<objectDesc>`: describes the support and layout


* `<handDesc>`: contains description of the script

* `<musicNotation>`: contains description of any musical notation in the manuscript

* `<decoDesc>`: contains description of any decoration

* `<additions>`: contains description of marginalia

* `<bindingDesc>`: contains description of the binding

* `<accMat>`: contains description of 'accompanying material'

## History

The `<history>` element describes the manuscripts origin, provenance, and acquisition, using elements with those names.


## Additional

The `<additional>` element is used to provide administrative information (including the source of the description, restrictions on access, exhibitions), information about surrogates, and bibliography.

## Composite manuscripts

Composite manuscripts are described using the `<msPart>` element. Any information relating to the manuscript as a whole - for example, its binding, foliation, or aspects of its history - should be placed in the `<msDesc>` element. Information relating to each separate codicological unit should be placed in a series of `<msPart>` elements which are placed at the end of `<msDesc>`, after the `<additional>` element. The structure of the `<msPart>` element is exactly the same as `<msDesc>`, that is, a sequence of the `<msIdentifier>`, `<msContents>`, `<physDesc>`, `<history>`, and `<additional>` sections. 
