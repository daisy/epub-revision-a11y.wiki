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
