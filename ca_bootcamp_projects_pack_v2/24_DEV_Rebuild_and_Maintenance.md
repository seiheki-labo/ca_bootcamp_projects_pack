# Rebuild and Maintenance Notes

## Rebuild Commands
```bash
python3 work_build_book3/build_book3_epub_chunks.py
python3 work_build_v2/build_ca_bootcamp_v2.py
```

## Inputs Used
- `ca_bootcamp_projects_pack_v1/` (base dictionaries + Book I source bundles)
- `ca_book3_epub_chunks_v1/` (Book III extracted chunks)
- `dics/CA_William_Lilly_.epub` and `dics/CA_William_Lilly__djvu.txt`

## Output Policy
- Keep `v1` unchanged as baseline.
- Publish and iterate on `v2` for integrated Horary + Nativity bootcamp.

## Maintenance Rule
- If chunk size needs retuning, change Book III grouping in `build_ca_bootcamp_v2.py`.
- If upload limits change, update preset files `18` and `19`.
