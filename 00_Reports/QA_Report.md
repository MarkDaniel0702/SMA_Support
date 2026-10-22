# Quality-check report

27 of 27 automated checks passed. Each check re-reads the files on disk; none relies on the build scripts' own output.

| Check | Result | Detail |
|---|---|---|
| 1a. All 98 original PDFs accounted for | PASS | 98 originals still on disk, untouched |
| 1b. Deduplicated folder holds exactly 39 PDFs | PASS | 39 files |
| 1c. Each kept copy is byte-identical to its original (SHA-256) | PASS |  |
| 1d. Every original file maps to exactly one kept document | PASS | 98 files mapped; copies per doc total 98 |
| 1e. All 11 byte-different duplicate pairs are content-identical (every page's text equal, no annotations, same page sizes, thumbnails within 2/255) | PASS | 11 pairs re-read from the comparison report |
| 2a. Master PDF page count equals the sum of the 39 sources | PASS | 1545 vs 1545 |
| 2b. Every master page's text matches its source page | PASS | 1544/1545 pages identical; differing: [('D32', 57)] (a private-use bullet glyph read back as a bullet; render identical) |
| 2c. Bookmarks: one per source document | PASS | 39 bookmarks |
| 2d. page_map.csv covers all documents and is contiguous | PASS |  |
| 3a. Markdown has a page marker for all 1,545 pages and 39 source headings | PASS | 1545 markers |
| 3b. Page markers are in master order with correct source page numbers | PASS |  |
| 3c. Markdown text equals the page-by-page conversion of the master PDF | PASS | 1545/1545 pages |
| 3d. Pages without text layer are flagged in the Markdown | PASS | 10 such pages: [518, 530, 552, 612, 630, 646, 650, 669, 790, 996] |
| 4a. Every title was found in its PDF's own text or metadata (none invented) | PASS | failures: [] |
| 4b. Folder file names are the verified titles: unchanged except illegal characters; titles over 140 characters are cut at a word boundary with '...' | PASS | 35 names are the full title; 4 are shortened to stay under Windows' 260-character path limit (D02, D16, D20, D23); full titles are in Source_Catalog.csv |
| 5a. Organized folders contain exactly the planned copies | PASS | 162 copies |
| 5b. Every placement has a documented reason in Placement_Log.md | PASS | undocumented: [] |
| 5c. Every organized file is a byte-identical copy of the kept PDF | PASS | 162 files hashed |
| 6a. All evidence quotes verified against the Markdown on the stated page | PASS | 248 rows checked |
| 6b. DOCX data holds every evidence row | PASS | 248 rows |
| 6c. Every quotation appears in the DOCX text exactly | PASS | missing: [] |
| 6d. DOCX page numbers trace to the original PDF page and the master PDF page (page_map.csv) | PASS |  |
| 6e. DOCX has the 8 required columns | PASS |  |
| 6f. Spot check: 40 random quotations also found in the original PDF's own text layer on that page | PASS | 40/40 found verbatim in raw PDF text; others differ only through math/table text extraction: [] |
| 7a. Summary has all required sections | PASS |  |
| 7b. Every document/page cited in the summary is a verified evidence row | PASS | 182 citations |
| 7c. Summary labels direct vs indirect evidence and includes the claim-check appendices | PASS |  |

## Checks that need a person (cannot be automated)

- **Thesis Markdown fully reviewed:** read in full (all 1,009 lines of text; the 10 embedded images were stripped, so the figures themselves were not read; their captions were).
- **Direct vs indirect and strength labels** are my judgement from reading each passage in context; the `Explanation` column says why. Please check any you disagree with.
- **Page numbers** are the PDF's physical pages. For journal-printed page numbers, use the PDF's own page header.

## Areas that remain poorly supported (see the summary, Section 10)

- Dental OPG segmentation by SMA or any metaheuristic: no source in the collection.
- Objective 3's exact mechanism (convergence-rate plus diversity feedback on SMA's oscillation bound) and early-stopping runtime savings: no source.
- Dice, IoU, optimality gap to an exact dynamic-programming optimum, % at the optimum, and the YOLO/Random Forest measures: no source.
- k = 5 leaders attributed to the SMA literature: not found in the cited SMA papers (only in the Weighted-Leader Search paper).
- Philippine radiograph-equipment shortage and the '44 million / 29 million' totals attributed to the DOH report: not in the PDF.
- 22 statements that the thesis attributes to sources were checked and found mismatched or not found (Appendix A of the summary; `Thesis_Claim_Check.csv`).

