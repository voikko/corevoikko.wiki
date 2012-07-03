Finnish is currently the only language supported by libvoikko. Experimental support for other languages is planned to be gradually improved. Some support already exists as of version 2.3.

## Supported backends

 * Malaga (enabled by default, can be disabled)

## Prospective backends

 * HFST (experimental)
   * Supports ZHFST speller archives.
   * BLOCKER: writes to temporary files, should just use streams when reading the zip archive.
   * Otherwise ready for stable release once we have a stable dictionary for some language (sme appears to be quite good already)
 * Lttoolbox / Apertium (experimental)
   * BLOCKER: Namespace pollution (generic class names in default namespace)
 * VFST (experimental)
   * Successor for Malaga backend, expected to be usable by Q4/2013.

## Available morphologies

 * Finnish (Malaga and VFST): Suomi-malaga
 * Finnish (HFST): Omorfi
 * North Sámi and Lule Sámi (HFST): https://victorio.uit.no/langtech/trunk/gt
 * Icelandic (Lttoolbox)

## See also

 * Lttoolbox/Apertium: http://wiki.apertium.org/wiki/List_of_dictionaries
   * NOTE: Dictionaries outside of "incubator" and with higher number of lemmata are more likely to be reliable/suitable for spell checking.