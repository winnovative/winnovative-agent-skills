---
name: winnovative-classic-to-next-migration
description: "Migrate .NET code from Winnovative Classic (Winnovative namespace) to Winnovative PDF Next by one of two routes: leave the Classic code unchanged on the Winnovative.HtmlToPdf platform packages, which run the Classic API on the Next engine on Windows, Linux and macOS and give access to the Next converter behind every Classic converter for PDF/UA and electronic invoices, or port to the Next API, with packages and namespace, license key, the full mapping of Classic page setup and scaling options to Next layout methods, the header and footer model, and differences in engine behaviour."
---

# Moving from Winnovative Classic to Winnovative PDF Next

Winnovative Classic and Winnovative PDF Next have the `HtmlToPdfConverter` class name, the conversion methods and most option names in common. Their rendering engines differ in how HTML is placed on the PDF page and in how headers and footers are described. A Classic integration therefore changes its output or its code in two areas, and this topic deals with both: page setup with its scaling rules, and headers and footers. For what changes in namespace, package and license key, see the Classic to Next migration guide on the website.

## The two migration routes

| | Option 1: the Classic code stays | Option 2: the code moves to the Next API |
|---|---|---|
| Packages | `Winnovative.HtmlToPdf.Windows`, `.Windows.Arm64`, `.Linux`, `.Linux.Arm64`, `.MacOS` | `Winnovative.Pdf.Next.HtmlToPdf.<Platform>` or `Winnovative.Pdf.Next.<Platform>` |
| Namespace used | `Winnovative`, as before | `Winnovative.Pdf.Next` |
| Code changes | none | the license key, the page sizing, headers, footers |
| Resulting PDF | Classic page layout that the Next engine renders | page model of Next |
| Options that are new (PDF/UA, PDF/A-3, electronic invoices, ...) | on the Next converter behind every Classic converter | set directly |
| Good fit for | a fast migration, PDF code scattered across many projects | code that is new, applications that will be developed further |

Windows, Linux (x64 and ARM64) and macOS (Apple Silicon) are supported by both options, and so is Azure App Service for Windows. The options can be mixed: Classic code and Next code each return plain PDF bytes and coexist in one application, so begin with option 1 and then port file after file. A single HTML to PDF license is valid for both.

## Option 1: Classic API on the platform packages

```bash
dotnet remove package Winnovative.HtmlToPdf
dotnet add package Winnovative.HtmlToPdf.Windows
```

```csharp
using Winnovative;   // unchanged

HtmlToPdfConverter converter = new HtmlToPdfConverter();
converter.LicenseKey = "your-license-key";

// The Next converter behind the Classic one, created for each conversion: options without a Classic counterpart
converter.NextConverterCreated += next =>
{
    next.PdfDocumentOptions.PdfStandard = Winnovative.Pdf.Next.PdfStandard.PdfUa1;
};

byte[] pdf = converter.ConvertUrl(url);
```

- No Classic class or member is missing, and the assembly is named `Winnovative.Classic.dll`. On `HtmlToPdfConverter` and `HtmlToImageConverter` the Next converter is available as `Next`, and `NextConverterCreated` is raised once they have created it.
- For several platforms, an application references two packages, such as `Winnovative.HtmlToPdf.Windows` plus `Winnovative.HtmlToPdf.Linux`. `Winnovative.HtmlToPdf` without a platform in its name remains the Classic engine on Windows.
- For an electronic invoice out of Classic code, the handler contains `next.PdfDocumentOptions.PdfStandard = Winnovative.Pdf.Next.PdfStandard.PdfA3b;` and `next.PdfDocumentOptions.AddElectronicInvoice(Winnovative.Pdf.Next.ElectronicInvoice.FromXml(xml));`.
- The print rendering of the page is what repeats table headers and footers: use `MediaType = "print"` together with `TableHeaderRepeatEnabled` or `TableFooterRepeatEnabled`.
- Options that only concern the Classic rendering engine can still be set, but do nothing. PDF/X (`PdfStandardSubset.Pdf_X_1a`), Flash content, and the gray scale and CMYK color spaces of `Document` are not produced by the Next engine.
- libgdiplus, the native library of System.Drawing, is required on Linux and macOS (`apt-get install libgdiplus`, `brew install mono-libgdiplus`) for fonts and images built from `System.Drawing` objects: a system font, a `System.Drawing.Image`, or an image returned by `HtmlToImageConverter`. Images passed by file path and fonts built from a file, from font data or from a standard font work without it.
- See the packages in use in the Classic demo application that runs on the Next engine: https://www.winnovative-software.com/downloaded?prodCode=winnovativePdfNextClassicOnNext. The code of this application is in the `classic-demo` folder of https://github.com/winnovative/winnovative-next-samples

