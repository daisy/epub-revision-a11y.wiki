# Metadata for Describing Braille Documents or Portions Thereof
This page proposes a metadata format for the description of braille material, including entire documents as well as shorter texts encoded in braille (e.g., the labels of a tactile graphic).

# Representative Applications
The format proposed here may be used for any application that would benefit from a precise identification of the braille standards followed in the preparation of a text. Examples of such applications include the following.

* Discovery: filtering or ranking the results of bibliographical searches.
* Selecting the appropriate braille form of a document to provide to a student in an educational setting, where multiple versions are available.
* Providing an unambiguous vocabulary with which to specify an individual's preference for specific braille codes.

# Syntax
Text encoded in braille is described in the metadata by a string that begins with "braille", which is then optionally followed by a slash ("/") character and a slash-separated sequence of one or more Braille Standard Identifiers. Each Braille Standard Identifier begins with a letter, which is followed by zero or more letters, digits, hyphens or underscores. Braille Standard Identifiers are not case-sensitive.

Formally, the syntax is described in the following Extended BNF grammar (see ISO/IEC 14977: 1996).

```
Braille Metadata = "braille" , [ "/" , Braille Standard Identifiers ];
Braille Standard Identifiers = Braille Standard Identifier |
	Braille Standard Identifier , "/" , Braille Standard Identifiers ;

Braille Standard Identifier = letter , { letter | digit | "-" | "_" } ;

letter = "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" |
	"k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" |
	"u" | "v" | "w" | "x" | "y" | "z" |
	"A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" |
	"K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" |
	"U" | "V" | "W" | "X" | "Y" | "Z" ;

digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
```

# Assignment of meaning to Braille Standard Identifiers
Each Braille Standard Identifier uniquely designates a braille code or formatting standard. It is proposed that a registry of Braille Standard Identifiers be established, where each entry in the registry specifies the Identifier, provides a description of the associated braille code or formatting standard, and gives the citation of the document in which the standard is defined. Where a braille standard defines multiple variants of a single code (e.g., contracted and uncontracted variants of a code capable of representing text), two or more Braille Standard Identifiers may be associated with the same standard. For example `british-1` and `british-2` could be assigned to British Braille, Grade I, and British Braille, Grade II, respectively.

# Examples of Braille Metadata
*Note*: throughout this document, examples of Braille Standard Identifiers are provided for illustrative purposes only. The full list of Braille Standard Identifiers is maintained in the registry, as described above.

 *Example 1:* Literary text in British Braille, grade II.
+## Example 1: Literary text in British Braille, grade II.
 
 `accessibilityFeature=braille/british-2`
 
-*Example 2:* North American mathematics textbook with Nemeth code. We here suppose that the registry contains two entries for English Braille, American Edition - one for Grade I and another for Grade II. We also assume that the Code of Braille Textbook Formats is followed in the braille transcription of the publication.
+## Example 2: North American mathematics textbook with Nemeth code. We here suppose that the registry contains two entries for English Braille, American Edition - one for Grade I and another for Grade II. We also assume that *Braille Formats: Principles of Print-toBraille Transcription* (2011) is followed in the braille transcription of the publication.
 
-`accessibilityFeature=braille/ebae-2/nemeth/textbook-format`
+`accessibilityFeature=braille/ebae-2/nemeth/braille-formats-2011`
 
-*Example 3:* contracted French braille text that follows the Abrege Orthographique Francais Etendu.
+## Example 3: contracted French braille text that follows the Abrege Orthographique Francais Etendu.
 
 `accessibilityFeature=braille/aoe`
 
-*Example 4*: A document written in Unified English Braille (UEB). It may, but need not contain mathematical notation. (UEB is a code that can represent both English text and mathematical notation as well as the ASCII characters used in computer programming.)
+## Example 4: A document written in Unified English Braille (UEB). It may, but need not contain mathematical notation. (UEB is a code that can represent both English text and mathematical notation as well as the ASCII characters used in computer programming.)
 
 `accessibilityFeature=braille/ueb`
 
-*Example 5:* a document transcribed in Unified English Braille, but with much of its mathematical content written in nemeth code.
+## Example 5: a document transcribed in Unified English Braille, but with much of its mathematical content written in nemeth code.
 
 `accessibilityFeature=braille/ueb/nemeth`
 
-*Example 6:* a musical score that includes English text transcribed according to English Braille, American Edition, Grade I.
+## Example 6: a musical score that includes English text transcribed according to English Braille, American Edition, Grade I.
 
 `accessibilityFeature=braille/ebae-1/music`
 
-*Example 7:* a braille document which is not known to conform to any code or formatting standard listed in the registry.
+## Example 7: a braille document which is not known to conform to any code or formatting standard listed in the registry.
 
 `accessibilityFeature=braille`
