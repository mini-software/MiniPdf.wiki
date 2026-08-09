# MiniPdf Wiki

A minimal, zero-dependency .NET library for converting Excel (`.xlsx`) and Word (`.docx`) files to PDF — including **chart rendering**.

---

## Pages

| Page | Description |
|------|-------------|
| [Benchmark](Benchmark) | Self-evolution benchmark pipeline — 180 test cases per format |
| [Benchmark Optimization Session 2026-03-05](Benchmark-Optimization-Session-2026-03-05) | XLSX optimization: 64→100 passing cases, all code changes and insights |
| [Benchmark Optimization Session 2026-03-08](Benchmark-Optimization-Session-2026-03-08) | XLSX + DOCX optimization: header/footer, paragraph borders, font-aware widths, virtual wrap fix |
| [PDF Coding Standards](PDF-Coding-Standards) | Coding conventions and standards for the MiniPdf library |
| [AI CI Reviewer Setup](AI-CI-Reviewer-Setup) | Copilot code review and Azure AI security scan |
| [NuGet Package](NuGet-Package) | NuGet publishing workflow and configuration |
| [DOCX-to-PDF Implementation Session 2026-03-05](DOCX-to-PDF-Implementation-Session-2026-03-05) | DOCX conversion: 30 test cases, 98.7% avg score, all cases Excellent |
| [DOCX Benchmark Expansion Session 2026-03-06](DOCX-Benchmark-Expansion-Session-2026-03-06) | Expanded to 60 DOCX cases, 97.4% avg score, tab stops, cell padding, shading fixes |
| [DOCX Benchmark Expansion Session 2 2026-03-06](DOCX-Benchmark-Expansion-Session-2-2026-03-06) | Expanded to 120 DOCX cases, 97.0% avg score, border detection, docDefaults parsing |
| [XLSX Benchmark Expansion Session 2026-03-09](XLSX-Benchmark-Expansion-Session-2026-03-09) | Expanded to 190 XLSX cases, 96.9% avg score, feedback tracker & image grid test cases |
| [DOCX Issue 78 Word Alignment Session 2026-08-10](DOCX-Issue-78-Word-Alignment-Session-2026-08-10) | Word parity follow-up: numbering tab semantics, SimSun table alignment, and fresh Office references |

---

## Project Overview

**MiniPdf** converts Excel `.xlsx` and Word `.docx` files to paginated PDF without any external dependencies — only built-in .NET APIs. Charts embedded in Excel worksheets are rendered as native PDF vector graphics.

### Key Features

- **Excel-to-PDF** — Automatic column layout, multi-page, text wrapping, font colors, cell alignment (left / center / right), vertical alignment (top / center / bottom)
- **Word-to-PDF** — Paragraphs, headings, tables, images, bullet/numbered lists, line spacing, page breaks, tab stops, paragraph shading, headers/footers, paragraph borders (97.6% benchmark avg across 180 cases)
- **Chart rendering** — Bar/column, line, area, pie/doughnut, scatter, radar charts as native PDF vector graphics
- **Cell styling** — Font sizes, bold/italic, cell borders (thin/medium/thick/dashed), fill colors, pattern fills, merged cells
- **Number formatting** — General, currency, percentage, scientific notation, date/time formats with auto-fit to column width
- **Unicode support** — WinAnsiEncoding for Latin text + CID font (Arial) for CJK and non-Latin characters
- **Excel row/column sizing** — Reads explicit row heights, column widths, and default dimensions from `.xlsx`
- **Zero dependencies** — No external NuGet packages; uses `System.IO.Compression` + `System.Xml`
- **Valid PDF 1.4** output compatible with all PDF readers
- **Streaming API** — Works with files, paths, or `Stream` inputs

### Chart Support

Charts are rendered as **native PDF vector graphics** (rectangles + line segments), not bitmap images. Data is extracted from cell references in chart XML via a two-pass sheet reading approach.

