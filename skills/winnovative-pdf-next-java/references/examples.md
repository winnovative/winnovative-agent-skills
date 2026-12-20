# Winnovative PDF Next in Java: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with Winnovative PDF Next in Java

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-java.htm

### Add the Library

```xml
<dependency>
    <groupId>com.winnovative-software</groupId>
    <artifactId>winnovative-next-client</artifactId>
    <version>21.4.1</version>
</dependency>
```

```groovy
implementation 'com.winnovative-software:winnovative-next-client:21.4.1'
```

### Set the Address of the Service

```java
import com.winnovative.next.client.*;

ServiceConnection.setDefault(
    new ServiceConnection("http://127.0.0.1:8460"));
```

### Convert HTML to PDF

```java
HtmlToPdfConverter converter = new HtmlToPdfConverter();
PdfDocumentOptions options = converter.getPdfDocumentOptions();
options.setPdfPageSize(PdfPageSize.A4);
options.getPdfHtmlFooter().setHtml("Page {page_number} of {total_pages}");

// a web page, by URL
converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
byte[] pdf = converter.convertHtml(
    "<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

### Convert a Page That Lives on Your Computer

```java
HtmlToPdfConverter converter = new HtmlToPdfConverter();
// Files of this computer are out of reach for the service. The option makes the library upload the page along
// with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
converter.setSendLocalResources(true);
converter.convertUrlToFile("/home/user/site/index.html", "site.pdf");
```

### Convert Word, Excel, RTF and Markdown to PDF

```java
WordToPdfConverter converter = new WordToPdfConverter();
converter.convertToPdfFile("contract.docx", "contract.pdf");
```

### Convert HTML to Markdown

```java
HtmlToMarkdownConverter converter = new HtmlToMarkdownConverter();
String markdown = converter.convertUrl("https://www.winnovative-software.com");
```

### Create a PDF Document

```java
try (PdfDocument document = new PdfDocument()) {
    PdfFont font = PdfFontManager.createStandardFont(
        PdfStandardFont.Helvetica, 14);
    document.addText(new PdfTextElement("Created from Java", font));
    document.saveToFile("created.pdf");
}
```

### Merge PDF Documents

```java
PdfMerge merge = new PdfMerge();
merge.addPdf("page.pdf");
merge.addPdf("contract.pdf");
merge.saveToFile("merged.pdf");
```

### Extract Text and Markdown from a PDF

```java
byte[] pdf = Files.readAllBytes(Paths.get("merged.pdf"));
String text = new PdfToTextConverter().convertToText(pdf);
String markdown = new PdfToMarkdownConverter().convertToMarkdown(pdf);
```

### Tag a PDF for Accessibility

```java
byte[] pdf = Files.readAllBytes(Paths.get("report.pdf"));
try (PdfTagger tagger = new PdfTagger(pdf)) {
    tagger.setLanguage("en-US");
    tagger.autoTag();
    tagger.saveToFile("report-tagged.pdf");
}
```

### Optimize, Archive and Inspect PDF Documents

```java
PdfOptimizer optimizer = new PdfOptimizer();
optimizer.optimizeToFile("merged.pdf", "merged-small.pdf");
System.out.println(optimizer.getResult().getOptimizedSize());
```

### Asynchronous Methods

```java
HtmlToPdfConverter converter = new HtmlToPdfConverter();
CompletableFuture<byte[]> future =
    converter.convertHtmlAsync("<h1>Hello World</h1>", null);
byte[] pdf = future.get();
```

### Handle the Errors

```java
try {
    String text = new PdfToTextConverter().convertToText(pdf);
} catch (WinnovativeNextSourcePdfException e) {
    // the document is not a PDF or it cannot be opened
} catch (WinnovativeNextClientException e) {
    System.err.println(e.getCode() + " " + e.getHttpStatus()
        + " " + e.getDetail() + " " + e.getRequestId());
}
```
