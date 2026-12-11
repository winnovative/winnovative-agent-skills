---
name: winnovative-pdf-next-pdf-processor
description: "Read content out of existing PDF documents using the PDF Processor of Winnovative PDF Next: conversion of PDF to text under several layout options, search for text that returns page positions, rendering of PDF pages as PNG images, extraction of embedded images, passwords, limits on pages and timeouts for a run."
---

# Text extraction, text search and page images in Winnovative PDF Next

Use the PDF to Text Converter component to get the text out of PDF documents. For a Windows x64 target it ships in the Winnovative.Pdf.Next.PdfProcessor.Windows NuGet package, and for a Linux x64 target in the Winnovative.Pdf.Next.PdfProcessor.Linux package. The Winnovative.Pdf.Next.Windows metapackage references the Windows x64 package, and the Winnovative.Pdf.Next.Linux metapackage references the one for Linux x64.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

Conversion of PDF documents to Markdown, keeping headings, lists, tables, links and images, is another PDF Processor
feature. The `winnovative-pdf-next-to-markdown` skill describes it under `PdfToMarkdownConverter`.

## Types in this skill

- **`PdfToTextConverter`**: Offers the conversion from PDF to text
- **`PdfToTextLayout`**: How the resulting text is laid out
- **`PdfToTextConversionInfo`**: Carries details on the outcome of a PDF to Text conversion. The object is filled once the conversion has finished, and you get it via the Convers...
- **`FindTextLocation`**: Describes where a text sits on a PDF page
- **`PdfToImageConverter`**: Wraps the conversion from PDF to image and lets you turn PDF pages into PNG images
- **`PdfPageImage`**: Describes one PDF page as an image
- **`PdfPageImageColorSpace`**: Selects the color space used by the image of a PDF page
- **`PdfToImageConversionInfo`**: Carries details on the outcome of a PDF to Image conversion. The object is filled once the conversion has finished, and you get it via the Conver...
- **`PdfImagesExtractor`**: Wraps the PDF Images Extractor feature, with which you pull the images out of a PDF document
- **`ExtractedImage`**: Wraps one image taken out of a PDF page
- **`PdfImagesExtractionInfo`**: Carries details on the outcome of an image extraction from a PDF. The object is filled once the conversion has finished, and you get it via the Ext...
- **`PdfProcessorImageType`**: The image formats that PDF processor operations can use
- **`PdfProcessorGlobalSettings`**: Holds settings that apply globally and set how the library behaves inside application
- **`PdfProcessorInstallation`**: Gives details on the global installation of the PDF processor

In total: 14 types, 161 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## PDF to text conversion

### Instantiate the PDF to Text Converter

```csharp
// Create a new PDF to Text converter instance
PdfToTextConverter pdfToTextConverter = new PdfToTextConverter();
```

### PDFs protected by a password

```csharp
pdfToTextConverter.UserPassword = userPasswordString;
pdfToTextConverter.OwnerPassword = ownerPasswordString;
```

```csharp
string extractedText = pdfToTextConverter.ConvertToText(inputPdfStream);
string extractedText = pdfToTextConverter.ConvertToText(inputPdfFile);
```

```csharp
string extractedText = pdfToTextConverter.ConvertToText(inputPdfStream, startPageNumber);
string extractedText = pdfToTextConverter.ConvertToText(inputPdfFile, startPageNumber);
```

`references/examples.md` holds in full the 20 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-pdf-to-text.htm

## Text search in PDF

With the PDF to Text Converter component you can also look for a text inside PDF documents and obtain, for every occurrence, its location and its bounding rectangle. For a Windows x64 target the component ships in the NuGet package Winnovative.Pdf.Next.PdfProcessor.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Windows), and for a Linux x64 target in the package Winnovative.Pdf.Next.PdfProcessor.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Linux). The metapackage Winnovative.Pdf.Next.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.Windows) references the Windows x64 package, and the metapackage Winnovative.Pdf.Next.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.Linux) references the one for Linux x64.

### Instantiate the PDF to Text Converter

```csharp
// Create a new PDF to Text converter instance
PdfToTextConverter pdfToTextConverter = new PdfToTextConverter();
```

### PDFs protected by a password

```csharp
pdfToTextConverter.UserPassword = userPasswordString;
pdfToTextConverter.OwnerPassword = ownerPasswordString;
```

### Locate a text in a PDF

```csharp
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfStream, textToFindString, caseSensitive, wholeWord);
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfFile, textToFindString, caseSensitive, wholeWord);
```

```csharp
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfStream, textToFindString, startPageNumber, caseSensitive, wholeWord);
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfFile, textToFindString, startPageNumber, caseSensitive, wholeWord);
```

`references/examples.md` holds in full the 18 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/search-for-text-in-pdf.htm

## PDF pages to images

Turning PDF pages into PNG images is the job of the PDF to Image Converter component. On Windows x64 you get it with the NuGet package Winnovative.Pdf.Next.PdfProcessor.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Windows), on Linux x64 with the package Winnovative.Pdf.Next.PdfProcessor.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Linux). A reference to the Windows x64 package exists in the metapackage Winnovative.Pdf.Next.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.Windows), and a reference to the Linux x64 package in the metapackage Winnovative.Pdf.Next.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.Linux).

### Instantiate the PDF to Image Converter

```csharp
// Create a new PDF to Image converter instance
PdfToImageConverter pdfToImageConverter = new PdfToImageConverter();
```

### PDFs protected by a password

```csharp
pdfToImageConverter.UserPassword = userPasswordString;
pdfToImageConverter.OwnerPassword = ownerPasswordString;
```

```csharp
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfStream);
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfFile);
```

```csharp
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfStream, startPageNumber);
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfFile, startPageNumber);
```

`references/examples.md` holds in full the 27 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-pdf-pages-to-images.htm

## Image extraction from PDF

The library has a PDF Images Extractor component that takes the images out of PDF documents and returns them in PNG format. Applications for Windows x64 find it in the NuGet package Winnovative.Pdf.Next.PdfProcessor.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Windows), applications for Linux x64 in the package Winnovative.Pdf.Next.PdfProcessor.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.PdfProcessor.Linux). Both are pulled in by a metapackage: Winnovative.Pdf.Next.Windows (https://www.nuget.org/packages/Winnovative.Pdf.Next.Windows) references the Windows x64 package, and Winnovative.Pdf.Next.Linux (https://www.nuget.org/packages/Winnovative.Pdf.Next.Linux) references the Linux x64 package.

### Instantiate the PDF Images Extractor

```csharp
 // Create the PDF Images Extractor instance with default options
PdfImagesExtractor pdfImagesExtractor = new PdfImagesExtractor();
```

### PDFs protected by a password

```csharp
pdfImagesExtractor.UserPassword = userPasswordString;
pdfImagesExtractor.OwnerPassword = ownerPasswordString;
```

```csharp
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfStream);
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfFile);
```

```csharp
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfStream, startPageNumber);
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfFile, startPageNumber);
```

`references/examples.md` holds in full the 24 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/extract-images-from-pdf.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
