---
name: winnovative-pdf-next-go
description: "Call Winnovative PDF Next from Go code: how to add the Go module and connect to the Self-hosted Service, convert HTML, Word and Markdown to PDF, convert HTML to Markdown and to image, create, edit, merge and split PDF documents, extract text, render PDF to images, redact, tag PDF, cancel with a context and handle errors; also how to make a PDF smaller and how to bring it to PDF/A."
---

# Winnovative PDF Next for Go applications

The `github.com/winnovative/winnovative-next-client-go/v21` module gives a Go application access to Winnovative PDF Next. Its types mirror those of the .NET library: identical options, identical results. Every component of Winnovative PDF Next is available through this library.

A Winnovative PDF Next Self-hosted Service must be running for the application to work. The user runs this program on machines of their own, either installed on Windows, Linux or macOS or as a Docker container; the `winnovative-pdf-next-self-hosted-service` skill describes it. Both the library and the service stay on machines under the user's control, and the one address the library connects to is the address you give it.

## Adding the module
The library ships as a Go module with no dependency beyond the standard library. Go 1.24 or later is required.

```bash
go get github.com/winnovative/winnovative-next-client-go/v21
```

All types belong to the `winnovativenext` package. Each sample in this skill is written as the body of a function whose return value is an error.

## Configuring the service address
Give the library the service address a single time, at application startup. All converters and documents created after that point use this address. If the service runs on the same machine, it answers at `http://127.0.0.1:8460`. `NewServiceConnection` takes the API key as its second argument; leave it empty when the service has no key. The key must come from the environment and must never appear in the code.

The imports below are the ones used by the samples in this skill. The service address is stored in the `address` variable.

```go
import (
	"context"
	"errors"
	"fmt"
	"os"
	"time"

	"github.com/winnovative/winnovative-next-client-go/v21/winnovativenext"
)
```

```go
// once, when the application starts; the API key is empty when the service has none
apiKey := os.Getenv("WINNOVATIVE_API_KEY")
winnovativenext.SetDefaultConnection(winnovativenext.NewServiceConnection(address, apiKey))
```

## How types and members are named
Go types and members carry the same names as the .NET classes and their members. Create a type with its constructor function, because that function applies the defaults of the .NET library, while a struct literal leaves them out. Enumeration members and standard page sizes exist as constants and values whose names begin with the type name. Where .NET has optional parameters, Go takes all of them, for example `CreateStandardFont(font, size, style, color)`.

| C# form | Go form |
|---|---|
| Class, `new HtmlToPdfConverter()` | `winnovativenext.NewHtmlToPdfConverter()` |
| Property, `converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4` | `converter.PdfDocumentOptions.PdfPageSize = winnovativenext.PdfPageSizeA4` |
| Method, `ConvertUrl(url)` | `ConvertUrl(url)`, with an error as an extra return value |
| Asynchronous method, `ConvertUrlAsync(url)` | `ConvertUrlContext(ctx, url)` |
| An enumeration member, `PdfPageOrientation.Landscape` | The constant `winnovativenext.PdfPageOrientationLandscape` |
| One of the standard page sizes, `PdfPageSize.A4` | `winnovativenext.PdfPageSizeA4` |
| A constructor that takes arguments, `new PdfTextElement(text, font)` | A function with its own name, `winnovativenext.NewPdfTextElementWithFont(text, font)` |
| `using (var tagger = new PdfTagger(...))` | `defer tagger.Dispose()` |

What the options are called, what they mean and which defaults they have is taken unchanged from the .NET library; the documentation and the other skills in this repository describe them. For a side by side view of the naming rules in every language, read the `winnovative-pdf-next-client-libraries` skill.

## HTML to PDF conversion
Use the `HtmlToPdfConverter` type for an HTML string or a web page. Set the document options before you convert; they include the header and footer, the orientation and the page size.

```go
converter := winnovativenext.NewHtmlToPdfConverter()
options := converter.PdfDocumentOptions
options.PdfPageSize = winnovativenext.PdfPageSizeA4
options.PdfPageOrientation = winnovativenext.PdfPageOrientationLandscape
options.PdfHtmlFooter.Html = "Page {page_number} of {total_pages}"

// a web page, by URL
if err := converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf"); err != nil {
	return err
}

// an HTML string, with the base URL of its images and CSS
pdf, err := converter.ConvertHtml("<h1>Hello World</h1>", "https://www.winnovative-software.com")
if err != nil {
	return err
}
```

## Password protection of a PDF
A converter has security options, and through them you choose the password a reader needs in order to open the PDF document that the converter produces. Page margins belong to the document options.

