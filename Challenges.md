# Challenges 

Information extraction challenges of the MTE (planetary science text) domain and how we solved them.

## Text processing
* Need to use UTF-8 to encode corpus to support non-ASCII characters that tell us important things about units (e.g., Greek letters: microns, degree symbol: degrees, carets: exponents)
* Use "space period" (" .") to terminate sentences or fragments to improve Sundance's ability to parse the text

## Term extraction
* Adjectives like "potassic" or "Fe-rich"

## Relationship extraction
* Relationships of interest (e.g., "contains") can cross sentences
