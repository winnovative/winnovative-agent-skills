---
name: winnovative-pdf-next-python
description: "Call Winnovative PDF Next from Python code: installing the PyPI package, connecting to the Self-hosted Service, converting HTML, Word and Markdown to PDF and HTML to Markdown or to an image, how to create, edit, merge and split PDF documents, extracting text, rendering PDF pages to images, redaction, tagging a PDF, calls with asyncio and error handling; also how to make a PDF smaller and how to bring it to PDF/A."
---

# Winnovative PDF Next for Python applications

The `winnovative-next-client` package gives a Python application access to Winnovative PDF Next. Its classes mirror those of the .NET library: the options are identical and so are the results. Every component of Winnovative PDF Next is available through the library.

A Winnovative PDF Next Self-hosted Service must be running for the application to work. The user runs this program on their own machines, either as a Docker container or as an installation on Windows, Linux or macOS; the `winnovative-pdf-next-self-hosted-service` skill describes it. Both the library and the service stay on machines under the user's control, and the only address the library connects to is the one it receives.

## Installing the package
PyPI hosts the package. Its only dependency is the standard library of Python, and Python 3.8 or later is required.

```bash
pip install winnovative-next-client
```

The `winnovative_next_client` module contains the classes.

## The address of the service
The service address is configured a single time, at application startup. All converters and documents created after that point use this address. If the service was started on the same machine, it answers at `http://127.0.0.1:8460`. When an API key is used, build the connection as `ServiceConnection(address, api_key)`. The key must come from the environment and must never appear in the code.

These imports are shared by the samples in this skill. The service address is kept in the `address` variable.

```python
import asyncio
import os

from winnovative_next_client import (
    WinnovativeNextClientError, WinnovativeNextSourcePdfError, HtmlToImageConverter,
    HtmlToMarkdownConverter, HtmlToPdfConverter, ImageType, MarkdownToPdfConverter,
    PdfDocument, PdfEditor, PdfFontManager, PdfMerge, PdfOptimizer, PdfPageOrientation,
    PdfPageSize, PdfRedactor, PdfSplit, PdfStandard, PdfStandardConverter, PdfStandardFont,
    PdfTagger, PdfTextElement, PdfToImageConverter, PdfToMarkdownConverter, PdfToTextConverter,
    ServiceConnection, WordToPdfConverter)
```

```python
# once, when the application starts; the API key only when the service has one
api_key = os.environ.get("WINNOVATIVE_API_KEY")
ServiceConnection.set_default(ServiceConnection(address, api_key))
```

## How classes and members are named
Class names are identical to the .NET ones. Property and method names are lower case with underscores.

| C# | Python |
|---|---|
| Class: `new HtmlToPdfConverter()` | `HtmlToPdfConverter()` |
| Property: `converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4` | `converter.pdf_document_options.pdf_page_size = PdfPageSize.A4` |
| Method: `ConvertUrl(url)` | `convert_url(url)` |
| Method, asynchronous: `ConvertUrlAsync(url)` | `await convert_url_async(url)` |
| Enumeration member: `PdfPageOrientation.Landscape` | `PdfPageOrientation.Landscape` |
| Standard size of a page: `PdfPageSize.A4` | `PdfPageSize.A4` |
| Element: `new PdfTextElement(text, font)` | `PdfTextElement(text=text, font=font)` |

Options keep the meaning and the default values they have in the .NET library. The documentation and the other skills in this repository describe them. For a side by side view of the naming rules in every language, open the `winnovative-pdf-next-client-libraries` skill.

## HTML to PDF
Use the `HtmlToPdfConverter` class for an HTML string or a web page. Before converting, set the document options, for example the header and footer, the orientation and the size of the page.

