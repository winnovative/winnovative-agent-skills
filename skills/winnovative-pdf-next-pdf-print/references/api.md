# Print PDF documents: complete API surface

Generated from the XML documentation shipped in the Winnovative PDF Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.
## PdfPrinter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinter.htm

Prints PDF documents on a printer of the system without showing any dialog, on Windows, Linux and macOS. The printer, the paper, the pages and the layout of the pages on the sheets are given by the properties of the object. The printers can be listed with GetPrinters and what a printer can do is given by GetPrinterCapabilities. On Linux and macOS the printing system CUPS is used. A printer object can be used for a single print job. Without a license key the pages are printed with an evaluation notice

### Properties

- `CenterOnPaper`: A flag indicating if the pages are centered in the printable area of the sheets. When it is false the pages are placed at the top left corner of the printable area. The default value is true
- `Collate`: A flag indicating if the copies are printed one complete copy after the other (1, 2, 3, 1, 2, 3) or with the copies of each page together (1, 1, 2, 2, 3, 3). The default value is true
- `ColorMode`: The colors of the printed pages. The default value is PrinterDefault
- `Copies`: The number of copies, between 1 and 999. The printer makes the copies when it can; otherwise, and always when the document is printed to a file, every copy is sent one after the other. The default value is 1
- `Duplex`: The printing on one side or on both sides of the paper. The default value is PrinterDefault
- `JobName`: The name of the print job shown in the print queue. When it is null the name of the PDF file is used, or a generic name for a document given as data or stream. The default value is null
- `Margins`: The margins left blank around the printed pages, in points. They are counted from the edges of the printable area when UseHardMargins is true, and from the edges of the paper otherwise. The default margins are 0
- `MaxPageCount`: Upper limit for the number of PDF pages to print. A value of 0 means there is no upper limit
- `Orientation`: The orientation of the printed sheets. The default value is Auto, which prints each page on a sheet of the same orientation
- `OutputFileName`: The full path of a file to print to instead of sending the document to the printer. On Windows the printer driver writes the file, for example a PDF file with the Microsoft Print to PDF printer, and the print method returns when the file is written. On Linux and macOS the document prepared for the printer is written to the file as a PDF document. The folder of the file must exist. The default value is null
- `OwnerPassword`: Owner password used to open a password-protected PDF document
- `PageRanges`: The pages to print, as page numbers and ranges separated by commas, for example "1-3,7,10-". A range without its last page goes to the end of the document and a range that ends after the last page ends at the last page. The selected pages are printed once each, in the order of the document. When it is null or empty all the pages are printed. The default value is null
- `PageSubset`: The pages printed from the page ranges: all of them, or only the pages with an odd or with an even page number. The default value is All
- `PaperSize`: The paper size: one of the paper sizes listed by GetPrinterCapabilities, a paper size created with its name or a custom paper size. When it is null the paper of the printer is used. The default value is null
- `PaperSource`: The name of the paper source, such as a tray, as listed by GetPrinterCapabilities. When it is null the paper source of the printer is used. The default value is null
- `PdfLoaderFilePath`: Sets the full path of the PDF loader file
- `PrinterName`: The name of the printer, exactly as listed by GetPrinters. When it is null the document is printed on the default printer of the account the application runs under. The default value is null
- `Resolution`: The resolution, in dots per inch, at which the pages are prepared for the printer, between MinResolution and MaxResolution. On Windows a resolution higher than the resolution of the printer is lowered to it. A higher resolution gives sharper pages and takes more time and memory. The default value is 300
- `ReverseOrder`: A flag indicating if the selected pages are printed from the last to the first. The default value is false
- `RunTimeoutSec`: The maximum time in seconds allowed to prepare the pages for printing. When the document is printed to a file on Windows, it is also the time allowed to the printing system to write the file. The default value is 60 seconds
- `ScalePercent`: The size of the printed pages in percent of their size, between 1 and 1000, used when Scaling is Custom. The default value is 100
- `Scaling`: The size of the pages on the sheets. The default value is ShrinkToFit, which makes smaller only the pages larger than the printable area
- `UseHardMargins`: A flag indicating if the pages are laid out inside the area of the paper the printer can print on. When it is false the pages are laid out on the whole paper and the parts that fall on the borders the printer cannot print on are not printed. The default value is true
- `UserPassword`: User password used to open a password-protected PDF document. The owner password of the document is accepted here too

