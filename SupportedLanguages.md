Voikko supports spell checking, hyphenation, grammar checking and morphological analysis for Finnish. Spell checking is supported also for other languages using zhfst spelling dictionaries.

Libvoikko has support for several versioned dictionary formats and backends:

## Supported backends

 * **Version 5** VFST based dictionary format for Finnish language (enabled by default)
 * **Version 3** HFST based spelling dictionary format for multiple languages (enabled by default)
   * Supports ZHFST speller archives.
 * **Version 2** Malaga based dictionary format for Finnish language (deprecated, disabled by default)

## Prospective backends

 * Language independed VFST speller format
 * Lttoolbox / Apertium (experimental)
   * BLOCKER: Namespace pollution (generic class names in default namespace)
 * **Version 4**: HFST + VISLCG3 language independent format for spelling and grammar checkers.

## Old backends and formats

 * **"Version 0"** or the unversioned format was used by libvoikko 1.0 and 1.1 for Finnish dictionaries. It is
   not supported in later versions.
 * **Version 1** was the first versioned Malaga based dictionary format for Finnish language. It was supported
   in libvoikko versions 1.2 - 2.1.
 * **Version 2** was the second Malaga based dictionary format for Finnish language. It has been supported in
   libvoikko since version 2.2 but it was deprecated in favor of version 5 VFST dictionaries in libvoikko 4.0.

## Available morphologies

 * Finnish (Malaga and VFST): voikko-fi
 * Finnish (HFST): Omorfi
 * North Sámi and Lule Sámi (HFST): https://victorio.uit.no/langtech/trunk/gt
 * Icelandic (Lttoolbox)

## See also

 * Lttoolbox/Apertium: http://wiki.apertium.org/wiki/List_of_dictionaries
   * NOTE: Dictionaries outside of "incubator" and with higher number of lemmata are more likely to be reliable/suitable for spell checking.