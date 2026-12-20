# Winnovative PDF Next in Go: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with Winnovative PDF Next in Go

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-go.htm

### Add the Module

```bash
go get github.com/winnovative/winnovative-next-client-go/v21
```

```go
import "github.com/winnovative/winnovative-next-client-go/v21/winnovativenext"
```

### Set the Address of the Service

```go
winnovativenext.SetDefaultConnection(
    winnovativenext.NewServiceConnection("http://127.0.0.1:8460", ""))
```

### Convert HTML to PDF

```go
converter := winnovativenext.NewHtmlToPdfConverter()
options := converter.PdfDocumentOptions
options.PdfPageSize = winnovativenext.PdfPageSizeA4
options.PdfHtmlFooter.Html = "Page {page_number} of {total_pages}"

// a web page, by URL
err := converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf")

// an HTML string, with the base URL of its images and CSS
pdf, err := converter.ConvertHtml(
    "<h1>Hello World</h1>", "https://www.winnovative-software.com")
```

### Convert a Page That Lives on Your Computer

```go
converter := winnovativenext.NewHtmlToPdfConverter()
// Files of this computer are out of reach for the service. The option makes the library upload the page along
// with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
converter.SendLocalResources = true
err := converter.ConvertUrlToFile("/home/user/site/index.html", "site.pdf")
```

### Convert Word, Excel, RTF and Markdown to PDF

```go
converter := winnovativenext.NewWordToPdfConverter()
err := converter.ConvertFileToPdfFile("contract.docx", "contract.pdf")
```

### Convert HTML to Markdown

```go
converter := winnovativenext.NewHtmlToMarkdownConverter()
markdown, err := converter.ConvertUrl("https://www.winnovative-software.com")
```

### Create a PDF Document

```go
document := winnovativenext.NewPdfDocument(
    winnovativenext.NewPdfDocumentCreateSettings())
font := winnovativenext.PdfFontManager.CreateStandardFont(
    winnovativenext.PdfStandardFontHelvetica, 14,
    winnovativenext.PdfFontStyleNormal, winnovativenext.PdfColorBlack)
document.AddText(
    winnovativenext.NewPdfTextElementWithFont("Created from Go", font))
err := document.SaveToFile("created.pdf")
```

### Merge PDF Documents

```go
merge := winnovativenext.NewPdfMerge()
merge.AddPdfFromFile("page.pdf", "")
merge.AddPdfFromFile("contract.pdf", "")
err := merge.SaveToFile("merged.pdf")
```

### Extract Text and Markdown from a PDF

```go
pdf, err := os.ReadFile("merged.pdf")
text, err := winnovativenext.NewPdfToTextConverter().ConvertToText(pdf)
markdown, err := winnovativenext.NewPdfToMarkdownConverter().ConvertToMarkdown(pdf)
```

### Tag a PDF for Accessibility

```go
tagger, err := winnovativenext.NewPdfTaggerFromFile("report.pdf", "")
defer tagger.Dispose()
tagger.Language = "en-US"
err = tagger.AutoTag()
err = tagger.SaveToFile("report-tagged.pdf")
```

### Optimize, Archive and Inspect PDF Documents

```go
optimizer := winnovativenext.NewPdfOptimizer()
err := optimizer.OptimizeFileToFile("merged.pdf", "merged-small.pdf", "")
fmt.Println(optimizer.Result().OriginalSize, optimizer.Result().OptimizedSize)
```

### Cancellation and Deadlines

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

converter := winnovativenext.NewHtmlToPdfConverter()
pdf, err := converter.ConvertHtmlContext(ctx, "<h1>Hello World</h1>", "")
```

### Handle the Errors

```go
text, err := winnovativenext.NewPdfToTextConverter().ConvertToText(pdf)
var serviceError *winnovativenext.ServiceError
switch {
case errors.Is(err, winnovativenext.ErrSourcePdf):
    // the document is not a PDF or it cannot be opened
case errors.As(err, &serviceError):
    fmt.Println(serviceError.Code, serviceError.HTTPStatus,
        serviceError.Detail, serviceError.RequestID)
}
```
