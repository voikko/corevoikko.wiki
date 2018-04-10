# Building libvoikko and voikko-fi for use in JavaScript applications

Libvoikko can be compiled into pure JavaScript and it runs in browser and Node environments quite nicely.
See this [interactive demo](https://www.puimula.org/htp/testing/js-libvoikko/js-libvoikko-demo.html).

Clone and configure to build the library that supports dictionary format 5 (Finnish VFST).
<pre>
git clone https://github.com/voikko/corevoikko
cd corevoikko/libvoikko
source ~/emscripten/emsdk_portable/emsdk_set_env.sh
./autogen.sh
js/configure.sh
</pre>

If you want to embed the dictionary or use a preload file you need to fetch or build
the dictionary or dictionaries that you need. Here we just download the latest snapshot
of the standard Finnish dictionary.
<pre>
wget https://www.puimula.org/htp/testing/voikko-snapshot-v5/dict.zip
unzip dict.zip
rm dict.zip
</pre>

## Select how you want to load the dictionaries

You need to select one of the three options below to build the library.

Preload mode is efficient in web environment but it cannot be used with Node:
<pre>
js/build.sh preload
</pre>

Embed mode works with Node but is slow to load in web environment:
<pre>
js/build.sh embed
</pre>

You can also choose not to load any dictionaries by default. Maybe you want to build the dictionaries separately or use the native file system directly (this is possible when you use Node). Consult Emscripten documentation on how you can load files to the virtual file system before the library is initialized:
<pre>
js/build.sh plain
</pre>

## Testing the library and dictionary with Node

<pre>
$ node
> const Libvoikko = require('./js/libvoikko.js')()
> let v = Libvoikko.init("fi")
> v.analyze("alusta")
[ { BASEFORM: 'alustaa',
    CLASS: 'teonsana',
    FSTOUTPUT: '[Lt][Xp]alustaa[X]alusta[Tk][Ap][P2][Ny][Eb]',
    MOOD: 'imperative',
    NEGATIVE: 'both',
    NUMBER: 'singular',
    PERSON: '2',
    STRUCTURE: '=pppppp',
    TENSE: 'present_simple',
    WORDBASES: '+alustaa(alustaa)' },
  { BASEFORM: 'alku',
    CLASS: 'nimisana',
    FSTOUTPUT: '[Ln][Xp]alku[X]alu[Sela][Ny]sta',
    NUMBER: 'singular',
    SIJAMUOTO: 'sisaeronto',
    STRUCTURE: '=pppppp',
    WORDBASES: '+alku(alku)' },
  { BASEFORM: 'alus',
    CLASS: 'nimisana',
    FSTOUTPUT: '[Ln][Xp]alus[X]alu[Sp][Ny]sta',
    NUMBER: 'singular',
    SIJAMUOTO: 'osanto',
    STRUCTURE: '=pppppp',
    WORDBASES: '+alus(alus)' },
  { BASEFORM: 'alunen',
    CLASS: 'nimisana',
    FSTOUTPUT: '[Ln][Xp]alunen[X]alu[Sp][Ny]sta',
    NUMBER: 'singular',
    SIJAMUOTO: 'osanto',
    STRUCTURE: '=pppppp',
    WORDBASES: '+alunen(alunen)' },
  { BASEFORM: 'alusta',
    CLASS: 'nimisana',
    FSTOUTPUT: '[Ln][Xp]alusta[X]alust[Sn][Ny]a',
    NUMBER: 'singular',
    SIJAMUOTO: 'nimento',
    STRUCTURE: '=pppppp',
    WORDBASES: '+alusta(alusta)' } ]
</pre>