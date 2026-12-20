# Winnovative PDF Next in Python: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with Winnovative PDF Next in Python

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-in-python.htm

### Install the Package

```bash
pip install winnovative-next-client
```

### Set the Address of the Service

```python
from winnovative_next_client import ServiceConnection

ServiceConnection.set_default(
    ServiceConnection("http://127.0.0.1:8460"))
```

### Convert HTML to PDF

```python
from winnovative_next_client import HtmlToPdfConverter, PdfPageSize

converter = HtmlToPdfConverter()
options = converter.pdf_document_options
options.pdf_page_size = PdfPageSize.A4
options.pdf_html_footer.html = "Page {page_number} of {total_pages}"

# a web page, by URL
converter.convert_url_to_file("https://www.winnovative-software.com", "page.pdf")

# an HTML string, with the base URL of its images and CSS
pdf = converter.convert_html(
    "<h1>Hello World</h1>", "https://www.winnovative-software.com")
```

### Convert a Page That Lives on Your Computer

```python
converter = HtmlToPdfConverter()
# Files of this computer are out of reach for the service. The option makes the library upload the page along
# with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
converter.send_local_resources = True
converter.convert_url_to_file("/home/user/site/index.html", "site.pdf")
```

### Convert Word, Excel, RTF and Markdown to PDF

```python
converter = WordToPdfConverter()
converter.convert_to_pdf_file("contract.docx", "contract.pdf")
```

### Convert HTML to Markdown

```python
converter = HtmlToMarkdownConverter()
markdown = converter.convert_url("https://www.winnovative-software.com")
```

### Create a PDF Document

```python
document = PdfDocument()
font = PdfFontManager.create_standard_font(
    PdfStandardFont.Helvetica, 14)
document.add_text(
    PdfTextElement(text="Created from Python", font=font))
document.save_to_file("created.pdf")
```

### Merge PDF Documents

```python
merge = PdfMerge()
merge.add_pdf("page.pdf")
merge.add_pdf("contract.pdf")
merge.save_to_file("merged.pdf")
```

### Extract Text and Markdown from a PDF

```python
with open("merged.pdf", "rb") as file:
    pdf = file.read()
text = PdfToTextConverter().convert_to_text(pdf)
markdown = PdfToMarkdownConverter().convert_to_markdown(pdf)
```

### Tag a PDF for Accessibility

```python
with open("report.pdf", "rb") as file:
    tagger = PdfTagger(file.read())
tagger.language = "en-US"
tagger.auto_tag()
tagger.save_to_file("report-tagged.pdf")
```

### Optimize, Archive and Inspect PDF Documents

```python
optimizer = PdfOptimizer()
optimizer.optimize_to_file("merged.pdf", "merged-small.pdf")
print(optimizer.result.original_size, optimizer.result.optimized_size)
```

### Asynchronous Methods

```python
converter = HtmlToPdfConverter()
pdf = await converter.convert_html_async("<h1>Hello World</h1>")
```

### Handle the Errors

```python
try:
    text = PdfToTextConverter().convert_to_text(pdf)
except WinnovativeNextSourcePdfError:
    # the document is not a PDF or it cannot be opened
    raise
except WinnovativeNextClientError as error:
    print(error.code, error.http_status, error.detail, error.request_id)
```
