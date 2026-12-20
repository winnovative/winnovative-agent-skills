---
name: winnovative-pdf-next-php
description: "Call Winnovative PDF Next from PHP code: installing the Composer package, connecting to the Self-hosted Service, converting HTML, Word and Markdown to PDF and HTML to Markdown or to an image, creating, editing, merging and splitting PDF documents, extracting text, turning PDF pages into images, redaction, PDF tagging, request timeouts and error handling; also how to make a PDF smaller and how to bring it to PDF/A."
---

# Using Winnovative PDF Next from PHP

The `winnovative/next-client` package gives a PHP application access to Winnovative PDF Next. It contains the classes of the .NET library, and these have identical options and produce identical results. Every component of Winnovative PDF Next is covered by the library.

A Winnovative PDF Next Self-hosted Service must be running for the application to work. The user runs this program on machines of their own, either as a Docker container or as an installation on Windows, Linux or macOS; the `winnovative-pdf-next-self-hosted-service` skill describes it. Both the library and the service run on machines under the user's control, and the only address the library connects to is the one you give it.

## Installing the package
Composer installs the package, which is published on Packagist. PHP 8.1 or later with the json and curl extensions is required, and the package brings no dependencies of its own.

```bash
composer require winnovative/next-client
```

The Composer autoloader loads the classes, and their namespace is `Winnovative\Next\Client`.

## Giving the service address
Give the service address a single time, at application startup. All converters and documents created after that point use this address. When the service was started on the same machine, it answers at `http://127.0.0.1:8460`. If there is an API key, create the connection as `new ServiceConnection($address, $apiKey)`. Take the key from the environment and never put it in the code.

These imports are used by the samples in this skill. The service address is kept in the variable `address`.

```php
use Winnovative\Next\Client\WinnovativeNextClientException;
use Winnovative\Next\Client\WinnovativeNextSourcePdfException;
use Winnovative\Next\Client\HtmlToImageConverter;
use Winnovative\Next\Client\HtmlToMarkdownConverter;
use Winnovative\Next\Client\HtmlToPdfConverter;
use Winnovative\Next\Client\ImageType;
use Winnovative\Next\Client\MarkdownToPdfConverter;
use Winnovative\Next\Client\PdfDocument;
use Winnovative\Next\Client\PdfEditor;
use Winnovative\Next\Client\PdfFontManager;
use Winnovative\Next\Client\PdfMerge;
use Winnovative\Next\Client\PdfOptimizer;
use Winnovative\Next\Client\PdfPageOrientation;
use Winnovative\Next\Client\PdfPageSize;
use Winnovative\Next\Client\PdfRedactor;
use Winnovative\Next\Client\PdfSplit;
use Winnovative\Next\Client\PdfStandard;
use Winnovative\Next\Client\PdfStandardConverter;
use Winnovative\Next\Client\PdfStandardFont;
use Winnovative\Next\Client\PdfTagger;
use Winnovative\Next\Client\PdfTextElement;
use Winnovative\Next\Client\PdfToImageConverter;
use Winnovative\Next\Client\PdfToMarkdownConverter;
use Winnovative\Next\Client\PdfToTextConverter;
use Winnovative\Next\Client\ServiceConnection;
use Winnovative\Next\Client\WordToPdfConverter;
```

```php
// once, when the application starts; the API key only when the service has one
$apiKey = getenv('WINNOVATIVE_API_KEY') ?: null;
ServiceConnection::setDefault(new ServiceConnection($address, $apiKey));
```

## How classes and members are named
Class names are the same as in .NET. Names of methods and properties begin with a lower case letter.

| In C# | In PHP |
|---|---|
| Class: `new HtmlToPdfConverter()` | `new HtmlToPdfConverter()` |
| Property: `converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4` | `$converter->pdfDocumentOptions->pdfPageSize = PdfPageSize::a4()` |
| Method: `ConvertUrl(url)` | `convertUrl($url)` |
| Asynchronous method: `ConvertUrlAsync(url)` | `convertUrl($url)`, because all methods are synchronous |
| Enumeration member: `PdfPageOrientation.Landscape` | Class constant: `PdfPageOrientation::Landscape` |
| Standard page size: `PdfPageSize.A4` | Static method: `PdfPageSize::a4()` |
| Named color: `PdfColor.Red` | Static method: `PdfColor::red()` |