## Option 2: porting the code to the Next API

Use the `Winnovative.Pdf.Next` namespace. The target platform needs a single NuGet package installed, such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

Before any change to option code, consult the complete property table in `references/option-map.md`.

### Unchanged parts
Kept as they are: `ConvertUrl`, `ConvertHtml(html, baseUrl)`, `...ToFile`, and the option groups (`PdfDocumentOptions`, `PdfSecurityOptions`, `PdfViewerPreferences`, `HtmlViewerWidth`, `ConversionDelay`, `NavigationTimeout`, `JavaScriptEnabled`, authentication, headers, cookies). One license is valid for Classic and for Next.

### Changed parts
1. **Namespace and package**: replace `Winnovative.HtmlToPdf` with `Winnovative.Pdf.Next.HtmlToPdf.<Platform>` and `using Winnovative;` with `using Winnovative.Pdf.Next;`. Apart from the HTML to PDF Converter, each Classic tool is a separate product with its own namespace, while all Next components are in a single namespace.
2. **The license key**: in place of the instance property `converter.LicenseKey = "..."`, assign the static `Licensing.LicenseKey = "..."` once in the process.
3. **Sizing of the page**: with `FitWidth`, true by default, Classic made the layout 1024 pixels wide and then reduced it to the page width. A newly created Next converter gives that result with `FitBrowserWindowToPage(PdfPageSize.A4)`: the layout uses a browser window of 1024 pixels and is drawn on A4 at 77.47 percent. Replace `FitWidth = false` plus `AutoSizePdfPage = true` with `PageWidthFromBrowserWindow()`, `StretchToFit` with a zoom over 100, and `SinglePage` with `PageWidthFromBrowserWindow(1024, singlePage: true)`. Nothing corresponds to `FitHeight`, `ClipHtmlView` or the destination rectangle. Use `PdfDocumentOptions.FirstPageTopMargin` for the `Y` offset that Classic applied on the first page. The page setup migration section of this skill has the whole mapping.
4. **Footers and headers**: Classic built `PdfHeaderOptions` out of `HtmlToPdfElement`, `TextElement` (`&p;`, `&P;`), `LineElement`, `HeaderHeight` and `HeaderBackColor`. In Next every header/footer is **a single HTML template**, set with `PdfDocumentOptions.PdfHtmlHeader.Html`/`HtmlSourceUrl`, `Height` or `AutoSizeContentHeight`, `{page_number}`/`{total_pages}`, `ShowInFirstPage`/`OddPages`/`EvenPages`, `ReserveSpaceAlways` and `AutoResizePdfMargins`. `PageNumberOffset`/`TotalPagesOffset` replace `PageNumberingStartIndex`, and the `ShowIn...` flags replace `PrepareRenderPdfPageEvent` (header on/off per page).
5. **Behaviour of the engine**: Chromium handles modern CSS/JS exactly like Chrome. It honours flexbox/grid/custom properties, ES2015+, and the `@page` and `break-*` rules. Line breaks and fonts match Chrome. Lazy images load unless configured otherwise. `LocalFilesEnabled`/`AllowInsecureContent` control local and mixed content. HTTP/2 and TLS 1.3 sites load directly.

### The code before and after
```csharp
// Classic
using Winnovative;
var c = new HtmlToPdfConverter();
c.LicenseKey = "...";
c.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
c.PdfDocumentOptions.FitWidth = true;
c.PdfFooterOptions.AddElement(new TextElement(0, 5, "Page &p; of &P;", font));
byte[] pdf = c.ConvertUrl(url);

// Next
using Winnovative.Pdf.Next;
Licensing.LicenseKey = "...";
var c = new HtmlToPdfConverter();
c.FitBrowserWindowToPage(PdfPageSize.A4);
c.PdfDocumentOptions.PdfHtmlFooter.Html = "<div style='font:9px Arial'>Page {page_number} of {total_pages}</div>";
c.PdfDocumentOptions.PdfHtmlFooter.Height = 30;
byte[] pdf = c.ConvertUrl(url);
```

### Steps
1. Choose option 1 or option 2. What follows applies to option 2.
2. Change the package and the `using` line, and set the license key through `Licensing.LicenseKey` during startup.
3. Run a build and correct each member that `option-map.md` flags.
4. Convert two or three representative documents. Get the page sizing right before porting the headers/footers.
5. Leave CSS for last, then remove the workarounds that the old engine needed.

