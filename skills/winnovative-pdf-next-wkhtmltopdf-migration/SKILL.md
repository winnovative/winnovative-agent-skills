---
name: winnovative-pdf-next-wkhtmltopdf-migration
description: "Move from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to Winnovative PDF Next in .NET: which HtmlToPdfConverter setting matches each wkhtmltopdf option, how to reproduce smart shrinking and zoom, how to set margins, how to write headers and footers with page numbers and no query string script, and what a current Chromium engine renders differently."
---

# Moving from wkhtmltopdf, DinkToPdf and Rotativa to Winnovative PDF Next

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Where this skill applies

Use it when the application runs wkhtmltopdf as a process, or reaches its library through a .NET
wrapper: DinkToPdf, Rotativa, TuesPechkin or Pechkin. These share one WebKit rendering engine,
which is why the option map below serves every one of them. The engine of Winnovative PDF Next is a
current Chromium delivered inside the NuGet package. A method call returns the PDF as a byte array.

## A method call replaces the process

```csharp
using Winnovative.Pdf.Next;

// wkhtmltopdf --page-size A4 --margin-top 10mm --margin-bottom 10mm
//             --margin-left 10mm --margin-right 10mm https://www.example.com out.pdf
var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.LeftMargin = 28;    // 10 mm in points
converter.PdfDocumentOptions.RightMargin = 28;
converter.PdfDocumentOptions.TopMargin = 28;
converter.PdfDocumentOptions.BottomMargin = 28;

// A4 laid out 896 pixels wide and drawn at 80 percent, as wkhtmltopdf does with smart shrinking
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 896);

byte[] pdf = converter.ConvertUrl("https://www.example.com");
File.WriteAllBytes("out.pdf", pdf);
```

## Coming from DinkToPdf or Rotativa

Turn the global settings into page layout calls and the object settings into converter properties.
Replace the header settings with an HTML template holding page number variables.

```csharp
var converter = new HtmlToPdfConverter();
converter.FitBrowserWindowToPage(PdfPageSize.A4);

var header = converter.PdfDocumentOptions.PdfHtmlHeader;
header.Html = "<div style=\"text-align:right\">Page {page_number} of {total_pages}</div>";

byte[] pdf = converter.ConvertHtml(html, baseUrl);
```

Where an ASP.NET Core action used a Rotativa `ViewAsPdf`, convert the view by its URL and send
the bytes back through `File(pdf, "application/pdf")`.

## Smart shrinking, margins and page size

By default wkhtmltopdf outputs A4, uses margins of 10 mm and has smart shrinking enabled, which means
a layout 896 pixels wide, drawn at 80 percent. By default a new Winnovative PDF Next converter outputs A4,
uses margins of 0 and makes the layout in a browser window of 1024 pixels, then scales it to the
width of the page. For each conversion moved from wkhtmltopdf, first set the margins. Then choose
the layout that yields the text size you want.

| wkhtmltopdf | Winnovative PDF Next | What you get on A4 when the margins are 10 mm |
| --- | --- | --- |
| smart shrinking enabled (the default) | `FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 896)` | layout of 896 pixels, then drawn at 80 percent |
| `--disable-smart-shrinking` | `LayoutAtPageWidth(PdfPageSize.A4)` | layout of 718 pixels (the width left between the margins), then drawn 1:1 |
| `--zoom 1.3` together with smart shrinking | `LayoutAtPageWidth(PdfPageSize.A4)` | the closest match for 689 pixels drawn at 104 percent |
| `--zoom 1.5 --disable-smart-shrinking` | `LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, zoom: 150)` | layout of 479 pixels, then drawn at 150 percent |
| `--page-width 200mm --page-height 300mm` | `PdfPageSize = new PdfPageSize(567, 850)` | a page of custom size, given in points |
| `--orientation Landscape` | pass the orientation to the layout method | |

Nothing is cut when content is wider than the page: it keeps its own layout width and is scaled until it fits.

## Map of the options

| wkhtmltopdf | Winnovative PDF Next |
| --- | --- |
| `--print-media-type` | `MediaType = "print"`; both tools use screen by default |
| `--no-background` | `PdfDocumentOptions.PrintBackgrounds = false` |
| `--javascript-delay 2000` | `ConversionDelay = 2`, a value in seconds |
| `--window-status done` | `TriggeringMode = TriggeringMode.Manual` while the page calls `winnovativeConverter_startConversion()`, or `WaitForSelector` set to the CSS selector of an element that the page adds once ready |
| `--run-script` | `ScriptToExecuteAfterLoad` |
| `--disable-javascript` | `JavaScriptEnabled = false` |
| `--no-stop-slow-scripts` | `NavigationTimeout`, whose default is 120 seconds |
| `--cookie name value` | `HttpRequestCookies.Add(name, value)` |
| `--custom-header name value` | `HttpRequestHeaders.Add(name, value)` |
| `--post name value` | `HttpPostFields.Add(name, value)` |
| `--username`, `--password` | `AuthenticationOptions.Username`, `AuthenticationOptions.Password` |
| `--enable-local-file-access` | `LocalFilesEnabled`, true unless changed; make it false when the HTML is not under your control |
| `--user-style-sheet file.css` | `ScriptToExecuteAfterLoad` that appends a style element as the last child of the head |
| `--title` | `PdfDocumentInfo.Title` |
| `--outline` | `PdfDocumentOptions.GenerateDocumentOutline = true` |
| `toc` object | `PdfDocumentOptions.TableOfContents`, which takes its style from CSS |
| `cover page.html` | the cover is a separate conversion that `PdfMerge` joins to the document |
| `--enable-forms` | `PdfDocumentOptions.GeneratePdfFormFields = true` |
| `--page-offset` | `PageNumberOffset` and `TotalPagesOffset` on the header or the footer |
| `thead` shown again on each page | `PdfDocumentOptions.RepeatTableHeaderFooter = true` |
| `--dpi`, `--image-dpi`, `--image-quality` | no equivalent: vector graphics and text are exact, image data is kept |

## Footers and headers

With wkhtmltopdf an HTML header receives `[page]` and `[topage]` as parameters in the query string,
and a script puts them into the page. Winnovative PDF Next needs no script: its header is an HTML
template where you type `{page_number}` and `{total_pages}` as they are.

```csharp
var converter = new HtmlToPdfConverter();
var header = converter.PdfDocumentOptions.PdfHtmlHeader;
header.Html = "<table style=\"width:100%;font:10pt Arial;border-bottom:1px solid #999\"><tr>" +
              "<td>Quarterly report</td>" +
              "<td style=\"text-align:right\">Page {page_number} of {total_pages}</td></tr></table>";
header.HtmlBaseUrl = "https://www.example.com";
header.Margins.Bottom = 14;   // --header-spacing 5
```

## Differences in rendering

- Chrome and the converter give the same result for flexbox, grid, CSS variables, ECMAScript 6 and later, and
  WOFF 2 fonts. Delete the workarounds that wkhtmltopdf required.
- Media queries of a page get the width of the browser window, 1024 pixels unless changed.
- `LoadLazyImages` is true by default, so images with lazy loading are fetched ahead of printing.

## Migration steps

1. Put a converter and a call to `ConvertUrl` or `ConvertHtml` where the process was started.
2. Give the margins in points, then pass the page size to `FitBrowserWindowToPage` or `LayoutAtPageWidth`.
3. Carry each option over to the property listed in the option map.
4. Write the HTML of the header and the footer again, using `{page_number}` and `{total_pages}`.
5. Place some documents from both tools next to each other and compare.

Full migration guide: https://www.winnovative-software.com/wkhtmltopdf-to-winnovative-migration

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.
