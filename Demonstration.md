# Demo app

Main deployment URL (Heroku):
https://readium2.herokuapp.com

Secondary deployment URL (Now):
https://readium2-zvltmimmjy.now.sh

# Test EPUB

`wasteland-otf-obf.epub`
(contains obfuscated fonts)

From: https://idpf.github.io/epub3-samples/samples.html (also see: https://github.com/IDPF/epub3-samples )

# Raw JSON data

(note that the JSON is canonical, keys are recursively alphabetically sorted)

"webpub" manifest: `application/webpub+json`
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json

Media Overlays ("MO"): `application/vnd.readium.mo+json`
(fictitious URLs, as the Wasteland test EPUB does not contains MO)

Full MO: https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay

Single-chapter MO: https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/media-overlay?resource=chapter.xhtml

# Pretty JSON data (debug)

## Whole

`/show` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show

...or alternatively, `/show/all` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/all

## Filtered

Cover, `/cover` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/cover

Table of Contents, `/toc` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/toc

Metadata, `/metadata` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/metadata

Spine, `/spine` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/spine

Page List, `/pagelist` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/pagelist

Landmarks, `/landmarks` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/landmarks

Links, `/links` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/links

Resources, `/resources` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/resources

Media Overlays, `/mediaoverlays` URL suffix:
https://readium2.herokuapp.com/pub/d2FzdGVsYW5kLW90Zi1vYmYuZXB1Yg==/manifest.json/show/mediaoverlays





