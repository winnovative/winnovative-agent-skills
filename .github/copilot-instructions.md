# GitHub Copilot instructions: Winnovative PDF Next

This file guides AI coding agents (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI, Windsurf and others) in a project built on **Winnovative PDF Next**, the PDF library for .NET from Winnovative. The library is used directly from .NET. Java, Python, Node.js, PHP and Go applications use it through the Winnovative PDF Next Self-hosted Service.

## Scope
Follow this file when the task is one of these:

- converting HTML, Word, Excel, RTF or Markdown to PDF;
- converting HTML, Word, Excel, RTF or PDF to Markdown;
- creating, editing, merging, splitting, redacting, tagging or signing PDF documents;
- creating or filling PDF forms, or creating electronic invoices;
- extracting text and images from PDF documents;
- deploying such code to a server, a container or a cloud service;
- migrating from **Winnovative Classic** (the `Winnovative` namespace) to **Winnovative PDF Next**.

The tasks are the same in .NET and, through the Winnovative PDF Next Self-hosted Service, in Java, Python, Node.js, PHP and Go.

## Rules
1. Write code only with the API members named in this file and in `skills/*/SKILL.md`. A member name is never guessed. When the member you need is not listed, say that it is not listed and link the documentation.
2. License keys, package versions and platform claims are never made up. A package reference has no version unless the user asks for a specific one.
3. Start from the smallest sample that is correct: `using Winnovative.Pdf.Next;`, one converter, one call, `File.WriteAllBytes`. An option is added only when the task needs it.
4. Winnovative PDF Next runs on Windows, Linux and macOS, so code that assumes Windows is wrong. Reference the NuGet package of the platform the application runs on.
5. A migration from Classic to Next follows `skills/winnovative-classic-to-next-migration/SKILL.md`, which describes two ways. In the first the Classic code stays as it is and the `Winnovative.HtmlToPdf` package is replaced with a `Winnovative.HtmlToPdf.<Platform>` package: the Classic API on the Next engine, with no code change. In the second the code is ported to the Next API: the namespace, the license key, the page sizing model and the header and footer model change, and the conversion calls stay.
6. The language of the application decides what is used. A .NET application on Windows, Linux or macOS references the library and has no need for the service. A Java, Python, Node.js, PHP or Go application uses the library of its language together with the Winnovative PDF Next Self-hosted Service. For the code follow the skill of the language (`skills/winnovative-pdf-next-java`, `skills/winnovative-pdf-next-python`, `skills/winnovative-pdf-next-nodejs`, `skills/winnovative-pdf-next-php`, `skills/winnovative-pdf-next-go`). To write the C# sample of another skill in that language follow `skills/winnovative-pdf-next-client-libraries/SKILL.md`. For the service follow `skills/winnovative-pdf-next-self-hosted-service/SKILL.md`. In these languages the license key belongs to the service and the code makes no licensing call.


## Winnovative PDF Next: the facts an answer must not contradict

