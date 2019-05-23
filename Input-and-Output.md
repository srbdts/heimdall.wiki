# Compatible formats

Heimdall is compatible with all plain text files and most xml-files. Note that Xml-files are only processable if they have a dedicated tag to mark every word. In the following snippet, taken from the EMMA corpus, this tag is *&lt;w&gt;*. It does not matter if the tag has additional attributes or not - Heimdall will work as long as all relevant text in the file is immediately enclosed by a tag of the same kind.

```xml
<p>
    <w>My</w>
    <w>Lords</w>
    <w>,</w>
    <w>this</w>
    <w>was</w>
    <w>not</w>
    <w>all</w>
    <w>.</w>
</p>
```
In addition to the word-level tag, the xml-option requires you to specify a section-level tag too. The section tag determines the size of the text blocks within which Heimdall looks for foreign language sequences. If your texts contain tags to mark single lines or paragraphs (like the *&lt;p&gt;*-tag in the snippet above), you could specify those, in which case Heimdall firsts extracts all *&lt;p&gt;*-elements, then collects all word-level elements within these paragraphs, and searches them for foreign language sequences.

This implies that:
1.  Word-tags not enclosed in *&lt;p&gt;* elements will be skipped;
1.  Foreign language sequences that stretch beyond a single *&lt;p&gt;* element will not be retrieved in their entirety (but may be retrieved in parts, each part bound by the *&lt;p&gt;* element it's embedded in). 

If your xml-texts have tags at various levels of granularity, it's probably best to experiment with the section tags a bit. Smaller sections (like lines) might lead to better detection of the boundaries of a foreign sequence if these boundaries coincide with a line boundary, but systematically prevent you from finding larger foreign languge spans. Bigger sections (like entire documents) enable you to detect longer sequences, but they ignore information about the internal structure of your document, which may lead to a poorer detection of foreign sequence boundaries.

# Sample Directories

  