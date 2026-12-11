---
name: winnovative-pdf-next-document-converters
description: "Turn DOCX, XLSX, RTF and Markdown files into PDF from .NET using Winnovative PDF Next: the WordToPdfConverter, ExcelToPdfConverter, RtfToPdfConverter and MarkdownToPdfConverter classes with the document options of each, fonts that are embedded in the document or supplied as files, headers and footers taken from the document, print layout, print area and page breaks of Excel, Word and Excel documents protected by a password, bookmarks built from headings, PDF/A and PDF/UA, attachments and electronic invoices, plus the AddWord, AddExcel, AddRtf and AddMarkdown methods that place Word, Excel, RTF and Markdown content in a PdfDocument."
---

# Winnovative PDF Next: converting Word, Excel, RTF and Markdown documents to PDF

Word documents in the DOCX format are converted to PDF with the Word to PDF Converter component.

The types are in the `Winnovative.Pdf.Next` namespace. Each target platform has its own NuGet package and you
install one of them, for example `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`WordToPdfConverter`**: Converts Word (.docx) documents to the PDF format. Customization options are supported, for example metadata, security and viewe...
- **`WordToPdfDocumentOptions`**: Groups the options that control how the PDF document is rendered. The WordToPdfConverter class holds a reference to an object of th...
- **`ExcelToPdfConverter`**: Converts Excel (.xlsx) documents to the PDF format. Customization options are supported, for example metadata, security and view...
- **`ExcelToPdfDocumentOptions`**: Groups the options that control how the PDF document is rendered. The ExcelToPdfConverter class holds a reference to an object of t...
- **`RtfToPdfConverter`**: Converts RTF documents to the PDF format. Customization options are supported, for example metadata, security and viewer prefere...
- **`RtfToPdfDocumentOptions`**: Groups the options that control how the PDF document is rendered. The RtfToPdfConverter class holds a reference to an object of thi...
- **`MarkdownToPdfConverter`**: Converts Markdown documents to the PDF format. Customization options are supported, for example metadata, security and viewer pr...
- **`MarkdownToPdfDocumentOptions`**: Groups the options that control how the PDF document is rendered. The MarkdownToPdfConverter class holds a reference to an object o...
- **`WordToPdfConversionInfo`**: Result data of a Word to PDF conversion: which pages were produced and which pages were inserted before and after them
- **`PdfWordElement`**: A Word document drawn in the pages of a PDF document that is being created. Rendering begins at a position in the current page and the content flows to as many new p...
- **`WordPdfDocumentExtensions`**: Draws Word documents in the pages of a PdfDocument
- **`ExcelToPdfConversionInfo`**: Result data of an Excel to PDF conversion: which pages were produced and which pages were inserted before and after them
- **`PdfExcelElement`**: An Excel workbook drawn in the pages of a PDF document that is being created. Rendering begins at a position in the current page and the content flows to as many new...
- **`ExcelPdfDocumentExtensions`**: Draws Excel workbooks in the pages of a PdfDocument
- **`RtfToPdfConversionInfo`**: Result data of an RTF to PDF conversion: which pages were produced and which pages were inserted before and after them
- **`PdfRtfElement`**: An RTF document drawn in the pages of a PDF document that is being created. Rendering begins at a position in the current page and the content flows to as many new p...
- **`RtfPdfDocumentExtensions`**: Draws RTF documents in the pages of a PdfDocument
- **`MarkdownToPdfConversionInfo`**: Result data of a Markdown to PDF conversion: which pages were produced and which pages were inserted before and after them
- **`PdfMarkdownElement`**: A Markdown document drawn in the pages of a PDF document that is being created. Rendering begins at a position in the current page and the content flows to as many n...
- **`MarkdownPdfDocumentExtensions`**: Draws Markdown documents in the pages of a PdfDocument
- **`PdfContentRenderInfo`**: Tells where content flowing over one or more pages was rendered in the document: which pages it occupies and what area it covers on each page

This skill covers 21 types with 316 public members. `references/api.md` lists every member together with
its shipped summary. If a member name is not in that list, do not guess it.

| What you need | API to use |
|---|---|
| Converting an entire document | `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter`, `MarkdownToPdfConverter` |
| Placing a document in a `PdfDocument` that is built from code, starting at a position and continuing across pages | `pdfDocument.AddWord(new PdfWordElement(...))`, `AddExcel(PdfExcelElement)`, `AddRtf(PdfRtfElement)`, `AddMarkdown(PdfMarkdownElement)` |
| The fonts used by the document | every converter has `FontFiles` and `FallbackFontFiles`; `WordToPdfConverter.UseEmbeddedFonts` handles fonts that the DOCX embeds |
| The header and the footer stored in a Word, Excel or RTF document | `WordToPdfDocumentOptions.UseHeaderFooterFromWord`, `ExcelToPdfDocumentOptions.UseHeaderFooterFromExcel`, `RtfToPdfDocumentOptions.UseHeaderFooterFromRtf` |
| Excel worksheets in the layout Excel uses for printing, including the print area, manual page breaks and repeated rows | `ExcelToPdfDocumentOptions.UsePrintLayoutFromExcel`, `UsePrintSettingsFromExcel`; the default of both is `true` |
| Recalculating the formula results of an Excel workbook | `ExcelToPdfDocumentOptions.RecalculateFormulas`; its default is `false` |
| A Word or Excel document protected by a password | `OpenPassword`, found on `WordToPdfConverter`, `ExcelToPdfConverter`, `PdfWordElement` and `PdfExcelElement` |
| Bookmarks generated from the headings of the document | `GenerateDocumentOutline` in the document options for Word, RTF and Markdown |
| Wide pictures and wide tables | `FitWideContentToPage` in the document options |
| PDF/A or PDF/UA output, file attachments, bookmarks, an open action, an electronic invoice | `PdfStandard`, `AddFileAttachment`, `Bookmarks`, `OpenAction`, `AddElectronicInvoice`, all in the document options (`converter.PdfDocumentOptions`) |
| The page counts once the conversion has finished | `ConversionInfo`, present on every converter |
| Markdown text as the output in place of PDF | `WordToMarkdownConverter`, `ExcelToMarkdownConverter`, `RtfToMarkdownConverter` (`winnovative-pdf-next-to-markdown`) |

The extension method for `PdfDocument` comes with the converter package of each format
(`Winnovative.Pdf.Next.WordToPdf.<Platform>` and its counterparts). A full platform package (`Winnovative.Pdf.Next.Windows`, ...) contains them all.

## Word DOCX to PDF Conversion

### The Word to PDF Converter Instance

```csharp
// Create a new Word to PDF converter instance
WordToPdfConverter wordToPdfConverter = new WordToPdfConverter();
```

### Page Settings of the PDF

```csharp
wordToPdfConverter.PdfDocumentOptions.UsePageSettingsFromWord = false;
wordToPdfConverter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
wordToPdfConverter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
wordToPdfConverter.PdfDocumentOptions.LeftMargin = 20;
wordToPdfConverter.PdfDocumentOptions.RightMargin = 20;
wordToPdfConverter.PdfDocumentOptions.TopMargin = 30;
wordToPdfConverter.PdfDocumentOptions.BottomMargin = 30;
```

`references/examples.md` has the full code of all 19 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-word-docx-to-pdf.htm

## Excel XLSX to PDF Conversion

Use the Excel to PDF Converter component to turn Excel documents in the XLSX format into PDF.

### The Excel to PDF Converter Instance

```csharp
// Create a new Excel to PDF converter instance
ExcelToPdfConverter excelToPdfConverter = new ExcelToPdfConverter();
```

### Page Settings of the PDF

```csharp
excelToPdfConverter.PdfDocumentOptions.UsePageSettingsFromExcel = true;
excelToPdfConverter.PdfDocumentOptions.UseFirstWorksheetPageSettings = true;
```

```csharp
excelToPdfConverter.PdfDocumentOptions.UsePageSettingsFromExcel = false;
excelToPdfConverter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
excelToPdfConverter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
excelToPdfConverter.PdfDocumentOptions.LeftMargin = 20;
excelToPdfConverter.PdfDocumentOptions.RightMargin = 20;
excelToPdfConverter.PdfDocumentOptions.TopMargin = 30;
excelToPdfConverter.PdfDocumentOptions.BottomMargin = 30;
```

### First Worksheet Only or Every Worksheet

```csharp
excelToPdfConverter.PdfDocumentOptions.ConvertOnlyFirstWorksheet = false;
excelToPdfConverter.PdfDocumentOptions.PageBreakBetweenWorksheets = true;
```

### Excel Print Layout, Print Settings, Header and Footer

Unless you change the options, the converter follows the way Excel prints a worksheet. Rows and columns get the
sizes they have in the printed worksheet, either at the print scale of the worksheet or fitted to the page count it
requests. Columns that are too many for one page go on to the following pages. The conversion is limited to the print
area. Every manual page break begins a new PDF page. Rows marked to repeat at the top appear on every page. The
worksheet header and footer are drawn, page numbers included. A separate option controls each of these behaviors,
and each option defaults to `true`:

```csharp
// Each worksheet takes the width of the page, with the columns in their proportions
excelToPdfConverter.PdfDocumentOptions.UsePrintLayoutFromExcel = false;

