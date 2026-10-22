# SMA thesis supporting-document system

Everything here was built from the PDFs in `Slime Mould Algorithm RRL and RRS` and your thesis file `Slime Mould Algorithm (SMA).md`. Everything below is a copy or a new file, with two exceptions you asked for: the 59 duplicate PDFs were deleted from your original folders (see below), and corrections were made to your thesis Markdown (the unedited original is kept in `06_Thesis_Edits/`).

| Folder / file | What it is |
|---|---|
| `01_Deduplicated/` | The 39 unique PDFs (from 98 files), named by the exact title printed on each PDF. |
| `02_Master/SMA_Master_Merged.pdf` | All 39 PDFs merged (1,545 pages, 39 bookmarks). |
| `02_Master/SMA_Master_Merged.md` | Markdown of the master PDF, with a marker before every page (`[D08 \| p.4/19 \| master p.119]`) and a heading per source. |
| `02_Master/page_map.csv` | First and last master page of each source. |
| `03_Organized/` | Copies of the PDFs sorted into SOP1, SOP2, SOP3, Objective 1-3, Performance, Accuracy, Speed, Methodology, Validation and Other Supporting Documents. A PDF appears in several folders only when it has separate evidence for each. Each folder has `_About_this_folder.txt`. |
| `04_Evidence/SMA_Supporting_Evidence.docx` | The table of passages to highlight: Source PDF, Page Number, Relevant Section, Exact Phrase or Passage, Supporting SOP or Objective, Supporting Topic, Explanation, Strength of Support. |
| `04_Evidence/SMA_Evidence_Rows.csv` | The same rows for sorting and filtering in Excel. |
| `05_Summary/SMA_Thesis_Connection_Summary.md` | How the literature connects to the thesis, section by section, with the gaps and the thesis statements that the PDFs do not support. |
| `06_Thesis_Edits/` | `Thesis_Edit_Log.md` (every change to the thesis: before, after, why, which PDF page) and `Slime Mould Algorithm (SMA)_BEFORE_edits.md` (the thesis as it was). |
| `00_Reports/` | `Dedup_Report.md`, `Deleted_Duplicates_Log.csv` (the 59 deleted files), `Placement_Log.md` (reason for every placement), `Placement_Matrix.csv`, `Source_Catalog.csv` (verified titles/authors/venues), `Thesis_Claim_Check.csv`, `QA_Report.md`. |

## Things to know

- **The 59 duplicate copies were deleted** from your original folders (`OBJ 1/2/3`, `SOP 1/2/3` and the nested folder). They went to the Windows Recycle Bin, so you can restore them until it is emptied; `00_Reports/Deleted_Duplicates_Log.csv` lists each one and the kept file it was identical to. Some now-empty folders remain; delete them if you like. One copy of every PDF is still in `01_Deduplicated/` and in your original folders (39 PDFs outside `SMA_Support`).
- **The thesis text was edited** where the PDFs did not support it or the reference list did not match the PDF. See `06_Thesis_Edits/Thesis_Edit_Log.md`. Repeat those changes in your Google Docs source.
- **Titles come from the PDFs, not the old file names.** Several old names were wrong (for example the file named "...Levy Flights and Quasi-Opposition-Based Learning" is the Entropy-measures paper). Four file names (D02, D16, D20, D23) are cut with `...` to stay under Windows' path limit; full titles are in `Source_Catalog.csv`.
- **Page numbers are the PDF's physical pages** (page 1 = first page), with the master-PDF page beside each. They are not the journal's printed page numbers.
- **The Markdown is a text conversion.** Equations and some tables are imperfect, and one old scan (PSO, 1995) has OCR errors; the PDF page is authoritative. Pages with no text are flagged.
- **Strength and direct/indirect labels are my judgement** from reading each passage; the Explanation column says why.
- A few of the source PDFs already contain highlighting; it appears as `<mark>` in the Markdown.
