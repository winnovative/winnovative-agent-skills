---
name: winnovative-pdf-next-to-markdown
description: "Generate Markdown from HTML, Word, Excel, RTF and PDF sources in .NET using Winnovative PDF Next: URLs and HTML strings go through HtmlToMarkdownConverter, DOCX, XLSX and RTF files through WordToMarkdownConverter, ExcelToMarkdownConverter and RtfToMarkdownConverter, any PDF through PdfToMarkdownConverter, and tagged PDF such as PDF/UA through TaggedPdfToMarkdownConverter. Each conversion keeps headings, lists, tables, links and code; images can be omitted, embedded or written to files; page ranges and password protected documents are handled; the resulting Markdown text can be stored, indexed or given to AI tools and language models."
---

# Winnovative PDF Next: Markdown conversion

Markdown text can be produced by Winnovative PDF Next from web pages and HTML strings, from Word, Excel and RTF documents, and from PDF documents. The converter expresses the code, images, links, tables, lists, paragraphs and headings of the source in Markdown syntax, so the result is simple to index, to store and to hand to AI tools. There is one converter class per kind of source and all of them are used alike: instantiate the class, adjust some options, then call a method that either gives back the Markdown string or saves it as a UTF-8 encoded file.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package that matches the platform you target, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`HtmlToMarkdownConverter`**: Takes an HTML string or the web page found at a URL and produces Markdown from the code, quotes, images, links, tables, lists, paragraphs and headings of the HTML document
- **`MarkdownImageMode`**: Enumeration that selects the Markdown form given to the images of an HTML document
- **`WordToMarkdownConverter`**: Produces Markdown text from Word (.docx) documents, including the pictures, notes, links, tables, lists and headings they contain
- **`WordToMarkdownImageMode`**: Selects how Markdown represents the pictures found in a Word document
- **`ExcelToMarkdownConverter`**: Produces Markdown text from Excel (.xlsx) workbooks; every worksheet becomes tables that hold its content
- **`ExcelToMarkdownImageMode`**: Selects how Markdown represents the pictures found in an Excel workbook
- **`RtfToMarkdownConverter`**: Produces Markdown text from RTF documents, including the pictures, notes, links, tables, lists and headings they contain
- **`RtfToMarkdownImageMode`**: Selects how Markdown represents the pictures found in an RTF document
- **`PdfToMarkdownConverter`**: Produces Markdown from PDF documents. It looks in the page text for headings, paragraphs, lists, tables, code and links and expresses them in Markdown syntax
- **`PdfToMarkdownImageMode`**: Selects how Markdown represents the images found in a PDF document
- **`TaggedPdfToMarkdownConverter`**: Produces Markdown from tagged PDF documents and expresses the code, quotes, links, tables, lists, paragraphs and headings of the document in Markdown syntax
- **`TaggedPdfToMarkdownImageMode`**: Selects how Markdown represents the figure images found in a tagged PDF document

This skill covers 12 types that have 171 public members. `references/api.md` lists every member together with
its shipped summary. When a member name is absent from that file, do not invent it.

## Which converter to use

| Input | Converter class | Component, package | Methods to call |
|---|---|---|---|
| HTML string or web page | `HtmlToMarkdownConverter` | HTML to PDF Converter component, `Winnovative.Pdf.Next.HtmlToPdf.<Platform>` | `ConvertUrl(url)`, `ConvertHtml(html, baseUrl)`, `ConvertUrlToFile`, `ConvertHtmlToFile` |
| Word document, DOCX | `WordToMarkdownConverter` | Word to PDF component, `Winnovative.Pdf.Next.WordToPdf.<Platform>` | `ConvertToMarkdown(file or bytes)`, `ConvertToMarkdownFile(file or bytes, markdownFile)` |
| Excel workbook, XLSX | `ExcelToMarkdownConverter` | Excel to PDF component, `Winnovative.Pdf.Next.ExcelToPdf.<Platform>` | `ConvertToMarkdown(file or bytes)`, `ConvertToMarkdownFile(file or bytes, markdownFile)` |
| RTF document | `RtfToMarkdownConverter` | RTF to PDF component, `Winnovative.Pdf.Next.RtfToPdf.<Platform>` | `ConvertToMarkdown(bytes)`, `ConvertFileToMarkdown`, `ConvertStreamToMarkdown`, `ConvertStringToMarkdown`; a `...File` variant exists for each one |
| Any PDF, with or without tags | `PdfToMarkdownConverter` | PDF Processor component, `Winnovative.Pdf.Next.PdfProcessor.<Platform>` | `ConvertToMarkdown(bytes, stream or file)`; a start page or a page range can be added |
| PDF with tags, for example PDF/UA | `TaggedPdfToMarkdownConverter` | Core component, `Winnovative.Pdf.Next.Core.<Platform>` | `ConvertToMarkdown(bytes, stream or file)`; a start page or a page range can be added |