// Convert the whole content of the worksheets, without the print area, the page breaks and the repeated rows
excelToPdfConverter.PdfDocumentOptions.UsePrintSettingsFromExcel = false;

// Do not render the header and footer of the worksheet
excelToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromExcel = false;
```

The converter ignores the worksheet header and footer if the converter options define a header or a footer, and also
if the headers or footers differ between the worksheets of the workbook. `PdfExcelElement` has other defaults, `true`
for `UsePrintSettingsFromExcel` and `false` for `UsePrintLayoutFromExcel`, so the worksheets are as wide as the content area.

### Formulas and Workbooks Protected by a Password

```csharp
// Calculate the formulas again instead of showing the results stored in the workbook
excelToPdfConverter.PdfDocumentOptions.RecalculateFormulas = true;

// The password of a workbook protected with a password to open
excelToPdfConverter.OpenPassword = "password";
```

In most cases you can leave `RecalculateFormulas` off. Turn it on when the workbook was saved with stale values, or
when the functions returning the current date and time should show the moment of the conversion. A Word document
protected by a password is opened the same way, through `WordToPdfConverter.OpenPassword`.

The 26 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-excel-xlsx-to-pdf.htm

## RTF to PDF Conversion

The RTF to PDF Converter component is the part of the library that converts RTF documents to PDF.

### The RTF to PDF Converter Instance

```csharp
// Create a new RTF to PDF converter instance
RtfToPdfConverter rtfToPdfConverter = new RtfToPdfConverter();
```

### Page Settings of the PDF

```csharp
rtfToPdfConverter.PdfDocumentOptions.UsePageSettingsFromRtf = false;
rtfToPdfConverter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
rtfToPdfConverter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
rtfToPdfConverter.PdfDocumentOptions.LeftMargin = 20;
rtfToPdfConverter.PdfDocumentOptions.RightMargin = 20;
rtfToPdfConverter.PdfDocumentOptions.TopMargin = 30;
rtfToPdfConverter.PdfDocumentOptions.BottomMargin = 30;
```

`references/examples.md` has the full code of all 26 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-rtf-to-pdf.htm

## Markdown to PDF Conversion

For Markdown documents, the conversion to PDF is done by the Markdown to PDF Converter component.

### The Markdown to PDF Converter Instance

```csharp
// Create a new Markdown to PDF converter instance
MarkdownToPdfConverter markdownToPdfConverter = new MarkdownToPdfConverter();
```

### Page Settings of the PDF

```csharp
markdownToPdfConverter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
markdownToPdfConverter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
markdownToPdfConverter.PdfDocumentOptions.LeftMargin = 20;
markdownToPdfConverter.PdfDocumentOptions.RightMargin = 20;
markdownToPdfConverter.PdfDocumentOptions.TopMargin = 30;
markdownToPdfConverter.PdfDocumentOptions.BottomMargin = 30;
```

### Using Your Own Style Sheet

```csharp
markdownToPdfConverter.PdfDocumentOptions.StyleSheet = @"
h1 {
    font-size: 24pt;
    color: #0b57d0;
}
";
```

```csharp
byte[] inputMarkdownBytes = System.IO.File.ReadAllBytes(markdownFilePath);
string markdownString = Encoding.UTF8.GetString(inputMarkdownBytes);
string baseUrl = "file://" + markdownFilePath;
```

The 16 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-markdown-to-pdf.htm

## Word Documents Inside PDF Documents

A PDF document that you create with the `PdfDocument` class can contain a Word document among the text, images and other elements that your code adds. Rendering begins at a position in the current page. The content respects the margins of the PDF document and takes as many new pages as it requires. Structure, headings, links and images of the Word document are preserved.

### Content Position, Width and Zoom

```csharp
PdfWordElement wordElement = new PdfWordElement(inputWordBytes)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0,
    Zoom = 100,
    GenerateDocumentOutline = true
};

