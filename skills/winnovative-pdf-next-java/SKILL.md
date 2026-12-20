---
name: winnovative-pdf-next-java
description: "Call Winnovative PDF Next from Java code: adding the library from Maven Central, connecting to the Self-hosted Service, converting HTML, Word and Markdown to PDF and HTML to Markdown or to an image, then creating, editing, merging and splitting PDF documents, extracting text, rendering PDF to images, redaction, PDF tagging, asynchronous calls and error handling; also how to make a PDF smaller and how to bring it to PDF/A."
---

# Winnovative PDF Next for Java applications

Java code reaches Winnovative PDF Next with the `com.winnovative-software:winnovative-next-client` library. Its classes are those of the .NET library; the options and the results do not differ. Every component of Winnovative PDF Next is available through it.

A Winnovative PDF Next Self-hosted Service must be running for the application to work. The user operates this program on machines of their own, either in a Docker container or as an installation on Windows, Linux or macOS; the `winnovative-pdf-next-self-hosted-service` skill describes it. Both the library and the service stay on machines under the user's control, and the only address the library contacts is the one you give it.

## Reference the library
Maven Central hosts the library as one jar that has no dependencies. Java 8 is the minimum version. For a Maven project, put this in the `pom.xml` file:

```xml
<dependency>
    <groupId>com.winnovative-software</groupId>
    <artifactId>winnovative-next-client</artifactId>
    <version>21.4.1</version>
</dependency>
```

For a Gradle project, the dependencies get this line:

```groovy
implementation 'com.winnovative-software:winnovative-next-client:21.4.1'
```

You find the classes in the `com.winnovative.next.client` package.

## Point the library at the service
Give the library the service address when the application starts, and do so only once. Converters and documents that are created after that point all use the address. The address of a service started on the same machine is `http://127.0.0.1:8460`. If there is an API key, create the connection as `new ServiceConnection(address, apiKey)`. The key comes from the environment and must never be written into the code.

All samples in this skill rely on the imports below. They also expect the service address in a variable called `address`.

```java
import com.winnovative.next.client.*;

import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.List;
import java.util.concurrent.CompletableFuture;
```

```java
// once, when the application starts; the API key only when the service has one
String apiKey = System.getenv("WINNOVATIVE_API_KEY");
ServiceConnection.setDefault(apiKey == null
    ? new ServiceConnection(address)
    : new ServiceConnection(address, apiKey));
```

## How classes and members are named
Class names are taken over from .NET without change. Method names begin with a lower case letter, and for each .NET property there is a getter and a setter.

| C# code | Java code |
|---|---|
| Class: `new HtmlToPdfConverter()` | `new HtmlToPdfConverter()` |
| Property: `converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4` | `converter.getPdfDocumentOptions().setPdfPageSize(PdfPageSize.A4)` |
| Method: `ConvertUrl(url)` | `convertUrl(url)` |
| Method in asynchronous form: `ConvertUrlAsync(url)` | `convertUrlAsync(url)`; the result is a `CompletableFuture` |
| Enumeration member: `PdfPageOrientation.Landscape` | `PdfPageOrientation.Landscape` |
| Standard page size: `PdfPageSize.A4` | `PdfPageSize.A4` |
| `using (var document = new PdfDocument())` | `try (PdfDocument document = new PdfDocument())` |

Options keep the meaning and the default values they have in the .NET library. The other skills in this repository and the documentation describe them. For a side by side view of the naming rules in every language, open the `winnovative-pdf-next-client-libraries` skill.

## From HTML to PDF
`HtmlToPdfConverter` is the class for converting an HTML string or a web page. Before the conversion starts, configure the document options, for example page size, orientation, header and footer.

