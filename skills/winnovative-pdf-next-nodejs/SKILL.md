---
name: winnovative-pdf-next-nodejs
description: "Integrate Winnovative PDF Next into a Node.js application: installing the npm package, configuring the connection to the Self-hosted Service, turning HTML, Word and Markdown into PDF and HTML into Markdown or an image, how to create, edit, merge and split PDF documents, text extraction, PDF to images, redaction, PDF tagging, working with promises and handling errors; also how to make a PDF smaller and how to bring it to PDF/A."
---

# Winnovative PDF Next from Node.js

The `@winnovative/next-client` package is how a Node.js application works with Winnovative PDF Next. It exposes the same classes as the .NET library, and they take the same options and return the same results. No component of Winnovative PDF Next is left out of the library.

Before the application can do anything, a Winnovative PDF Next Self-hosted Service has to be up. This is a program that users run on machines they own, as a Docker container or as an install on Windows, Linux or macOS (details are in the `winnovative-pdf-next-self-hosted-service` skill). The user controls the machines of the service and of the library alike. The library opens connections to the configured address and to nothing else.

## Get the package from npm
You install the package from npm, where it is published. Its code is plain JavaScript and it ships TypeScript declarations. Both `import` and `require` can load it. Node.js 18 or a later version is needed.

```bash
npm install @winnovative/next-client
```

## Tell the library where the service is
The service address is configured one time, during application start. From then on, any converter or document you create works with that address. When the service was started on the same machine, its address is `http://127.0.0.1:8460`. If no API key is in use, the address is enough to create the connection: `new ServiceConnection("http://127.0.0.1:8460")`. An API key belongs in the environment, and the code reads it from there; do not put the key in the code.

Below are the imports that the samples in this skill need. `address` is a variable with the service address.

```javascript
import { mkdir, readFile } from "node:fs/promises";

import {
    WinnovativeNextClientError, WinnovativeNextSourcePdfError, HtmlToImageConverter,
    HtmlToMarkdownConverter, HtmlToPdfConverter, MarkdownToPdfConverter, PdfDocument,
    PdfEditor, PdfFontManager, PdfMerge, PdfOptimizer, PdfPageSize, PdfRedactor, PdfSplit,
    PdfStandardConverter, PdfTagger, PdfToImageConverter, PdfToMarkdownConverter,
    PdfToTextConverter, ServiceConnection, WordToPdfConverter,
} from "@winnovative/next-client";
```

```javascript
// once, when the application starts; the API key only when the service has one
ServiceConnection.setDefault(new ServiceConnection({
    endpoint: address,
    apiKey: process.env.WINNOVATIVE_API_KEY,
}));
```

## Naming of classes and members
A class is called what it is called in .NET. Properties and methods have a lower case first letter. An enumeration member is passed as a string.

| Written in C# | Written in Node.js |
|---|---|
| `new HtmlToPdfConverter()`, a class | `new HtmlToPdfConverter()` |
| `converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4`, a property | `converter.pdfDocumentOptions.pdfPageSize = PdfPageSize.A4` |
| `ConvertUrl(url)`, a method | `await convertUrl(url)` |
| `ConvertUrlAsync(url)`, an asynchronous method | `await convertUrl(url)` |
| `PdfPageOrientation.Landscape`, an enumeration member | `"Landscape"`, a string |
| `PdfPageSize.A4`, a standard page size | `PdfPageSize.A4` |
| `new PdfTextElement(text, font)`, an element | `{ text, font }`, an object |

Every option means what it means in the .NET library and has the same default value. Look in the documentation and in the other skills of the repository for their description. The naming rules for all languages are compared side by side in the `winnovative-pdf-next-client-libraries` skill.

## Create a PDF from HTML
Pass a web page or an HTML string to the `HtmlToPdfConverter` class to convert it. Document options such as page size, orientation, header and footer must be in place before the call that converts.

