# Extraction Method and Quality Notes

## Source Priority
1. EPUB (`CA_William_Lilly_.epub`)
2. TXT (`CA_William_Lilly__djvu.txt`) for keyword sanity checks
3. PDF for difficult visual verification

## Extraction Rules
- Parsed `EPUB/page_*.html` directly from the epub zip archive.
- Target range fixed to pages `521-851` as Book III body window.
- HTML stripped to plain text with paragraph/line break preservation.
- Removed OCR confidence boilerplate lines such as "estimated to be only XX% accurate".
- Kept page segmentation (`EPUB Page N`) for citation and debug.

## Expected Noise
- Historical OCR confusions (`f/s`, punctuation, broken ligatures).
- Occasional low-accuracy pages.
- Spelling variants are preserved; no semantic rewriting was performed.
