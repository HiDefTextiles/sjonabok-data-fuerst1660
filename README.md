# Das Neue Modelbuch, parts I–IV (1660)

First draft containing 178 gallery grids. The edition is partly digitised.

Historical comparison record and rights: [The Metropolitan Museum of Art](https://www.metmuseum.org/art/collection/search/350203). The upstream catalogue lists the source as Public Domain. The CSV files preserve the available provenance and review notes.

Extracted from [Sjonabok at 95e1da9a465e](https://github.com/HiDefTextiles/Sjonabok/tree/95e1da9a465e922baab56e9cf1b975b8845d2edd). To generate gallery data, run `make gallery-data BOOKS_DIR=/path/to/sjonabok-data-fuerst1660/patterns/books` from the Sjonabok checkout.

[Browse the motif gallery](https://hideftextiles.github.io/sjonabok-data-fuerst1660/).

[Browse catalogue metadata and references](metadata/README.md).

## CEPR reconstruction index

The [CEPR plate index](books/cepr-plate-index.csv) covers 177 references
from the thumbnail index and Part III, plate 1 from the addendum. It links
the thematic chart pages, records explicit verso references and lists
Clark scan leaves and draft grid candidates. Leaf candidates from
sequence still need visual confirmation. The existing grid ledger’s
numeric plate column supplies the scan sequence number for draft grid
candidates. It differs from the CEPR plate number.

All four parts are represented in the [bound Clark scan](https://archive.org/details/modelbucht1400frst),
which supplied the draft grids. The Met record documents a separate
witness. The bound Clark copy lacks Part III, plate 1. The
[CEPR addendum](https://archive.org/details/FurstAddenda) supplies a
reconstruction from a [BnF witness](https://catalogue.bnf.fr/ark:/12148/cb352849951).
CEPR’s chart legends and bibliography differ in their first two part
titles. The CSV keeps the numbers printed beside the charts and thumbnails.

The gallery has 113 side-by-side comparisons across 110 source-plate references.
Each uses an aligned excerpt from the CEPR chart. The original card shows
where that excerpt fits in the larger grid. The comparison ledger records
the page, crop, transformation and cell agreement.

The index also lists high-scoring grid candidates for review. The score
is a normalized correlation for a local excerpt, with rotations and
polarity considered. A repeated ornament can score highly on a different
plate, so the proposed candidates still need a plate check.

CEPR T1 plates 2 and 3 were visually located in a second Clark copy
(`modelbuchtei1200frst`), on scan leaves n12 and n14. The plate index
records these links under the alternate witness.

The [segmentation review](books/segmentation-review.csv) records the four
combined readings split at printed dividers and the excluded extraction
fragments. The parent readings and fragments are in `patterns/archived-drafts`.
The n416 fragments come from one floral plate and need a new grid fit.
Comparison previews show the aligned scan excerpt. Gallery TXT downloads
preserve the full grid for each displayed chart.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
