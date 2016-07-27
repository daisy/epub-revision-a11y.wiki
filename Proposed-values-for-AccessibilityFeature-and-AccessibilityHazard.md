The page lists proposed values and their descriptions for schema.org accessibilityFeature and accessibilityHazard properties.

## accessibilityFeature

Value | Description
--------------------|----------------------------------------
synchronizedAudioText | Describes a resource that offers both audio and text, with information that allows them to be rendered simultaneously. The granularity of the synchronization is not specified. This term is not recommended when the only material that is synchronized is the document headings.
rubyAnnotations | Indicates that ruby annotations are provided in the content. Ruby annotations are used as pronunciation guides for the logographic characters for languages like Chinese or Japanese. It makes difficult Kanji or CJK ideographic characters more accessible. It can have four levels: <ul><li>rubyAnnotations/full (every CJK ideographic character has ruby)</li><li>rubyAnnotations/partial (some CJK ideographic characters have ruby)</li><li>rubyAnnotations/originaal (EPUB publication has the same ruby as the original publication)</li><li>rubyAnnotations/unknown (the use of ruby is not known).</li></ul>  The absence of ruby/annotations/* implies that no CJK ideographic characters have ruby.

## accessibilityHazard

Value | Description
--------------------|--------------------------------
unknown | The accessibilityHazard in the publication is not known