```go
protected := winnovativenext.NewHtmlToPdfConverter()
protected.PdfDocumentOptions.TopMargin = 20
protected.PdfSecurityOptions.UserPassword = "user"
if err := protected.ConvertHtmlToFile("<h1>Confidential</h1>", "", "protected.pdf"); err != nil {
	return err
}
```

## Word, Excel, RTF and Markdown to PDF conversion
A file, or the content of a file, is converted by one of the `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` and `MarkdownToPdfConverter` types.

```go
// a Word document; ExcelToPdfConverter is used the same way
word := winnovativenext.NewWordToPdfConverter()
if err := word.ConvertFileToPdfFile("contract.docx", "contract.pdf"); err != nil {
	return err
}

// a Markdown string; the second argument is the base URL of its images
notes, err := winnovativenext.NewMarkdownToPdfConverter().ConvertStringToPdf("# Notes\n\nCreated from **Markdown**.", "")
if err != nil {
	return err
}
```

## HTML to Markdown and HTML to an image
For Markdown output from an HTML string or a web page use the `HtmlToMarkdownConverter` type; for a WebP, JPEG or PNG image of the same input use the `HtmlToImageConverter` type. Converters to Markdown also exist for PDF, RTF, Excel and Word documents.

```go
pageMarkdown, err := winnovativenext.NewHtmlToMarkdownConverter().ConvertUrl("https://www.winnovative-software.com")
if err != nil {
	return err
}
```

```go
toImage := winnovativenext.NewHtmlToImageConverter()
if err := toImage.ConvertUrlToFile("https://www.winnovative-software.com", winnovativenext.ImageTypePng, "page.png"); err != nil {
	return err
}
```

## Creating and editing a PDF document
With the `PdfDocument` type you build a new document out of HTML, shapes, images and text. With the `PdfEditor` type you place those same elements on pages of a PDF document that already exists.

```go
document := winnovativenext.NewPdfDocument(winnovativenext.NewPdfDocumentCreateSettings())
font := winnovativenext.PdfFontManager.CreateStandardFont(winnovativenext.PdfStandardFontHelvetica, 14,
	winnovativenext.PdfFontStyleNormal, winnovativenext.PdfColorBlack)
document.AddText(winnovativenext.NewPdfTextElementWithFont("Created from Go", font))
if err := document.SaveToFile("created.pdf"); err != nil {
	return err
}
```

```go
// the second argument is the password of the document, empty when it has none
editor, err := winnovativenext.NewPdfEditorFromFile("page.pdf", "")
if err != nil {
	return err
}
pages, err := editor.PageCount()
if err != nil {
	return err
}
editor.AddText(1, winnovativenext.NewPdfTextElementWithFont("Reviewed", font))
if err := editor.SaveToFile("page-reviewed.pdf"); err != nil {
	return err
}
```

## Merging and splitting PDF documents
To join page ranges and whole PDF documents into a single document use the `PdfMerge` type. To divide a document use the `PdfSplit` type.

```go
merge := winnovativenext.NewPdfMerge()
if _, err := merge.AddPdfFromFile("page.pdf", ""); err != nil {
	return err
}
if _, err := merge.AddPdfFromFile("contract.pdf", ""); err != nil {
	return err
}
if err := merge.SaveToFile("merged.pdf"); err != nil {
	return err
}
```

```go
merged, err := os.ReadFile("merged.pdf")
if err != nil {
	return err
}
split, err := winnovativenext.NewPdfSplit(merged, "")
if err != nil {
	return err
}
parts, err := split.SplitByPageCount(2)
if err != nil {
	return err
}
```

## Text and Markdown extraction from a PDF
Reading the text out of a PDF document is the job of the `PdfToTextConverter` and `PdfToMarkdownConverter` types.

```go
text, err := winnovativenext.NewPdfToTextConverter().ConvertToText(merged)
if err != nil {
	return err
}
markdown, err := winnovativenext.NewPdfToMarkdownConverter().ConvertToMarkdown(merged)
if err != nil {
	return err
}
```

## PDF pages to images
Images of the pages in a PDF document are produced by the `PdfToImageConverter` type.

```go
// one image file for each page, named with the prefix and the page number; the folder must exist
if err := os.MkdirAll("images", 0o755); err != nil {
	return err
}
if err := winnovativenext.NewPdfToImageConverter().ConvertToImageFiles(pdf, "images", "page"); err != nil {
	return err
}
```

## Text redaction in a PDF
Use the `PdfRedactor` type to take a text out of a PDF document. After the save, the document no longer contains the redacted text. The return value of the redaction method is the count of occurrences that were found.