```python
converter = HtmlToPdfConverter()
options = converter.pdf_document_options
options.pdf_page_size = PdfPageSize.A4
options.pdf_page_orientation = PdfPageOrientation.Landscape
options.pdf_html_footer.html = "Page {page_number} of {total_pages}"

# a web page, by URL
converter.convert_url_to_file("https://www.winnovative-software.com", "page.pdf")

# an HTML string, with the base URL of its images and CSS
pdf = converter.convert_html("<h1>Hello World</h1>", "https://www.winnovative-software.com")
```

## Password protection of a PDF
A converter has security options, and the password needed to open the resulting PDF document is one of them. Page margins belong to the document options.

```python
protected = HtmlToPdfConverter()
protected.pdf_document_options.top_margin = 20
protected.pdf_security_options.user_password = "user"
protected.convert_html_to_file("<h1>Confidential</h1>", None, "protected.pdf")
```

## Word, Excel, RTF and Markdown to PDF
Either a file or the content of a file can be converted with the `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter` and `MarkdownToPdfConverter` classes.

```python
# a Word document; ExcelToPdfConverter is used the same way
WordToPdfConverter().convert_to_pdf_file("contract.docx", "contract.pdf")

# a Markdown string
notes = MarkdownToPdfConverter().convert_string_to_pdf("# Notes\n\nCreated from **Markdown**.")
```

## HTML to Markdown and HTML to image
To get Markdown out of an HTML string or a web page, use the `HtmlToMarkdownConverter` class. To get a PNG, JPEG or WebP image, use the `HtmlToImageConverter` class. Converters to Markdown also exist for Word, Excel, RTF and PDF documents.

```python
markdown = HtmlToMarkdownConverter().convert_url("https://www.winnovative-software.com")
```

```python
HtmlToImageConverter().convert_url_to_file("https://www.winnovative-software.com", ImageType.Png, "page.png")
```

## Creating and editing PDF documents
A new document is built from HTML, shapes, images and text with the `PdfDocument` class. For a PDF document that already exists, the `PdfEditor` class puts those same elements on its pages.

```python
document = PdfDocument()
font = PdfFontManager.create_standard_font(PdfStandardFont.Helvetica, 14)
document.add_text(PdfTextElement(text="Created from Python", font=font))
document.save_to_file("created.pdf")
```

```python
editor = PdfEditor("page.pdf")
pages = editor.page_count
editor.add_text(1, PdfTextElement(text="Reviewed", font=font))
editor.save_to_file("page-reviewed.pdf")
```

## Merging and splitting PDF documents
Use the `PdfMerge` class to join page ranges and whole PDF documents into a single document. Use the `PdfSplit` class to divide a document.

```python
merge = PdfMerge()
merge.add_pdf("page.pdf")
merge.add_pdf("contract.pdf")
merge.save_to_file("merged.pdf")
```

```python
with open("merged.pdf", "rb") as file:
    merged = file.read()
parts = PdfSplit(merged).split_by_page_count(2)
```

## Text and Markdown extracted from a PDF
To read what a PDF document says, use the `PdfToTextConverter` and `PdfToMarkdownConverter` classes.

```python
text = PdfToTextConverter().convert_to_text(merged)
markdown = PdfToMarkdownConverter().convert_to_markdown(merged)
```

## PDF pages to images
Each page of a PDF document becomes an image with the `PdfToImageConverter` class.

```python
# one image file for each page, named with the prefix and the page number; the folder must exist
os.makedirs("images", exist_ok=True)
PdfToImageConverter().convert_to_image_files(pdf, "images", "page")
```

## Redacting text of a PDF
With the `PdfRedactor` class a text is removed from a PDF document, and the saved document no longer contains the redacted text. The return value of the redaction method is the count of occurrences that were found.

```python
redactor = PdfRedactor(pdf)
found = redactor.redact_text("Hello World")
redactor.save_to_file("redacted.pdf")
```

## Accessibility tags for a PDF
PDF/UA requires a document structure. The `PdfTagger` class adds it to a PDF document that already exists.

```python
tagger = PdfTagger("created.pdf")
tagger.language = "en-US"
tagger.auto_tag()
tagger.save_to_file("created-tagged.pdf")
```