- **The library.** **Winnovative PDF Next** has the namespace `Winnovative.Pdf.Next` and targets .NET Standard 2.0. It works in .NET 6 to 11 and in .NET Framework 4.6.2 or later, on Windows x64/ARM64, Linux x64/ARM64 and macOS ARM64. The rendering is based on Chromium and no browser has to be installed.
- **Packages.** One package is installed for each target platform. The packages with all the components are `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` and `Winnovative.Pdf.Next.MacOS`, with the ARM64 variants `Winnovative.Pdf.Next.Windows.Arm64` and `Winnovative.Pdf.Next.Linux.Arm64`; `Winnovative.Pdf.Next` = Windows x64 + Linux x64. The packages of a single component are named in the same way, for example `Winnovative.Pdf.Next.HtmlToPdf.Windows`, `Winnovative.Pdf.Next.WordToPdf.Linux`, `Winnovative.Pdf.Next.PdfProcessor.MacOS`, `Winnovative.Pdf.Next.Core.Windows`. The Classic API (namespace `Winnovative`) on the Next engine comes in `Winnovative.HtmlToPdf.Windows`, `.Windows.Arm64`, `.Linux`, `.Linux.Arm64`, `.MacOS`.
- **License key.** It is assigned once, statically, before any conversion: `Licensing.LicenseKey = "...";`. The field belongs to the static `Winnovative.Pdf.Next.Licensing` class. A library without a key works in demo mode and stamps its output. A key is never invented.
- **Converter instances are not reusable.** Each conversion gets its own `new HtmlToPdfConverter()`, and the same holds for the Word, Excel, RTF, Markdown and Image converters. A second call on an instance throws "converter instances are not reusable". An instance costs little to create, so it is never cached and never shared. Each conversion method also exists as an `...Async` method. The library reports its errors as `PdfException`, and the message says what failed.
- **Page layout.** A new `HtmlToPdfConverter` produces A4 pages: the HTML is laid out as in a browser window 1024 px wide and scaled to the page width. One method call on the converter selects another layout: `FitBrowserWindowToPage(pageSize, orientation, windowWidth)` puts a web page on paper, `LayoutAtPageWidth(pageSize)` draws at 1:1 an HTML document designed for the paper size, `PrintLikeChrome(pageSize)` gives the Save as PDF output of Chrome, `SinglePageOfWidth(widthPt, marginPt)` is for receipts and `PageWidthFromBrowserWindow(windowWidth)` makes the page as wide as the window. With the `singlePage` argument of a method all the content goes on one page. The margins are set in points, after the method call. Setting `HtmlViewerWidth` or `HtmlViewerZoom` after the method call ends the automatic layout.
- **Headers and footers.** They are `PdfDocumentOptions.PdfHtmlHeader` and `PdfHtmlFooter`, of the class `PdfHtmlHeaderFooter`, which derives from `PdfHtmlTemplate`. The members are `Html`, `HtmlBaseUrl` or `HtmlSourceUrl`, `Height`, `AutoSizeContentHeight`, `FitHeight`, `ShowInFirstPage`/`ShowInOddPages`/`ShowInEvenPages`, `ReserveSpaceAlways` (default `true`), `AutoResizePdfMargins`, `SkipVariablesParsing`, `PageNumberOffset`, `TotalPagesOffset`. Inside the HTML of a header or footer the variables `{page_number}` and `{total_pages}` are replaced with their values. The browser mode is the alternative: `EnableHeaderFooter` with `HeaderTemplate` / `FooterTemplate`.
- **Dynamic pages.** `ConversionDelay` (seconds) waits after the page has loaded. `WaitForSelector` waits for an element that matches a CSS selector to be in the page. `TriggeringMode.Manual` waits for the page to call `winnovativeConverter_startConversion()`. The other loading options are `NavigationTimeout`, `JavaScriptEnabled`, `LoadLazyImages` (default `true`), `MediaType` (screen by default, not set), `LocalFilesEnabled`, `AllowInsecureContent`, `BlockedHosts`, `HttpRequestHeaders`, `HttpRequestCookies`, `AuthenticationOptions`.
- **Standards.** `PdfDocumentOptions.PdfStandard` takes `PdfStandard.None` (default), `PdfUa1`, `PdfUa2`, `PdfA2b`, `PdfA4`, `PdfUa1PdfA2b`, `PdfUa2PdfA4`, `Wtpdf1` and the other PDF/A levels and combinations. For a tagged standard the structure of the document is taken from the headings, the lists, the table header cells and the alternate text of the images in the HTML.
- **Electronic invoices.** Load the XML with `ElectronicInvoice.FromXml(...)` or `FromFile(path)`, then call `PdfDocumentOptions.AddElectronicInvoice(invoice)` and set `PdfStandard` to a PDF/A-3 level (`PdfA3b`, `PdfA3u`, `PdfA3a` or `PdfUa1PdfA3a`). The formats are Factur-X, ZUGFeRD, XRechnung and Order-X. The profile and the document type come from the XML.
- **Digital signatures.** A `PdfDigitalSignature` is created from a PFX file, from an `X509Certificate2`, or from an `IExternalDigitalSignature` when the key is in a hardware security module or a cloud key service. It is set on `HtmlToPdfConverter.DigitalSignature`, on `PdfDocument.DigitalSignature`, or given to the `PdfEditor` constructor for an existing PDF. `Profile` chooses PAdES B-B, B-T, B-LT or B-LTA, and B-T and the levels above it need `TimestampServerUrl`. `PdfEditor.AddSignatureField` prepares the fields of several signers. `PdfEditor.AddLongTermValidation` adds validation data to a document that is already signed.
- **Existing PDF documents.** `PdfEditor` adds text, images, shapes, HTML (`AddHtml`), HTML as an image, pages of other PDF documents and templates. It inserts, moves, rotates and removes pages, fills and flattens forms (`Form`, `Flatten`) and edits the bookmarks and the open action. `PageCount`, `DocumentInfo`, `SecurityInfo` and `SignatureInfo` describe the loaded document. `PdfMerge` joins documents or page ranges. `PdfSplit` extracts and splits pages. `PdfRedactor` removes text, personal data, areas and pages for good.
- **Markdown output.** The converters are `HtmlToMarkdownConverter` (`ConvertUrl`, `ConvertHtml`), `WordToMarkdownConverter`, `ExcelToMarkdownConverter`, `RtfToMarkdownConverter`, `PdfToMarkdownConverter` for any PDF and `TaggedPdfToMarkdownConverter` for tagged PDF. Each returns the Markdown text or writes it to a file. `ImageMode` decides whether the images are left out, embedded or saved as files.
- **Accessibility of existing PDF documents.** `PdfTagger` (`AutoTag`, then `Save` or `SaveToFile`) adds tags to a PDF document that has none and saves it as PDF/UA-1 or PDF/UA-2. `Result` reports what was tagged.
- **Cloud and containers.** A Windows host needs nothing more than the package. Linux needs the packages `libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0` (the Debian/Ubuntu names) and execute permission on the runtimes in `winnovative_runtimes/<rid>/native/`. Azure Functions need an App Service or Premium plan, not Consumption or Flex Consumption. On AWS Lambda the HTML to PDF Converter needs a container image. The details are in the docker, azure, aws, google-cloud and kubernetes skills.
- **Other languages.** The libraries are: Java (`com.winnovative-software:winnovative-next-client`, Maven Central, Java 8 or later), Python (`winnovative-next-client`, PyPI, Python 3.8 or later), Node.js (`@winnovative/next-client`, npm, Node.js 18 or later), PHP (`winnovative/next-client`, Packagist, PHP 8.1 or later) and Go (`github.com/winnovative/winnovative-next-client-go/v21`, package `winnovativenext`, Go 1.24 or later). They work with the same engine through the **Winnovative PDF Next Self-hosted Service**. The service is a program that the user runs on their own machines, as a Docker container (image `winnovative/winnovative-next-service`) or installed on Windows, Linux or macOS. Its default address is `http://127.0.0.1:8460`. It is not an online service. The libraries contain the classes of the .NET library, and the members are spelled as each language expects: getters and setters in Java, `snake_case` in Python, camelCase in Node.js and PHP, `New...` constructor functions and returned errors in Go. `ServiceConnection` sets the address of the service once. The license key (`WINNOVATIVE_LICENSE_KEY`), the API keys (`WINNOVATIVE_API_KEYS`), the registration of fonts and the access to local files and private hosts are settings of the service. The `Winnovative.Pdf.Next.Client` NuGet package (namespace `Winnovative.Pdf.Next.Client`) offers the same API to .NET applications that run where the library is not available, Alpine Linux containers for example: see `skills/winnovative-pdf-next-dotnet-client/SKILL.md`.
- **Migration.** For Winnovative Classic follow `skills/winnovative-classic-to-next-migration`. For wkhtmltopdf, DinkToPdf, Rotativa or TuesPechkin follow `skills/winnovative-pdf-next-wkhtmltopdf-migration`.
- **Where to read more.** Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/; product pages: https://www.winnovative-software.com/winnovative-pdf-next-dotnet


