---
name: winnovative-pdf-next-pdf-create
description: "Create new PDF documents in .NET code using the Core PDF API of Winnovative PDF Next: the PdfDocument class, pages in any size, elements for text and images, HTML content that flows across pages, HTML drawn as an image, pages taken from other PDFs, shapes, lines, paths and polygons filled with a solid colour or a gradient, reusable templates, colours, alignment and rotation, plus the render info that each added element returns."
---

# Winnovative PDF Next: building PDF documents in code

A PDF document is built in code from text, images and other kinds of elements that you add to it. Save the result to memory or to a file; the PdfEditor component can process it further afterwards. Security features (encryption, permissions, a digital signature) can be applied to the generated PDF, and so can custom headers and footers and visual elements such as stamps and shapes.

The types are in the `Winnovative.Pdf.Next` namespace. Each target platform has its own NuGet package and you
install one of them, for example `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfDocument`**: A new PDF document that is built in memory
- **`PdfTextElement`**: A text block drawn in a PDF document. It can be positioned and styled, and it can continue over several pages
- **`PdfImageElement`**: An image drawn in a PDF document. It can be positioned, scaled and aligned
- **`PdfRectangleElement`**: A rectangle drawn in the PDF document. Coordinates are expressed in points, measured from the top left corner of the page content area...
- **`PdfRoundedRectangleElement`**: A rectangle whose corners are rounded, drawn in a PDF document. Coordinates are expressed in points, measured from the top left corner of the content...
- **`PdfCircleElement`**: A circle in a PDF document, given by the point at its center and by its radius. Coordinates are expressed in points, measured from the top left corner ...
- **`PdfEllipseElement`**: An ellipse in a PDF document. Until a rotation is applied, it is inscribed in a bounding rectangle aligned with the axes. Coordinates are expressed in...
- **`PdfArcElement`**: An elliptical arc in a PDF document. It is a part of the ellipse inscribed in the axis-aligned rectangle given by X, Y, Width ...
- **`PdfArcClosureType`**: The way an arc element is closed, and whether a fill can be applied to it
- **`PdfLineElement`**: A straight segment that joins two points in a PDF document. Coordinates are expressed in points, measured from the top left corner of the c...
- **`PdfPathElement`**: A general path made of move, line, cubic Bezier and close operations. Choose it when no dedicated shape element is expres...
- **`PdfPathOperation`**: One drawing operation that adds to the geometry of a PdfPathElement. Construct operations with the factory methods rather tha...
- **`PdfPathOperationType`**: The kind of operation that a PdfPathOperation stores
- **`PdfPolygonElement`**: A closed polygon that passes through a sequence of points in a PDF document. It accepts a stroke and a fill together. Coordinates are expressed in poin...
- **`PdfPolylineElement`**: An open polyline that passes through a sequence of points in a PDF document. It gets a stroke and no fill. Coordinates are expressed in points a...
- **`PdfLineStyle`**: How a stroked line looks: its width, its dash pattern, the shape of its endpoints and the join style at its corners
- **`PdfLineCapStyle`**: The shape drawn at each end of an open path that is stroked
- **`PdfLineDashStyle`**: The dash style applied when lines are rendered
- **`PdfLineJoinStyle`**: The shape drawn at a corner, where two segments of a stroked path meet
- **`PdfColor`**: A color for use in PDF content
- **`PdfColorModel`**: The color model that a color instance uses
- **`PdfElementHorizontalAlign`**: How a PDF element is aligned horizontally on a PDF page
- **`PdfElementVerticalAlign`**: How a PDF element is aligned vertically on a PDF page
- **`PdfTextAlignment`**: How text is aligned horizontally when it is rendered in a PDF document
- **`PdfTextDirection`**: Which way the text flows in the PDF
- **`PdfRotationPivot`**: The pivot point for the rotation of a PDF element, that is the fixed point the element turns around
- **`PdfPointF`**: A point in the public PDF coordinate space of the library
- **`PdfRectangle`**: Holds the coordinates of a rectangle
- **`PdfRectangleF`**: A rectangle in the PDF coordinate space of the library
- **`PdfQuadF`**: The four corners of a rectangle after transformation, in page space
- **`PdfElementRenderInfo`**: Metadata on the place where an element was rendered in the document. One entry of RenderedRectangles describes one occurrence on a specific page or...
- **`PdfTextRenderInfo`**: Metadata on where and how text was rendered across pages. Every page that received a portion of the text has a corresponding entry ...
- **`PdfTextPageRenderInfo`**: The render result of a text element for one page: the geometric rectangle on that specific page, with the portion of text drawn there...
- **`PdfImageRenderInfo`**: Metadata on how and where an image was rendered on a PDF page. It gives the axis-aligned bounding box as well as the rotated four-corner outl...
- **`PdfRenderedRectangle`**: One occurrence of an element on a PDF page. It holds the axis-aligned bounding rectangle, the rotated outline with four corners and the page ...
- **`PdfHtmlElement`**: HTML content drawn in the pages of a document. When the document is being created, the content begins at a position in the current page and flows to as man...
- **`PdfHtmlImageElement`**: HTML content drawn as an image in a PDF document. The HTML to Image converter of the element turns the HTML into an image, at th...
- **`PdfPageElement`**: A page from an existing PDF document, drawn in a page of the document that is being created or edited. It has a given position and size, an optional rotation and ...
- **`PdfHtmlRenderInfo`**: Tells where the content of a PdfHtmlElement was rendered in the document: which pages it occupies, what area it covers on each page and the positi...
- **`PdfContentRenderInfo`**: Tells where content flowing over one or more pages was rendered in the document: which pages it occupies and what area it covers on each page
- **`PdfGradientFill`**: A fill with a smooth change from one color to another across the bounds of a shape. Setting it on a shape replaces the fill color of that shape
- **`PdfGradientDirection`**: The direction of the color change of a gradient inside a shape
- **`PdfSizeF`**: A width and a height, as a size in points