```java
HtmlToPdfConverter converter = new HtmlToPdfConverter();
PdfDocumentOptions options = converter.getPdfDocumentOptions();
options.setPdfPageSize(PdfPageSize.A4);
options.setPdfPageOrientation(PdfPageOrientation.Landscape);
options.getPdfHtmlFooter().setHtml("Page {page_number} of {total_pages}");

// a web page, by URL
converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
byte[] pdf = converter.convertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

## Require a password to open a PDF
The password that opens the created PDF document is one of the security options of the converter. The page margins are set in the document options instead.

```java
HtmlToPdfConverter protectedConverter = new HtmlToPdfConverter();
protectedConverter.getPdfDocumentOptions().setTopMargin(20);
protectedConverter.getPdfSecurityOptions().setUserPassword("user");
protectedConverter.convertHtmlToFile("<h1>Confidential</h1>", null, "protected.pdf");
```

## From Word, Excel, RTF and Markdown to PDF
A file, or the content of a file, is converted by the class for its format: `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` or `MarkdownToPdfConverter`.

```java
// a Word document; ExcelToPdfConverter is used the same way
new WordToPdfConverter().convertToPdfFile("contract.docx", "contract.pdf");

// a Markdown string; the second argument is the base URL of its images
byte[] notes = new MarkdownToPdfConverter()
    .convertStringToPdf("# Notes\n\nCreated from **Markdown**.", null);
```

## From HTML to Markdown or to an image
A web page or an HTML string becomes Markdown with the `HtmlToMarkdownConverter` class. It becomes an image (PNG, JPEG or WebP) with the `HtmlToImageConverter` class. There are Markdown converters for Word, Excel, RTF and PDF documents as well.

```java
String pageMarkdown = new HtmlToMarkdownConverter().convertUrl("https://www.winnovative-software.com");
```

```java
new HtmlToImageConverter().convertUrlToFile("https://www.winnovative-software.com", ImageType.Png, "page.png");
```

## Create a PDF document and edit one
A new document is assembled from text, images, shapes and HTML by the `PdfDocument` class. For a PDF document you already have, the `PdfEditor` class puts the same elements on its pages.

```java
PdfFont font = PdfFontManager.createStandardFont(PdfStandardFont.Helvetica, 14);
try (PdfDocument document = new PdfDocument()) {
    document.addText(new PdfTextElement("Created from Java", font));
    document.saveToFile("created.pdf");
}
```

```java
try (PdfEditor editor = new PdfEditor("page.pdf")) {
    int pageCount = editor.getPageCount();
    editor.addText(1, new PdfTextElement("Reviewed", font));
    editor.saveToFile("page-reviewed.pdf");
}
```

## Combine and divide PDF documents
Use the `PdfMerge` class to put PDF documents and page ranges together in one document. Use the `PdfSplit` class to divide a document.

```java
try (PdfMerge merge = new PdfMerge()) {
    merge.addPdf("page.pdf");
    merge.addPdf("contract.pdf");
    merge.saveToFile("merged.pdf");
}
```

```java
byte[] merged = Files.readAllBytes(Paths.get("merged.pdf"));
List<byte[]> parts = new PdfSplit(merged).splitByPageCount(2);
```

## Get text and Markdown from a PDF
The text of a PDF document is read by the `PdfToTextConverter` class and by the `PdfToMarkdownConverter` class.

```java
String text = new PdfToTextConverter().convertToText(merged);
String markdown = new PdfToMarkdownConverter().convertToMarkdown(merged);
```

## Render PDF pages as images
Images of the pages of a PDF document come from the `PdfToImageConverter` class.

```java
// one image file for each page, named with the prefix and the page number
Files.createDirectories(Paths.get("images"));
List<String> imageFiles = new PdfToImageConverter().convertToImageFiles(pdf, "images", "page");
```

## Remove text from a PDF by redaction
Redaction with the `PdfRedactor` class takes a text out of a PDF document, and the saved document no longer has it. The method that redacts reports how many occurrences it found as its return value.

```java
PdfRedactor redactor = new PdfRedactor(pdf);
int found = redactor.redactText("Hello World");
redactor.saveToFile("redacted.pdf");
```

## Make a PDF accessible with tags
An existing PDF document receives the document structure that PDF/UA requires from the `PdfTagger` class.

```java
try (PdfTagger tagger = new PdfTagger("created.pdf")) {
    tagger.setLanguage("en-US");
    tagger.autoTag();
    tagger.saveToFile("created-tagged.pdf");
}
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```java
PdfOptimizer optimizer = new PdfOptimizer();
optimizer.optimizeToFile("merged.pdf", "merged-small.pdf");
long saved = optimizer.getResult().getOriginalSize() - optimizer.getResult().getOptimizedSize();
```

