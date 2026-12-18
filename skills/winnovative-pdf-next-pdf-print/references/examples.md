# Print PDF documents: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Print PDF Documents

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/print-pdf-documents.htm

### Choose the Printer

```csharp
foreach (PdfPrinterInfo printerInfo in PdfPrinter.GetPrinters())
    Console.WriteLine("{0}{1} - {2}", printerInfo.Name, printerInfo.IsDefault ? " (default)" : "", printerInfo.Status);

PdfPrinter pdfPrinter = new PdfPrinter();
pdfPrinter.PrinterName = "Office Printer";
```

### Read What a Printer Can Do

```csharp
PdfPrinterCapabilities capabilities = PdfPrinter.GetPrinterCapabilities("Office Printer");

foreach (PdfPrinterPaperSize paperSize in capabilities.PaperSizes)
    Console.WriteLine("{0}: {1} x {2} points", paperSize.Name, paperSize.Width, paperSize.Height);

foreach (PdfPrinterPaperSource paperSource in capabilities.PaperSources)
    Console.WriteLine("Paper source: " + paperSource.Name);

Console.WriteLine("Both sides: {0}, color: {1}", capabilities.DuplexSupported, capabilities.ColorSupported);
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

### Follow and Cancel the Print Job

```csharp
pdfPrinter.PrintPage += (sender, e) =>
{
    Console.WriteLine("Printing page {0} on sheet side {1} of {2}", e.PageNumber, e.SheetNumber, e.SheetCount);

    // Print the first page on the paper of the second tray (Windows only)
    if (e.PageNumber == 1)
        e.PaperSource = "Tray 2";

    // Stop a job that became too long
    if (e.SheetNumber > 200)
        e.Cancel = true;
};

try
{
    PdfPrinterResult result = await pdfPrinter.PrintAsync("Report.pdf", cancellationToken);
}
catch (OperationCanceledException)
{
    Console.WriteLine("The print job was cancelled");
}
```

### Code Sample - Print a PDF Document

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Use Winnovative Namespace
using Winnovative.Pdf.Next;

namespace PrintPdfSample
{
    public static class Program
    {
        public static async Task Main()
        {
            // Set the license key received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.LicenseKey = "your-license-key";

            string printerName = PdfPrinter.GetDefaultPrinterName();
            if (printerName == null)
            {
                Console.WriteLine("There is no default printer");
                return;
            }

            PdfPrinterCapabilities capabilities = PdfPrinter.GetPrinterCapabilities(printerName);

            PdfPrinter pdfPrinter = new PdfPrinter
            {
                PrinterName = printerName,
                JobName = "Monthly Report",
                PageRanges = "1-10",
                Copies = 1,
                // Print on both sides only when the printer can do it
                Duplex = capabilities.DuplexSupported ? PdfPrinterDuplex.LongEdge : PdfPrinterDuplex.OneSided,
                ColorMode = capabilities.ColorSupported ? PdfPrinterColorMode.Color : PdfPrinterColorMode.Grayscale,
                Scaling = PdfPrinterScaling.ShrinkToFit,
                Resolution = 300
            };

            pdfPrinter.PrintPage += (sender, e) =>
                Console.WriteLine("Sheet side {0} of {1}: page {2}", e.SheetNumber, e.SheetCount, e.PageNumber);

            using CancellationTokenSource cancellation = new CancellationTokenSource(TimeSpan.FromMinutes(5));

            try
            {
                PdfPrinterResult result = await pdfPrinter.PrintAsync("Monthly_Report.pdf", cancellation.Token);
                Console.WriteLine("Sent {0} pages to {1}, job {2}", result.PageCount, result.PrinterName, result.JobId);
            }
            catch (OperationCanceledException)
            {
                Console.WriteLine("The print job was cancelled");
            }
            catch (PdfException ex)
            {
                Console.WriteLine("The document could not be printed: " + ex.Message);
            }
        }
    }
}
```
