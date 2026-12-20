# Winnovative PDF Next in PHP: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with Winnovative PDF Next in PHP

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-php.htm

### Install the Package

```bash
composer require winnovative/next-client
```

### Set the Address of the Service

```php
use Winnovative\Next\Client\ServiceConnection;

ServiceConnection::setDefault(
    new ServiceConnection('http://127.0.0.1:8460'));
```

### Convert HTML to PDF

```php
use Winnovative\Next\Client\HtmlToPdfConverter;
use Winnovative\Next\Client\PdfPageSize;

$converter = new HtmlToPdfConverter();
$options = $converter->pdfDocumentOptions;
$options->pdfPageSize = PdfPageSize::a4();
$options->pdfHtmlFooter->html = 'Page {page_number} of {total_pages}';

// a web page, by URL
$converter->convertUrlToFile('https://www.winnovative-software.com', 'page.pdf');

// an HTML string, with the base URL of its images and CSS
$pdf = $converter->convertHtml(
    '<h1>Hello World</h1>', 'https://www.winnovative-software.com');
```

### Convert a Page That Lives on Your Computer

```php
$converter = new HtmlToPdfConverter();
// Files of this computer are out of reach for the service. The option makes the library upload the page along
// with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
$converter->sendLocalResources = true;
$converter->convertUrlToFile('/home/user/site/index.html', 'site.pdf');
```

### Convert Word, Excel, RTF and Markdown to PDF

```php
$converter = new WordToPdfConverter();
$converter->convertFileToPdfFile('contract.docx', 'contract.pdf');
```

### Convert HTML to Markdown

```php
$converter = new HtmlToMarkdownConverter();
$markdown = $converter->convertUrl('https://www.winnovative-software.com');
```

### Create a PDF Document

```php
$document = new PdfDocument();
$font = PdfFontManager::createStandardFont(
    PdfStandardFont::Helvetica, 14);
$document->addText(
    new PdfTextElement('Created from PHP', $font));
$document->saveToFile('created.pdf');
```

### Merge PDF Documents

```php
$merge = new PdfMerge();
$merge->addPdfFromFile('page.pdf');
$merge->addPdfFromFile('contract.pdf');
$merge->saveToFile('merged.pdf');
```

### Extract Text and Markdown from a PDF

```php
$pdf = file_get_contents('merged.pdf');
$text = (new PdfToTextConverter())->convertToText($pdf);
$markdown = (new PdfToMarkdownConverter())->convertToMarkdown($pdf);
```

### Tag a PDF for Accessibility

```php
$tagger = PdfTagger::fromFile('report.pdf');
$tagger->language = 'en-US';
$tagger->autoTag();
$tagger->saveToFile('report-tagged.pdf');
```

### Optimize, Archive and Inspect PDF Documents

```php
$optimizer = new PdfOptimizer();
$optimizer->optimizeFileToFile('merged.pdf', 'merged-small.pdf');
echo $optimizer->getResult()->optimizedSize;
```

### Documents and Files

```php
ServiceConnection::setDefault(
    new ServiceConnection($address, $apiKey, 600, true));
```

### Handle the Errors

```php
try {
    $text = (new PdfToTextConverter())->convertToText($pdf);
} catch (WinnovativeNextSourcePdfException $error) {
    // the document is not a PDF or it cannot be opened
    throw $error;
} catch (WinnovativeNextClientException $error) {
    echo $error->getErrorCode(), ' ', $error->getHttpStatus(), ' ',
        $error->getDetail(), ' ', $error->getRequestId();
}
```