```javascript
const converter = new HtmlToPdfConverter();
const options = converter.pdfDocumentOptions;
options.pdfPageSize = PdfPageSize.A4;
options.pdfPageOrientation = "Landscape";
options.pdfHtmlFooter.html = "Page {page_number} of {total_pages}";

// a web page, by URL
await converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
const pdf = await converter.convertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

## Set a password on a PDF
To make the created PDF document ask for a password when it is opened, use the security options of the converter. Margins of the pages are part of the document options.

```javascript
const protectedConverter = new HtmlToPdfConverter();
protectedConverter.pdfDocumentOptions.topMargin = 20;
protectedConverter.pdfSecurityOptions.userPassword = "user";
await protectedConverter.convertHtmlToFile("<h1>Confidential</h1>", undefined, "protected.pdf");
```

## Create a PDF from Word, Excel, RTF or Markdown
For a file or for its content, pick the matching class among `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` and `MarkdownToPdfConverter`.

```javascript
// a Word document; ExcelToPdfConverter is used the same way
await new WordToPdfConverter().convertToPdfFile("contract.docx", "contract.pdf");

// a Markdown string
const notes = await new MarkdownToPdfConverter().convertStringToPdf("# Notes\n\nCreated from **Markdown**.");
```

## Markdown or an image from HTML
`HtmlToMarkdownConverter` produces Markdown from an HTML string or a web page. `HtmlToImageConverter` produces a PNG, JPEG or WebP image from it. Markdown can be produced from Word, Excel, RTF and PDF documents too, through their converters.

```javascript
const pageMarkdown = await new HtmlToMarkdownConverter().convertUrl("https://www.winnovative-software.com");
```

```javascript
await new HtmlToImageConverter().convertUrlToFile("https://www.winnovative-software.com", "Png", "page.png");
```

## New PDF documents and edits to existing ones
Text, images, shapes and HTML are the elements from which the `PdfDocument` class makes a document. The `PdfEditor` class works on an existing PDF document and adds elements of the same kinds to its pages.

```javascript
const document = new PdfDocument();
const font = PdfFontManager.createStandardFont("Helvetica", 14);
document.addText({ text: "Created from Node.js", font });
await document.saveToFile("created.pdf");
```

```javascript
const editor = new PdfEditor("page.pdf");
const pages = await editor.getPageCount();
editor.addText(1, { text: "Reviewed", font });
await editor.saveToFile("page-reviewed.pdf");
```

## Join PDF documents and split them
Several PDF documents and page ranges become one document through the `PdfMerge` class. A document is divided through the `PdfSplit` class.

```javascript
const merge = new PdfMerge();
await merge.addPdf("page.pdf");
await merge.addPdf("contract.pdf");
await merge.saveToFile("merged.pdf");
```

```javascript
const merged = await readFile("merged.pdf");
const parts = await new PdfSplit(merged).splitByPageCount(2);
```

## Read a PDF as text or Markdown
Reading the text in a PDF document is the job of the `PdfToTextConverter` and `PdfToMarkdownConverter` classes.

```javascript
const text = await new PdfToTextConverter().convertToText(merged);
const markdown = await new PdfToMarkdownConverter().convertToMarkdown(merged);
```

## Images of the pages of a PDF
The pages of a PDF document are turned into images through the `PdfToImageConverter` class.

```javascript
// one image file for each page, named with the prefix and the page number; the folder must exist
await mkdir("images", { recursive: true });
await new PdfToImageConverter().convertToImageFiles(pdf, "images", "page");
```

## Text redaction in a PDF
A text that is redacted with the `PdfRedactor` class is gone from the PDF document once it is saved. Call the redaction method and it gives back the number of occurrences found.

```javascript
const redactor = new PdfRedactor(pdf);
const found = await redactor.redactText("Hello World");
await redactor.saveToFile("redacted.pdf");
```

## Add accessibility tagging to a PDF
To meet PDF/UA, a document needs a certain structure. The `PdfTagger` class writes it into an existing PDF document.

```javascript
const tagger = new PdfTagger("created.pdf");
tagger.language = "en-US";
await tagger.autoTag();
await tagger.saveToFile("created-tagged.pdf");
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```javascript
const optimizer = new PdfOptimizer();
await optimizer.optimizeToFile("merged.pdf", "merged-small.pdf");
const saved = (optimizer.result?.originalSize ?? 0) - (optimizer.result?.optimizedSize ?? 0);
```

