---
name: winnovative-pdf-next-html-to-pdf
description: "Turn URLs and HTML strings into PDF in .NET with the HtmlToPdfConverter of Winnovative PDF Next: its conversion methods with the async forms, the options of the converter, a conversion delay or manual triggering, SVG, conversion of the current ASP.NET page, the conversion information and errors reported as PdfException. By default a converter prints on an A4 page and lays the HTML out as a 1024 pixel browser window would; for the page layout see winnovative-pdf-next-page-setup. This is the starting point for every C# HTML to PDF task."
---

# HTML to PDF with Winnovative PDF Next

Web pages and HTML strings become PDF documents through the HTML to PDF Converter. A Chromium engine included in the NuGet package does the rendering. For that reason HTML5, CSS3, JavaScript, web fonts and SVG look the way they do in the Chrome browser, and the server does not need an installed browser. Through the `HtmlToImageConverter` class, this component also converts HTML to images.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`HtmlToPdfConverter`**: The central class of the HTML to PDF Converter. It has the methods needed for making a PDF document out of the web page found at a given URL or ...
- **`PdfDocumentOptions`**: Groups the options with which you control how the PDF document is rendered. In the HtmlToPdfConverter class there is a reference to an object of th...
- **`PdfPadding`**: The padding of a PDF element.
- **`TriggeringMode`**: An enumeration of the modes in which the conversion of a HTML document can be triggered
- **`HtmlToPdfConversionInfo`**: Carries details on the outcome of an HTML to PDF conversion. The object is filled once the conversion has finished, and you get it from the Convers...
- **`PdfDocumentCreateSettings`**: The configuration settings used when a PDF document is created
- **`PdfException`**

In total: 7 types, 129 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

The library reports its errors as `PdfException`. The exception message names the operation that failed, and it also names
the fault when the input or the environment caused it. Once a conversion is done, read `ConversionInfo` for the count of pages
produced from the HTML, the pages inserted ahead of it and behind it, the total page count and the zoom that was drawn.

## Overview of the HTML to PDF Converter

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-pdf-converter-overview.htm

## Options of the HTML to PDF Converter

Various options of the Winnovative HTML to PDF Converter let you control the internal HTML viewer and the properties of the PDF document. Below, the most important of them are listed in groups, by category.

`references/examples.md` holds in full the 2 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-pdf-converter-options.htm

## Save the current HTML page as PDF

The HTML page that is currently displayed can be saved as PDF with the Winnovative HTML to PDF Converter. The PDF page also captures every value that was filled in the HTML form.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-current-html-page-to-pdf.htm

## Choose how the conversion is triggered

A conversion from HTML to PDF has two main stages. The internal HTML viewer loads the HTML document during the first stage. The second stage begins once loading has finished, and it renders the HTML content into a PDF document or an image. Not every HTML document has a clear moment at which loading is finished. A page can, for example, run scripts that keep updating the HTML document. With a triggering mode the converter decides when to treat the page as loaded and when the actual rendering to PDF may begin. Set the mode through the `HtmlToPdfConverter.TriggeringMode` property. Two triggering modes are possible:

```csharp
// Create the PDF converter
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();
// Set the triggering mode
htmlToPdfConverter.TriggeringMode = TriggeringMode.Auto;
```

```csharp
// Create the PDF converter
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();
// Set the triggering mode
htmlToPdfConverter.TriggeringMode = TriggeringMode.Auto;
```

```csharp
// Create the PDF converter
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();
// Set the triggering mode
htmlToPdfConverter.TriggeringMode = TriggeringMode.Manual;
```

`references/examples.md` holds in full the 6 samples of the topic.

A dynamic page can also be awaited with `WaitForSelector`. The conversion begins as soon as an element that matches the CSS
selector exists in the HTML document. If such an element never appears, the conversion stops with a navigation timeout error.
`HtmlToImageConverter` and `HtmlToMarkdownConverter` offer this property too.

```csharp
htmlToPdfConverter.WaitForSelector = "#content-loaded";
```

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-conversion-triggering-mode.htm

## HTML with SVG converted to PDF

SVG vector graphics are fully supported by the Winnovative HTML to PDF Converter. You can either put the SVG code straight into the HTML page or reference it from an external file.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-with-svg-to-pdf.htm

## Read the information of an HTML to PDF conversion

When a conversion has finished, read the `HtmlToPdfConverter.ConversionInfo` property of `HtmlToPdfConverter`. It returns a `HtmlToPdfConversionInfo` object. The object tells how many pages the HTML content produced, how many pages came from the table of contents and from the external PDF documents inserted ahead of the HTML content and behind it, how many pages the generated document has in total, and at which zoom the HTML content was drawn.

### The conversion information

```csharp
byte[] outPdfBuffer = htmlToPdfConverter.ConvertUrl(url);

HtmlToPdfConversionInfo conversionInfo = htmlToPdfConverter.ConversionInfo;
Console.WriteLine("Pages from HTML: {0}", conversionInfo.PagesFromHtml);
Console.WriteLine("Pages inserted before: {0}, after: {1}", conversionInfo.TotalPagesInsertedBefore, conversionInfo.ExternalPagesInsertedAfter);
Console.WriteLine("Total pages: {0}, zoom: {1}%", conversionInfo.TotalPages, conversionInfo.PrintZoom);
```

`references/examples.md` holds in full the 2 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/retrieve-html-to-pdf-conversion-information.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
