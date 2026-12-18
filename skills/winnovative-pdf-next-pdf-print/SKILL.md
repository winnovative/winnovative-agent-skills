---
name: winnovative-pdf-next-pdf-print
description: "Send PDF documents to a system printer without any dialog from .NET code using PdfPrinter from Winnovative PDF Next, on Windows, Linux and macOS: the list of printers and what each can do, paper size and paper source, orientation, colors, resolution, page ranges, copies, two-sided printing, scaling, margins, output to a file, the PrintPage event and how a job is cancelled."
---

# Winnovative PDF Next: how to print PDF documents

The `PdfPrinter` class sends a PDF document to a printer of the system, and no dialog is shown, on Windows, Linux and macOS. Through its properties your application selects the printer, the paper, the pages, the number of copies, two-sided printing and the way the pages sit on the sheets. The output can go to a file as well, in place of the printer.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

The PDF printer belongs to the PDF Processor component, which also holds the PDF to Markdown Converter, and ships in
the `Winnovative.Pdf.Next.PdfProcessor` packages that the metapackages above reference. A Toolkit license key is
needed; as long as none is set, the printed pages show an evaluation notice. Documents go to the printers set up on
the machine, and a Linux or macOS machine needs the CUPS printing system for that.

## Types in this skill

- **`PdfPrinter`**: Sends PDF documents to a printer of the system with no dialog, on Windows, Linux and macOS; its properties choose the printer, the paper, the pages and the layout on the sheets
- **`PdfPrinterResult`**: What a print call returns: the printer, the printed pages and sheet sides, the job number and the output file
- **`PdfPrinterInfo`**: One printer of the system, an item of the list given by GetPrinters
- **`PdfPrinterCapabilities`**: The abilities of a printer, given by GetPrinterCapabilities
- **`PdfPrinterPaperSize`**: A paper size: one that the printer lists, one named by you or a custom one in points
- **`PdfPrinterPaperSource`**: A paper source of a printer, a tray for instance
- **`PdfPrinterResolution`**: A printer resolution in dots per inch
- **`PdfPrinterMargins`**: The margins around the printed pages, in points
- **`PdfPrinterOrientation`**: How the printed sheets are oriented
- **`PdfPrinterColorMode`**: Whether the pages are printed in color
- **`PdfPrinterDuplex`**: Printing on one side or on the two sides of the paper
- **`PdfPrinterScaling`**: How large the pages are on the printed sheets
- **`PdfPrinterPageSubset`**: Which of the selected pages are printed: all, odd or even
- **`PdfPrinterPageEventArgs`**: The data given to a PrintPage handler ahead of every printed sheet side

In total: 14 types, 92 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## The settings of a print job

| What you need | Members to use |
|---|---|
| The printers and the default printer | `PdfPrinter.GetPrinters()` and `PdfPrinter.GetDefaultPrinterName()` |
| The abilities of a printer | `PdfPrinter.GetPrinterCapabilities(printerName)`, with `PaperSizes`, `PaperSources`, `Resolutions`, `DuplexSupported`, `ColorSupported` and `MaxCopies` |
| The printer to use | `PrinterName`. Left null, its default, the job goes to the default printer of the account that runs the application |
| Paper and colors | `PaperSize`, `PaperSource`, `Orientation`, `ColorMode` and `Resolution` |
| Pages and copies | `PageRanges`, for instance `"1-3,7,10-"`, then `PageSubset`, `ReverseOrder`, `Copies`, `Collate` and `Duplex` |
| Size and position of the pages on a sheet | `Scaling`, `ScalePercent`, `CenterOnPaper`, `Margins` and `UseHardMargins` |
| Output to a file | `OutputFileName`: a full path whose folder exists |
| Documents with a password | `UserPassword` and `OwnerPassword` |
| Printing | `Print(file)`, `Print(stream)`, `Print(bytes)` or a `PrintAsync` form. Each returns a `PdfPrinterResult` |

- One printer object serves one print job. Make a new object for the next document.
- Which printers are listed depends on the account that runs the application. Printers added by a signed in user
  are not visible to a service or to a web application.
- Printing shows no dialog, and each sheet side carries one page.
- A print method returns once the printing system has the job. Read `PrinterName`, `PageCount`, `SheetCount`,
  `JobId` and `OutputFileName` from the `PdfPrinterResult`.
- `PrintPage` fires ahead of every printed sheet side. A handler that sets `Cancel` to true stops the job, and the
  print method then throws `OperationCanceledException`. An asynchronous print is stopped through its
  `CancellationToken`.
- Printing does not look at the permissions of the document. If documents that forbid printing must be honored,
  the application has to test that on its own.

## Printing PDF documents

### Choose the Printer

```csharp
foreach (PdfPrinterInfo printerInfo in PdfPrinter.GetPrinters())
    Console.WriteLine("{0}{1} - {2}", printerInfo.Name, printerInfo.IsDefault ? " (default)" : "", printerInfo.Status);

PdfPrinter pdfPrinter = new PdfPrinter();
pdfPrinter.PrinterName = "Office Printer";
```

### Orientation, Scaling and Margins

```csharp
PdfPrinter pdfPrinter = new PdfPrinter
{
    PrinterName = "Office Printer",
    PaperSize = new PdfPrinterPaperSize("A4"),
    PageRanges = "1-4,9",
    Copies = 2,
    Duplex = PdfPrinterDuplex.LongEdge,
    ColorMode = PdfPrinterColorMode.Grayscale,
    Scaling = PdfPrinterScaling.FitToPaper,
    Margins = new PdfPrinterMargins(18)
};

PdfPrinterResult result = pdfPrinter.Print("Report.pdf");
Console.WriteLine("{0} pages printed on {1} sheet sides", result.PageCount, result.SheetCount);
```

### Print to a File

```csharp
PdfPrinter pdfPrinter = new PdfPrinter
{
    PrinterName = "Microsoft Print to PDF",
    OutputFileName = @"C:\Output\Printed_Report.pdf"
};

pdfPrinter.Print(File.ReadAllBytes("Report.pdf"));
```

The 6 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/print-pdf-documents.htm

## Rules valid for all the samples in this skill

- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
