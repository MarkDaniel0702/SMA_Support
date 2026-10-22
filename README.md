# SMA thesis supporting-document system

Supporting papers, evidence, reviews and thesis drafts for the ESMA thesis (Enhanced Slime Mould Algorithm for dental OPG segmentation). Folder layout as of 2026-10-23.

```
SMA_Support/
├─ 00_Reports/        QA, dedup, placement and rename logs; Source_Catalog.csv (D-ID, exact title, venue, folders)
├─ 01_Deduplicated/   49 unique paper PDFs, named Year_FirstAuthor_ShortTitle.pdf
├─ 02_Master/         all 49 PDFs merged (PDF and Markdown, 1,825 pages) + page_map.csv
├─ 03_Organized/      copies of the PDFs sorted into SOP1-3, Objective 1-3, Performance, Accuracy,
│                     Speed, Methodology, Validation and Background (each folder has _About_this_folder.txt)
├─ 04_Evidence/       passages to highlight (SMA_Supporting_Evidence.docx, SMA_Evidence_Rows.csv)
├─ 05_Summary/        thesis connection summary, thesis review (Oct 21), fix suggestions (Oct 22)
├─ 07_ESMA_Revision/
│   ├─ comparisons/   ESMA_Top3_Comparisons_v1 (Oct 19) and _v2 (matched to the Oct 23 thesis, with novelty section)
│   ├─ pseudocode/    ESMA_Pseudocode_Changes_v2_2026-10-19_final (.md/.pdf); _superseded/ holds the earlier version
│   ├─ panel/         ESMA_Panel_Revision_Papers.md (papers listed for the panel revision)
│   └─ results/       earlier standard-vs-enhanced ranking and results files
├─ 08_Thesis/         thesis drafts, unchanged: Oct 21 and Oct 23 11PM (.md and .docx)
└─ graphify-out/      generated knowledge graph (built before the 2026-10-23 renames; re-run /graphify --update)
```

## Things to know

- **Names.** Papers are `Year_FirstAuthor_ShortTitle.pdf`. The D-ID (D01-D49), exact printed title, venue and the original file names are in `00_Reports/Source_Catalog.csv`; D-ID to file name is in `02_Master/page_map.csv`. A PDF appears in several `03_Organized` folders only when it has separate evidence for each.
- **Renames of 2026-10-23.** 221 PDFs (49 in `01_Deduplicated`, 172 copies in `03_Organized`) were renamed, the folder `Other Supporting Documents` became `Background`, and the loose files moved into `07_ESMA_Revision/*` and `08_Thesis/`. Nothing was deleted. `00_Reports/Rename_Log.csv` (last 238 rows) lists every old path, new path and SHA-256 so each move can be undone and checked. The plan came from `00_Reports/Rename_Plan_PROPOSED.csv`; D45 is dated 2001 and D13 has no year ("nd") as planned.
- **Page numbers** are the PDF's physical pages (page 1 = first page), with the master-PDF page beside each. They are not the journal's printed page numbers.
- **The Markdown is a text conversion.** Equations and some tables are imperfect; the PDF page is authoritative.
- **History.** Earlier, 59 duplicate PDFs were deleted from the original folders (sent to the Recycle Bin). The `Deleted_Duplicates_Log.csv` and the `06_Thesis_Edits/` folder named in the older README are not in this repository.
- **Thesis files** in `08_Thesis/` are the author's originals. Review notes cite them by line number of the `.md`.
- **Stale paths inside older documents.** `ESMA_Top3_Comparisons_v1`, `ESMA_Panel_Revision_Papers.md` and the dated reviews in `05_Summary/` still mention the old file names; they were left as written.
