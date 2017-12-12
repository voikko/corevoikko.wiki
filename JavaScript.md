# Building libvoikko and voikko-fi for use in JavaScript applications

<pre>
git clone https://github.com/voikko/corevoikko
cd corevoikko/libvoikko
source ~/emscripten/emsdk_portable/emsdk_set_env.sh
./autogen.sh
js/configure.sh

wget https://www.puimula.org/htp/testing/voikko-snapshot-v5/dict.zip
unzip dict.zip
rm dict.zip

</pre>