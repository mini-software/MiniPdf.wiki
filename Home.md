# MiniPdf Wiki

A minimal, zero-dependency .NET library for converting Excel (`.xlsx`) files to PDF — including **chart rendering**.

---

## Pages

| Page | Description |
|------|-------------|
| [Benchmark](Benchmark) | Self-evolution benchmark pipeline (120 test cases, 94.7% avg score) |
| [PDF Coding Standards](PDF-Coding-Standards) | Coding conventions and standards for the MiniPdf library |
| [AI CI Reviewer Setup](AI-CI-Reviewer-Setup) | Copilot code review and Azure AI security scan |
| [NuGet Package](NuGet-Package) | NuGet publishing workflow and configuration |

---

## Project Overview

**MiniPdf** converts Excel `.xlsx` files to paginated PDF without any external dependencies — only built-in .NET APIs. Charts embedded in Excel worksheets are rendered as native PDF vector graphics.

### Key Features

- **Excel-to-PDF** — Automatic column layout, multi-page, text wrapping, font colors
- **Chart rendering** — Bar/column, line, area, pie/doughnut, scatter, radar charts as native PDF vector graphics
- **Zero dependencies** — No external NuGet packages; uses `System.IO.Compression` + `System.Xml`
- **Valid PDF 1.4** output compatible with all PDF readers
- **Streaming API** — Works with files, paths, or `Stream` inputs

### Chart Support

Charts are rendered as **native PDF vector graphics** (rectangles + line segments), not bitmap images. Data is extracted from cell references in chart XML via a two-pass sheet reading approach.

| Chart Type | Status |
|------------|--------|
| Bar / Column (clustered & stacked) | ✅ Supported |
| Line | ✅ Supported |
| Area (filled) | ✅ Supported |
| Pie / Doughnut | ✅ Supported |
| Scatter | ✅ Supported |
| Radar | ✅ Supported |
| Stock / Bubble / Combo | ⚠️ Fallback (basic bar) |

Additional chart features:
- **NiceAxisScale** — round-number Y-axis bounds (0 / 5,000 / 10,000 …) matching LibreOffice
- **Color palette** — 8 standard chart colors cycled across series
- **Overflow pages** — right-anchored charts automatically spill to a second page
- **Legend** — rendered below the chart area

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

### Benchmark Summary (as of 2026-03-03)

| Metric | Value |
|--------|-------|
| Test cases | 120 |
| Average score | **94.7%** |
| 🟢 Excellent (≥ 90%) | 97 |
| 🟡 Acceptable (70–90%) | 21 |
| 🔴 Needs improvement (< 70%) | 2 |
| C# unit tests passing | 94 / 94 |

See [Benchmark](Benchmark) for the full pipeline and score table.

### CI / Security

Every PR to `main` runs:
1. `dotnet build` + `dotnet test` (94 tests)
2. **Copilot Code Review** — automatic PR review comments
3. **Azure AI Security Scan** — GPT-4.1 scans `.cs` diff, fails CI on security issues

See [AI CI Reviewer Setup](AI-CI-Reviewer-Setup) for details.
