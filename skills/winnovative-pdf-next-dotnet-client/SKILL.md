---
name: winnovative-pdf-next-dotnet-client
description: "Work with the Winnovative PDF Next Client for .NET in places where the Winnovative PDF Next library cannot be used, for example Alpine Linux containers: how to choose between library and client, the Winnovative.Pdf.Next.Client package, connecting to the Self-hosted Service, porting code in either direction between library and client, members that exist only in the library, and error handling."
---

# The .NET client of Winnovative PDF Next

On Windows, Linux or macOS a .NET application adds a reference to the Winnovative PDF Next library, and the engine then works within the application itself. Some .NET applications run in places where that library cannot be used. A container built on Alpine Linux is an example, because Alpine does not build on glibc. For those applications there is a separate package, the Winnovative PDF Next Client for .NET, and its API is identical. Every operation is forwarded by the client to a Winnovative PDF Next Self-hosted Service, which the user hosts in a Docker container or on a different machine. The `winnovative-pdf-next-self-hosted-service` skill covers the service.

## Choosing between the library and the client
| | Winnovative PDF Next library | Winnovative PDF Next Client |
|---|---|---|
| Location of the engine | Within the application itself | The user hosts a Winnovative PDF Next Self-hosted Service, on the same machine or a different one, and the engine is in it |
| Supported platforms | x64 and ARM64 for both Windows and Linux, plus Apple Silicon for macOS | Any platform able to execute code built for .NET Standard 2.0 |
| Package on NuGet | `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux`, `Winnovative.Pdf.Next.MacOS`, or a package that holds one component only | `Winnovative.Pdf.Next.Client` |
| Namespace of the classes | `Winnovative.Pdf.Next` | `Winnovative.Pdf.Next.Client` |
| Where the license key goes | Into the application code | Into the service |

The library is the choice for most applications. Class names are identical in both packages, so one project can reference only one of them: the library or the client.

## Install the package
```bash
dotnet add package Winnovative.Pdf.Next.Client
```

Its target is .NET Standard 2.0. All of its classes live in the `Winnovative.Pdf.Next.Client` namespace.

## Connect to the service
At application startup, tell the client where the service is. Do it a single time: each converter and each document created later picks up that address. If the service was started on the machine of the application, it listens at `http://127.0.0.1:8460`. A service that was started with API keys also needs a key, passed along with the address. Take the key from the environment and keep it out of the source code. The samples below assume a variable named `address` that contains the service address.

```csharp
using Winnovative.Pdf.Next.Client;
```

```csharp
// once, when the application starts; the API key only when the service has one
string? apiKey = Environment.GetEnvironmentVariable("WINNOVATIVE_API_KEY");
ServiceConnection.Default = new ServiceConnection(address, apiKey);
```

From here on, what you write is identical to library code.

## HTML to PDF
To turn a web page or a string of HTML into a PDF, use the `HtmlToPdfConverter` class. Set the document options before you convert; they include the page size, the orientation, the header and the footer.

```csharp
var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
converter.PdfDocumentOptions.PdfHtmlFooter.Html = "Page {page_number} of {total_pages}";

// a web page, by URL
converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
byte[] pdf = converter.ConvertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

## Password protection for a PDF
A converter has security options, and through them you choose the password a reader must enter to open the PDF document that the converter produces. Page margins belong to the document options.

```csharp
var protectedConverter = new HtmlToPdfConverter();
protectedConverter.PdfDocumentOptions.TopMargin = 20;
protectedConverter.PdfSecurityOptions.UserPassword = "user";
protectedConverter.ConvertHtmlToFile("<h1>Confidential</h1>", null, "protected.pdf");
```

## Word, Excel, RTF and Markdown to PDF
Each of these formats has its own class: `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` and `MarkdownToPdfConverter`. The input is either a file or what the file contains.

```csharp
// a Word document; ExcelToPdfConverter is used the same way
new WordToPdfConverter().ConvertToPdfFile("contract.docx", "contract.pdf");

