Full (draft) encoding guidelines can be found [here](https://bodleian.github.io/consolidated-tei-schema/msdesc.html). This page is intended as a high-level overview for cataloguers unfamiliar with TEI.

TEI has the same aim as a printed catalogue - to present information about the manuscript in a structured and consistent manner and to make that information discoverable. The different parts of a printed catalogue entry are typically indicated by labels and/or typographical clues (font size, italic, whitespace, etc.). The different parts of a TEI entry are indicated using **elements** and **attributes**. The entries of a printed catalogue are made discoverable via indices and tables; the entries in a TEI catalogue are made discoverable by processing the elements and attributes to create electronic indices.

Elements and attributes are part of the XML markup language: the TEI guidelines provide a [gentle introduction to XML](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/SG.html). An element usually comprises a start-tag and end-tag which enclose text, for example the element `incipit`: `<incipit>Lorem ipsum</incipit>`. An attribute typically characterizes an element in some way, for example the attribute `type`: `<incipit type="prologue">Lorem ipsum</incipit>`. Elements are usually part of a nested hierarchy or tree which expresses the relationships between them. In the following instance, for example, the incipit and explicit belong to the same manuscript item:
`<msItem>
    <incipit>Lorem ipsum</incipit>
    <explicit>id est laborum</explicit>
</msItem>`. 
To create valid XML you need to ensure: (1) that there is a single element enclosing the whole document (the root element); (2) that elements do not partially overlap one another; (3) that a tag marks the start and end of each element; (4) that reserved characters are avoided - thus the ampersand needs to be written `&amp;` and the opening and closing angle-brackets need to be written `&lt;`, `&gt;`. Valid TEI needs in addition to follow the rules of TEI! 

The quickest way to start creating a TEI record is to use a template. Be very careful, though, that you remove everything from the template that is not relevant, and that you do not accidentally carry over element or attribute that are irrelevant or incorrect in the context of your description. TEI documents must contain certain elements which describe the nature of the TEI record and those responsible for its creation - these are most easily adapted from a template.

Printed descriptions usually contain identifying information about a manuscript (its shelfmark) followed by three basic section - the textual content, the physical description, and the history (origin and provenance). TEI uses the element `<msDesc>` to enclose a manuscript description. This element contains the elements `<msIdentifier>`, `<msContents>`, `<physDesc>`, and `<history>` for these sections. They must appear in that order. 

