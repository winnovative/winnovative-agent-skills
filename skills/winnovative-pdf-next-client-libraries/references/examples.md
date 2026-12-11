# Winnovative PDF Next in Java, Python, Node.js, PHP and Go: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Use the Code Samples of the Documentation in Java, Python, Node.js, PHP and Go

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/use-the-code-samples-in-other-languages.htm

### A Sample in Each Language

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
converter.PdfDocumentOptions.TopMargin = 20;
converter.PdfSecurityOptions.UserPassword = "user";
byte[] pdf = converter.ConvertUrl("https://www.winnovative-software.com");
```

```java
HtmlToPdfConverter converter = new HtmlToPdfConverter();
converter.getPdfDocumentOptions().setPdfPageSize(PdfPageSize.A4);
converter.getPdfDocumentOptions().setPdfPageOrientation(PdfPageOrientation.Landscape);
converter.getPdfDocumentOptions().setTopMargin(20);
converter.getPdfSecurityOptions().setUserPassword("user");
byte[] pdf = converter.convertUrl("https://www.winnovative-software.com");
```

```python
converter = HtmlToPdfConverter()
converter.pdf_document_options.pdf_page_size = PdfPageSize.A4
converter.pdf_document_options.pdf_page_orientation = PdfPageOrientation.Landscape
converter.pdf_document_options.top_margin = 20
converter.pdf_security_options.user_password = "user"
pdf = converter.convert_url("https://www.winnovative-software.com")
```

```javascript
const converter = new HtmlToPdfConverter();
converter.pdfDocumentOptions.pdfPageSize = PdfPageSize.A4;
converter.pdfDocumentOptions.pdfPageOrientation = "Landscape";
converter.pdfDocumentOptions.topMargin = 20;
converter.pdfSecurityOptions.userPassword = "user";
const pdf = await converter.convertUrl("https://www.winnovative-software.com");
```

```php
$converter = new HtmlToPdfConverter();
$converter->pdfDocumentOptions->pdfPageSize = PdfPageSize::a4();
$converter->pdfDocumentOptions->pdfPageOrientation = PdfPageOrientation::Landscape;
$converter->pdfDocumentOptions->topMargin = 20;
$converter->pdfSecurityOptions->userPassword = 'user';
$pdf = $converter->convertUrl('https://www.winnovative-software.com');
```

```go
converter := winnovativenext.NewHtmlToPdfConverter()
converter.PdfDocumentOptions.PdfPageSize = winnovativenext.PdfPageSizeA4
converter.PdfDocumentOptions.PdfPageOrientation = winnovativenext.PdfPageOrientationLandscape
converter.PdfDocumentOptions.TopMargin = 20
converter.PdfSecurityOptions.UserPassword = "user"
pdf, err := converter.ConvertUrl("https://www.winnovative-software.com")
```