All six converters ship in each full platform package: `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux`,
`Winnovative.Pdf.Next.MacOS` and their ARM64 variants. For each conversion method there is an asynchronous counterpart whose
name ends in `Async` and which accepts a `CancellationToken`. An instance of `HtmlToMarkdownConverter` or
`PdfToMarkdownConverter` can run one conversion only, and an exception is thrown if you start another one on it. To stay
safe with all six classes, build a fresh converter object every time you convert.

- **HTML**: as it happens when converting to PDF, the converter first loads the page together with its JavaScript and CSS. It
  runs on the same runtime and accepts the same loading options: `HtmlViewerWidth`, `ConversionDelay`, `WaitForSelector`,
  `TriggeringMode`, `HttpRequestHeaders`, `HttpRequestCookies`, `AuthenticationOptions`, `ProxyOptions`. To convert just one
  region of the page set `ConvertedElementsSelector`; to drop elements set `ExcludedElementsSelector`. Link addresses are
  written when `IncludeLinks` is `true`, which is its default.
- **Word and RTF**: the output contains the pictures, notes, links, tables, lists and headings of the document. A Word
  document protected by a password is opened by setting `OpenPassword`.
- **Excel**: every worksheet gets a heading that carries its name, followed by Markdown tables built from its cells. The
  values appear the way Excel shows them. The available options are `ConvertOnlyFirstWorksheet`, `DisplayWorksheetTitle`,
  `RecalculateFormulas` and `OpenPassword`.
- **PDF**: no tags are needed in the document, because `PdfToMarkdownConverter` works out the headings, lists, tables, code
  and links by reading the page text and the lines drawn on the pages. The default value of `DetectTables`, `IncludeLinks`
  and `RemoveHeadersAndFooters` is `true`. The remaining options are `MaxPageCount`, `UserPassword`, `OwnerPassword` and
  `RunTimeoutSec`, whose default is 60 seconds. The first page has the number 1.
- **Tagged PDF**: the structure written by `TaggedPdfToMarkdownConverter` is precisely the one that the document tags
  define. Read `DocumentStructureUsed` once the conversion is done to learn whether the tags were used. When a document has
  no tags, the output is only text paragraphs. Convert such a document with `PdfToMarkdownConverter` instead, or add the
  tags beforehand with `PdfTagger` (see `winnovative-pdf-next-pdf-tagging`).

## How images are written

An `ImageMode` property exists on every converter, and its type is an enumeration specific to that converter.

| Class | Enumeration type | Default value | Remaining values |
|---|---|---|---|
| `HtmlToMarkdownConverter` | `MarkdownImageMode` | `Link`: URL plus alternative text | `None`, `KeepSource`, `Embed` |
| `WordToMarkdownConverter` | `WordToMarkdownImageMode` | `None`: just the alternative text | `Embed`, `File` |
| `ExcelToMarkdownConverter` | `ExcelToMarkdownImageMode` | `None`: just the alternative text | `Embed`, `File` |
| `RtfToMarkdownConverter` | `RtfToMarkdownImageMode` | `None`: no pictures in the output | `Embed`, `File` |
| `PdfToMarkdownConverter` | `PdfToMarkdownImageMode` | `None`: the images are omitted | `Embed`, `File` |
| `TaggedPdfToMarkdownConverter` | `TaggedPdfToMarkdownImageMode` | `None`: just the alternative text of the figures | `Embed`, `File` |

With `Embed` the image data goes into the Markdown text itself, so the text needs no other files. With `File` the images are
stored in the folder named by `ImagesFolder`. Each file name begins with `ImageFileName`, which is `image` unless changed, and
ends with a number. The links in the Markdown point to the folder name, or to the path set in `ImagesLinkPath` when one is given.

The license of a converter is the license of the component it belongs to (see `winnovative-licensing`). A license key for PDF Toolkit PRO or Toolkit Total is needed by `PdfToMarkdownConverter`.