// a Markdown string; the second argument is the base URL of its images
byte[] notes = new MarkdownToPdfConverter().ConvertStringToPdf("# Notes\n\nCreated from **Markdown**.", null);
```

## HTML to Markdown and HTML to an image
For Markdown output from a web page or from a string of HTML there is `HtmlToMarkdownConverter`. For an image in PNG, JPEG or WebP format from the same input there is `HtmlToImageConverter`. Converters to Markdown also exist for Word, Excel, RTF and PDF documents.

```csharp
string pageMarkdown = new HtmlToMarkdownConverter().ConvertUrl("https://www.winnovative-software.com");
```

```csharp
new HtmlToImageConverter().ConvertUrlToFile("https://www.winnovative-software.com", ImageType.Png, "page.png");
```

## Build a PDF document or change an existing one
With `PdfDocument` you build a new document out of text, images, shapes and HTML. With `PdfEditor` you place those same kinds of element on pages of a PDF document that already exists.

```csharp
PdfFont font = PdfFontManager.CreateStandardFont(PdfStandardFont.Helvetica, 14);
using (var document = new PdfDocument())
{
    document.AddText(new PdfTextElement("Created from the .NET client", font));
    document.SaveToFile("created.pdf");
}
```

```csharp
using (var editor = new PdfEditor("page.pdf"))
{
    int pageCount = editor.PageCount;
    editor.AddText(1, new PdfTextElement("Reviewed", font));
    editor.SaveToFile("page-reviewed.pdf");
}
```

## Merging and splitting PDF documents
`PdfMerge` joins several PDF documents, or ranges of their pages, into a single document. `PdfSplit` does the opposite and divides a document.

```csharp
using (var merge = new PdfMerge())
{
    merge.AddPdf("page.pdf");
    merge.AddPdf("contract.pdf");
    merge.SaveToFile("merged.pdf");
}
```

```csharp
byte[] merged = File.ReadAllBytes("merged.pdf");
var parts = new PdfSplit(merged).SplitByPageCount(2);
```

## Text and Markdown out of a PDF
Two classes return the text found in a PDF document: `PdfToTextConverter` and `PdfToMarkdownConverter`.

```csharp
string text = new PdfToTextConverter().ConvertToText(merged);
string markdown = new PdfToMarkdownConverter().ConvertToMarkdown(merged);
```

## PDF pages to images
Use `PdfToImageConverter` when each page of a PDF document has to become an image.

```csharp
// one image file for each page, named with the prefix and the page number; the folder must exist
Directory.CreateDirectory("images");
new PdfToImageConverter().ConvertToImageFiles(pdf, "images", "page");
```

## Redaction of text in a PDF
`PdfRedactor` deletes a given text from a PDF document. After the save, the document does not contain the redacted text any more. The return value of the redaction method tells how many occurrences were found.

```csharp
using (var redactor = new PdfRedactor(pdf))
{
    int found = redactor.RedactText("Hello World");
    redactor.SaveToFile("redacted.pdf");
}
```

## Accessibility tags for a PDF
PDF/UA requires a document structure. `PdfTagger` takes a PDF document that already exists and adds that structure to it.

```csharp
using (var tagger = new PdfTagger("created.pdf"))
{
    tagger.Language = "en-US";
    tagger.AutoTag();
    tagger.SaveToFile("created-tagged.pdf");
}
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```csharp
var optimizer = new PdfOptimizer();
optimizer.OptimizeToFile("merged.pdf", "merged-small.pdf");
long saved = optimizer.Result.OriginalSize - optimizer.Result.OptimizedSize;
```

```csharp
var archiver = new PdfStandardConverter { PdfStandard = PdfStandard.PdfA2b };
archiver.ConvertToFile("created.pdf", "created-archive.pdf");
var issues = archiver.Result.RemainingIssues;
```

## Calling asynchronously
Both kinds of method from the library are present in the client: synchronous and asynchronous. An asynchronous method is named with the `Async` suffix, and what it returns is a `Task`.

