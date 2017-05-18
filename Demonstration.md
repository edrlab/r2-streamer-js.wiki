# NodeJS "streamer" service

https://readium2-mlowondbfb.now.sh

(with various reader/viewer/navigator links)

# Built-in test EPUBs

`wasteland-otf-obf.epub`
(contains obfuscated fonts)

`childrens-literature.epub`

From: https://idpf.github.io/epub3-samples/samples.html (also see: https://github.com/IDPF/epub3-samples )

# Custom EPUBs (remote URLs)

Any HTTP URL pointing to a packed EPUB:

https://readium2-mlowondbfb.now.sh/url/

Try with:  
`https://readium.firebaseapp.com/epub_content/internal_link.epub`  
( https://readium2-mlowondbfb.now.sh/pub/aHR0cHM6Ly9yZWFkaXVtLmZpcmViYXNlYXBwLmNvbS9lcHViX2NvbnRlbnQvaW50ZXJuYWxfbGluay5lcHVi/ )  
for a simple test file,  
...or:  
`https://rawgit.com/readium/readium-test-files/master/functional/smoke-tests/SmokeTestFXL/SmokeTestFXL.epub`  
( https://readium2-mlowondbfb.now.sh/pub/aHR0cHM6Ly9yYXdnaXQuY29tL3JlYWRpdW0vcmVhZGl1bS10ZXN0LWZpbGVzL21hc3Rlci9mdW5jdGlvbmFsL3Ntb2tlLXRlc3RzL1Ntb2tlVGVzdEZYTC9TbW9rZVRlc3RGWEwuZXB1Yg==/ )  
for a large sample (>5MB).

Note that HTTP partial requests (byte ranges) are used to query fragments of the EPUB's zip archive "on demand".
If the server does not support "accept-ranges: bytes", then the download fallback is used (for small EPUB files only).

Loads of sample EPUBs located in this GitHub repository, in both exploded and zipped form:
https://github.com/pmstss/epub-books

For example, this large video/audio EPUB (30MB):
https://github.com/pmstss/epub-books/blob/master/cc-shared-culture.epub
...can be referenced directly via a rawgit.com URL:
`https://rawgit.com/pmstss/epub-books/master/cc-shared-culture.epub`
...and its contents displayed:
https://readium2-mlowondbfb.now.sh/pub/aHR0cHM6Ly9yYXdnaXQuY29tL3Btc3Rzcy9lcHViLWJvb2tzL21hc3Rlci9jYy1zaGFyZWQtY3VsdHVyZS5lcHVi/manifest.json/show/all
...checkout video streaming:
https://readium2-mlowondbfb.now.sh/pub/aHR0cHM6Ly9yYXdnaXQuY29tL3Btc3Rzcy9lcHViLWJvb2tzL21hc3Rlci9jYy1zaGFyZWQtY3VsdHVyZS5lcHVi/EPUB/video/shared-culture.mp4
(in the Google Chrome web browser, the video scrub bar indicates clearly the HTTP byte ranges that are prefetched for media playback of small portions only)

Other large EPUBs (10-20MB) to try in https://readium2-mlowondbfb.now.sh/url :
`https://rawgit.com/pmstss/epub-books/master/moby-dick-mo.epub`
and
`https://rawgit.com/pmstss/epub-books/master/kusamakura-japanese-vertical-writing.epub`


# Raw JSON data

(note that the JSON is canonical, keys are recursively alphabetically sorted)

`application/webpub+json` "webpub" manifest:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json

`application/vnd.readium.mo+json` Media Overlays ("MO"):

Full MO: https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay

Single-chapter MO: https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay?resource=chapter.xhtml

Note that these URLs are fictitious, as the current test EPUB (Wasteland) does not contains MO.

# Pretty JSON data (debug)

Note that each page displays the partial JSON output (manifest fragment), immediately followed by a dump of the data model used internally by the "streamer" app.

## Whole

`/show` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show

...or alternatively, `/show/all` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/all

## Filtered

Cover, `/cover` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/cover

Table of Contents, `/toc` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/toc

Metadata, `/metadata` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/metadata

Spine, `/spine` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/spine

Page List, `/pagelist` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/pagelist

Landmarks, `/landmarks` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/landmarks

Links, `/links` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/links

Resources, `/resources` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/resources

Media Overlays, `/mediaoverlays` URL suffix:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/mediaoverlays

# EPUB resource URLs

`wasteland-content.xhtml` (filepath relative to OPF package, as expressed by the links in the "webpub" JSON manifest):
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/wasteland-content.xhtml

Alternatively, filepath absolute to the zip archive / EPUB container:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland-content.xhtml

...which means that other zip entries can be accessed too:

`META-INF/container.xml`:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/META-INF/container.xml

`EPUB/wasteland.opf`:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland.opf

For text files, the `show` query string parameter can be added to the URL
in order to display the raw / unrendered contents inside the page. e.g.:
https://readium2-mlowondbfb.now.sh/pub/L2hvbWUvbm93dXNlci9zcmMvd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland.opf?show=1

# OPDS

Any HTTP URL pointing to a packed EPUB:

https://readium2-mlowondbfb.now.sh/opds/

NYPL INSTANT CLASSICS:  
https://instantclassics-beta.librarysimplified.org/index.xml  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Finstantclassics-beta.librarysimplified.org%2Findex.xml

NYPL OPEN ACCESS:  
http://oacontent.librarysimplified.org/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Foacontent.librarysimplified.org

FEEDBOOKS:  
https://www.feedbooks.com/catalog.atom  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fwww.feedbooks.com%2Fcatalog.atom

WEB ARCHIVE:  
http://bookserver.archive.org/catalog/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fbookserver.archive.org%2Fcatalog%2F

SMASHWORDS:  
http://www.smashwords.com/lexcycle/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fwww.smashwords.com%2Flexcycle%2F

ATRAMENTA:  
http://www.atramenta.net/opds/catalog.atom  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fwww.atramenta.net%2Fopds%2Fcatalog.atom

PRAGPUB:  
https://pragprog.com/magazines.opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fpragprog.com%2Fmagazines.opds

STANDARD EBOOK:  
https://standardebooks.org/opds/all  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fstandardebooks.org%2Fopds%2Fall

OPEN EDITION:  
http://opds.openedition.org  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fopds.openedition.org

REVUES (OPEN EDITION):  
http://bookserver.revues.org  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fbookserver.revues.org

BOOKS ON BOARD:  
http://www.booksonboard.com/xml/catalog.atom  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fwww.booksonboard.com%2Fxml%2Fcatalog.atom

HISTORY STATE GOV:  
https://history.state.gov/api/v1/catalog  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fhistory.state.gov%2Fapi%2Fv1%2Fcatalog

TUEBL.CA:  
http://tuebl.ca/catalog/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Ftuebl.ca%2Fcatalog%2F

FBREADER ARMENIAN:  
http://armebooks.fbreader.org/books/index.xml  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Farmebooks.fbreader.org%2Fbooks%2Findex.xml

EBOOKS GRATUITS:  
http://www.ebooksgratuits.com/opds/feed.php  
==>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fwww.ebooksgratuits.com%2Fopds%2Ffeed.php

MANY BOOKS:  
http://manybooks.net/opds/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fmanybooks.net%2Fopds%2F

eFORGE:  
http://eforge.eu/OPDS/_catalog/index.xml  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Feforge.eu%2FOPDS%2F_catalog%2Findex.xml

EBOOK BIKE:  
https://ebook.bike/catalog  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Febook.bike%2Fcatalog

WOLNELEKTURY:  
http://www.wolnelektury.pl/opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fwww.wolnelektury.pl%2Fopds

MEK.OSZK.HU:  
http://bookserver.mek.oszk.hu  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fbookserver.mek.oszk.hu

LITRES RU:  
http://opds.litres.ru/  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fopds.litres.ru%2F

CHITANKA:  
http://chitanka.info/catalog.opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fchitanka.info%2Fcatalog.opds

GITBOOK:  
https://www.gitbook.com/api/opds/catalog.atom  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fwww.gitbook.com%2Fapi%2Fopds%2Fcatalog.atom%20

LIB RUS EC:  
http://lib.rus.ec/opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Flib.rus.ec%2Fopds

FLASCHENPOST:  
https://flaschenpost.piratenpartei.de/catalog/  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Fflaschenpost.piratenpartei.de%2Fcatalog%2F

ANARCHIST LIB:  
https://theanarchistlibrary.org/opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/https%3A%2F%2Ftheanarchistlibrary.org%2Fopds

BNF.FR (GALLICA):  
http://gallica.bnf.fr/opds  
=>  
https://readium2-mlowondbfb.now.sh/opds/http%3A%2F%2Fgallica.bnf.fr%2Fopds