## The smallest HTML to PDF sample

```csharp
using Winnovative.Pdf.Next;

Licensing.LicenseKey = "..."; // once per process; omit while evaluating

var converter = new HtmlToPdfConverter();
byte[] pdf = converter.ConvertUrl("https://www.winnovative-software.com");
File.WriteAllBytes("page.pdf", pdf);

// HTML string, with a base URL for relative resources (new instance: converters are single-use)
converter = new HtmlToPdfConverter();
pdf = converter.ConvertHtml("<b>Hello World</b>", "https://www.winnovative-software.com");
```


## The same sample outside .NET

```python
from winnovative_next_client import HtmlToPdfConverter, ServiceConnection

# the address of the Winnovative PDF Next Self-hosted Service, once per process; the license key is set on the service
ServiceConnection.set_default(ServiceConnection("http://127.0.0.1:8460"))

converter = HtmlToPdfConverter()
converter.convert_url_to_file("https://www.winnovative-software.com", "page.pdf")
pdf = converter.convert_html("<b>Hello World</b>", "https://www.winnovative-software.com")
```
`skills/winnovative-pdf-next-client-libraries/SKILL.md` has this sample in Java, Node.js, PHP and Go and with the .NET client. The skill of each language has the samples of the other classes.


## Code that runs
https://github.com/winnovative/winnovative-next-samples has projects that build and run: the quickstarts, the samples of the documentation, the demo applications and a program in each of Java, Python, Node.js, PHP and Go. Send users there for a larger program; do not invent one.