## HTML to Markdown conversion

HTML pages and HTML strings can be turned into Markdown text with Winnovative PDF Next for .NET. Markdown syntax is used for the images, links, code blocks, tables, lists, paragraphs and headings of the HTML document, so the content becomes simple to index, to store and to give to AI tools.

### Using the HtmlToMarkdownConverter Class for HTML to Markdown

```csharp
// Create a HTML to Markdown converter object with default settings
HtmlToMarkdownConverter htmlToMarkdownConverter = new HtmlToMarkdownConverter();

// Convert the web page to a Markdown string
string markdown = htmlToMarkdownConverter.ConvertUrl("https://www.example.com");
```

```csharp
// Create a HTML to Markdown converter object with default settings
HtmlToMarkdownConverter htmlToMarkdownConverter = new HtmlToMarkdownConverter();

// Convert the HTML string to a Markdown string
// The base URL is used to resolve the relative URLs found in the HTML string
string markdown = htmlToMarkdownConverter.ConvertHtml("<h1>Title</h1><p>The first paragraph</p>", "https://www.example.com/");
```

```csharp
HtmlToMarkdownConverter htmlToMarkdownConverter = new HtmlToMarkdownConverter();

// Convert the web page and write the Markdown text to a file
htmlToMarkdownConverter.ConvertUrlToFile("https://www.example.com", "page.md");
```

### Options for the Markdown Output

```csharp
// Write the text of the links without their addresses
htmlToMarkdownConverter.IncludeLinks = false;

// Embed the images in the Markdown text
htmlToMarkdownConverter.ImageMode = MarkdownImageMode.Embed;
```

`references/examples.md` holds the 8 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-to-markdown.htm

## Word DOCX to Markdown conversion

Word DOCX documents are turned into Markdown text by the Word to Markdown Converter. The output includes the pictures, formulas, notes, links, tables, lists and headings of each document.

### From a Word Document to Markdown

```csharp
// Create a Word to Markdown converter instance
WordToMarkdownConverter wordToMarkdownConverter = new WordToMarkdownConverter();

// Convert the Word file to a Markdown string
string markdown = wordToMarkdownConverter.ConvertToMarkdown("document.docx");
```

```csharp
WordToMarkdownConverter wordToMarkdownConverter = new WordToMarkdownConverter();

// Convert the Word document and write the Markdown text to a file encoded as UTF-8
wordToMarkdownConverter.ConvertToMarkdownFile(wordBytes, "document.md");
```

### Document Pictures

```csharp
wordToMarkdownConverter.ImageMode = WordToMarkdownImageMode.Embed;
```

```csharp
wordToMarkdownConverter.ImageMode = WordToMarkdownImageMode.File;

// The folder where the image files are saved
wordToMarkdownConverter.ImagesFolder = "output/document_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
wordToMarkdownConverter.ImagesLinkPath = "document_images";
wordToMarkdownConverter.ImageFileName = "picture";
```

`references/examples.md` holds the 7 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-word-docx-to-markdown.htm

## Excel XLSX to Markdown conversion

Excel XLSX workbooks are turned into Markdown text by the Excel to Markdown Converter. Every worksheet has its cells placed in Markdown tables, and each value looks the way Excel displays it.

### From an Excel Workbook to Markdown

```csharp
// Create an Excel to Markdown converter instance
ExcelToMarkdownConverter excelToMarkdownConverter = new ExcelToMarkdownConverter();

// Convert the Excel file to a Markdown string
string markdown = excelToMarkdownConverter.ConvertToMarkdown("workbook.xlsx");
```

```csharp
ExcelToMarkdownConverter excelToMarkdownConverter = new ExcelToMarkdownConverter();

// Convert the Excel workbook and write the Markdown text to a file encoded as UTF-8
excelToMarkdownConverter.ConvertToMarkdownFile(excelBytes, "workbook.md");
```

### Worksheet Pictures

```csharp
excelToMarkdownConverter.ImageMode = ExcelToMarkdownImageMode.Embed;
```

```csharp
excelToMarkdownConverter.ImageMode = ExcelToMarkdownImageMode.File;

// The folder where the image files are saved
excelToMarkdownConverter.ImagesFolder = "output/workbook_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
excelToMarkdownConverter.ImagesLinkPath = "workbook_images";
excelToMarkdownConverter.ImageFileName = "picture";
```

