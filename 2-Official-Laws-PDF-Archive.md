# Official laws corpus

All text comes from [adala.justice.gov.ma](https://adala.justice.gov.ma), the Ministry of Justice portal.

## Build steps

| Step | Tool | Result |
|---|---|---|
| List the documents | `tools/crawl_adala.py` | `data/adala_catalog.json`, 8,226 documents |
| Choose the laws | by hand | `data/core_laws.json`, 50 laws |
| Download them | `tools/download_core.py` | `data/adala_cache/` (not committed) |
| Cut into articles and index | `tools/build_corpus.py` | `data/corpus.sqlite` (22 MB), `data/corpus_report.json` |

## Reading Arabic PDFs

The stored text of these PDFs is in a broken order: "المادة" can arrive as "ملا ادة", and "الله" as "هللا". `src/pdf_articles.py` rebuilds each line from where the glyphs sit on the page:

- Letters are read right to left by position. Number and Latin runs are turned back.
- A ligature's zero-width letters attach to their real glyph.
- A gap wider than 11% of the font size is a word gap. Stored spaces are ignored.
- Fake bold, which prints each letter twice, is reduced to one.
- Small print at the foot of a page is a footnote and stays out of the article.

## Finding articles

- A law numbers its articles one way. When it also quotes another code, the marker that gives the fuller, gap-free run is the law's own.
- A heading must look like one: "الفصل 486." wrapped from "... الفقرة الأولى من" is a reference, not a new article.
- The longest run of rising numbers is kept, with steps of at most 60.

## Known limits

- Gaps in numbering are listed per law in `data/corpus_report.json`. Many are repealed articles, but they have not all been checked by a person.
- French versions can be much older than Arabic. The labour code's French is consolidated to October 2011, its Arabic to July 2026. The app shows both dates.
- The General Tax Code is not on the portal as one document.