| Chart Type | Status |
|------------|--------|
| Bar / Column (clustered, stacked, % stacked) | ✅ Supported |
| Horizontal Bar | ✅ Supported |
| Line (with markers) | ✅ Supported |
| Area (filled, stacked, % stacked) | ✅ Supported |
| Pie / Doughnut | ✅ Supported (data labels, legend) |
| Scatter (XY) | ✅ Supported (dedicated renderer) |
| Radar | ✅ Supported (spoke labels) |
| Stock / Bubble / Combo | ⚠️ Fallback (basic bar) |

Additional chart features:
- **NiceAxisScale** — round-number axis bounds (0 / 5,000 / 10,000 …) matching LibreOffice
- **Axis format codes** — reads `numFmt` from chart XML (e.g., `#,##0` for thousand separators)
- **Percent-stacked axes** — Y-axis shows 0% – 100% for percent-stacked bar/area charts
- **Color palette** — LibreOffice-compatible 8-color chart palette
- **Chart title clipping** — titles clipped to chart width using FittingChars
- **Pie data labels** — percentage labels when `showPercent` is enabled in chart XML
- **Overflow pages** — right-anchored charts automatically spill to a second page
- **Legend** — rendered below the chart area (reversed order for stacked series)

### Repository Structure

```
MiniPdf.sln
├── src/MiniPdf/                     # Library (zero-dependency)
│   ├── MiniPdf.cs                   # Public API entry point
│   ├── ExcelToPdfConverter.cs       # Core converter (column grouping, wrapping, chart rendering)
│   ├── ExcelReader.cs               # .xlsx parser (sparse rows, shared strings, chart data)
│   ├── PdfDocument.cs               # PDF document model
│   ├── PdfPage.cs                   # Page with text & line drawing
│   ├── PdfWriter.cs                 # Low-level PDF 1.4 binary writer (text, rectangles, lines)
│   ├── PdfTextBlock.cs              # Text block data
│   └── PdfColor.cs                  # RGB color support
└── tests/
    ├── MiniPdf.Tests/               # xUnit unit tests (94 tests)
    │   ├── ClassicExcelToPdfTests.cs    # 120 classic scenario tests
    │   └── ExcelToPdfConverterTests.cs  # Converter unit tests
    ├── MiniPdf.Benchmark/           # Self-evolution benchmark pipeline
    │   ├── run_benchmark.py         # Total pipeline controller
    │   ├── compare_pdfs.py          # MiniPdf vs LibreOffice comparison engine
    │   ├── generate_reference_pdfs.py  # LibreOffice reference PDF generator
    │   └── reports/                 # HTML / JSON / Markdown reports
    └── MiniPdf.Scripts/             # Excel generators and converters
        ├── generate_classic_xlsx.py # 120 classic .xlsx test file generator
        └── convert_xlsx_to_pdf.cs   # dotnet-script converter runner
```

### Quick Start

```bash
dotnet add package MiniPdf
```

```csharp
using MiniSoftware;

// File → File
MiniPdf.ConvertToPdf("report.xlsx", "report.pdf");

// File → byte[]
byte[] pdf = MiniPdf.ConvertToPdf("report.xlsx");

// Stream → byte[]
using var stream = File.OpenRead("report.xlsx");
byte[] pdf = MiniPdf.ConvertToPdf(stream);
```

### Benchmark Summary (as of 2026-03-04)

| Metric | Value |
|--------|-------|
| Test cases | 120 |
| Average score | **96.4%** |
| Cases ≥ 99% | 68 / 120 |
| 🟢 Excellent (≥ 90%) | 105+ |
| C# unit tests passing | 94 / 94 |

See [Benchmark](Benchmark) for the full pipeline and score table.

### CI / Security

Every PR to `main` runs:
1. `dotnet build` + `dotnet test` (94 tests)
2. **Copilot Code Review** — automatic PR review comments
3. **Azure AI Security Scan** — GPT-4.1 scans `.cs` diff, fails CI on security issues

See [AI CI Reviewer Setup](AI-CI-Reviewer-Setup) for details.
