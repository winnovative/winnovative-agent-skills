---
name: winnovative-pdf-next-page-setup
description: "Set the PDF page size and the way the HTML is laid out and scaled on that page using the layout methods of Winnovative PDF Next: FitBrowserWindowToPage (the layout a new converter starts with, a 1024 pixel window on A4), LayoutAtPageWidth, PrintLikeChrome, SinglePageOfWidth and PageWidthFromBrowserWindow. Also covers the browser window width and the zoom, a window that follows content wider than the page and the zoom that is drawn, a single page holding all the content, margins, @page rules, page breaks, the media type and table headers that repeat."
---

# Winnovative PDF Next: setting up and scaling the page

Three things are set by the layout methods of the `HtmlToPdfConverter` class: how large the PDF page is, how wide the HTML layout is and at which scale that layout is drawn on the page. There is one method for each kind of document. Call the method and then convert. At the moment the PDF is generated, the converter works out the layout width and the scale from the page size, the orientation and the margins that are in effect.

The types are in the `Winnovative.Pdf.Next` namespace. Pick the single NuGet package that matches the target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, and install it.

## Types in this skill

- **`PageLayoutMethod`**: Names the layout method, which determines the way HTML is arranged on the PDF page
- **`PdfPageSize`**: A class that holds the size of a PDF page
- **`PdfPageOrientation`**: An enumeration of the orientations that the pages of a PDF document can have
- **`PdfMargins`**: A class for the document margins that PDF pages use

This skill covers 4 types with 45 public members. `references/api.md` holds the full list of members
together with their shipped summaries. Never guess a member name that is missing from that list.

For a letterhead or a cover, set `PdfDocumentOptions.FirstPageTopMargin` to a top margin, in points, that applies to the
first page only. Its default is a negative value, which leaves the first page with the same top margin as the other pages.

## Setting Up and Scaling the Page in HTML to PDF

### FitBrowserWindowToPage

```csharp
// A4 portrait, the desktop layout of the page scaled to the page width: the settings of a new converter
converter.FitBrowserWindowToPage(PdfPageSize.A4);

// Letter landscape, a 1280 pixel window
converter.FitBrowserWindowToPage(PdfPageSize.Letter, PdfPageOrientation.Landscape, 1280);
```

### LayoutAtPageWidth

```csharp
// An invoice template designed for A4
converter.LayoutAtPageWidth(PdfPageSize.A4);

// A template whose @page rule sets the paper size
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, preferCssPageSize: true);

// A template with a print style sheet
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, mediaType: "print");

// A web page laid out at the width of a landscape page
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Landscape);
```

### PrintLikeChrome

```csharp
// The same as converter.PrintLikeChrome(PdfPageSize.Letter)
converter.PdfDocumentOptions.LeftMargin = 28;
converter.PdfDocumentOptions.RightMargin = 28;
converter.PdfDocumentOptions.TopMargin = 28;
converter.PdfDocumentOptions.BottomMargin = 28;
converter.PdfDocumentOptions.PrintBackgrounds = false;
converter.LayoutAtPageWidth(PdfPageSize.Letter, PdfPageOrientation.Portrait, false, "print");
```

### SinglePageOfWidth

```csharp
// A receipt for 80 mm paper, 5 mm margins
converter.SinglePageOfWidth(227, 14);
```

### PageWidthFromBrowserWindow

```csharp
// A 768 point wide page (1024 pixels), the content drawn 1:1, paginated at the A4 height
converter.PageWidthFromBrowserWindow();

// The whole page on one PDF page
converter.PageWidthFromBrowserWindow(1024, singlePage: true);
```

### All the Content on One PDF Page

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// The page width follows the viewer width, the page height follows the content
converter.PageWidthFromBrowserWindow(1024, singlePage: true);

byte[] pdf = converter.ConvertUrl(url);

// The same settings made one by one
converter.HtmlViewerWidth = 1024;
converter.PdfDocumentOptions.AutoResizePdfPageWidth = true;
converter.PdfDocumentOptions.AutoResizePdfPageHeight = true;
```

### The Desktop Layout of a Web Page on A4 or Letter

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// A4 portrait page, the 1024 pixel browser window scaled to it
converter.FitBrowserWindowToPage(PdfPageSize.A4);

byte[] pdf = converter.ConvertUrl("https://www.winnovative-software.com");

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Portrait;
// Lay the page out at 793 / 0.7747 = 1024 pixels and draw it at 77.47 percent
converter.HtmlViewerZoom = 77.47;
converter.HtmlViewerWidth = 1024;
```

### An HTML Template Made to Match the Paper Size

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// Margins in points; a @page rule in the template overrides them
converter.PdfDocumentOptions.LeftMargin = 36;
converter.PdfDocumentOptions.RightMargin = 36;
converter.PdfDocumentOptions.TopMargin = 36;
converter.PdfDocumentOptions.BottomMargin = 36;

// The exact page size, the template laid out at the page width with its print style sheet;
// preferCssPageSize lets a @page { size } rule in the template decide the page size
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, preferCssPageSize: true, mediaType: "print");

byte[] pdf = converter.ConvertHtml(invoiceHtml, baseUrl);

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.AutoResizePdfPageHeight = false;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
converter.MediaType = "print";
// Viewer width equal to the content width: (595 - 72) * 4 / 3 = 697 pixels
converter.HtmlViewerWidth = 697;
converter.PdfDocumentOptions.PreferCssPageSize = true;
```

### Converting an HTML Page at Its Exact Size in Pixels

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// The page width follows a 1000 pixel window: 1000 * 0.75 = 750 points
converter.PageWidthFromBrowserWindow(1000);

// A4 height for each page; PageWidthFromBrowserWindow(1000, singlePage: true) gives one page instead
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;

byte[] pdf = converter.ConvertUrl(url);

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = true;
converter.HtmlViewerWidth = 1000;
```