This skill covers 43 types with 525 public members. `references/api.md` lists every member together with
its shipped summary. If a member name is not in that list, do not guess it.

To install only the Core PDF API, reference `Winnovative.Pdf.Next.Core.Windows` (x64 and ARM64), `Winnovative.Pdf.Next.Core.Linux` (x64 and
ARM64) or `Winnovative.Pdf.Next.Core.MacOS`, or take the `Winnovative.Pdf.Next.Core` metapackage, which brings all three. The full
packages already contain the Core PDF API.
Overview of the Core component: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/core-component.htm

Other skills describe the following members. See `winnovative-pdf-next-security-signatures` and
`winnovative-pdf-next-electronic-invoices` for `PdfDocument.DigitalSignature`, `PdfDocument.AddSignatureField` and
`PdfDocument.AddElectronicInvoice`, `winnovative-pdf-next-pdf-forms` for `PdfDocument.AddFormField`, and
`winnovative-pdf-next-bookmarks-and-toc` for `PdfDocument.Bookmarks`, `OpenAction` and `TableOfContents`.
The document converter packages (`winnovative-pdf-next-document-converters`) supply the extension methods `AddWord`,
`AddExcel`, `AddRtf` and `AddMarkdown`, which put Word, Excel, RTF and Markdown documents into a `PdfDocument`.

The kinds of content a page accepts, each with the method to call for it:

| What you add | Element class | Method to call |
|---|---|---|
| Text that continues across pages | `PdfTextElement` | `AddText` |
| An image | `PdfImageElement` (when `KeepAspectRatio` is false the image is stretched to the size you set) | `AddImage` |
| HTML kept as text and vector graphics, continuing across pages | `PdfHtmlElement` | `AddHtml`, `AddHtmlAsync` |
| HTML converted to an image | `PdfHtmlImageElement` | `AddHtmlImage` |
| One page taken from another PDF | `PdfPageElement` | `AddPdfPage` |
| Lines, shapes, polygons and paths | `PdfRectangleElement`, `PdfCircleElement`, `PdfPathElement`, ... | `AddRectangle`, `AddCircle`, `AddPath`, ... |
| A gradient that fills a shape | `PdfGradientFill` on `GradientFill` | the method of the shape |

Call `AddPage(pageSize, orientation)` to add a page with a size you choose. The call returns the page number, and
that size stays in effect for the pages you add afterwards. A `PdfTextElement` or a `PdfImageElement` that does not
fit goes on to the following pages. If `InsertContinuationPages` is true, new pages are inserted after the current
page for the remaining part, and `ContinuationTopMargin` and `ContinuationBottomMargin` apply to them. Use `Border`,
`BorderColor` and `BorderOpacity` to draw the outline of paths and closed shapes.

