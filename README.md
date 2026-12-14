# DocumentationPublic

Agito's published documents. Nothing writes here except the promotion job of
[akribis-agito/Documentation](https://github.com/akribis-agito/Documentation),
`_tools/promotion/promote.py`, which also writes this README (AGITO-AN-001,
N19). This repository's main branch refuses every other push, so a pull request
here cannot be merged.

**To change a document, edit its source in Documentation and open the pull
request there.** A document is published here when its entry in Documentation's
`PROMOTION_WHITELIST.yaml` is approved (N31). The keyword reference is published
again whenever its source in Documentation changes, and its PDFs are built again
whenever their cover, version or revision history there changes too.

A document is published here as its renditions: its PDFs and, where it has
them, its HTML editions, as release assets, and its item in `promotion.json`. Only a document whose whitelist entry has
`publish: pages`, the keyword reference first, also has its pages in this
repository, at the path its item names, for browsing page by page or for
external tools.

Each promotion that changes this repository is tagged `promotion-1.N`. A
document's PDFs and HTML editions, one per language, are assets of the release
of the tag that first published its current version; `promotion.json` names
that release. The keyword reference's item also names, as `pdf_commit`, the
Documentation commit its PDFs were built from. A withdrawn document's PDFs and
HTML editions are deleted from every release; a superseded one's stay.