```csharp
// two conversions at the same time
Task<byte[]> first = new HtmlToPdfConverter().ConvertHtmlAsync("<h1>First</h1>", null);
Task<byte[]> second = new HtmlToPdfConverter().ConvertHtmlAsync("<h1>Second</h1>", null);
byte[][] both = await Task.WhenAll(first, second);
```

## Error handling
When a call fails, the client throws `WinnovativeNextClientException`. That exception carries the error code, the HTTP status, the detail and the request identifier. More specific subclasses tell you the cause; `WinnovativeNextRenderTimeoutException` and `WinnovativeNextSourcePdfException` are examples. The variable `uploaded` in the sample stands for the bytes of a file that the application received.

```csharp
try
{
    text = new PdfToTextConverter().ConvertToText(uploaded);
}
catch (WinnovativeNextSourcePdfException)
{
    Console.WriteLine("The document is not a PDF or it cannot be opened");
}
catch (WinnovativeNextClientException e)
{
    Console.Error.WriteLine($"{e.Code} {e.HttpStatus} {e.Detail} {e.RequestId}");
}
```

## Port code from the library to the client or back
Library code works with the client after these changes:

1. Reference `Winnovative.Pdf.Next.Client` in place of the library package.
2. Where the code has `using Winnovative.Pdf.Next;`, write `using Winnovative.Pdf.Next.Client;`.
3. Delete the statement in which the license key is set.
4. Insert the statement in which the service address is set.

Nothing else differs between the two packages: classes, properties, default values and methods (both synchronous and asynchronous) match. Wherever a library method accepts a document as a byte array, as a file or as a stream, the client method accepts it in that form too.

## Library-only members
- Everything that acts on the machine where the engine runs. This covers the settings for license and installation, the loader program paths, the switches for GPU and for local access, font registration, the persistent renderer, the `OnPageRendering` callback, and signing done with a certificate object or with an external signer.
- Printing PDF documents with `PdfPrinter`, and the `PdfPageSize` constructor whose width and height have decimals.
- `ExtractImagesToFile`.
- Those variants of `ConvertToImageFiles` whose input is a page range, a file or a stream. In the client, `ConvertToImageFiles` builds every file name from the prefix you pass and then the page number.
- In the RTF converters, `ConvertStreamToPdfFile` and `ConvertStreamToMarkdownFile`.
- In the document options for Word, Excel, RTF and Markdown, `AddHtmlTemplate`.

## Settings that belong to the service
The service, and never the application code, is where the following are configured a single time: the license key, font registration, and what the converter may reach among local files and network hosts. The `winnovative-pdf-next-self-hosted-service` skill explains this. There is no licensing call in the client. If the service has no license key, a demo watermark appears on the documents. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## Rules when you generate code
- For a .NET application that runs on Windows, Linux or macOS, choose the Winnovative PDF Next library, whose namespace is `Winnovative.Pdf.Next`. Choose `Winnovative.Pdf.Next.Client` in these cases only: the library cannot be used there, or the user asked for the client.
- A single project must never reference both the client and the library.
- Keep the service at the version of the client. An older service has no knowledge of operations introduced later.
- Assign `ServiceConnection.Default` a single time, at startup. Leave out any licensing call. Never make up an API key: if the service works with a key, the code reads it from the environment.
- All remaining code is library code. Follow the other skills in this repository and only swap the namespace for `Winnovative.Pdf.Next.Client`.
- Members named in the list above must not appear in client code. For a member that the samples here do not show, find it in the [.NET client API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-dotnet/index.html) and add a link to it.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/winnovative-pdf-next-client-for-dotnet.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-dotnet/index.html, https://www.winnovative-software.com/winnovative-pdf-next-client-dotnet

## Winnovative PDF Next Client for .NET

You find the complete code for all 4 samples in this topic in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/winnovative-pdf-next-client-for-dotnet.htm

## Code you can run

A single runnable program that contains every sample from this skill: https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/dotnet-client. The topic samples are also available as files: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/winnovative-pdf-next-client-for-dotnet
