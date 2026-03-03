# Benchmark — Self-Evolution Pipeline

MiniPdf uses a self-evolution benchmark pipeline to measure output quality against **LibreOffice** as the reference renderer across 120 classic Excel scenarios.

---

## Pipeline Architecture

```
generate_classic_xlsx.py  →  120 .xlsx files
        │
        ├──► dotnet (MiniPdf)    →  ./pdf_output/classic*.pdf
        └──► LibreOffice          →  ./reference_pdfs/classic*.pdf
                            │
                        compare_pdfs.py
                            │
                        reports/comparison_report.{md,json,html}
```

### Scoring Formula

| Component | Weight | Method |
|-----------|--------|--------|
| Text similarity | 40% | `difflib.SequenceMatcher` on per-page extracted text |
| Visual similarity | 40% | Pixel-level diff via PyMuPDF rendering (150 DPI) |
| Page count match | 20% | `1.0` if equal, `min/max` ratio otherwise |

**Overall score** = `text × 0.4 + visual × 0.4 + pages × 0.2`

---

## Running the Benchmark

### Prerequisites

```bash
pip install openpyxl pymupdf
# LibreOffice installed (soffice on PATH)
# .NET 9 SDK
```

### Full Pipeline

```powershell
# Windows (UTF-8 output)
$env:PYTHONIOENCODING="utf-8"
python tests/MiniPdf.Benchmark/run_benchmark.py
```

### Partial Runs

```powershell
# Skip Excel generation (xlsx already exist)
python tests/MiniPdf.Benchmark/run_benchmark.py --skip-generate

# Skip both generation and LibreOffice reference (only re-run MiniPdf + compare)
python tests/MiniPdf.Benchmark/run_benchmark.py --skip-generate --skip-reference

# Only compare (assumes all PDFs already exist)
python tests/MiniPdf.Benchmark/run_benchmark.py --compare-only
```

The report is written to `tests/MiniPdf.Benchmark/reports/`:
- `comparison_report.md` — human-readable Markdown with diffs
- `comparison_report.json` — machine-readable scores
- `comparison_report.html` — visual side-by-side page images
- `images/` — PNG renders of each PDF page (minipdf + reference)

---

## Current Results (2026-03-03)

**Average overall score: 94.7%** across 120 test cases (97 Excellent, 21 Acceptable, 2 Needs Improvement).

Test cases classic61–classic120 include **chart rendering** scenarios (bar, line, area, pie, scatter, radar).