```go
redactor, err := winnovativenext.NewPdfRedactor(pdf, "")
if err != nil {
	return err
}
defer redactor.Dispose()
// the second and the third argument: match the case, match whole words
found, err := redactor.RedactText("Hello World", false, false)
if err != nil {
	return err
}
if err := redactor.SaveToFile("redacted.pdf"); err != nil {
	return err
}
```

## Accessibility tagging of a PDF
PDF/UA requires a document structure, and the `PdfTagger` type adds that structure to a PDF document that already exists.

```go
tagger, err := winnovativenext.NewPdfTaggerFromFile("created.pdf", "")
if err != nil {
	return err
}
defer tagger.Dispose()
tagger.Language = "en-US"
if err := tagger.AutoTag(); err != nil {
	return err
}
if err := tagger.SaveToFile("created-tagged.pdf"); err != nil {
	return err
}
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```go
optimizer := winnovativenext.NewPdfOptimizer()
if err := optimizer.OptimizeFileToFile("merged.pdf", "merged-small.pdf", ""); err != nil {
	return err
}
saved := optimizer.Result().OriginalSize - optimizer.Result().OptimizedSize
```

```go
archiver := winnovativenext.NewPdfStandardConverter()
archiver.PdfStandard = winnovativenext.PdfStandardPdfA2b
if err := archiver.ConvertFileToFile("created.pdf", "created-archive.pdf", ""); err != nil {
	return err
}
issues := archiver.Result().RemainingIssues
```

## Deadlines and cancellation
Each method that sends a request to the service, whether a conversion, a save or another operation, comes with a second form named with the `Context` suffix; `ConvertHtmlContext`, `ConvertToPdfContext` and `SaveContext` are examples. That form accepts a `context.Context` as the first argument. The call stops when the context is cancelled or when its deadline passes. No second form of this kind exists for methods that read or write a file, for example `ConvertFileToPdfFile` and `SaveToFile`.

```go
// the conversion ends when the context is cancelled or its deadline is reached
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
report, err := winnovativenext.NewHtmlToPdfConverter().ConvertHtmlContext(ctx, "<h1>Hello World</h1>", "")
if err != nil {
	return err
}
```

## Error handling
The last value returned by any method that calls the service is an error. When a call fails, that error is a `*ServiceError` carrying the error code, the HTTP status, the detail and the request identifier. It wraps a category that names the cause, for instance `ErrRenderTimeout` or `ErrSourcePdf`. The `uploaded` variable in the sample contains the bytes of a file that the application received.

```go
_, err = winnovativenext.NewPdfToTextConverter().ConvertToText(uploaded)
var serviceError *winnovativenext.ServiceError
switch {
case errors.Is(err, winnovativenext.ErrSourcePdf):
	fmt.Println("The document is not a PDF or it cannot be opened")
case errors.As(err, &serviceError):
	fmt.Println(serviceError.Code, serviceError.HTTPStatus, serviceError.Detail, serviceError.RequestID)
case err != nil:
	return err
}
```

## Files and documents
- File reading and writing methods operate on files of the application. They do not touch files on the machine where the service runs.
- A `[]byte` represents a document. Functions and methods that read from a file say so in their name: `ConvertFileToPdfFile`, `AddPdfFromFile(path, password)`, `NewPdfEditorFromFile(path, password)`, `NewPdfTaggerFromFile(path, password)`.
- These functions take the document password as an argument. Pass an empty value if the document has no password.

## Settings that belong to the service
The following are configured a single time on the service and never in the code: the license key, the font registration, and the converter's access to local files and to network hosts. The `winnovative-pdf-next-self-hosted-service` skill explains them. No licensing call exists in the library. If the service has no license key, a demo watermark appears on the documents. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## Rules when generating code
- The import is `github.com/winnovative/winnovative-next-client-go/v21/winnovativenext`. Note that `/v21` is the last part of the module path.
- Never build a type from a struct literal; call its `New...` function.
- A service call returns an error and so does a function that reads or writes a file: check that error each time.
- Configure the connection a single time when the application starts. Leave out any licensing call and never make up an API key. If the service uses a key, take it from the environment.
- Use the table above to translate the C# samples found in the other skills, since the names, the meaning and the defaults of the options match the .NET library.
- Keep the service at the version of the library. An older service has no knowledge of operations introduced later, for instance the size reduction and the PDF/A conversion that came with 21.4.
- Member names are never guessed. If the samples here and `references/examples.md` do not show a member, find it in the [Go library API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-go/index.html) and add a link to it.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-go.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-go/index.html

## First steps with Winnovative PDF Next in Go

`references/examples.md` holds the 14 samples that belong to this topic, each one in full.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-go.htm

## Code you can run

A single runnable program that contains the samples of this skill: https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/go. Separate files with the samples of the topic: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/getting-started-in-go