The options, what they mean and what their default values are all match the .NET library. The other skills in this repository and the documentation describe them. For a side by side view of the naming rules in every language, read the `winnovative-pdf-next-client-libraries` skill.

## Converting HTML to PDF
Use the `HtmlToPdfConverter` class for a web page or for an HTML string. Set document options such as the page size, the orientation, the header and the footer before you convert.

```php
$converter = new HtmlToPdfConverter();
$options = $converter->pdfDocumentOptions;
$options->pdfPageSize = PdfPageSize::a4();
$options->pdfPageOrientation = PdfPageOrientation::Landscape;
$options->pdfHtmlFooter->html = 'Page {page_number} of {total_pages}';

// a web page, by URL
$converter->convertUrlToFile('https://www.winnovative-software.com', 'page.pdf');

// an HTML string, with the base URL of its images and CSS; the PDF is a string of bytes
$pdf = $converter->convertHtml('<h1>Hello World</h1>', 'https://www.winnovative-software.com');
```

## Password protection for a PDF
A converter's security options hold the password that a reader needs to open the PDF document the converter creates. Page margins belong to the document options.

```php
$protected = new HtmlToPdfConverter();
$protected->pdfDocumentOptions->topMargin = 20;
$protected->pdfSecurityOptions->userPassword = 'user';
$protected->convertHtmlToFile('<h1>Confidential</h1>', null, 'protected.pdf');
```

## Converting Word, Excel, RTF and Markdown to PDF
A file or the content of a file is converted with the `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` or `MarkdownToPdfConverter` class.

```php
// a Word document; ExcelToPdfConverter is used the same way
(new WordToPdfConverter())->convertFileToPdfFile('contract.docx', 'contract.pdf');

// a Markdown string
$notes = (new MarkdownToPdfConverter())->convertStringToPdf("# Notes\n\nCreated from **Markdown**.");
```

## Converting HTML to Markdown or an image
To get Markdown from a web page or an HTML string, use the `HtmlToMarkdownConverter` class. To get a PNG, JPEG or WebP image from it, use the `HtmlToImageConverter` class. Converters to Markdown exist for Word, Excel, RTF and PDF documents as well.

```php
$pageMarkdown = (new HtmlToMarkdownConverter())->convertUrl('https://www.winnovative-software.com');
```

```php
(new HtmlToImageConverter())->convertUrlToFile('https://www.winnovative-software.com', ImageType::Png, 'page.png');
```

## Creating and editing a PDF document
A new document is built from text, images, shapes and HTML with the `PdfDocument` class. To put the same kinds of elements on the pages of a PDF document that already exists, use the `PdfEditor` class.

```php
$document = new PdfDocument();
$font = PdfFontManager::createStandardFont(PdfStandardFont::Helvetica, 14);
$document->addText(new PdfTextElement('Created from PHP', $font));
$document->saveToFile('created.pdf');
```

```php
$editor = PdfEditor::fromFile('page.pdf');
$pages = $editor->pageCount;
$editor->addText(1, new PdfTextElement('Reviewed', $font));
$editor->saveToFile('page-reviewed.pdf');
```

## Merging and splitting PDF documents
Use the `PdfMerge` class to join PDF documents and ranges of pages into a single document, and the `PdfSplit` class to divide one document.

```php
$merge = new PdfMerge();
$merge->addPdfFromFile('page.pdf');
$merge->addPdfFromFile('contract.pdf');
$merge->saveToFile('merged.pdf');
```

```php
$merged = file_get_contents('merged.pdf');
$parts = (new PdfSplit($merged))->splitByPageCount(2);
```

## Getting text and Markdown out of a PDF
The text of a PDF document is read by the `PdfToTextConverter` class and by the `PdfToMarkdownConverter` class.

```php
$text = (new PdfToTextConverter())->convertToText($merged);
$markdown = (new PdfToMarkdownConverter())->convertToMarkdown($merged);
```

## Turning PDF pages into images
Images of the pages of a PDF document are produced by the `PdfToImageConverter` class.

```php
// one image file for each page, named with the prefix and the page number; the folder must exist
if (!is_dir('images')) {
    mkdir('images');
}
(new PdfToImageConverter())->convertToImageFiles($pdf, 'images', 'page');
```