| # | Test Case | Text | Visual | Pages | Overall |
|---|-----------|------|--------|-------|---------|
| 1 | classic01 basic table with headers | 1.000 | 0.995 | 1/1 | 🟢 **99.8%** |
| 2 | classic02 multiple worksheets | 0.991 | 0.997 | 3/3 | 🟢 **99.5%** |
| 3 | classic03 empty workbook | 1.000 | 1.000 | 1/1 | 🟢 **100.0%** |
| 4 | classic04 single cell | 1.000 | 1.000 | 1/1 | 🟢 **100.0%** |
| 5 | classic05 wide table (A–Z) | 1.000 | 0.992 | 3/3 | 🟢 **99.7%** |
| 6 | classic06 tall table (200 rows) | 1.000 | 0.878 | 5/5 | 🟢 **95.1%** |
| 7 | classic07 numbers only | 1.000 | 0.999 | 1/1 | 🟢 **99.9%** |
| 8 | classic08 mixed text and numbers | 1.000 | 0.997 | 1/1 | 🟢 **99.9%** |
| 9 | classic09 long text | 0.183 | 0.076 | 1/12 | 🔴 **20.3%** |
| 10 | classic10 special XML characters | 1.000 | 0.994 | 1/1 | 🟢 **99.8%** |
| 11 | classic11 sparse rows | 1.000 | 0.999 | 2/2 | 🟢 **100.0%** |
| 12 | classic12 sparse columns | 1.000 | 0.998 | 1/1 | 🟢 **99.9%** |
| 13 | classic13 date strings | 0.975 | 0.994 | 1/1 | 🟢 **98.8%** |
| 14 | classic14 decimal numbers | 1.000 | 0.996 | 1/1 | 🟢 **99.8%** |
| 15 | classic15 negative numbers | 1.000 | 0.995 | 1/1 | 🟢 **99.8%** |
| 16 | classic16 percentage strings | 0.994 | 0.995 | 1/1 | 🟢 **99.6%** |
| 17 | classic17 currency strings | 0.980 | 0.994 | 1/1 | 🟢 **99.0%** |
| 18 | classic18 large dataset (1000×10) | 1.000 | 0.788 | 24/24 | 🟢 **91.5%** |
| 19 | classic19 single column list | 1.000 | 0.992 | 1/1 | 🟢 **99.7%** |
| 20 | classic20 all empty cells | 1.000 | 1.000 | 1/1 | 🟢 **100.0%** |
| 21 | classic21 header only | 1.000 | 0.999 | 1/1 | 🟢 **99.9%** |
| 22 | classic22 long sheet name | 1.000 | 0.998 | 1/1 | 🟢 **99.9%** |
| 23 | classic23 unicode / CJK text | 0.661 | 0.991 | 1/1 | 🟡 **86.1%** |
| 24 | classic24 red text | 1.000 | 0.995 | 1/1 | 🟢 **99.8%** |
| 25 | classic25 multiple colors | 0.996 | 0.992 | 1/1 | 🟢 **99.5%** |
| 26 | classic26 inline strings | 1.000 | 0.996 | 1/1 | 🟢 **99.9%** |
| 27 | classic27 single row | 1.000 | 0.998 | 1/1 | 🟢 **99.9%** |
| 28 | classic28 duplicate values | 1.000 | 0.996 | 1/1 | 🟢 **99.8%** |
| 29 | classic29 formula results | 1.000 | 0.996 | 1/1 | 🟢 **99.8%** |
| 30 | classic30 mixed empty & filled sheets | 1.000 | 0.998 | 2/2 | 🟢 **99.9%** |
| 31 | classic31 bold header row | 1.000 | 0.992 | 1/1 | 🟢 **99.7%** |
| 32 | classic32 right-aligned numbers | 1.000 | 0.996 | 1/1 | 🟢 **99.9%** |
| 33 | classic33 centered text | 1.000 | 0.998 | 1/1 | 🟢 **99.9%** |
| 34 | classic34 explicit column widths | 1.000 | 0.994 | 1/1 | 🟢 **99.8%** |
| 35 | classic35 explicit row heights | 0.923 | 0.997 | 1/1 | 🟢 **96.8%** |
| 36 | classic36 merged cells | 0.952 | 0.994 | 1/1 | 🟢 **97.8%** |
| 37 | classic37 freeze panes | 1.000 | 0.978 | 1/1 | 🟢 **99.1%** |
| 38 | classic38 hyperlink cell | 0.986 | 0.995 | 1/1 | 🟢 **99.2%** |
| 39 | classic39 financial table | 1.000 | 0.991 | 1/1 | 🟢 **99.6%** |
| 40 | classic40 scientific notation | 0.871 | 0.993 | 1/1 | 🟢 **94.6%** |
| 41 | classic41 integer vs float | 0.945 | 0.994 | 1/1 | 🟢 **97.6%** |
| 42 | classic42 boolean values | 0.820 | 0.995 | 1/1 | 🟢 **92.6%** |
| 43 | classic43 inventory report | 0.998 | 0.980 | 1/1 | 🟢 **99.2%** |
| 44 | classic44 employee roster | 0.571 | 0.968 | 1/1 | 🟡 **81.6%** |
| 45 | classic45 sales by region (4 sheets) | 1.000 | 0.997 | 4/4 | 🟢 **99.9%** |
| 46 | classic46 grade book | 1.000 | 0.987 | 1/1 | 🟢 **99.5%** |
| 47 | classic47 time series (31 rows) | 1.000 | 0.965 | 1/1 | 🟢 **98.6%** |
| 48 | classic48 survey results | 0.980 | 0.990 | 1/1 | 🟢 **98.8%** |
| 49 | classic49 contact list | 0.685 | 0.977 | 1/1 | 🟡 **86.4%** |
| 50 | classic50 budget vs actuals (3 sheets) | 0.993 | 0.985 | 3/3 | 🟢 **99.1%** |
| 51 | classic51 product catalog | 0.462 | 0.969 | 1/1 | 🟡 **77.2%** |
| 52 | classic52 pivot summary | 0.998 | 0.984 | 1/1 | 🟢 **99.3%** |
| 53 | classic53 invoice layout | 0.921 | 0.979 | 1/1 | 🟢 **96.0%** |
| 54 | classic54 multi-level header | 1.000 | 0.988 | 1/1 | 🟢 **99.5%** |
| 55 | classic55 error values (#N/A, #DIV/0!) | 1.000 | 0.991 | 1/1 | 🟢 **99.7%** |
| 56 | classic56 alternating row colors | 1.000 | 0.972 | 1/1 | 🟢 **98.9%** |
| 57 | classic57 CJK-only sheet | 0.608 | 0.993 | 1/1 | 🟡 **84.0%** |
| 58 | classic58 mixed numeric formats | 0.880 | 0.990 | 1/1 | 🟢 **94.8%** |
| 59 | classic59 multi-sheet summary (4 sheets) | 1.000 | 0.995 | 4/4 | 🟢 **99.8%** |
| 60 | classic60 large wide table (20×50) | 1.000 | 0.874 | 4/4 | 🟢 **94.9%** |

---

## Known Limitations

| Issue | Affected Cases | Root Cause |
|-------|---------------|-----------|
| Long text not paginated | classic09 (20.3%) | MiniPdf renders all content in 1 page; LibreOffice paginates at ~60 lines |
| CJK / Unicode glyphs | classic23, classic57 | Helvetica (built-in PDF font) does not include CJK code points |
| Wide description columns | classic44, classic49, classic51 | Natural column width spills email/description across a second column group || No 3-D chart effects | chart scenarios | 3-D chart styles rendered as flat 2-D equivalents |
| Fixed chart color palette | chart scenarios | Custom theme colors from chart XML not yet read |
| Unsupported chart types | stock, bubble, combo | Fall back to basic bar renderer |
---

## Adding New Test Cases

1. **Add the generator** in `tests/MiniPdf.Scripts/generate_classic_xlsx.py`:
   ```python
   def classic121_my_new_scenario():
       wb = Workbook()
       ws = wb.active
       ws.append(["Col1", "Col2"])
       ws.append(["val1", "val2"])
       save(wb, "classic121_my_new_scenario.xlsx")
   ```
   Register it in `main()` → `generators` list.

2. **Add the C# test** in `tests/MiniPdf.Tests/ClassicExcelToPdfTests.cs`:
   ```csharp
   [Fact]
   public void Classic121_MyNewScenario()
   {
       using var xlsx = XlsxBuilder.Simple(
           new[] { "Col1", "Col2" },
           new[] { "val1", "val2" });
       AssertValidPdf(xlsx, "Col1", "val1");
   }
   ```

3. **Run the pipeline**:
   ```powershell
   $env:PYTHONIOENCODING="utf-8"
   python tests/MiniPdf.Benchmark/run_benchmark.py
   ```

4. **Check the report** in `tests/MiniPdf.Benchmark/reports/comparison_report.md`.

---

## Self-Evolution Loop

```
Run Benchmark
     │
     ▼
Read report → find low-score cases
     │
     ▼
AI fixes ExcelToPdfConverter.cs
     │
     ▼
dotnet test (94 tests must pass)
     │
     ▼
Re-run benchmark (--skip-generate --skip-reference)
     │
     ▼
Score improved? → commit. Otherwise → iterate.
```
