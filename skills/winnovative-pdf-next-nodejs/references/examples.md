# Winnovative PDF Next in Node.js: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with Winnovative PDF Next in Node.js

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-nodejs.htm

### Install the Package

```bash
npm install @winnovative/next-client
```

### Set the Address of the Service

```javascript
import { ServiceConnection } from "@winnovative/next-client";

ServiceConnection.setDefault(
    new ServiceConnection("http://127.0.0.1:8460"));
```

### Convert HTML to PDF

```javascript
import { HtmlToPdfConverter, PdfPageSize } from "@winnovative/next-client";

const converter = new HtmlToPdfConverter();
converter.pdfDocumentOptions.pdfPageSize = PdfPageSize.A4;
converter.pdfDocumentOptions.pdfHtmlFooter.html =
    "Page {page_number} of {total_pages}";

// a web page, by URL
await converter.convertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
const pdf = await converter.convertHtml(
    "<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

### Convert a Page That Lives on Your Computer

```javascript
// Files of this computer are out of reach for the service. The option makes the library upload the page along
// with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
const converter = new HtmlToPdfConverter({ sendLocalResources: true });
await converter.convertUrlToFile("/home/user/site/index.html", "site.pdf");
```

### Convert Word, Excel, RTF and Markdown to PDF

```javascript
const converter = new WordToPdfConverter();
await converter.convertToPdfFile("contract.docx", "contract.pdf");
```

### Convert HTML to Markdown

```javascript
const converter = new HtmlToMarkdownConverter();
const markdown = await converter.convertUrl("https://www.winnovative-software.com");
```

### Create a PDF Document

```javascript
const document = new PdfDocument();
const font = PdfFontManager.createStandardFont("Helvetica", 14);
document.addText({ text: "Created from Node.js", font });
await document.saveToFile("created.pdf");
```

### Merge PDF Documents

```javascript
const merge = new PdfMerge();
await merge.addPdf("page.pdf");
await merge.addPdf("contract.pdf");
await merge.saveToFile("merged.pdf");
```

### Extract Text and Markdown from a PDF

```javascript
const pdf = await readFile("merged.pdf");
const text = await new PdfToTextConverter().convertToText(pdf);
const markdown = await new PdfToMarkdownConverter().convertToMarkdown(pdf);
```

### Tag a PDF for Accessibility

```javascript
const tagger = new PdfTagger("report.pdf");
tagger.language = "en-US";
await tagger.autoTag();
await tagger.saveToFile("report-tagged.pdf");
```

### Optimize, Archive and Inspect PDF Documents

```javascript
const optimizer = new PdfOptimizer();
await optimizer.optimizeToFile("merged.pdf", "merged-small.pdf");
console.log(optimizer.result.originalSize, optimizer.result.optimizedSize);
```

### Asynchronous Methods

```javascript
const converter = new HtmlToPdfConverter();
const pdf = await converter.convertHtml("<h1>Hello World</h1>");
```

### Handle the Errors

```javascript
try {
    const text = await new PdfToTextConverter().convertToText(pdf);
} catch (error) {
    if (error instanceof WinnovativeNextSourcePdfError) {
        // the document is not a PDF or it cannot be opened
    } else if (error instanceof WinnovativeNextClientError) {
        console.error(error.code, error.httpStatus, error.detail, error.requestId);
    } else {
        throw error;
    }
}
```