### Methods

- `GetDefaultPrinterName`: Gets the name of the default printer of the account the application runs under
- `GetPrinterCapabilities`: Gets what a printer can do: its paper sizes, paper sources and resolutions, the printing on both sides and in color and the number of copies it makes
- `GetPrinters`: Gets the printers the application can use. The list depends on the account the application runs under: a service or a web application does not see the printers added by a signed in user
- `Print`: Prints a PDF document from a memory buffer
- `Print`: Prints a PDF document from a stream
- `Print`: Prints a PDF file
- `PrintAsync`: Asynchronously prints a PDF document from a memory buffer
- `PrintAsync`: Asynchronously prints a PDF document from a stream
- `PrintAsync`: Asynchronously prints a PDF file

### Fields and values

- `MaxResolution`: The highest resolution, in dots per inch, of Resolution
- `MinResolution`: The lowest resolution, in dots per inch, of Resolution

### Events

- `PrintPage`: Raised before each printed sheet side with the numbers of the page and of the sheet side. The handler can change the orientation, the paper size and the paper source of the sheet, or cancel the print job

## PdfPrinterResult

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterResult.htm

The result of printing a PDF document

### Properties

- `JobId`: The number given to the print job by the printing system, or 0 when the system does not give one
- `OutputFileName`: The full path of the output file, or null when the document was sent to the printer
- `PageCount`: The number of pages of the PDF document that were printed, each counted once
- `PrinterName`: The name of the printer the document was sent to. It is null when the document was written to a file on Linux or macOS and no printer name was set
- `SheetCount`: The number of printed sheet sides sent to the printer, including the copies sent one after the other when the printer does not make them and the blank sides added between copies printed on both sides of the paper

## PdfPrinterInfo

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterInfo.htm

A printer of the system, as listed by GetPrinters

### Properties

- `IsDefault`: A flag indicating if this is the default printer of the account the application runs under
- `IsNetwork`: True for a printer shared by another computer of the network, false for a printer of this computer and null when the system does not tell
- `Name`: The name of the printer, to be set in PrinterName
- `Status`: A short description of the state of the printer, for example Ready or Offline, or null when the system does not tell

### Methods

- `ToString`: Gets the name of the printer

## PdfPrinterCapabilities

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterCapabilities.htm

What a printer can do, as returned by GetPrinterCapabilities

### Properties

- `ColorSupported`: A flag indicating if the printer can print in color
- `DuplexSupported`: A flag indicating if the printer can print on both sides of the paper
- `MaxCopies`: The largest number of copies the printer makes of a document, or 0 when the system does not tell
- `PaperSizes`: The paper sizes of the printer. One of them can be set in PaperSize
- `PaperSources`: The paper sources of the printer, such as its trays. The name of one of them can be set in PaperSource. The list is empty when the system does not tell
- `PrinterName`: The name of the printer
- `Resolutions`: The resolutions of the printer. The list is empty when the system does not tell

## PdfPrinterPaperSize

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterPaperSize.htm

A paper size: a size of a printer listed by GetPrinterCapabilities, a size given by its name or a custom size given in points

### Properties

- `Height`: The height of the paper in points (1/72 inch), in portrait orientation. It is 0 for a paper size created with its name only
- `Id`: The identifier of the paper size in the printing system, or null for a paper size created by the application
- `Name`: The name of the paper size
- `Width`: The width of the paper in points (1/72 inch), in portrait orientation. It is 0 for a paper size created with its name only

### Methods

- `ToString`: Gets the name of the paper size

## PdfPrinterPaperSource

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterPaperSource.htm