## Creating a PDF Document

### Create the Document, Render Elements and Save

```csharp
// Create a new PDF document with the default settings
using PdfDocument pdfDocument = new PdfDocument();
```

```csharp
PdfDocumentCreateSettings pdfCreateSettings = new PdfDocumentCreateSettings()
{
  PageSize = PdfPageSize.A4,
  PageOrientation = PdfPageOrientation.Portrait,
  Margins = new PdfMargins(36, 36, 36, 36)
};

// Create a new PDF document with the specified settings
using PdfDocument pdfDocument = new PdfDocument(pdfCreateSettings);
```

### Adding Pages

```csharp
// Add a new PDF page with current settings
pdfDocument.AddPage();
```

```csharp
// The margins of the pages added next
pdfDocument.Margins = new PdfMargins(100, 100, 100, 100);

// A landscape A4 page; the pages added next keep this size
pdfDocument.AddPage(PdfPageSize.A4, PdfPageOrientation.Landscape);
```

`references/examples.md` has the full code of all 11 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents.htm

## Text in PDF Documents

With the `PdfDocument` class you start from an empty PDF and put content elements into it. Its object-oriented API is small.

### Creating a Font

```csharp
// Bold italic green Courier at 16 points
PdfFont fontCourier = PdfFontManager.CreateStandardFont(
    PdfStandardFont.Courier, 16f,
    PdfFontStyle.Bold | PdfFontStyle.Italic,
    PdfColor.Green);
```

```csharp
string fontFilePath = Path.Combine(fontsPath, "DejaVuSerif.ttf");

// Load the font file into a base font (cached by physical path)
PdfBaseFont baseFont = PdfFontManager.CreateBaseFont(fontFilePath);

// Derive a styled PdfFont from the base font
PdfFont trueTypeFont = PdfFontManager.CreateFont(
    baseFont, 16f,
    PdfFontStyle.Normal, PdfColor.Black);
```

### The Text Element

```csharp
PdfTextElement pdfText = new PdfTextElement("The text element string", fontCourier)
{
    X = crtXPos,
    Y = crtYPos
};
```

### Highlighting the Background

```csharp
PdfTextElement highlighted = new PdfTextElement(text, bodyFont)
{
    X = 0, Y = crtYPos, Width = pdfDocument.ContentWidth,
    BackgroundColor = PdfColor.Yellow,
    BackgroundOpacity = 0.4f
};
pdfDocument.AddText(highlighted);
```

The 10 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-text.htm

## Images in PDF Documents

A PDF is built from nothing with the `PdfDocument` class, whose compact object-oriented API adds the content elements.

### The Image Element

```csharp
PdfImageElement pdfImage = new PdfImageElement(imagePath)
{
    X = crtXPos,
    Y = crtYPos
};
```

### Position and Scale

```csharp
string imagesPath = GetDemoImagesPath();

// Add a transparent PNG image with a custom width
PdfImageElement pdfPngImage = new PdfImageElement(
    Path.Combine(imagesPath, "transparent.png"))
{
    X = crtXPos,
    Y = crtYPos,
    Width = 150
};
```

### Rendering the Image

```csharp
PdfImageRenderInfo imageRenderInfo = pdfDocument.AddImage(pdfPngImage);

// Use the rendered geometry to position the next element
crtYPos = imageRenderInfo.BoundingBox.Bottom + ySeparator;
```

`references/examples.md` has the full code of the 5 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-images.htm

## Shapes in PDF Documents

Every common geometric primitive has its own element in the library. This keeps the calling code short, and such shapes go through the rendering pipeline more efficiently than the same shapes built from arbitrary paths.

The 2 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-shapes.htm

## Paths, Polygons and Polylines in PDF Documents

When a drawing needs more than a basic rectangle or circle, three vector primitives handle most cases. An open path made of straight pieces is drawn by `PdfPolylineElement`. A closed polygon given as a list of vertices is drawn by `PdfPolygonElement`. For any other path, `PdfPathElement` combines move, line and Bezier curve operations.

