Voikko supports spell checking, hyphenation, grammar checking and morphological analysis for Finnish. Spell checking is supported also for other languages using zhfst spelling dictionaries.

Libvoikko has support for several versioned dictionary formats and backends:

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

## Old backends and formats

 * "version 0" or the unversioned format was used by libvoikko 1.0 and 1.1 for Finnish dictionaries. It is
   not supported in later versions.
 * version 1 was the first versioned Malaga based dictionary format for Finnish language. It was supported
   in libvoikko versions 1.2 - 2.1.
 * version 2 was the second Malaga based dictionary format for Finnish language. It has been supported in
   libvoikko since version 2.2 but it was deprecated in favor of version 5 VFST dictionaries in libvoikko 4.0.

## Available morphologies

 * Finnish (Malaga and VFST): Suomi-malaga
 * Finnish (HFST): Omorfi
 * North Sámi and Lule Sámi (HFST): https://victorio.uit.no/langtech/trunk/gt
 * Icelandic (Lttoolbox)

## See also

 * Lttoolbox/Apertium: http://wiki.apertium.org/wiki/List_of_dictionaries
   * NOTE: Dictionaries outside of "incubator" and with higher number of lemmata are more likely to be reliable/suitable for spell checking.