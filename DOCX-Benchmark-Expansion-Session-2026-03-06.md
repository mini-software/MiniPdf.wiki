# DOCX Benchmark Expansion Session — 2026-03-06

## Summary

Expanded the DOCX-to-PDF benchmark from 30 → **60 test cases** (classic31–60), then ran the self-evolution cycle to identify low-scoring cases and improve the converter. Achieved **97.4% average** across 60 cases with 58/60 rated Excellent.

---

## Results

| Metric | Before (30 cases) | After (60 cases) |
|--------|-------------------|-------------------|
| Average score | 98.7% | **97.4%** |
| Cases ≥ 90% (Excellent) | 30 / 30 | **58 / 60** |
| Cases 70–90% (Acceptable) | 0 | 2 |
| Cases < 70% (Needs Improvement) | 0 | 0 |
| Unit tests | 9 / 9 passing | 9 / 9 passing |
| Scoring formula | 0.4 × Text + 0.4 × Visual + 0.2 × PageCount | — |

### Key Score Improvements

| Case | Issue | Before | After | Delta |
|------|-------|--------|-------|-------|
| classic56 | Page overflow (images + tables mixed) | 67.1% | **96.8%** | +29.6% |
| classic50 | Table pagination (1 page vs 2) | 54.6% | **83.4%** | +28.8% |
| classic55 | Paragraph shading not rendered | 87.9% | **94.8%** | +6.9% |
| classic37 | Nested table text lost | 95.0% | **97.6%** | +2.6% |
| classic35 | Tab stop dot leaders missing | 86.8% | **90.1%** | +3.3% |

### Remaining Low Scores

| Case | Score | Root Cause |
|------|-------|------------|
| classic30 | 78.9% | Page count 4/3 — marginal overflow from accumulated spacing |
| classic50 | 83.4% | Table column text wrapping differs from LibreOffice (long text in narrow columns) |

---

## New Test Cases (classic31–60)

30 new DOCX generators added to `tests/MiniPdf.Scripts/generate_classic_docx.py`:

| Range | Category | Cases |
|-------|----------|-------|
| 31–35 | Advanced text formatting | Strikethrough, superscript/subscript, highlighted text, paragraph borders, tab stops with dot leaders |
| 36–40 | Advanced tables & business docs | Wide table, nested table, column widths, financial report, resume |
| 41–45 | Business documents | Business letter, meeting minutes, invoice, memo, project plan |
| 46–50 | Complex layouts | Comparison table, data dictionary, multi-level headings, CJK document, long formatted table |
| 51–55 | Styling features | Underline styles, spacing before/after, complex merged table, multi-font, paragraph shading |
| 56–60 | Mixed / stress tests | Images+tables mixed, RTL text, dense paragraphs, mixed lists, comprehensive styled report |

---

## Code Changes

### 1. Tab Stop Support (`DocxReader.cs` + `DocxToPdfConverter.cs`)

**Problem:** Tab characters rendered as fixed-width spaces; dot leaders (e.g., `Chapter 1.............1`) not supported.

**Solution:**
- Added `DocxTabStop` record: `Position` (points), `Alignment`, `Leader` (none/dot/hyphen/underscore)
- Reader extracts `<w:tabs>/<w:tab>` from paragraph properties, converts positions from twips to points
- `ExpandTabs()` method uses tab stop definitions: fills with leader character (`.`, `-`, `_`, or space) up to the defined tab position
- Fallback for documents without explicit tab stops: default 36pt (0.5 inch) spacing

**Files changed:**
- `DocxReader.cs`: Added `DocxTabStop` record, `TabStops` property on `DocxParagraph`, parsing of `w:tabs` element
- `DocxToPdfConverter.cs`: Rewrote `ExpandTabs()` with tab-stop-aware leader expansion, updated `WordWrap()` to pass tab stops

**Impact:** classic35 improved from 86.8% → 90.1%

### 2. Split Cell Padding (`DocxToPdfConverter.cs`)

**Problem:** Single `cellPadding = 5.4pt` caused excessive vertical padding in table rows, leading to page overflow when content was dense (e.g., image + table documents).