For reference: https://www.winnovative-software.com/winnovative-classic-to-next-migration

## Migrate HTML to PDF Page Setup and Headers from Winnovative Classic

### The Classic Default: 1024 Pixel Layout Fitted to an A4 Page

```csharp
using Winnovative;

HtmlToPdfConverter converter = new HtmlToPdfConverter();
converter.LicenseKey = "...";

converter.HtmlViewerWidth = 1024;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.FitWidth = true;

byte[] pdf = converter.ConvertUrl(url);
```

```csharp
using Winnovative.Pdf.Next;

Licensing.LicenseKey = "...";
HtmlToPdfConverter converter = new HtmlToPdfConverter();

byte[] pdf = converter.ConvertUrl(url);

// The same settings made explicitly
converter.FitBrowserWindowToPage(PdfPageSize.A4);

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.HtmlViewerZoom = 77.47;
converter.HtmlViewerWidth = 1024;
```

### A Page with a Fixed Width Larger Than the Viewer

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// Same as Classic: A4 page, a 1600 pixel window scaled to it, drawn at 49.58 percent
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 1600);

// Or a 1200 point wide page with the content at 1:1
converter.PageWidthFromBrowserWindow(1600);
```

### AutoSizePdfPage and SinglePage

```csharp
// Classic
converter.PdfDocumentOptions.FitWidth = false;
converter.PdfDocumentOptions.AutoSizePdfPage = true;
converter.PdfDocumentOptions.SinglePage = true;

// Next
converter.PageWidthFromBrowserWindow(1024, singlePage: true);
```

### StretchToFit

```csharp
// Classic
converter.PdfDocumentOptions.FitWidth = true;
converter.PdfDocumentOptions.StretchToFit = true;

// Next: a 600 pixel window enlarged to the A4 page, drawn at 132 percent
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 600);
```

### A Header with HTML and Page Numbers

```csharp
using Winnovative;
using System.Drawing;

converter.PdfDocumentOptions.ShowHeader = true;
converter.PdfHeaderOptions.HeaderHeight = 60;
converter.PdfHeaderOptions.HeaderBackColor = Color.White;

HtmlToPdfElement headerHtml = new HtmlToPdfElement(headerHtmlUrl);
headerHtml.FitHeight = true;
converter.PdfHeaderOptions.AddElement(headerHtml);

float headerWidth = converter.PdfDocumentOptions.PdfPageSize.Width -
    converter.PdfDocumentOptions.LeftMargin - converter.PdfDocumentOptions.RightMargin;
LineElement headerLine = new LineElement(0, 59, headerWidth, 59);
headerLine.ForeColor = Color.Gray;
converter.PdfHeaderOptions.AddElement(headerLine);

converter.PdfDocumentOptions.ShowFooter = true;
converter.PdfFooterOptions.FooterHeight = 40;
TextElement footerText = new TextElement(0, 15, "Page &p; of &P;",
    new Font(new FontFamily("Times New Roman"), 10, GraphicsUnit.Point));
footerText.TextAlign = HorizontalTextAlign.Right;
converter.PdfFooterOptions.AddElement(footerText);
```

```csharp
using Winnovative.Pdf.Next;

PdfHtmlHeaderFooter header = converter.PdfDocumentOptions.PdfHtmlHeader;
header.HtmlSourceUrl = headerHtmlUrl;
header.Height = 60;
header.FitHeight = true;

PdfHtmlHeaderFooter footer = converter.PdfDocumentOptions.PdfHtmlFooter;
footer.Html = "<div style=\"font-family: 'Times New Roman'; font-size: 10pt; text-align: right\">" +
    "Page {page_number} of {total_pages}</div>";
footer.HtmlBaseUrl = baseUrl;
footer.Height = 40;
```

```html
<!DOCTYPE html>
<html>
<body style="margin: 0; background: white; border-bottom: 1px solid gray; font-family: Arial; font-size: 12pt">
    <div style="padding: 8px">Quarterly report</div>
</body>
</html>
```

The topic has 15 samples; their complete code is in `references/examples.md`.

The topic itself: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/migrate-html-to-pdf-from-classic.htm

## Rules valid for all samples in this skill

- A converter instance serves one conversion only. Each conversion needs a newly created converter, because calling the same instance a second time throws.
- The static field `Licensing.LicenseKey` gets its value one time in a process, before the first conversion.
- Each conversion method also has an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code that compiles

The samples above are available in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