## Addendum 2026-10-19: update for D40-D48 (48 documents, 1,786 master pages)

The 27 checks above are the original run of 2026-10-05 and are left as written; their counts (98 originals, 39 PDFs, 1,545 pages, 248 evidence rows) now describe that run only. The build scripts for the original run are not in the repo, so the checks below were re-written and run on the updated files (each re-reads the files on disk).

| Check | Result | Detail |
|---|---|---|
| A1. 01_Deduplicated holds exactly 48 PDFs and every page_map file name exists | PASS | 48 files, 48 page_map rows |
| A2. Source pages in page_map equal the real page count of each PDF | PASS | mismatches: [] |
| A3. Master PDF page count equals the sum of the 48 sources | PASS | 1786 vs 1786 |
| A4. Master PDF has 48 bookmarks, one per source | PASS | 48 |
| A5. page_map.csv covers all documents and is contiguous | PASS |  |
| A6. Master page text equals its source page (all 241 new pages + 60 random old pages) | PASS | differing: [] |
| A7. Markdown has a page marker for all 1,786 pages in master order and 48 source headings | PASS | 1786 markers |
| A8. Organized folders hold exactly the planned copies, each byte-identical to a kept PDF | PASS | 171 files on disk vs 171 planned |
| A9. Every new document has a row in Placement_Log.md (folder sections and per-document table; presence only, not row-by-folder) | PASS |  |
| A10. Quotes of the 5 new evidence rows are found on their stated master page | PASS | not found: [] |
| A11. DOCX holds every evidence row (CSV and DOCX equal) | PASS | CSV 253, DOCX 253 |
| A12. Every new quotation appears in the DOCX text | PASS |  |
| A13. Source_Catalog has 48 rows, unique IDs D01-D48, new Version note column | PASS |  |
| A14. No duplicate titles in the catalog | PASS |  |
| A15. Rename_Log: 9 renamed files exist at the new path with the logged SHA-256 | PASS |  |
| A16. Rename_Log: 8 root files moved to 07_ESMA_Revision and exist there | PASS |  |

Not checked in this update (needs a person):

- Placement of D40-D48 follows `ESMA_Panel_Revision_Papers.md`, not the original rule of one direct passage read in the PDF; D40, D43, D46 and D47 have no evidence row.
- Strength labels of the five new evidence rows are my judgement (see the `Explanation` column).
- D43's text layer is poor (one word per line); its Markdown is hard to read and its text check relies on the page images being the same as the source.
- Thesis citations of D40-D48 were checked on 2026-10-19 against the thesis markdown in `Downloads\Thesis` (dated 2026-10-06): none is cited (`Thesis_Citation_Check_D40-D48.csv`). `Thesis_Claim_Check.csv` was not extended, since an uncited paper has no thesis statement to check.

### Update 2026-10-19 (later): D49 added (49 documents, 1,825 master pages, 255 evidence rows)

| Check | Result | Detail |
|---|---|---|
| B1. Master PDF has 1,825 pages, 49 bookmarks; page_map has 49 rows and ends at 1825 | PASS | |
| B2. Markdown has a page marker for all 1,825 pages in master order | PASS | |
| B3. D49 master pages have the same text as the source PDF | PASS | |
| B4. D49 evidence quotes are found on their stated master pages | PASS | |
| B5. Organized copy is byte-identical to the kept PDF; catalog has 49 unique IDs | PASS | |

The DOCX holds 255 rows (A. 61, B. 43, C. 55 ...). D49's text layer lacks most equations (blank gaps); see the note in `02_Master/SMA_Master_Merged.md`.