PdfContentRenderInfo wordRenderInfo = pdfDocument.AddWord(wordElement);
```

### Result of the Rendering

```csharp
// The rendered area reported for the last page places the elements after the content
crtYPos = wordRenderInfo.LastPageRectangle.Bounds.Bottom + 15;

PdfTextElement closingElement = new PdfTextElement("This text was added after the Word content", textFont)
{
    X = 0,
    Y = crtYPos,
    Width = pdfDocument.ContentWidth
};
pdfDocument.AddText(closingElement);
```

`references/examples.md` has the full code of the 3 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-word-documents-to-pdf-documents.htm

## Excel Workbooks Inside PDF Documents

You can place an Excel workbook in the pages of a PDF document built with the `PdfDocument` class, among the text, images and other elements your code adds. Rendering of the worksheets begins at a position in the current page; they continue on as many new pages as required and stay within the margins of the PDF document. Formatting, images and shapes of the workbook are preserved in the worksheets.

### Content Position, Width and Zoom

```csharp
PdfExcelElement excelElement = new PdfExcelElement(inputExcelBytes)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0,
    Zoom = 100
};

PdfContentRenderInfo excelRenderInfo = pdfDocument.AddExcel(excelElement);
```

The 2 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-excel-workbooks-to-pdf-documents.htm

## RTF Documents Inside PDF Documents

The `PdfDocument` class accepts an RTF document among the text, images and other elements that code adds to the PDF document it creates. The RTF content is placed from a position in the current page, is kept inside the PDF document margins and runs over as many new pages as necessary. Formatting, headings, links and images of the RTF document remain.

### Giving the RTF Content

```csharp
// A RTF string is given to the element as it is
PdfRtfElement rtfElement = new PdfRtfElement(rtfString);