## Redacting text in a PDF
With the `PdfRedactor` class a text is removed from a PDF document, so the saved document no longer contains the redacted text. The return value of the redaction method is the count of occurrences that were found.

```php
$redactor = new PdfRedactor($pdf);
$found = $redactor->redactText('Hello World');
$redactor->saveToFile('redacted.pdf');
```

## Tagging a PDF for accessibility
An existing PDF document receives the document structure that PDF/UA requires from the `PdfTagger` class.

```php
$tagger = PdfTagger::fromFile('created.pdf');
$tagger->language = 'en-US';
$tagger->autoTag();
$tagger->saveToFile('created-tagged.pdf');
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```php
$optimizer = new PdfOptimizer();
$optimizer->optimizeFileToFile('merged.pdf', 'merged-small.pdf');
$saved = $optimizer->result->originalSize - $optimizer->result->optimizedSize;
```

```php
$archiver = new PdfStandardConverter();
$archiver->pdfStandard = PdfStandard::PdfA2b;
$archiver->convertFileToFile('created.pdf', 'created-archive.pdf');
$issues = $archiver->result->remainingIssues;
```

## Request timeout and a busy service
A method does not return until the service has answered. The connection takes a third and a fourth argument: the request timeout in seconds, and whether to send a request again after a busy service refused it. When a converter is created with a connection, it uses that one and not the default connection.

```php
// every method returns when the service has answered; a longer timeout, in seconds,
// and a request refused by a busy service sent again
$connection = new ServiceConnection($address, $apiKey, 600, true);
$report = (new HtmlToPdfConverter($connection))->convertHtml('<h1>A long report</h1>');
```

## Error handling
When a call fails, a `WinnovativeNextClientException` is thrown. It carries the error code, the HTTP status, the detail and the request identifier. The cause is named by subclasses, for example `WinnovativeNextRenderTimeoutException` and `WinnovativeNextSourcePdfException`. The `$uploaded` variable in the sample contains the bytes of a file that the application received.

```php
try {
    $text = (new PdfToTextConverter())->convertToText($uploaded);
} catch (WinnovativeNextSourcePdfException $error) {
    echo 'The document is not a PDF or it cannot be opened', "\n";
} catch (WinnovativeNextClientException $error) {
    echo $error->getErrorCode(), ' ', $error->getHttpStatus(), ' ',
        $error->getDetail(), ' ', $error->getRequestId();
}
```

## Files and documents
- File reading and file writing methods operate on the files of the application. They do not touch files on the machine where the service runs.
- The bytes of a document are held in a PHP string. `convertHtml` gives back the PDF as such a string, and `addPdf` accepts one.
- A path is also a string, so the methods that read a file have names of their own: `convertFileToPdf`, `convertFileToPdfFile`, `addPdfFromFile`, `PdfEditor::fromFile`, `PdfTagger::fromFile`.
- A method whose name ends in `ToFile` writes its result to a path.

## Settings made on the service
Configure the license key, font registration and the converter's access to local files and to network hosts on the service, a single time, and not in the code. The `winnovative-pdf-next-self-hosted-service` skill explains how. There is no licensing call in the library. Documents carry a demo watermark when the service has no license key. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## Rules for the code you generate
- Use Composer to install `winnovative/next-client`, and import classes from the namespace `Winnovative\Next\Client`.
- Where a method expects a document, never give it a path. Call the file reading method instead, for example `addPdfFromFile` or `PdfEditor::fromFile`.
- Standard page sizes and named colors are static methods, so write `PdfPageSize::a4()` and `PdfColor::red()`.
- Configure the connection a single time when the application starts. Never add a licensing call and never make up an API key. If the service uses a key, read it from the environment.
- Option names, meanings and default values match the .NET library. Use the table above to translate the C# samples found in the other skills.
- Keep the service at the version of the library. An older service has no knowledge of operations introduced later, for instance the size reduction and the PDF/A conversion that came with 21.4.
- Never guess the name of a member. If the samples here and `references/examples.md` do not show a member, find it in the [PHP library API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-php/index.html) and link to it.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-php.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-php/index.html

## First Steps with Winnovative PDF Next in PHP

The 13 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-php.htm

## Code you can run

A single runnable program with the samples of this skill is at https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/php. The topic samples are available as files at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/getting-started-in-php
