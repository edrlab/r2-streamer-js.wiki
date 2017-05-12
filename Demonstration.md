# Reader / navigator links

EPUB.js:

https://s3.amazonaws.com/epubjs-manifest/examples/manifest.html?href=https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json

Hadrien's viewer:

https://readium2-kpobheasmv.now.sh/readerHADRIEN/?manifest=true&href=https%3A%2F%2Freadium2-kpobheasmv.now.sh%2Fpub%2Fd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg%3D%3D%2Fmanifest.json

https://hadriengardeur.github.io/webpub-manifest/examples/viewer/?manifest=true&href=https%3A%2F%2Freadium2-kpobheasmv.now.sh%2Fpub%2Fd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg%3D%3D%2Fmanifest.json

NYPL viewer:

https://readium2-kpobheasmv.now.sh/readerNYPL/?url=https%3A%2F%2Freadium2-kpobheasmv.now.sh%2Fpub%2Fd2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg%3D%3D%2Fmanifest.json

# NodeJS "streamer" app

Main deployment URL (Now):
https://readium2-kpobheasmv.now.sh

Secondary deployment URL (Heroku):
https://readium2.herokuapp.com

# Test EPUB

`wasteland-otf-obf.epub`
(contains obfuscated fonts)

From: https://idpf.github.io/epub3-samples/samples.html (also see: https://github.com/IDPF/epub3-samples )

# Raw JSON data

(note that the JSON is canonical, keys are recursively alphabetically sorted)

`application/webpub+json` "webpub" manifest:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json

`application/vnd.readium.mo+json` Media Overlays ("MO"):

Full MO: https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay

Single-chapter MO: https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay?resource=chapter.xhtml

Note that these URLs are fictitious, as the current test EPUB (Wasteland) does not contains MO.

# Pretty JSON data (debug)

Note that each page displays the partial JSON output (manifest fragment), immediately followed by a dump of the data model used internally by the "streamer" app.

## Whole

`/show` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show

...or alternatively, `/show/all` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/all

## Filtered

Cover, `/cover` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/cover

Table of Contents, `/toc` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/toc

Metadata, `/metadata` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/metadata

Spine, `/spine` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/spine

Page List, `/pagelist` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/pagelist

Landmarks, `/landmarks` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/landmarks

Links, `/links` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/links

Resources, `/resources` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/resources

Media Overlays, `/mediaoverlays` URL suffix:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/mediaoverlays

# EPUB resource URLs

`wasteland-content.xhtml` (filepath relative to OPF package, as expressed by the links in the "webpub" JSON manifest):
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/wasteland-content.xhtml

Alternatively, filepath absolute to the zip archive / EPUB container:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland-content.xhtml

...which means that other zip entries can be accessed too:

`META-INF/container.xml`:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/META-INF/container.xml

`EPUB/wasteland.opf`:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland.opf

For text files, the `show` query string parameter can be added to the URL
in order to display the raw / unrendered contents inside the page. e.g.:
https://readium2-kpobheasmv.now.sh/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/EPUB/wasteland.opf?show=1