### Paths of Any Form

```csharp
PdfPathElement heart = new PdfPathElement
{
    FillColor = PdfColor.Crimson,
    FillOpacity = 0.8f,
    BorderColor = PdfColor.DarkRed,
    Border = new PdfLineStyle { LineWidth = 1.5f, LineJoin = PdfLineJoinStyle.Round }
};
heart
    .MoveTo(cx, cy + s * 0.25f)
    .CurveTo(cx - s * 0.55f, cy + s * 0.55f,
             cx - s * 1.10f, cy - s * 0.10f,
             cx, cy - s * 0.35f)
    .CurveTo(cx + s * 1.10f, cy - s * 0.10f,
             cx + s * 0.55f, cy + s * 0.55f,
             cx, cy + s * 0.25f)
    .Close();
pdfDocument.AddPath(heart);
```

`references/examples.md` has the full code of the 2 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-paths-and-polygons.htm

## HTML Content in PDF Documents

Use the `PdfHtmlElement` class to draw HTML content in the pages of a document that you build with `PdfDocument`. Rendering begins at a position in the current page, after the elements that were added earlier. The content is laid out within the document margins and continues on as many new pages as it requires. Elements that you add afterwards are placed on the last of those pages, under the rendered content. As with the HTML to PDF converter, you pass the HTML either as a string plus a base URL or as the URL of a page.

### Placement and Width

```csharp
PdfHtmlElement htmlElement = new PdfHtmlElement(htmlString, baseUrl)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0
};
PdfHtmlRenderInfo htmlRenderInfo = pdfDocument.AddHtml(htmlElement);

// The elements added after the content go below it, in its last page
crtYPos = htmlRenderInfo.LastPageRectangle.Bounds.Bottom + 15;
```

### Settings of the Converter

```csharp
htmlElement.Converter.MediaType = "print";
htmlElement.Converter.PdfDocumentOptions.GenerateDocumentOutline = true;
```

### Table of Contents

```csharp
pdfDocument.TableOfContents.Enabled = true;
pdfDocument.TableOfContents.Title = "Contents";
pdfDocument.AddHtml(new PdfHtmlElement(firstHtml, null));
pdfDocument.AddPage();
pdfDocument.AddHtml(new PdfHtmlElement(secondHtml, null));
byte[] pdf = pdfDocument.Save();
```

### Where the HTML Elements Were Rendered

```csharp
htmlElement.HtmlElementsInfoSelector = "h1, h2";
PdfHtmlRenderInfo htmlRenderInfo = pdfDocument.AddHtml(htmlElement);

foreach (HtmlElementInfo elementInfo in htmlRenderInfo.HtmlElementsInfo.Elements)
{
    foreach (PdfRenderedRectangle rectangle in elementInfo.RenderedRectangles)
        Console.WriteLine("{0} on page {1} at {2}", elementInfo.TagName, rectangle.PageNumber, rectangle.Bounds);
}
```

The 5 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-html-content.htm

## HTML as an Image in PDF Documents

Use the `PdfHtmlImageElement` class when an HTML document must appear as an image in the pages of a document that you build with `PdfDocument`. Pass the HTML as a page URL or as a string plus a base URL. The element has its own HTML to Image converter, and this converter captures the entire page at its content height. The image is placed at a position in the current page, after the elements that were added earlier. If the room left on the page is shorter than the image, the image goes on to the following pages. Anything added later is drawn under the image, on the last page it reached.

### Placement, Size and Resolution

```csharp
PdfHtmlImageElement htmlImage = new PdfHtmlImageElement(htmlCode, baseUrl)
{
    X = 0,
    Y = crtYPos,
    // 0 draws the image at the size of the content on screen, scaled down to the right margin when it is wider
    Width = 0,
    // 0 gives no height limit
    Height = 0,
    // The image has the same size in the page at any resolution; a higher resolution gives a sharper image
    Resolution = 150
};
htmlImage.Accessibility.AlternateText = "Sales table rendered from HTML";

PdfImageRenderInfo htmlImageInfo = pdfDocument.AddHtmlImage(htmlImage);
```

### Settings of the Converter

```csharp
htmlImage.Converter.HtmlViewerWidth = 1024;
htmlImage.Converter.MediaType = "print";
```

