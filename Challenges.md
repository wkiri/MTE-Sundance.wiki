Information extraction challenges of the MTE (planetary science text) domain and how we solved them.

## Text processing
* Need to use UTF-8 to encode corpus to support non-ASCII characters that tell us important things about units (e.g., Greek letters: microns, degree symbol: degrees, carets: exponents)
* Use "space period" (" .") to terminate sentences or fragments to improve Sundance's ability to parse the text

## Term extraction
* How best to handle adjectives like "potassic" or "Fe-rich"?  What do we want to extract?
* LPSC 2016 Abstract #2397: "Fm" used as abbreviation for "Formation" (this is even spelled out in the first usage as "Murray Fm (Formation)").  It does not mean the chemical symbol Fm.
* LPSC 2016 Abstract #2397: "Mbr" is an abbreviation for Member.  
* LPSC 2015 Abstract #1901: Target Moenkopi misspelled as Meonkopi.  Elsewhere in the same document, Moenkopi is spelled correctly.  Also, Windjana misspelled as Winjana. 

## Relationship extraction
* Relationships of interest (e.g., "contains") can cross sentences

