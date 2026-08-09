# DOCX Issue 78 Word Alignment Session - 2026-08-10

## Summary

Follow-up investigation for [MiniPdf issue #78](https://github.com/mini-software/MiniPdf/issues/78), using the original user document and Microsoft Word as the reference renderer. The earlier document-grid work fixed vertical line spacing, but user feedback exposed two independent horizontal alignment problems:

- Automatic numbered-list text incorrectly used an unrelated paragraph tab stop.
- Centered and right-aligned table-cell text used fallback width estimates instead of the embedded SimSun font metrics.

The fixes restored Word-compatible list placement and aligned the header form labels and date placeholder. The final Office benchmark score was **0.9806**, with **163/163** unit tests passing.

Tracking and session discussion: [issue #89](https://github.com/mini-software/MiniPdf/issues/89).

---

## User-Visible Symptoms

The original DOCX rendered differently from Word in two areas:

1. Numbered body paragraphs started too far to the right. The first item could wrap its final characters onto a separate line.
2. The five labels in the top form table did not share the same left edge, and the date placeholder started too far to the right.

The repository fixture was verified as byte-for-byte identical to the file attached to issue #78:

`tests/Issue_Files/docx/TestIssue78.docx`

---

## Investigation Method

### 1. Compare the Correct Renderers

The following artifacts were compared:

- User screenshots from issue #78
- Current MiniPdf output
- Existing cached benchmark reference
- A freshly generated Microsoft Word PDF through COM automation

The fresh Word output was essential. The cached reference had previously been generated with different behavior and did not represent the Word result reported by the user.

### 2. Inspect OOXML Directly

Relevant package parts:

- `word/document.xml`
- `word/numbering.xml`
- `word/styles.xml`

The numbered paragraphs contained:

- A normal paragraph tab at `w:pos="3315"`
- Numbering level indentation `w:left="480" w:hanging="480"`
- `w:numFmt="japaneseCounting"`
- `w:lvlText="%1、"`

The paragraph tab was intended for explicit tab characters in paragraph content. It was not the automatic-numbering suffix destination.

### 3. Measure PDF Coordinates

PyMuPDF span bounding boxes provided a cheaper and more precise check than visual inspection alone. This identified exact horizontal offsets for list labels, table labels, and the date placeholder.

---

## Root Cause 1: Tab Sources Were Conflated

### Problem

MiniPdf stored paragraph tab stops and automatic-numbering tab behavior in the same path. During list rendering, every paragraph tab could be considered a destination for the numbering suffix.

In issue #78, the ordinary paragraph tab at 3315 twips moved body text approximately **120.75 pt** to the right.

A second condition also used the presence of an ordinary paragraph tab to move the list label to a style-based first-line position. The label rendered at X=135 pt instead of the Word position near X=92 pt.

### Correct OOXML Distinction

Two tab concepts must remain separate:

| Tab source | Purpose |
|------------|---------|
| Paragraph `pPr/tabs/tab` | Positions explicit tab characters in paragraph content |
| Numbering level `lvl/pPr/tabs/tab[@w:val='num']` | Positions the automatic numbering suffix |

An ordinary paragraph tab must not reposition an automatic list label or its body text.

### Fix

- Added `ListTabStop` to the parsed paragraph model.
- Populated it only from numbering-level `w:tab w:val="num"`.
- Stopped ordinary paragraph tabs from moving automatic-numbering suffixes.
- Removed the ordinary-tab condition that shifted list labels to a style first-line offset.

Files:

- `src/MiniPdf/DocxReader.cs`
- `src/MiniPdf/DocxToPdfConverter.cs`

---

## Root Cause 2: Table Alignment Used Fallback Widths

### Problem

The form labels are right-aligned, and their corresponding values are centered. Positioning used Calibri/Helvetica-oriented width estimation even though the rendered font was embedded SimSun.

The fallback widths caused:

- Up to **8.316 pt** of variation between the five label left edges.
- Date placeholder X position of **306.74 pt** instead of Word's **277.49 pt**.

### Fix

For centered and right-aligned table text, the renderer now calls:

`PdfWriter.TryMeasurePreferredFontWidth`

When the preferred embedded font is available, its measured glyph widths determine the alignment position. Existing wrapping and drawing behavior remain unchanged.

### Coordinate Result

| Element | MiniPdf | Microsoft Word | Difference |
|---------|--------:|---------------:|-----------:|
| Header labels left edge | 121.25 pt | 120.74 pt | 0.51 pt |
| Date placeholder left edge | 277.47 pt | 277.49 pt | 0.02 pt |

All five MiniPdf header labels now share the same X coordinate.

---

## Benchmark Reference Pitfall

The command below selects the Office engine:

```powershell
scripts/Run-Benchmark_issues.ps1 -Filter "TestIssue78" -Engine office -SkipInstall
```

However, the Office generator skips an existing PDF unless `--force` is supplied. Selecting `-Engine office` does not prove that the reference was regenerated in the current run.

For a disputed renderer-parity case, force-refresh the reference:

```powershell
python tests/MiniPdf.Benchmark/generate_office_pdfs_docx.py `
  --docx-dir tests/Issue_Files/docx `
  --pdf-dir tests/Issue_Files/reference_docx `
  --filter TestIssue78 `
  --force
```

Then run the focused comparison:

```powershell
scripts/Run-Benchmark_issues.ps1 `
  -Filter "TestIssue78" `
  -CompareOnly `
  -Engine office `
  -SkipInstall
```

General lesson: inspect generator output for `Skipping ... (PDF exists)` before trusting a benchmark delta.

---

## Regression Coverage

`tests/MiniPdf.Tests/DocxIssueFileTests.cs` now verifies:

- The automatic list label and body share a baseline.
- The body remains within 60 pt of the label.
- The list label stays in the expected absolute X range.
- All five form labels share the same X coordinate.
- The date placeholder starts in the Word-compatible X range.

Coordinate assertions are useful here because they directly test the behavior reported by the user and avoid depending only on a composite image-similarity score.

---

## Validation

### Focused Benchmark

| Metric | Result |
|--------|--------|
| Case | `TestIssue78` |
| Reference engine | Microsoft Word COM |
| Overall score | **0.9806** |
| Score-drop check | No lower scores found |
| Page count | 1 / 1 |

### Unit Tests

```powershell
dotnet test tests/MiniPdf.Tests --no-restore --verbosity minimal
```

Result: **163 passed, 0 failed**.

### Diagnostics

No VS Code diagnostics were reported in:

- `src/MiniPdf/DocxReader.cs`
- `src/MiniPdf/DocxToPdfConverter.cs`
- `tests/MiniPdf.Tests/DocxIssueFileTests.cs`

---

## Files Updated

| File | Purpose |
|------|---------|
| `src/MiniPdf/DocxReader.cs` | Parse numbering-level `num` tab separately |
| `src/MiniPdf/DocxToPdfConverter.cs` | Correct list tab semantics and preferred-font table alignment |
| `tests/MiniPdf.Tests/DocxIssueFileTests.cs` | Add coordinate-based Issue 78 regression tests |
| `tests/Issue_Files/reference_docx/TestIssue78.pdf` | Refresh Microsoft Word reference |
| `tests/Issue_Files/reports_docx/` | Refresh benchmark report and comparison images |

---

## Reusable Lessons

1. Do not merge semantically different OOXML sources merely because they share an element name such as `w:tab`.
2. Resolve numbered-list indentation per attribute: direct paragraph formatting, then numbering level, then paragraph style.
3. Use the actual embedded font metrics for centered and right-aligned text whenever available.
4. Add coordinate assertions for small but user-visible alignment defects.
5. Force-refresh external-renderer references when the expected output is disputed.
6. A high benchmark score can still hide a clear local defect; inspect the specific user-marked region.