---
name: winnovative-pdf-next-client-libraries
description: "Reach Winnovative PDF Next from code in Java, Python, Node.js, PHP or Go, or from .NET through the Winnovative PDF Next Client: the package and the skill that belong to each language, and the way each language spells the C# API shown in the documentation."
---

# Client libraries of Winnovative PDF Next: Java, Python, Node.js, PHP and Go

As a .NET library, Winnovative PDF Next is loaded into a .NET application and runs there. A Java, Python, Node.js, PHP or Go application reaches the same engine in another way: it calls the Winnovative PDF Next Self-hosted Service through a library written for its language. Each of these libraries exposes the classes of the .NET library, and the options and results are identical. For that reason the documentation topics and the other skills in this repository are valid for every one of them.

No component of Winnovative PDF Next is missing from any library. Included are the converters from HTML, Word, Excel, RTF and Markdown to PDF, the converters that produce Markdown and images, the classes for creating, editing, merging, splitting and redacting PDF documents, the classes for extracting images and text from PDF documents, and accessibility tagging of PDF.

Treat this skill as the overview. For a given language it names the package and the skill to use, and it shows how to write a C# sample in that language. Code for a specific language lives in that language's own skill. A running service is required by the application, and the `winnovative-pdf-next-self-hosted-service` skill explains it. Both the library and the service stay on machines under the user's control, and the only address the library connects to is the one it receives.

## Libraries by language
| Language | Skill to open | Package and registry | Requirements | Location of the classes |
|---|---|---|---|---|
| Java | `winnovative-pdf-next-java` | Maven Central: `com.winnovative-software:winnovative-next-client` | Java 8 or newer | the `com.winnovative.next.client` package |
| Python | `winnovative-pdf-next-python` | PyPI: `winnovative-next-client` | Python 3.8 or newer | the `winnovative_next_client` module |
| Node.js | `winnovative-pdf-next-nodejs` | npm: `@winnovative/next-client` | Node.js 18 or newer | `@winnovative/next-client`, which works with both `import` and `require` |
| PHP | `winnovative-pdf-next-php` | Packagist: `winnovative/next-client` | PHP 8.1 or newer, plus the json and curl extensions | the `Winnovative\Next\Client` namespace |
| Go | `winnovative-pdf-next-go` | a Go module, `github.com/winnovative/winnovative-next-client-go/v21` | Go 1.24 or newer | the `winnovativenext` package |
| .NET client | `winnovative-pdf-next-dotnet-client` | NuGet: `Winnovative.Pdf.Next.Client` | .NET Standard 2.0 | the `Winnovative.Pdf.Next.Client` namespace |

For Java the library is a single jar that has no dependencies. For Python and Go the standard library is all that is used. For Node.js the package consists of plain JavaScript and ships TypeScript declarations. For PHP the package brings no dependencies of its own.

