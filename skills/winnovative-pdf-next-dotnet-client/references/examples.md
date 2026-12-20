# Winnovative PDF Next: the .NET client: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Winnovative PDF Next Client for .NET

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/winnovative-pdf-next-client-for-dotnet.htm

### Use the Client

```bash
dotnet add package Winnovative.Pdf.Next.Client
```

```csharp
using Winnovative.Pdf.Next.Client;

ServiceConnection.Default =
    new ServiceConnection("http://127.0.0.1:8460");

var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.PdfHtmlFooter.Html =
    "Page {page_number} of {total_pages}";

// a web page, by URL
converter.ConvertUrlToFile("https://www.winnovative-software.com", "page.pdf");

// an HTML string, with the base URL of its images and CSS
byte[] pdf = converter.ConvertHtml(
    "<h1>Hello World</h1>", "https://www.winnovative-software.com");
```

### Convert a Page That Lives on Your Computer

```csharp
// Files of this computer are out of reach for the service. The option makes the library upload the page along
// with the CSS, image and font files it references by relative address, so turn it on for your own pages only.
var converter = new HtmlToPdfConverter { SendLocalResources = true };
converter.ConvertUrlToFile(@"C:\site\index.html", "Site.pdf");
```

### Optimize, Archive and Inspect PDF Documents

```csharp
var optimizer = new PdfOptimizer();
optimizer.OptimizeToFile("Merged.pdf", "Merged_Small.pdf", null);
Console.WriteLine($"{optimizer.Result.OriginalSize} bytes reduced to {optimizer.Result.OptimizedSize} bytes");
```