// The content of a RTF file
PdfRtfElement rtfFileElement = new PdfRtfElement(inputRtfBytes);
```

### Content Position, Width and Zoom

```csharp
rtfElement.X = 0;
rtfElement.Y = crtYPos;
// 0 extends the content to the right margin of the page
rtfElement.Width = 0;
rtfElement.Zoom = 100;
// The headings of the RTF document join the outline of the PDF document
rtfElement.GenerateDocumentOutline = true;

PdfContentRenderInfo rtfRenderInfo = pdfDocument.AddRtf(rtfElement);
```

`references/examples.md` has the full code of the 3 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-rtf-documents-to-pdf-documents.htm

## Markdown Content Inside PDF Documents

Markdown content can be drawn into a PDF document that the `PdfDocument` class creates, in between the text, images and other elements added in code. It begins at a position in the current page and occupies as many new pages as needed, within the margins of the PDF document. Its structure, headings, links, code blocks and images are kept.

### Giving the Markdown Content

```csharp
// A Markdown string with a base URL for its relative links and images
PdfMarkdownElement markdownElement = new PdfMarkdownElement(markdownString, baseUrl);

// A Markdown file
PdfMarkdownElement markdownFileElement = new PdfMarkdownElement(markdownFilePath);
```

### Content Position, Width and Zoom

```csharp
markdownElement.X = 0;
markdownElement.Y = crtYPos;
// 0 extends the content to the right margin of the page
markdownElement.Width = 0;
markdownElement.Zoom = 100;
// The CSS applied to the rendered Markdown content
markdownElement.StyleSheet = styleSheet;
// The headings of the Markdown content join the outline of the PDF document
markdownElement.GenerateDocumentOutline = true;