A paper source of a printer, such as a tray, listed by GetPrinterCapabilities

### Properties

- `Id`: The identifier of the paper source in the printing system
- `Name`: The name of the paper source, to be set in PaperSource

### Methods

- `ToString`: Gets the name of the paper source

## PdfPrinterResolution

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterResolution.htm

A resolution of a printer, in dots per inch

### Properties

- `Horizontal`: The horizontal resolution in dots per inch
- `Vertical`: The vertical resolution in dots per inch

### Methods

- `ToString`: Gets the resolution as text, for example 600 x 600 dpi

## PdfPrinterMargins

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterMargins.htm

The margins of the printed pages, in points (1/72 inch)

### Properties

- `Bottom`: The bottom margin in points. The default value is 0
- `Left`: The left margin in points. The default value is 0
- `Right`: The right margin in points. The default value is 0
- `Top`: The top margin in points. The default value is 0

## PdfPrinterOrientation

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterOrientation.htm

The orientation of the printed sheets

### Fields and values

- `Auto`: Each sheet takes the orientation of the page printed on it: a landscape page is printed on a landscape sheet and a portrait page on a portrait sheet
- `Landscape`: All the sheets are printed in landscape orientation
- `Portrait`: All the sheets are printed in portrait orientation

## PdfPrinterColorMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterColorMode.htm

The colors of the printed pages

### Fields and values

- `Color`: The pages are printed in color
- `Grayscale`: The pages are printed in shades of gray
- `PrinterDefault`: The pages are sent in color and the setting of the printer is used

## PdfPrinterDuplex

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterDuplex.htm

The printing on one side or on both sides of the paper

### Fields and values

- `LongEdge`: The pages are printed on both sides of the paper, turned on the long edge like the pages of a book
- `OneSided`: The pages are printed on one side of the paper
- `PrinterDefault`: The setting of the printer is used
- `ShortEdge`: The pages are printed on both sides of the paper, turned on the short edge like the pages of a notepad

## PdfPrinterScaling

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterScaling.htm

The size of the pages on the printed sheets

### Fields and values

- `ActualSize`: The pages are printed at their size. The part of a page that does not fit on the printable area of the sheet is not printed
- `Custom`: The pages are printed at the size given by ScalePercent
- `FitToPaper`: The pages are made larger or smaller to fill the printable area of the sheet, keeping their proportions
- `ShrinkToFit`: Only the pages larger than the printable area of the sheet are made smaller to fit, keeping their proportions. The other pages are printed at their size

## PdfPrinterPageSubset

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterPageSubset.htm

The pages printed from the selected page ranges

### Fields and values

- `All`: All the pages of the selected ranges are printed
- `Even`: Only the pages with an even page number are printed from the selected ranges
- `Odd`: Only the pages with an odd page number are printed from the selected ranges

## PdfPrinterPageEventArgs

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfPrinterPageEventArgs.htm

The data of the PrintPage event, raised before each printed sheet side

### Properties

- `Cancel`: Set this flag to cancel the print job. The sheets already printed are discarded when the printing system allows it and the print method throws OperationCanceledException
- `Orientation`: The orientation of this sheet. It can be changed for this sheet only
- `PageNumber`: The number of the PDF page printed on this sheet side, starting from 1
- `PaperSize`: The paper size of this sheet: the paper size of the print job, or null when the job uses the paper of the printer. It can be changed for this sheet only on Windows; set to null, the sheet is printed on the paper of the job. On Linux and macOS all the sheets of a job are printed on the paper of the job and a change here only changes the size of the page sent to the printer
- `PaperSource`: The name of the paper source of this sheet: the paper source of the print job, or null when the job uses the paper source of the printer. It can be changed for this sheet only on Windows; set to null, the sheet is taken from the paper source of the job. On Linux and macOS all the sheets of a job are taken from the paper source of the job
- `SheetCount`: The number of sheet sides of the print job
- `SheetNumber`: The number of this sheet side in the print job, starting from 1