```java
PdfStandardConverter archiver = new PdfStandardConverter();
archiver.setPdfStandard(PdfStandard.PdfA2b);
archiver.convertToFile("created.pdf", "created-archive.pdf");
String[] issues = archiver.getResult().getRemainingIssues();
```

## Asynchronous methods
For the methods that convert and the methods that save there is a second form, asynchronous, whose name ends in `Async` and whose return type is `CompletableFuture`. A few methods that put the result in a file exist in the synchronous form only; `convertToPdfFile` of `WordToPdfConverter` is an example.

```java
// two conversions at the same time
CompletableFuture<byte[]> first = new HtmlToPdfConverter().convertHtmlAsync("<h1>First</h1>", null);
CompletableFuture<byte[]> second = new HtmlToPdfConverter().convertHtmlAsync("<h1>Second</h1>", null);
byte[] firstPdf = first.get();
byte[] secondPdf = second.get();
```

## Failures and exceptions
If a call does not succeed, you get a `WinnovativeNextClientException`. It is unchecked and it gives the error code, the HTTP status, the detail and the identifier assigned to the request. The cause is named by a subclass, for instance `WinnovativeNextRenderTimeoutException` or `WinnovativeNextSourcePdfException`. `uploaded` in the following sample is a byte array with a file the application has received.

```java
try {
    text = new PdfToTextConverter().convertToText(uploaded);
} catch (WinnovativeNextSourcePdfException e) {
    System.out.println("The document is not a PDF or it cannot be opened");
} catch (WinnovativeNextClientException e) {
    System.err.println(e.getCode() + " " + e.getHttpStatus()
        + " " + e.getDetail() + " " + e.getRequestId());
}
```

## Files and documents
- File reading and file writing happen on the application side. The methods never touch files on the machine that runs the service.
- You pass a document to a method either by path or by content in bytes. Examples: `new PdfEditor("page.pdf")` or `new PdfEditor(bytes)`, `merge.addPdf("page.pdf")` or `merge.addPdf(bytes)`.
- Put `PdfDocument`, `PdfEditor`, `PdfMerge` and `PdfTagger` objects in a `try` with resources.

## Configuration held by the service
Do not set the license key, register fonts, or grant the converter access to local files and network hosts in the code. Each of these is configured once on the service, as the `winnovative-pdf-next-self-hosted-service` skill shows. The library offers no call for licensing. Documents are marked with a demo watermark as long as the service lacks a license key. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## What generated code must follow
- The dependency is `com.winnovative-software:winnovative-next-client` in version `21.4.1`, and the import is `com.winnovative.next.client.*`.
- Access a property through the getter and the setter that replace it, as in `getPdfDocumentOptions().setPdfPageSize(...)`.
- No exception is checked. Add a catch for `WinnovativeNextClientException` at the place where the application deals with a conversion that failed.
- Create the connection at startup and only once. Generated code contains no licensing call and no invented API key. When the service requires a key, get it from the environment.
- Names of options, what they mean and what their defaults are all come from the .NET library. Use the table above to convert the C# samples found in the other skills.
- Keep the service at the version of the library. An older service has no knowledge of operations introduced later, for instance the size reduction and the PDF/A conversion that came with 21.4.
- Never guess what a member is called. If neither these samples nor `references/examples.md` show it, check the [Java library API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-java/index.html) and give the link.

Documentation pages: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-java.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-java/index.html

## Getting Started with Winnovative PDF Next in Java

`references/examples.md` has all 14 samples of the topic in complete form.

The topic in full: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-java.htm

## A program to run

The skill samples, put together in one program that runs, are at https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/java. The topic samples are stored as files at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/getting-started-in-java