PdfContentRenderInfo markdownRenderInfo = pdfDocument.AddMarkdown(markdownElement);
```

The 3 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-markdown-content-to-pdf-documents.htm

## Document Fonts in Word to PDF Conversion

To draw the text of a document, the Word to PDF Converter takes fonts from the machine where they are installed, from the Word document when its author stored them there, and from font files that you pass to the converter. As a result, the text looks the same on a server that lacks the fonts of the document.

### Fonts Stored in the Word Document

```csharp
wordToPdfConverter.UseEmbeddedFonts = true;
```

### Font Files

```csharp
wordToPdfConverter.FontFiles.Add(Path.Combine(fontsPath, "DejaVuSerif.ttf"));
```

### Fallback Font Files

```csharp
wordToPdfConverter.FallbackFontFiles.Add(Path.Combine(fontsPath, "NotoSansArabic-Regular.ttf"));
```

`references/examples.md` has the full code of the 4 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-word-to-pdf-with-document-fonts.htm

## Document Headers and Footers in Word to PDF Conversion

The running header and footer of a Word document are drawn on the PDF pages by the Word to PDF Converter. Page number and page count fields inside them are rendered, and so is a different first page if the document defines one. The `WordToPdfDocumentOptions.UseHeaderFooterFromWord` property switches the feature on or off; its default value is true.

### Keeping the Header and Footer of the Word Document

```csharp
wordToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromWord = true;
```

### Replacing the Header or Footer of the Document

```csharp
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.Html = footerHtml;
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.HtmlBaseUrl = footerHtmlBaseUrl;
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.AutoSizeContentHeight = true;
```

The 3 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-word-to-pdf-with-document-headers-and-footers.htm

## Outline, Open Action and Attachments in Word to PDF Conversion

From the headings of a Word document, the Word to PDF Converter can build the outline of the PDF document it generates. You can add bookmarks of your own to that outline, choose the action that runs when the document is opened, and attach files to the document. All these options are on the `WordToPdfDocumentOptions` object that the `WordToPdfConverter.PdfDocumentOptions` property returns. The Excel, RTF and Markdown to PDF converters offer the bookmark, open action and attachment options too. The outline built from headings exists in the RTF and Markdown to PDF converters as well.

### Outline Built from the Headings

```csharp
wordToPdfConverter.PdfDocumentOptions.GenerateDocumentOutline = true;
```

### Bookmarks of Your Own

```csharp
// Bookmarks added to the outline after the ones created from the headings: a bookmark to
// a page location with a child bookmark and a bookmark opening a web address
PdfBookmark contentBookmark = wordToPdfConverter.PdfDocumentOptions.Bookmarks.Add(
    "Converted Word document", firstContentPage, PdfLinkPageLocation.FitWidth(0));
contentBookmark.Bold = true;
contentBookmark.Color = PdfColor.DarkBlue;
contentBookmark.Children.Add("Top of the first page, zoomed", firstContentPage, PdfLinkPageLocation.AtCoordinates(0, 0, 1.5f));

wordToPdfConverter.PdfDocumentOptions.Bookmarks.AddUrl("Library web site", "https://www.winnovative-software.com");
```

### The Open Action

```csharp
// The action executed when the document is opened: go to the first page of the
// converted content, fit to the page width
wordToPdfConverter.PdfDocumentOptions.OpenAction = new PdfGoToPageAction(firstContentPage, PdfLinkPageLocation.FitWidth(0));
```

### File Attachments

```csharp
// Attach the source Word document to the generated PDF. The attachment appears in the
// Attachments panel of the PDF viewer
PdfFileAttachment attachment = PdfFileAttachment.FromBytes(inputWordBytes, "Source_Document.docx");
attachment.Description = "The Word document the PDF was generated from";
wordToPdfConverter.PdfDocumentOptions.AddFileAttachment(attachment);

// The panel shown by the viewer when the document is opened
wordToPdfConverter.PdfViewerPreferences.PageMode = ViewerPageMode.UseAttachments;
```

`references/examples.md` has the full code of the 5 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-word-to-pdf-with-outline-open-action-and-attachments.htm

## Document Headers and Footers in RTF to PDF Conversion

On the PDF pages, the RTF to PDF Converter reproduces the running header and footer of the RTF document. This includes the page number and page count fields they hold, and a different first page where the document has one. Control the feature with the `RtfToPdfDocumentOptions.UseHeaderFooterFromRtf` property, true by default.

### Keeping the Header and Footer of the RTF Document

```csharp
rtfToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromRtf = true;
```

### Replacing the Header or Footer of the Document

```csharp
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.Html = footerHtml;
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.HtmlBaseUrl = footerHtmlBaseUrl;
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.AutoSizeContentHeight = true;
```

The 3 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-rtf-to-pdf-with-document-headers-and-footers.htm

## Rules for all the samples in this skill

- A converter instance works for a single conversion only. Calling it a second time throws, so make a new
  converter each time you convert.
- Set the static field `Licensing.LicenseKey` once in each process, and do so before the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
