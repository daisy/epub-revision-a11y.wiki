<h1 id="metadata-for-describing-braille-documents-or-portions-thereof">Metadata for Describing Braille Documents or Portions Thereof</h1>
<p>This page proposes a metadata format for the description of braille material, including entire documents as well as shorter texts encoded in braille (e.g., the labels of a tactile graphic).</p>
<h1 id="representative-applications">Representative Applications</h1>
<p>The format proposed here may be used for any application that would benefit from a precise identification of the braille standards followed in the preparation of a text. Examples of such applications include:</p>
<ul>
<li>Discovery: filtering or ranking the results of bibliographical searches.</li>
<li>Selecting the appropriate braille form of a document to provide to a student in an educational setting, where multiple versions are available.</li>
<li>Providing an unambiguous vocabulary with which to specify an individual's preference for specific braille codes.</li>
</ul>
<h1 id="syntax">Syntax</h1>
<p>Text encoded in braille is described in the metadata by a string that begins with &quot;braille&quot;, which is then optionally followed by a slash (&quot;/&quot;) character and a slash-separated sequence of one or more Braille Standard Identifiers. Each Braille Standard Identifier begins with a letter, which is followed by zero or more letters, digits, hyphens or underscores. Braille Standard Identifiers are not case-sensitive. The order in which Braille Standard Identifiers occur is not significant.</p>
<p>Formally, the syntax is described in the following Extended BNF grammar (see ISO/IEC 14977: 1996).</p>
<pre><code>Braille Metadata = &quot;braille&quot; , [ &quot;/&quot; , Braille Standard Identifiers ] ;
Braille Standard Identifiers = Braille Standard Identifier |
    Braille Standard Identifier , &quot;/&quot; , Braille Standard Identifiers ;

Braille Standard Identifier = letter , { letter | digit | &quot;-&quot; | &quot;_&quot; } ;

letter = &quot;a&quot; | &quot;b&quot; | &quot;c&quot; | &quot;d&quot; | &quot;e&quot; | &quot;f&quot; | &quot;g&quot; | &quot;h&quot; | &quot;i&quot; | &quot;j&quot; |
    &quot;k&quot; | &quot;l&quot; | &quot;m&quot; | &quot;n&quot; | &quot;o&quot; | &quot;p&quot; | &quot;q&quot; | &quot;r&quot; | &quot;s&quot; | &quot;t&quot; |
    &quot;u&quot; | &quot;v&quot; | &quot;w&quot; | &quot;x&quot; | &quot;y&quot; | &quot;z&quot; |
    &quot;A&quot; | &quot;B&quot; | &quot;C&quot; | &quot;D&quot; | &quot;E&quot; | &quot;F&quot; | &quot;G&quot; | &quot;H&quot; | &quot;I&quot; | &quot;J&quot; |
    &quot;K&quot; | &quot;L&quot; | &quot;M&quot; | &quot;N&quot; | &quot;O&quot; | &quot;P&quot; | &quot;Q&quot; | &quot;R&quot; | &quot;S&quot; | &quot;T&quot; |
    &quot;U&quot; | &quot;V&quot; | &quot;W&quot; | &quot;X&quot; | &quot;Y&quot; | &quot;Z&quot; ;

digit = &quot;0&quot; | &quot;1&quot; | &quot;2&quot; | &quot;3&quot; | &quot;4&quot; | &quot;5&quot; | &quot;6&quot; | &quot;7&quot; | &quot;8&quot; | &quot;9&quot; ;</code></pre>
<h1 id="assignment-of-meaning-to-braille-standard-identifiers">Assignment of Meaning to Braille Standard Identifiers</h1>
<p>Each Braille Standard Identifier uniquely designates a braille code or formatting standard. It is proposed that a registry of Braille Standard Identifiers be established, where each entry in the registry specifies the Identifier, provides a description of the associated braille code or formatting standard, and gives the citation of the document in which the standard is defined. Where a braille standard defines multiple variants of a single code (e.g., contracted and uncontracted variants of a code capable of representing text), two or more Braille Standard Identifiers may be associated with the same standard. For example <code>british-1</code> and <code>british-2</code> could be assigned with <em>British Braille</em>, Grade I, and <em>British Braille</em>, Grade II, respectively.</p>
<h1 id="examples-of-braille-metadata">Examples of Braille Metadata</h1>
<p><em>Note</em>: throughout this document, examples of Braille Standard Identifiers are provided for illustrative purposes only. The full list of Braille Standard Identifiers is maintained in the registry, as described above.</p>
<p><em>Example 1:</em> Literary text in <em>British Braille</em>, grade II.</p>
<pre><code>braille/british-2</code></pre>
<p><em>Example 2:</em> North American mathematics textbook with Nemeth code. We here suppose that the registry contains two entries for <em>English Braille, American Edition</em> - one for Grade I and another for Grade II. We also assume that the <em>Code of Braille Textbook Formats</em> is followed in the braille transcription of the publication.</p>
<pre><code>braille/ebae-2/nemeth/textbook-format</code></pre>
<p><em>Example 3:</em> contracted French braille text that follows the <em>Abrege Orthographique Francais Etendu</em>.</p>
<pre><code>braille/aoe</code></pre>
<p><em>Example 4</em>: A document written in <em>Unified English Braille</em> (UEB). It may, but need not contain mathematical notation. (UEB is a code that can represent both English text and mathematical notation as well as the ASCII characters used in computer programming.)</p>
<pre><code>braille/ueb</code></pre>
<p><em>Example 5:</em> a document transcribed in <em>Unified English Braille</em>, but with much of its mathematical content written in <em>Nemeth Code</em>.</p>
<pre><code>braille/ueb/nemeth</code></pre>
<p><em>Example 6:</em> a musical score that includes English text transcribed according to <em>English Braille, American Edition</em>, Grade I.</p>
<pre><code>braille/ebae-1/music</code></pre>
<p><em>Example 7:</em> a braille document which is not known to conform to any code or formatting standard listed in the registry.</p>
<pre><code>braille</code></pre>