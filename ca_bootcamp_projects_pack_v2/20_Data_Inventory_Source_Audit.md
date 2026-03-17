# Data Inventory Source Audit (v2)

## v1 Inventory Snapshot

# Data Inventory and Classification

## Scope
- Source roots: `corpus/`, `corpus_raw/`
- Goal: ChatGPT Projects upload-ready bootcamp corpus (manual upload, no zip dependency)
- Non-destructive policy: source directories were read-only in this reorganization

## File Counts
- `corpus/` files: 52
- `corpus_raw/` files: 126
- `corpus_raw/lilly_html/chunks/` files: 122

## Extension Breakdown
| extension | count |
|---|---:|
| `.md` | 172 |
| `(none)` | 3 |
| `.json` | 2 |
| `.html` | 1 |

## `corpus/` Classification
- `house/*.md`: 12 files (house significations and correspondences)
- `planet/*.md`: 7 files (planet keywords, temperament, rulership)
- `sign/*.md`: 12 files (sign qualities, dignities, body parts)
- `locate_direction/*.md`: 19 files (direction/place lookup by planet/sign)
- `manifest.json`: metadata registry for the above

## `corpus_raw/lilly_html/` Classification
- `raw/wikisource__christian_astrology.html`: full archived HTML source
- `chunks/*.md`: 122 chunked markdown files with per-chunk front matter
- `manifest.json`: per-chunk metadata (`content_type`, `topics`, `char_count`)

## Chunk Manifest Breakdown (`content_type`)
| content_type | count |
|---|---:|
| `planet_properties` | 44 |
| `calculation` | 30 |
| `judgment` | 29 |
| `theory` | 18 |
| `sign_properties` | 1 |

## Top Topics (from chunk manifest)
| topic | count |
|---|---:|
| `houses` | 66 |
| `sun` | 50 |
| `saturn` | 45 |
| `mars` | 39 |
| `moon` | 35 |
| `jupiter` | 34 |
| `aspects` | 34 |
| `aries` | 34 |
| `venus` | 33 |
| `capricorn` | 30 |
| `aquarius` | 29 |
| `taurus` | 28 |
| `mercury` | 27 |
| `gemini` | 25 |
| `leo` | 25 |
| `scorpio` | 24 |
| `pisces` | 24 |
| `sagittarius` | 22 |
| `cancer` | 21 |
| `virgo` | 21 |

## v2 Additions
- Added Book III extraction source: `dics/CA_William_Lilly_.epub`
- Added intermediate extraction pack: `ca_book3_epub_chunks_v1/`
- Added merged Book III upload files: `11` to `16` in this pack.
