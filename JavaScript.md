# Building libvoikko and voikko-fi for use in JavaScript applications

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