Each API reference shows a usage example for the main classes: [Java](https://www.winnovative-software.com/help/winnovative-pdf-next-client-java/index.html), [Python](https://www.winnovative-software.com/help/winnovative-pdf-next-client-python/index.html), [Node.js](https://www.winnovative-software.com/help/winnovative-pdf-next-client-nodejs/index.html), [PHP](https://www.winnovative-software.com/help/winnovative-pdf-next-client-php/index.html), [Go](https://www.winnovative-software.com/help/winnovative-pdf-next-client-go/index.html), [.NET client](https://www.winnovative-software.com/help/winnovative-pdf-next-client-dotnet/index.html).

## The C# API as each language writes it
| C# | Java | Python | Node.js | PHP | Go |
|---|---|---|---|---|---|
| Class: `HtmlToPdfConverter` | Name unchanged | Name unchanged | Name unchanged | Name unchanged | Name unchanged; `NewHtmlToPdfConverter()` creates it |
| Property: `PdfPageSize` | `getPdfPageSize()` with `setPdfPageSize(value)` | `pdf_page_size` | `pdfPageSize` | `pdfPageSize` | `PdfPageSize` |
| Method: `ConvertUrl(url)` | `convertUrl(url)` | `convert_url(url)` | `await convertUrl(url)` | `convertUrl($url)` | `ConvertUrl(url)`, with an error as an additional return value |
| Method, asynchronous: `ConvertUrlAsync(url)` | `convertUrlAsync(url)` | `await convert_url_async(url)` | `await convertUrl(url)` | `convertUrl($url)`, because the methods are synchronous | `ConvertUrlContext(ctx, url)` |
| Enumeration member: `PdfPageOrientation.Landscape` | `PdfPageOrientation.Landscape` | `PdfPageOrientation.Landscape` | `"Landscape"` | `PdfPageOrientation::Landscape` | `PdfPageOrientationLandscape` |
| Standard size of a page: `PdfPageSize.A4` | `PdfPageSize.A4` | `PdfPageSize.A4` | `PdfPageSize.A4` | `PdfPageSize::a4()` | `PdfPageSizeA4` |

In every language an option has the default value it has in the .NET library. PHP also exposes the named colors as static methods, `PdfColor::red()` for example.

## One sample written in every language
At application startup the service address is configured a single time. After that, the code follows the C# code in the documentation, with names spelled according to the table above.

```java
ServiceConnection.setDefault(new ServiceConnection("http://127.0.0.1:8460"));

HtmlToPdfConverter converter = new HtmlToPdfConverter();
PdfDocumentOptions options = converter.getPdfDocumentOptions();
options.setPdfPageSize(PdfPageSize.A4);
options.getPdfHtmlFooter().setHtml("Page {page_number} of {total_pages}");

// a web page, by URL
converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
byte[] pdf = converter.convertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```
```python
from winnovative_next_client import HtmlToPdfConverter, PdfPageSize, ServiceConnection

ServiceConnection.set_default(ServiceConnection("http://127.0.0.1:8460"))

converter = HtmlToPdfConverter()
options = converter.pdf_document_options
options.pdf_page_size = PdfPageSize.A4
options.pdf_html_footer.html = "Page {page_number} of {total_pages}"

converter.convert_url_to_file("https://www.winnovative-software.com", "page.pdf")
pdf = converter.convert_html("<h1>Hello World</h1>", "https://www.winnovative-software.com")
```
```javascript
import { HtmlToPdfConverter, PdfPageSize, ServiceConnection } from "@winnovative/next-client";

ServiceConnection.setDefault(new ServiceConnection("http://127.0.0.1:8460"));

const converter = new HtmlToPdfConverter();
converter.pdfDocumentOptions.pdfPageSize = PdfPageSize.A4;
converter.pdfDocumentOptions.pdfHtmlFooter.html = "Page {page_number} of {total_pages}";

await converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");
const pdf = await converter.convertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```
```php
use Winnovative\Next\Client\HtmlToPdfConverter;
use Winnovative\Next\Client\PdfPageSize;
use Winnovative\Next\Client\ServiceConnection;

ServiceConnection::setDefault(new ServiceConnection('http://127.0.0.1:8460'));

$converter = new HtmlToPdfConverter();
$options = $converter->pdfDocumentOptions;
$options->pdfPageSize = PdfPageSize::a4();
$options->pdfHtmlFooter->html = 'Page {page_number} of {total_pages}';

$converter->convertUrlToFile('https://www.winnovative-software.com', 'page.pdf');
$pdf = $converter->convertHtml('<h1>Hello World</h1>', 'https://www.winnovative-software.com');
```
```go
// the second argument is the API key, empty when the service has none
winnovativenext.SetDefaultConnection(winnovativenext.NewServiceConnection("http://127.0.0.1:8460", ""))

converter := winnovativenext.NewHtmlToPdfConverter()
options := converter.PdfDocumentOptions
options.PdfPageSize = winnovativenext.PdfPageSizeA4
options.PdfHtmlFooter.Html = "Page {page_number} of {total_pages}"

err := converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf")
pdf, err := converter.ConvertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com")
```
```csharp
// with the .NET client
ServiceConnection.Default = new ServiceConnection("http://127.0.0.1:8460");

var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.PdfHtmlFooter.Html = "Page {page_number} of {total_pages}";

converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf");
byte[] pdf = converter.ConvertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com");
```
This pattern also holds for the remaining classes: `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter`, `MarkdownToPdfConverter`, `HtmlToMarkdownConverter`, `PdfDocument`, `PdfEditor`, `PdfMerge`, `PdfToTextConverter`, `PdfToMarkdownConverter`, `PdfTagger`. Samples for them are found in each language's skill.

## Settings that belong to the service
Some members of the .NET library describe the machine on which the engine runs. When the .NET client or a library for another language is used, these are configured a single time on the service instead: the license key, font registration, and what the converter may access among local files and network hosts. No library contains a licensing call. Details are in the `winnovative-pdf-next-self-hosted-service` skill.

## About the .NET client
On Windows, Linux or macOS a .NET application works without a service, because it references the Winnovative PDF Next library. Some .NET applications run in places where the library is not available, for example in a container built on Alpine Linux. For them there is a second package, `Winnovative.Pdf.Next.Client`, which offers the same API in the `Winnovative.Pdf.Next.Client` namespace. The `winnovative-pdf-next-dotnet-client` skill covers it.

## Rules for the code you generate
- The application language decides what to use. For .NET on Windows, Linux or macOS it is the library (`Winnovative.Pdf.Next`). For Java, Python, Node.js, PHP and Go it is the service plus the library of that language. `Winnovative.Pdf.Next.Client` is for .NET only in places where the library is not available.
- Before any code is written, read the language's skill. The imports, the connection and tested samples for the main classes are there.
- Configure the connection a single time, at startup. Never add a licensing call and never make up an API key. If the service uses a key, take it from the environment.
- Use the naming table above to translate C# samples from the other skills. Option names, meanings and default values match the .NET library.
- Member names in another language are never guessed. If the samples in that language's skill do not show a member, find it in the API reference for the language and link to it.
- Package references must match the table exactly. For Go, the path of the module ends in `/v21`, and the `winnovativenext` package holds the types.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/winnovative-pdf-next-for-java-python-nodejs.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/use-the-code-samples-in-other-languages.htm, https://www.winnovative-software.com/winnovative-pdf-next-service

## Documentation Code Samples in Java, Python, Node.js, PHP and Go

The 6 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/use-the-code-samples-in-other-languages.htm

## Code that runs

Every language has a quickstart at https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients. The samples above are available as files at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