## Smaller PDF files and PDF/A
`PdfOptimizer` shrinks an existing PDF document and leaves the look of its pages untouched, and `PdfStandardConverter` brings an existing PDF document to PDF/A. Both report on their work in a result: the size before and the size after for the first, the issues still open after the conversion for the second.

```python
optimizer = PdfOptimizer()
optimizer.optimize_to_file("merged.pdf", "merged-small.pdf")
saved = optimizer.result.original_size - optimizer.result.optimized_size
```

```python
archiver = PdfStandardConverter()
archiver.pdf_standard = PdfStandard.PdfA2b
archiver.convert_to_file("created.pdf", "created-archive.pdf")
issues = archiver.result.remaining_issues
```

## Calls with asyncio
For asyncio code, each conversion method and each save method comes with a second version whose name has the `_async` suffix. A few methods that write their result to a file exist only in synchronous form; `convert_to_pdf_file` of `WordToPdfConverter` is an example.

```python
async def convert_two():
    first = HtmlToPdfConverter().convert_html_async("<h1>First</h1>")
    second = HtmlToPdfConverter().convert_html_async("<h1>Second</h1>")
    return await asyncio.gather(first, second)

first_pdf, second_pdf = asyncio.run(convert_two())
```

## Error handling
When a call fails, the library raises an `WinnovativeNextClientError`. It carries the error code, the HTTP status, the detail and the request identifier. The cause is named by a subclass, for example `WinnovativeNextRenderTimeoutError` or `WinnovativeNextSourcePdfError`. The `uploaded` variable in the sample contains the bytes of a file that the application received.

```python
try:
    text = PdfToTextConverter().convert_to_text(uploaded)
except WinnovativeNextSourcePdfError:
    print("The document is not a PDF or it cannot be opened")
except WinnovativeNextClientError as error:
    print(error.code, error.http_status, error.detail, error.request_id)
```

## Files and documents
- File reading and file writing methods operate on files of the application. They do not touch files on the machine where the service runs.
- A document is passed to a method either as its bytes or as a path: `PdfEditor("page.pdf")`, `PdfTagger("created.pdf")`, `merge.add_pdf("page.pdf")`, `PdfSplit(pdf_bytes)`.
- The result of a conversion to PDF is `bytes`. The result of a conversion to Markdown or text is `str`.

## Settings that belong to the service
Some settings are made a single time on the service and never in the code: the license key, font registration, and what the converter may access among local files and network hosts. The `winnovative-pdf-next-self-hosted-service` skill covers them. There is no licensing call in the library. If the service has no license key, a demo watermark appears on the documents. Sending local resources is unrelated to these settings: there the library reads a page from the application's own computer, together with the files it references, and puts them in the request.

## Rules for the code you generate
- The package to install is `winnovative-next-client`; the module to import from is `winnovative_next_client`.
- Class names and enumeration members are spelled as in .NET. Methods and properties are lower case with underscores.
- Outside asyncio code, do not call the `_async` methods. All other methods block until the answer of the service arrives.
- Configure the connection a single time, at startup. Never add a licensing call and never make up an API key. If the service uses a key, take it from the environment.
- Option names, meanings and default values match the .NET library, so the C# samples in the other skills can be translated using the table above.
- Keep the service at the version of the library. An older service has no knowledge of operations introduced later, for instance the size reduction and the PDF/A conversion that came with 21.4.
- Member names are never guessed. If neither the samples here nor `references/examples.md` show a member, find it in the [Python library API reference](https://www.winnovative-software.com/help/winnovative-pdf-next-client-python/index.html) and link to it.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-python.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-client-python/index.html

## Winnovative PDF Next in Python: Getting Started

The 13 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-python.htm

## Code that runs

A single runnable program with the samples of this skill is at https://github.com/winnovative/winnovative-next-samples/tree/main/service-clients/python. The topic samples are available as files at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples/getting-started-in-python