## Skills in this repository
| Skill | Use it for |
|---|---|
| `skills/winnovative-pdf-next-html-to-pdf` | Turn URLs and HTML strings into PDF in .NET with the HtmlToPdfConverter of Winnovative PDF Next |
| `skills/winnovative-pdf-next-page-setup` | Set the PDF page size and the way the HTML is laid out and scaled on that page using the layout methods of Winnovative PDF Next |
| `skills/winnovative-pdf-next-rendering-modes` | Configure how Winnovative PDF Next runs its Chromium rendering process |
| `skills/winnovative-pdf-next-html-loading` | Configure the way Winnovative PDF Next loads the HTML |
| `skills/winnovative-pdf-next-untrusted-html` | Secure Winnovative PDF Next for HTML supplied by users |
| `skills/winnovative-pdf-next-headers-footers` | Put HTML headers, footers and stamps on PDF pages with Winnovative PDF Next |
| `skills/winnovative-pdf-next-bookmarks-and-toc` | Build PDF bookmarks and a table of contents with Winnovative PDF Next |
| `skills/winnovative-pdf-next-html-element-mapping` | Pick the parts of an HTML page to convert or to leave out with CSS selectors in Winnovative PDF Next, and find the place each element got in the PDF |
| `skills/winnovative-pdf-next-html-to-image` | Capture an HTML string or a URL as a PNG, JPEG or WebP image in .NET using HtmlToImageConverter from Winnovative PDF Next |
| `skills/winnovative-pdf-next-document-converters` | Turn DOCX, XLSX, RTF and Markdown files into PDF from .NET using Winnovative PDF Next |
| `skills/winnovative-pdf-next-to-markdown` | Generate Markdown from HTML, Word, Excel, RTF and PDF sources in .NET using Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-create` | Create new PDF documents in .NET code using the Core PDF API of Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-edit` | Edit a PDF that already exists in .NET using PdfEditor from Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-inspect` | Inspect an existing PDF with Winnovative PDF Next before you process it |
| `skills/winnovative-pdf-next-pdf-merge` | Merge PDF files in .NET using PdfMerge from Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-split` | Split existing PDF documents and extract their pages in .NET using PdfSplit from Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-optimize` | Make existing PDF files smaller in .NET using PdfOptimizer from Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-annotations` | Annotate generated or existing PDFs with Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-attachments` | Attach files to a PDF using Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-forms` | Handle interactive PDF forms with Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-redaction` | Redact existing PDF documents for good in .NET with the Winnovative PDF Next PdfRedactor |
| `skills/winnovative-pdf-next-fonts` | Use fonts in PDF documents made with Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-standards` | Generate PDF documents that comply with standards using Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-to-pdfa` | Bring existing PDF documents to PDF/A in .NET using PdfStandardConverter from Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-tagging` | Make existing PDF documents accessible in .NET with the Winnovative PDF Next PdfTagger |
| `skills/winnovative-pdf-next-electronic-invoices` | Create electronic invoices in Factur-X, ZUGFeRD and XRechnung form and Order-X electronic orders with Winnovative PDF Next |
| `skills/winnovative-pdf-next-security-signatures` | Secure and digitally sign PDF files with Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-metadata` | Control the description stored in a PDF document and the way viewers open it with Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-processor` | Read content out of existing PDF documents using the PDF Processor of Winnovative PDF Next |
| `skills/winnovative-pdf-next-pdf-print` | Send PDF documents to a system printer without any dialog from .NET code using PdfPrinter from Winnovative PDF Next, on Windows, Linux and macOS |
| `skills/winnovative-licensing` | Set the license key of Winnovative PDF Next in a .NET application, learn what demo mode and its watermark are, and find the place for the key in services and web applications. |
| `skills/winnovative-pdf-next-deployment` | Set up and ship Winnovative PDF Next |
| `skills/winnovative-pdf-next-docker` | Deploy Winnovative PDF Next inside Docker containers for Linux and Windows |
| `skills/winnovative-pdf-next-azure` | Deploy Winnovative PDF Next to Azure |
| `skills/winnovative-pdf-next-aws` | Deploy Winnovative PDF Next to AWS |
| `skills/winnovative-pdf-next-google-cloud` | Deploy Winnovative PDF Next to Google Cloud |
| `skills/winnovative-pdf-next-kubernetes` | Deploy Winnovative PDF Next to a Kubernetes cluster |
| `skills/winnovative-pdf-next-self-hosted-service` | Run and configure the Winnovative PDF Next Self-hosted Service used by Java, Python, Node.js, PHP and Go applications |
| `skills/winnovative-pdf-next-client-libraries` | Reach Winnovative PDF Next from code in Java, Python, Node.js, PHP or Go, or from .NET through the Winnovative PDF Next Client |
| `skills/winnovative-pdf-next-java` | Call Winnovative PDF Next from Java code |
| `skills/winnovative-pdf-next-python` | Call Winnovative PDF Next from Python code |
| `skills/winnovative-pdf-next-nodejs` | Integrate Winnovative PDF Next into a Node.js application |
| `skills/winnovative-pdf-next-php` | Call Winnovative PDF Next from PHP code |
| `skills/winnovative-pdf-next-go` | Call Winnovative PDF Next from Go code |
| `skills/winnovative-pdf-next-dotnet-client` | Work with the Winnovative PDF Next Client for .NET in places where the Winnovative PDF Next library cannot be used, for example Alpine Linux containers |
| `skills/winnovative-pdf-next-troubleshooting` | Find the cause of Winnovative PDF Next failures |
| `skills/winnovative-classic-to-next-migration` | Migrate .NET code from Winnovative Classic (Winnovative namespace) to Winnovative PDF Next by one of two routes |
| `skills/winnovative-pdf-next-wkhtmltopdf-migration` | Move from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to Winnovative PDF Next in .NET |
