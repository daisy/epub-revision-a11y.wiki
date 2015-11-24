<h2>Metadata for identifying the Braille codes</h2>

<p>Braille may be represented as Unicode Braille where each character represents an unambiguous pattern of dots. A reader can likely recognize the meaning of the dots, the language and Braille code used, by the context. Search engines that need to discover Braille content however must use metadata to identify the language and Braille code in order to communicate that information back to users of the search engine. There needs to be metadata that identifies the language, contraction and Braille code being used; i.e. English Braille American Edition (EBAE), Unified English Braille (UEB), music, Nemeth math, etc.</p>

<h3>Items of Interest</h3>
<p>1.	In some cases graphical content or specially formatted content may be best represented as pre-formatted Unicode Braille. We are recommending that the DIAGRAM content model (Diagrammar) be used to present such content to Braille readers.<br>
2.	Some organizations may wish to provide a complete Braille edition of an EPUB 3 document. IN this case we are recommending that Braille be one of the possible choices for “renditions” of an EPUB 3 document.</p>

<h2>Technical requirements</h2>
<ol>
<li>Metadata for search and discovery. Objective is to identify the language, grade and the Braille code (music, math etc.). Important to note that for now we are looking for the place folders, the ontology for the metadata will be populated with the time.</li>
<li>Identify the Braille rendition in a multiple rendition publication.</li>
<li>Inline metadata to inform the user about the language, grade and Braille code for a block of Braille in publication. For example, it is possible that chunks of music Braille code is used in one or more blocks in a publication.</li>
</ol>


<h2>Proposed Properties</h2>

<p>Our intent here is to conform to the metadata schema used by <a href="https://schema.org/">Schema.org</a>. We hope to abstract the general codes and types so that, along with the language metadata, search engines can present to a user documents containing the correct language and braille codes desired. The properties listed below are not considered to be comprehensive. We hope to gather feedback so that the list becomes more comprehensive over time.</p>

<ul>
<li>braille 
<ul><li>braille/literary
<ul><li>braille/literary/uncontracted</li>
<li>braille/literary/contracted</li>
<li>braille/literary/grade-0</li>
<li>braille/literary/grade-1</li>
<li>braille/literary/grade-2</li>
<!-- This could be extended to cover additional levels of contraction of different naming conventions. The term is agnostic in that it implies whatever meaning is appropriate for the gien region or language metadata.-->
</ul>
</li>
<li>braille/unified
<!-- Braille that combines literary and mathmatics into a unified code.-->
<ul><li>braille/unified/uncontracted</li>
<li>braille/unified/contracted</li>
</ul>
</li>
<li>braille/math
<ul>
<li>braille/math/nemeth</li>
<li>braille/math/uk</li>
<li>braille/math/marburg</li>
</ul>
</li>
<li>braille/music
</li>
<li>braille/phonetic
</li>
<li>braille/chemestry
</li>
<li>braille/computer
<ul>
<li>6-dot</li>
<li>8-dot</li>
</ul>
</li>
<li>braille/symbolic
</li>
</ul>
</li>
</ul>
