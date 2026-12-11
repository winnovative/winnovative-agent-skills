---
name: winnovative-pdf-next-pdf-standards
description: "Generate PDF documents that comply with standards using Winnovative PDF Next: every PdfStandard value, among them PDF/UA-1, PDF/UA-2, Well-Tagged PDF (WTPDF 1.0), PDF/A-2, PDF/A-3, PDF/A-4 and the combined profiles, how the HTML supplies the document structure, and tagging of single elements through structure roles, alternate text, actual text, language and role maps."
---

# PDF/UA and PDF/A compliance with Winnovative PDF Next

Set the `PdfDocumentOptions.PdfStandard` property, and Winnovative HTML to PDF Converter automatically produces PDF documents that comply with standards for accessibility and for archival. You reach the `PdfDocumentOptions` object through the `HtmlToPdfConverter.PdfDocumentOptions` property.

Everything is in the `Winnovative.Pdf.Next` namespace. Add the NuGet package that matches the target platform, one package only; examples are `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` and `Winnovative.Pdf.Next.MacOS`.

## Types this skill covers

- **`PdfStandard`**: Selects which level of PDF standards compliance the generated PDF document has
- **`PdfAccessibilityProperties`**: Metadata for accessibility; it controls the way an element enters the structure tree in a tagged PDF
- **`PdfStructureType`**: Names the role in the PDF logical structure that a content element receives in a tagged document

Together the 3 types expose 49 public members. For the full list of members and their shipped summaries read `references/api.md`, and never guess a member name that the list does not contain.

## From HTML to PDF/UA and PDF/A

The only change to the code is that the converter gets a standard before it converts. If `PdfDocumentInfo.Title` has no value, the `title` element of the HTML provides the title of the document. The document language written to the PDF is the value of `PdfDocumentInfo.Language`.

```csharp
var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfStandard = PdfStandard.PdfUa2;   // PdfUa1, PdfA2b, PdfUa1PdfA2b, PdfUa2PdfA4, ...
converter.PdfDocumentInfo.Language = "en-US";
byte[] pdf = converter.ConvertUrl(url);
```

The default value is `PdfStandard.None`. It gives a plain PDF that has no structure tree. When you select a tagged standard, the HTML is the source of the document structure. Headings, paragraphs, lists, links, tables and their header cells, and the alternate text on images are all transferred to the PDF, and so are the language and the title of the document. For an accessible document that is complete, put this structure in the HTML: `th` cells, `alt` attributes and a `lang` attribute.

Documents made with `PdfStandard.Wtpdf1`, `Wtpdf1PdfA4` or `Wtpdf1PdfA4f` are Well-Tagged PDF 1.0. They are identified as PDF/UA-2 too, and they are written as PDF 2.0. An embedded file, one or more, is mandatory for `PdfA4f`, `PdfUa2PdfA4f` and `Wtpdf1PdfA4f`. Factur-X and ZUGFeRD electronic invoices are documents of the PDF/A-3 kind, covered by the `winnovative-pdf-next-electronic-invoices` skill.

Text that runs from right to left, for example Arabic, Hebrew or Persian, can be stored in reading order when a document is generated with a PDF standard. `PdfDocumentOptions.ReorderRightToLeftText` turns this on. With it, a document in which most of the text is of that kind is additionally marked as read from right to left. The default is `false` and normally there is no need to change it. Enable it if text copied out of such a document in a PDF viewer has to be in reading order.

The `PdfDocumentOptions` of the converters for Word, Excel, RTF and Markdown accept these `PdfStandard` values as well (`winnovative-pdf-next-document-converters`). To tag an existing PDF document that has no tags and save it as PDF/UA-1 or PDF/UA-2, use `PdfTagger` (`winnovative-pdf-next-pdf-tagging`). To convert a tagged PDF document to Markdown on the basis of its structure, use `TaggedPdfToMarkdownConverter` (`winnovative-pdf-next-to-markdown`).

## Create PDF/UA and PDF/A Compliant Documents

`references/examples.md` holds all 1 samples of the topic, complete.

Read the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdfua-and-pdfa-documents.htm

## Create PDF/UA and PDF/A Documents

When `PdfDocument` builds a PDF from scratch, the document can aim at a standard for accessibility (PDF/UA) or for archival (PDF/A). All it takes is a value for the `PdfDocumentCreateSettings.PdfStandard` property of the `PdfDocumentCreateSettings` object that the constructor receives. The document the library then writes conforms to the standard you selected.

### Configure Standard, Language and Page Setup

```csharp
PdfDocumentCreateSettings settings = new PdfDocumentCreateSettings
{
    PageSize = PdfPageSize.A4,
    PageOrientation = PdfPageOrientation.Portrait,
    Margins = new PdfMargins(36, 36, 36, 36),
    PdfStandard = PdfStandard.PdfUa2PdfA4,
    Language = "en-US"
};
using PdfDocument pdfDocument = new PdfDocument(settings);
pdfDocument.PdfDocumentInfo.Title = "Accessibility and Archival Demo";
pdfDocument.PdfViewerPreferences.DisplayDocTitle = true;
```

`references/examples.md` holds all 2 samples of the topic, complete.

Read the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-standards.htm

## Rules shared by all the samples

- Never reuse a converter instance: it is good for a single conversion, and a second call on it throws. Create a fresh converter each time you convert.
- Assign the static field `Licensing.LicenseKey` once in each process, ahead of every conversion.
- An asynchronous variant exists for every conversion method. It has `Async` at the end of its name and takes a `CancellationToken`.

## Code ready to compile

The samples above, in versions that compile: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