`references/examples.md` holds the 9 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-excel-xlsx-to-markdown.htm

## RTF to Markdown conversion

RTF documents are turned into Markdown text by the RTF to Markdown Converter. The output includes the pictures, notes, links, tables, lists and headings of each document.

### From an RTF Document to Markdown

```csharp
// Create an RTF to Markdown converter instance
RtfToMarkdownConverter rtfToMarkdownConverter = new RtfToMarkdownConverter();

// Convert the RTF file to a Markdown string
string markdown = rtfToMarkdownConverter.ConvertFileToMarkdown("document.rtf");
```

```csharp
RtfToMarkdownConverter rtfToMarkdownConverter = new RtfToMarkdownConverter();

// Convert the RTF document and write the Markdown text to a file encoded as UTF-8
rtfToMarkdownConverter.ConvertToMarkdownFile(rtfBytes, "document.md");
```

```csharp
// Convert the RTF document read from a stream
string markdownFromStream = rtfToMarkdownConverter.ConvertStreamToMarkdown(rtfStream);

// Convert the RTF content given as a string
string markdownFromString = rtfToMarkdownConverter.ConvertStringToMarkdown(rtfContent);
```

### Document Pictures

```csharp
rtfToMarkdownConverter.ImageMode = RtfToMarkdownImageMode.Embed;
```

`references/examples.md` holds the 7 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-rtf-to-markdown.htm

## PDF to Markdown conversion

PDF documents are turned into Markdown text by the PDF to Markdown Converter component. A PDF document needs no tags for this: the component derives the headings, lists, tables, code and links from the page text and from the lines drawn on the pages.

### Creating the PDF to Markdown Converter

```csharp
// Create a new PDF to Markdown converter instance
PdfToMarkdownConverter pdfToMarkdownConverter = new PdfToMarkdownConverter();
```

### Options for the Markdown Output

```csharp
// Write the tables as plain text
pdfToMarkdownConverter.DetectTables = false;

// Write the text of the links without their addresses
pdfToMarkdownConverter.IncludeLinks = false;

// Keep the page headers and footers in the Markdown text
pdfToMarkdownConverter.RemoveHeadersAndFooters = false;
```

### Image Handling

```csharp
pdfToMarkdownConverter.ImageMode = PdfToMarkdownImageMode.Embed;
```

```csharp
pdfToMarkdownConverter.ImageMode = PdfToMarkdownImageMode.File;

// The folder where the PNG files are saved
pdfToMarkdownConverter.ImagesFolder = "output/report_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
pdfToMarkdownConverter.ImagesLinkPath = "report_images";
pdfToMarkdownConverter.ImageFileName = "figure";
```

`references/examples.md` holds the 10 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-pdf-to-markdown.htm

## Tagged PDF to Markdown conversion

Tagged PDF documents are turned into Markdown text by the Tagged PDF to Markdown Converter. In a tagged PDF document, a PDF/UA document for example, the headings, paragraphs, lists, tables and links are marked. The converter reads these marks, so the Markdown structure it writes is exactly the one the document author defined.

### From a Tagged PDF to Markdown

```csharp
// Create a tagged PDF to Markdown converter instance
TaggedPdfToMarkdownConverter taggedPdfToMarkdownConverter = new TaggedPdfToMarkdownConverter();

// Convert the PDF file to a Markdown string
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf");
```

```csharp
TaggedPdfToMarkdownConverter taggedPdfToMarkdownConverter = new TaggedPdfToMarkdownConverter();

string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown(pdfBytes);

// Write the Markdown text to a file encoded as UTF-8
File.WriteAllText("document.md", markdown);
```

### Selecting the Pages

```csharp
// Convert the pages from 2 to 5
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 2, 5);

// Convert from the page 3 to the end of the document
string markdownFromPage = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 3);
```

```csharp
taggedPdfToMarkdownConverter.MaxPageCount = 10;
```

`references/examples.md` holds the 10 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-tagged-pdf-to-markdown.htm

## Rules valid for all the samples in this skill

- Each conversion gets its own new converter, because an `HtmlToMarkdownConverter` or `PdfToMarkdownConverter` instance
  throws when it is called a second time.
- Assign the static field `Licensing.LicenseKey` a single time in the process, ahead of the first conversion.
- For each conversion method there is an asynchronous counterpart with the `Async` suffix, and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available as code that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
