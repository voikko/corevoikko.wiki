This is the development wiki for Voikko. Feel free to edit this wiki or add pages for any topic related to Voikko.

## Bugs and feature requests

Bugs and feature requests should be reported as issues in GitHub. All linguistic issues and issues related to libvoikko should be filed under **corevoikko**. Application integration components have their own issue trackers.

## Application support

### Supported applications

<table>
<tr><td> <strong>Application</strong> </td><td> <strong>Integration with Voikko</strong> </td><td> <strong>Status</strong> </td><td> <strong>Maintained by/within</strong> </td><td> <strong>Releases</strong> </td><td> <strong>SCM</strong> 
</td></tr>

<tr><td>LibreOffice</td><td>as extension</td><td>stable</td><td>Voikko project</td>
<td><a href="http://voikko.puimula.org">http://voikko.puimula.org</a></td><td><a href="https://github.com/voikko/libreoffice-voikko">GIT</a></td></tr>

<tr><td>Firefox, Iceweasel</td><td>as extension</td><td>stable</td><td>Voikko project</td><td><a href="http://voikko.puimula.org">http://voikko.puimula.org</a></td><td><a href="https://github.com/voikko/mozvoikko">GIT</a></td></tr>

<tr><td> applications using Enchant spell checking library or Enchant Ispell emulation </td><td> built in </td><td> stable (Ispell emulation is incomplete) </td><td> Enchant project </td><td> <a class="ext-link" href="http://www.abisource.com/projects/enchant/"><span class="icon">http://www.abisource.com/projects/enchant/</span></a> </td><td> <a class="ext-link" href="http://www.abisource.com/viewvc/enchant/trunk/"><span class="icon">browse SVN</span></a> 
</td></tr><tr><td> applications using OS X spell service </td><td> spell service implementation </td><td> stable </td><td> Marko Wallin </td><td> <a class="ext-link" href="http://verteksi.net/lab/osxspell/"><span class="icon">http://verteksi.net/lab/osxspell/</span></a> </td><td> <a class="ext-link" href="http://verteksi.net/git/osxspell/"><span class="icon">GIT</span></a> 

</td></tr>

<tr><td>applications using Ispell</td><td>wrapper (tmispell)</td><td>unmaintained, use Enchant instead </td><td>Voikko project</td><td><a href="http://voikko.puimula.org">http://voikko.puimula.org</a> </td><td><a href="https://github.com/voikko/tmispell">GIT</a></td></tr>

<tr><td> <a class="ext-link" href="http://lucene.apache.org/solr/"><span class="icon">Apache Solr search platform</span></a> </td><td> as plugin </td><td>stable</td><td> The National Library of Finland </td><td> <a class="ext-link" href="https://github.com/KDK-Alli/SolrPlugins/wiki/Voikko-plugin"><span class="icon">Instructions</span></a> </td><td> <a class="ext-link" href="https://github.com/KDK-Alli/SolrPlugins"><span class="icon">GIT</span></a>, <a class="ext-link" href="https://github.com/KDK-Alli/NDL-VuFind-Solr/blob/master/vufind/biblio/conf/schema.xml"><span class="icon">config</span></a>, <a class="ext-link" href="https://github.com/KDK-Alli/NDL-VuFind-Solr"><span class="icon">Full Solr example</span></a> </td>

<tr><td> <a class="ext-link" href="http://www.elasticsearch.org/">Elasticsearch</a> </td><td> as plugin </td><td> in testing </td><td> Evident Solutions </td><td>
<a class="ext-link" href="https://bitbucket.org/evidentsolutions/elasticsearch-analysis-voikko"><span class="icon">Instructions</span></a> </td><td> <a class="ext-link" href="https://bitbucket.org/evidentsolutions/elasticsearch-analysis-voikko/src"><span class="icon">GIT</span></a> </td></tr>

<tr><td>applications for Android</td><td>spell service implementation</td><td>in testing</td><td>Harri Pitkänen</td><td><a href="https://github.com/voikko/droidvoikko/wiki">https://github.com/voikko/droidvoikko/wiki</a> </td><td><a href="https://github.com/voikko/droidvoikko">GIT</a></td></tr>

<tr><td>Subtitle Edit</td><td>built in</td><td>stable (separate download for Finnish)</td><td>Nikolaj Olsson</td><td><a href="http://www.nikse.dk/SubtitleEdit/">http://www.nikse.dk/SubtitleEdit</a> </td><td><a href="http://code.google.com/p/subtitleedit/source/browse/trunk/">browse SVN</a></td></tr>

<tr><td>PostgreSQL</td><td>extension</td><td>unknown</td><td>Houston Inc.</td><td><a href="https://github.com/Houston-Inc/dict_voikko">https://github.com/Houston-Inc/dict_voikko</a> </td><td><a href="https://github.com/Houston-Inc/dict_voikko">GIT</a></td></tr>

</td></tr></table>