### A Landscape Page for a Wide Table

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// A4 landscape, the HTML laid out at its 1123 pixel content width
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Landscape);

// A table built for 1280 pixels: a 1280 pixel window scaled to the page, zoom 87.71
// converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape, 1280);

byte[] pdf = converter.ConvertUrl(url);
```

### Output That Matches Save as PDF in Chrome

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

converter.PrintLikeChrome(PdfPageSize.A4);

byte[] pdf = converter.ConvertUrl(url);

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
// Chrome prints with 1 cm margins, print media type and no backgrounds
converter.PdfDocumentOptions.LeftMargin = 28;
converter.PdfDocumentOptions.RightMargin = 28;
converter.PdfDocumentOptions.TopMargin = 28;
converter.PdfDocumentOptions.BottomMargin = 28;
converter.MediaType = "print";
converter.PdfDocumentOptions.PrintBackgrounds = false;
// Viewer width equal to the content width: (595 - 56) * 4 / 3, rounded down = 718 pixels
converter.HtmlViewerWidth = 718;
```

### The Mobile Layout of a Page

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// A phone window of 412 pixels enlarged to an A4 page
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 412);

byte[] pdf = converter.ConvertUrl(url);

// The same settings made one by one
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.PdfPageSize = PdfPageSize.A4;
// Lay the page out at 793 / 1.9256 = 412 pixels and draw it at 192.56 percent
converter.HtmlViewerZoom = 192.56;
converter.HtmlViewerWidth = 412;
```

### A Receipt on a Single Page with a Fixed Width

```csharp
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// One page 227 points (80 mm) wide with 14 point (5 mm) margins, as tall as the content
converter.SinglePageOfWidth(227, 14);

byte[] pdf = converter.ConvertHtml(receiptHtml, baseUrl);

// The same settings made one by one: 5 mm margins are 14 points
converter.PdfDocumentOptions.LeftMargin = 14;
converter.PdfDocumentOptions.RightMargin = 14;
converter.PdfDocumentOptions.TopMargin = 14;
converter.PdfDocumentOptions.BottomMargin = 14;
converter.PdfDocumentOptions.PdfPageSize = new PdfPageSize(227, 227);
converter.PdfDocumentOptions.AutoResizePdfPageWidth = false;
converter.PdfDocumentOptions.AutoResizePdfPageHeight = true;
// the content width in pixels: (227 - 2 * 14) * 4 / 3, rounded down
converter.HtmlViewerWidth = 265;
converter.HtmlViewerZoom = 100;
```

### Setting Options After a Layout Method Call

```csharp
// A4 landscape in the default layout, with margins set after the call:
// the zoom is computed for the landscape page and the margins
converter.FitBrowserWindowToPage(PdfPageSize.A4);
converter.PdfDocumentOptions.PdfPageOrientation = PdfPageOrientation.Landscape;
converter.PdfDocumentOptions.LeftMargin = 36;
converter.PdfDocumentOptions.RightMargin = 36;

// Setting the zoom ends the automatic layout: the page is laid out for zoom 90, whatever its size
converter.HtmlViewerZoom = 90;
```

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-pdf-page-setup-and-scaling.htm

## Forcing Page Breaks in the PDF with CSS in the HTML

To force a page break in the PDF, put the CSS attribute page-break-before:always or page-break-after:always in the style of an HTML element. With page-break-before:always the break comes immediately ahead of the place in the PDF page where the element would normally be rendered. With page-break-after:always the break comes immediately behind that place.

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/insert-page-breaks-in-pdf-using-css.htm

## Keeping Page Breaks Out of HTML Elements with CSS

The CSS attribute page-break-inside:avoid, placed in the style of an HTML element, keeps page breaks from falling inside that element when it is rendered to PDF. When an element with this attribute would normally be rendered on two PDF pages, the converter tries to move its rendering to the start of the next PDF page.

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/avoid-page-break-inside-elements-uising-css.htm

## Choosing the Screen or Print Media Type

An HTML document can use @media rules to give each media type its own styles. A screen style may have background colors and images, for example, while the print style leaves them out so that less ink is used. Set the `HtmlToPdfConverter.MediaType` property to tell Winnovative HTML to PDF Converter which media type the HTML document is rendered for.

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-media-type-for-screen-or-print.htm

## Repeating the Header and Footer of an HTML Table on PDF Pages

When the `PdfDocumentOptions.RepeatTableHeaderFooter` property of the Winnovative PDF Next HTML to PDF Converter is turned on, the header (thead) and footer (tfoot) sections of an HTML table are repeated automatically on every page during the conversion from HTML to PDF. Long tables that run over several pages benefit most, because their headers and footers stay visible all through the document. The property is false by default. Reach the `PdfDocumentOptions` object through the `HtmlToPdfConverter.PdfDocumentOptions` property.

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/repeat-html-table-header-and-footer-in-pdf.htm

## Rules for all the samples in this skill

- A converter instance can be used only once. Each conversion needs its own new converter, because
  calling the same instance a second time throws an exception.
- Assign the static field `Licensing.LicenseKey` a single time in each process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