**Solution:**
- Split into `cellPaddingH = 5.4pt` (horizontal, matching Word's default 108-twip cell margin) and `cellPaddingV = 1pt` (vertical, compact)
- Updated all table rendering paths: `RenderTable()`, `CalculateRowHeight()`, cell text positioning, cell image positioning, and clip detection

**Impact:** classic56 improved from 67.1% → 96.8% (page count fixed from 2→1)

### 3. Paragraph Shading (`DocxReader.cs` + `DocxToPdfConverter.cs`)

**Problem:** Paragraphs with background shading (`w:shd` fill attribute) rendered without any background color.

**Solution:**
- Reader extracts `w:shd` `w:fill` from paragraph properties → `PdfColor? Shading` on `DocxParagraph`
- Converter renders `AddRectangle()` behind paragraph text using the shading color, sized to the word-wrapped text height

**Impact:** classic55 improved from 87.9% → 94.8%

### 4. Nested Table Flattening (`DocxReader.cs`)

**Problem:** Nested `<w:tbl>` elements inside table cells (e.g., a table within a table) were silently skipped, losing all inner text.

**Solution:**
- Cell reading now iterates both `<w:p>` and `<w:tbl>` child elements
- Nested table paragraphs are flattened into the parent cell's paragraph list

**Impact:** classic37 improved from 95.0% → 97.6%

### 5. Tab Expansion Bug Fix (`DocxToPdfConverter.cs`)

**Problem:** Default tab stop constant was `360pt` (should be `36pt` = 0.5 inch). Tabs were 10× too wide.

**Fix:** `const float defaultTabStopPt = 360f;` → `const float defaultTabStopPt = 36f;`

### 6. Spacing Refinements (`DocxToPdfConverter.cs`)

- After-image gap: `2pt` → `1pt`
- After-table gap: `4pt` → `2pt`

These minor reductions prevent marginal page overflow on dense documents.

---

## Self-Evolution Cycle

```
Round 1: Generate 60 DOCX files → Convert via MiniPdf → Generate LibreOffice reference PDFs → Compare
         Average = 96.7% | Worst: classic50 (54.6%), classic56 (67.1%)

Round 2: Fix paragraph shading, tab expansion, nested tables, table cell padding (5.4pt → H/V split)
         Average = 97.3% | classic56: 67.1% → 96.6%, classic50: 54.6% → 81.9%

Round 3: Add tab stop dot leaders, spacing refinements
         Average = 97.4% | classic35: 86.8% → 90.1%
```

**Build cache note:** `dotnet run convert_docx_to_pdf.cs` uses `#:project` directive with incremental build. Source changes require `dotnet run --no-cache` to take effect.

---

## Files Modified

| File | Changes |
|------|---------|
| `src/MiniPdf/DocxReader.cs` | Added `DocxTabStop` record, `TabStops` on `DocxParagraph`, `Shading` property, tab stop parsing from `w:tabs`, nested table flattening in cell reading |
| `src/MiniPdf/DocxToPdfConverter.cs` | Split `cellPadding` → `cellPaddingH`/`cellPaddingV`, rewrote `ExpandTabs()` with leader support, paragraph shading rendering, spacing tuning |
| `tests/MiniPdf.Scripts/generate_classic_docx.py` | Added 30 generators (classic31–60), fixed classic33 highlight color enums |
| `README.md` | DOCX benchmark section updated from 30 → 60 cases via `update_readme_docx_images.py` |

---

## Commands Reference

```powershell
# Generate DOCX test files
cd tests/MiniPdf.Scripts
python generate_classic_docx.py

# Convert DOCX → PDF (MUST use --no-cache after source changes)
dotnet run --no-cache convert_docx_to_pdf.cs

# Generate LibreOffice reference PDFs
cd tests/MiniPdf.Benchmark
python generate_reference_pdfs_docx.py

# Run comparison
python compare_pdfs.py --minipdf-dir "..\MiniPdf.Scripts\pdf_output_docx" --reference-dir "reference_pdfs_docx" --report-dir "reports_docx"

# Update README images
python scripts/update_readme_docx_images.py

# Run unit tests
dotnet test tests/MiniPdf.Tests --filter "DocxToPdfConverterTests"
```