```javascript
const archiver = new PdfStandardConverter({ pdfStandard: "PdfA2b" });
await archiver.convertToFile("created.pdf", "created-archive.pdf");
const issues = archiver.result?.remainingIssues ?? [];
```

## Promises
A promise is what you get back from any method that makes a call to the service. Await those calls.

```javascript
// every call to the service returns a promise; two conversions at the same time
const [firstPdf, secondPdf] = await Promise.all([
    new HtmlToPdfConverter().convertHtml("<h1>First</h1>"),
    new HtmlToPdfConverter().convertHtml("<h1>Second</h1>"),
]);
```

## Rejections and error classes
The promise of a call that fails is rejected, and the rejection value is a `WinnovativeNextClientError`. On it you can read the error code, the HTTP status, the detail and the request identifier. What went wrong is shown by the subclass, `WinnovativeNextRenderTimeoutError` or `WinnovativeNextSourcePdfError` for example. The sample uses `uploaded` for the bytes of a file that reached the application.

```javascript
try {
    await new PdfToTextConverter().convertToText(uploaded);
} catch (error) {
    if (error instanceof WinnovativeNextSourcePdfError) {
        console.log("The document is not a PDF or it cannot be opened");
    } else if (error instanceof WinnovativeNextClientError) {
        console.error(error.code, error.httpStatus, error.detail, error.requestId);
    } else {
        throw error;
    }
}
```

## Working with files and documents
- Methods that read files or write files use the file system of the application. Files on the service machine are not involved.
- A document goes into a method as a path or as bytes, as these calls show: `new PdfEditor("page.pdf")`, `new PdfTagger("created.pdf")`, `await merge.addPdf("page.pdf")`, `new PdfSplit(bytes)`. For `convertToText` of `PdfToTextConverter`, pass the bytes.
- The promise from a conversion to PDF resolves to a `Uint8Array`. When the output is text or Markdown, the resolved value is a string.

## What you configure on the service
Code does not set the license key, the font registration, or the access that the converter has to local files and to network hosts. All of that is set once on the service; the `winnovative-pdf-next-self-hosted-service` skill has the details. You will not find a licensing call in the library. A service with no license key puts a demo watermark on the documents. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## Rules to apply in generated code
- The package to install is `@winnovative/next-client`. Use named imports for its classes.
- No call to the service goes without an await. That includes `getPageCount()` and `saveToFile(...)`.
- An enumeration member is a string spelled as in .NET, for example `"Landscape"`, `"Helvetica"` or `"Png"`.
- Startup is the one place where the connection is set. Keep licensing calls out of the code and do not make up an API key. If the service uses a key, read it from the environment.
- Option names, meanings and default values match the .NET library. To translate a C# sample from another skill, apply the table above.
- Keep the service at the version of the library. An older service has no knowledge of operations introduced later, for instance the size reduction and the PDF/A conversion that came with 21.4.
- Member names are never guessed. A member that is missing from these samples and from `references/examples.md` must be looked up in the [Node.js library API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-nodejs/index.html) and linked.

See the docs: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-nodejs.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-nodejs/index.html

## Getting Started with Winnovative PDF Next in Node.js

This topic has 13 samples, and `references/examples.md` contains them all in full.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-nodejs.htm

## Samples that run

One program that runs holds the samples of this skill: https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/nodejs. As individual files, the samples of the topic are here: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/getting-started-in-nodejs