### Continuing the Image on the Following Pages

```csharp
htmlImage.ContinueOnNextPage = true;
PdfImageRenderInfo htmlImageInfo = pdfDocument.AddHtmlImage(htmlImage);

foreach (PdfRenderedRectangle part in htmlImageInfo.RenderedRectangles)
    Console.WriteLine("Page {0}: {1}", part.PageNumber, part.Bounds);

// The elements added after the image go below the part drawn on its last page
PdfRectangleF lastPart = htmlImageInfo.LastPageRectangle.VisibleBounds ?? htmlImageInfo.LastPageRectangle.Bounds;
crtYPos = lastPart.Bottom + 10;
```

`references/examples.md` has the full code of the 4 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-html-as-image.htm

## Pages of Other PDF Documents in a New Document

With the `PdfPageElement` class, one page from an existing PDF document is drawn inside a page of the document you are creating. You set its position, its size and its opacity, and you can rotate it. Content, fonts, images and vector graphics of the source page are preserved. Links and form fields are preserved if the annotations are included, and the structure is preserved if the two documents are both tagged. Add the element by calling `PdfDocument.AddPdfPage(PdfPageElement)`; the return value gives the rectangle that the drawn page occupies.

### Placement, Size and Rotation

```csharp
// The letterhead page covers the whole current page, under the content added later
PdfPageElement letterhead = new PdfPageElement(letterheadPath, 1)
{
    X = -margins.Left,
    Y = -margins.Top,
    RenderUnderContent = true
};
pdfDocument.AddPdfPage(letterhead);

// A page of another document scaled to fit a rectangle, keeping its proportions
PdfPageElement pageElement = new PdfPageElement(sourcePdfBytes, 2)
{
    X = 0,
    Y = crtYPos,
    Width = 150,
    Height = 210,
    Opacity = 1,
    RotationDegrees = 0,
    IncludeAnnotations = true
};
PdfElementRenderInfo renderInfo = pdfDocument.AddPdfPage(pageElement);
PdfRectangleF bounds = renderInfo.LastPageRectangle.Bounds;
```

The 2 samples that belong to this topic are given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-pdf-pages.htm

## Gradient Fills in PDF Documents

A linear gradient can replace the solid color as the paint of a shape in a PDF document. A `PdfGradientFill` object goes smoothly from its start color to its end color over the bounds of the shape. The `PdfGradientDirection` enumeration lists the directions the change can follow.

### Colors and Directions of a Gradient

```csharp
PdfRectangleElement rectangle = new PdfRectangleElement(0, 0, 110, 60)
{
    GradientFill = new PdfGradientFill(PdfColor.LightSkyBlue, PdfColor.DarkBlue, PdfGradientDirection.Horizontal),
    BorderColor = PdfColor.DarkBlue,
    Border = new PdfLineStyle { LineWidth = 1f }
};
pdfDocument.AddRectangle(rectangle);
```

### Using the Measured Text Width to Size Shapes

```csharp
// The width of the text written with the font gives the width of its badge
float textWidth = badgeFont.GetTextWidth("GRADIENT FILL");
float badgeWidth = textWidth + 2 * badgePadding;

pdfDocument.AddRoundedRectangle(new PdfRoundedRectangleElement(badgeX, badgeY, badgeWidth, badgeHeight, badgeHeight / 2)
{
    GradientFill = new PdfGradientFill(PdfColor.LightSkyBlue, PdfColor.DarkBlue, PdfGradientDirection.Vertical),
    BorderColor = PdfColor.DarkBlue,
    Border = new PdfLineStyle { LineWidth = 0.5f }
});

// The text is centered in the badge from the measured width
PdfTextElement badgeText = new PdfTextElement("GRADIENT FILL", badgeFont)
{
    X = badgeX + badgePadding,
    Y = badgeY + (badgeHeight - badgeFont.Size) / 2 - 1,
    Width = textWidth + 2
};
pdfDocument.AddText(badgeText);
```

`references/examples.md` has the full code of the 3 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-gradient-fills.htm

## Rules for all the samples in this skill

- A converter instance works for a single conversion only. Calling it a second time throws, so make a new
  converter each time you convert.
- Set the static field `Licensing.LicenseKey` once in each process, and do so before the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
