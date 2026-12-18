---
name: winnovative-pdf-next-pdf-edit
description: "Edit a PDF that already exists in .NET using PdfEditor from Winnovative PDF Next: place text, images, shapes, HTML content, HTML rendered as an image, pages taken from other PDFs and HTML templates on the loaded pages, then insert, move, rotate or remove pages, append blank pages, flatten and save the result. Suited to stamping, watermarking and post-processing work; how the media, crop, bleed, trim and art boxes of a page are set."
---

# Winnovative PDF Next: changing a PDF that already exists

Use the `PdfEditor` class to put new content into an existing PDF while the remainder of the document stays untouched. Create the editor from the bytes of the source PDF or from its file path; a password can be passed as well. The editor takes over the page geometry of the source document and the standard which that document claims. The dedicated Add methods place content at absolute coordinates in a page; their first argument is always the number of the target page. When rendered content does not fit in the space available, the engine creates a new page automatically. Call `PdfEditor.Save` to obtain the modified PDF.

The types are in the `Winnovative.Pdf.Next` namespace. Pick the single NuGet package that matches the target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, and install it.

## Types in this skill

- **`PdfEditor`**: Edits PDF documents that already exist. It adds HTML content, text, images and shapes, form fields and annotations, fills the form fields already present...
- **`PdfPageBox`**: The boxes of a PDF page, each one describing an area of it

This skill covers 2 types with 79 public members. `references/api.md` holds the full list of members
together with their shipped summaries. Never guess a member name that is missing from that list.

Other skills describe further work done with `PdfEditor`. Signing a document that exists, adding signature
fields and adding long-term validation data are in `winnovative-pdf-next-security-signatures`. Embedding an
electronic invoice in a PDF/A-3 document is in `winnovative-pdf-next-electronic-invoices`. Filling, flattening
and adding form fields through `Form` and `AddFormField` is in `winnovative-pdf-next-pdf-forms`. Editing the
bookmarks and the open action through `Bookmarks` and `OpenAction` is in `winnovative-pdf-next-bookmarks-and-toc`.

| What to do | Member to use |
|---|---|
| Get the page count | `PageCount` |
| Append an empty page sized like the last page or as specified | `AddPage()`, `AddPage(pageSize, orientation)` |
| Insert pages, move them or remove them | `InsertPage`, `MovePage`, `RemovePage`, `RemovePages("2,4-")` |
| Turn a page | `RotatePage(page, degrees)` is relative to the current rotation, while `SetPageRotation(page, rotation)` replaces it |
| Render HTML as text and vectors, starting at a position and continuing on the following pages | `AddHtml(pageNumber, PdfHtmlElement)` |
| Draw HTML rendered as an image | `AddHtmlImage(pageNumber, PdfHtmlImageElement)` |
| Draw a page taken from another PDF on a page | `AddPdfPage(pageNumber, PdfPageElement)` |
| Turn the form fields into static content and leave no form | `Flatten = true` |
| Set document information, viewer preferences and security for the saved document | `PdfDocumentInfo`, `PdfViewerPreferences`, `PdfSecurityOptions` |
| Read those values back from the loaded document | `DocumentInfo`, `ViewerPreferencesInfo`, `SecurityInfo`, `SignatureInfo` |

The numbering of pages is 1-based. The editor performs the page operations first and adds content to the affected
pages afterwards. Bookmarks and an open action that were set in the editor still point to the same pages.

## Adding Text to an Existing PDF

### Opening the Source PDF

```csharp
string password = string.IsNullOrEmpty(ownerPassword) ? userPassword : ownerPassword;
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, password);
```

### AddText, the Page Cursor and Flow over Several Pages

```csharp
PdfTextElement element = new PdfTextElement(text, font) { X = 0, Y = crtYPos, Width = contentWidth };
var info = pdfEditor.AddText(currentPage, element);
currentPage = info.LastPageRectangle.PageNumber;        // follow the engine if it overflowed
crtYPos = (int)info.LastPageRectangle.Bounds.Bottom + ySeparator;
```

The 4 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-text-to-existing-pdf.htm

## Adding Images to an Existing PDF

The 1 sample for this topic is complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-images-to-existing-pdf.htm

## Adding Shapes to an Existing PDF

The 1 sample for this topic is complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-shapes-to-existing-pdf.htm

## Adding Polylines, Polygons and Paths to an Existing PDF

The 1 sample for this topic is complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-paths-and-polygons-to-existing-pdf.htm

## Adding HTML to an Existing PDF

To render HTML content in the pages of a loaded document, call `PdfEditor.AddHtml(Int32, PdfHtmlElement)` on the `PdfEditor` object, or `PdfEditor.AddHtmlAsync(Int32, PdfHtmlElement, CancellationToken)` for an asynchronous call. Both receive the number of the page in which the content begins and a `PdfHtmlElement`, which is the element this topic describes. The element gives the start position, measured from the top left corner of the page. Content that does not fit goes on to the following pages, where it is laid out between the continuation margins set on the element. Links and form fields found in the content are preserved. The HTML headings produce an outline, and this outline is added to the bookmarks of the document. If the document is tagged, as a PDF/UA document is, the engine renders the content according to the standard of that document and adds the structure of the content to the document's structure tree.

### Placement, Width and Continuation

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

PdfHtmlElement htmlElement = new PdfHtmlElement(htmlString, baseUrl)
{
    X = 36,
    Y = 120,
    Width = 523,
    // The pages where the content continues are inserted after the first page
    InsertContinuationPages = true,
    ContinuationTopMargin = 72,
    ContinuationBottomMargin = 72
};
PdfHtmlRenderInfo htmlRenderInfo = pdfEditor.AddHtml(1, htmlElement);

// The elements added after the content go below it, in its last page
int lastPage = htmlRenderInfo.LastPageNumber;
float crtYPos = htmlRenderInfo.LastPageRectangle.Bounds.Bottom + 15;
```

### Settings of the Converter and Positions of Elements

```csharp
htmlElement.Converter.MediaType = "print";
htmlElement.Converter.PdfDocumentOptions.GenerateDocumentOutline = true;
htmlElement.HtmlElementsInfoSelector = "h1, h2";

PdfHtmlRenderInfo htmlRenderInfo = pdfEditor.AddHtml(1, htmlElement);
foreach (HtmlElementInfo elementInfo in htmlRenderInfo.HtmlElementsInfo.Elements)
{
    foreach (PdfRenderedRectangle rectangle in elementInfo.RenderedRectangles)
        Console.WriteLine("{0} on page {1} at {2}", elementInfo.TagName, rectangle.PageNumber, rectangle.Bounds);
}
```

The 4 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-html-to-existing-pdf.htm

## Adding HTML as an Image to an Existing PDF

Call `PdfEditor.AddHtmlImage(Int32, PdfHtmlImageElement)` to have `PdfEditor` render an HTML document as an image inside a page of the loaded document. The arguments are the number of the page that receives the drawing and a `PdfHtmlImageElement`, the element covered by this topic. When a document is edited, the element is positioned from the top left corner of the page. An image that is wider than the space up to the right edge of the page is reduced in scale until it ends at that edge.

### An Image That Continues on the Following Pages

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

int pageNumber = pdfEditor.AddPage();
PdfHtmlImageElement htmlImage = new PdfHtmlImageElement(htmlCode, baseUrl)
{
    X = 36,
    Y = 72,
    Resolution = 150,
    ContinueOnNextPage = true,
    // The pages where the image continues are inserted after the current page
    InsertContinuationPages = true,
    ContinuationTopMargin = 36,
    ContinuationBottomMargin = 36
};
PdfImageRenderInfo htmlImageInfo = pdfEditor.AddHtmlImage(pageNumber, htmlImage);

byte[] outPdfBuffer = pdfEditor.Save();
```

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-html-as-image-to-existing-pdf.htm

## Adding Pages from Other PDF Documents to an Existing PDF

With `PdfEditor.AddPdfPage(Int32, PdfPageElement)` a `PdfEditor` object draws one page of a different PDF document on the pages of the document it has loaded. Pass the number of the destination page and a `PdfPageElement`, which is the element this topic explains. You can leave the drawn page at its own size or have it scaled so that it fits a width and a height you give. Rotation around a pivot point and an opacity value are also available. If the annotations are included, the edited page receives the links and the form fields of the page that was drawn.

### Drawing a Page on the Edited Pages

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

for (int pageNumber = 1; pageNumber <= pdfEditor.PageCount; pageNumber++)
{
    // The letterhead page under the content of each page, at its own size
    PdfPageElement pageElement = new PdfPageElement(letterheadPdfBytes, 1)
    {
        X = 0,
        Y = 0,
        Opacity = 1,
        RenderUnderContent = true,
        IncludeAnnotations = true
    };
    PdfElementRenderInfo renderInfo = pdfEditor.AddPdfPage(pageNumber, pageElement);
}

byte[] outPdfBuffer = pdfEditor.Save();
```

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-pdf-pages-to-existing-pdf.htm

## Appending, Inserting, Moving, Rotating and Removing PDF Pages

Page-level changes to an existing PDF document are also made with `PdfEditor`. Blank pages can be appended after the last page or inserted at a chosen position, and pages can be moved to a different position, rotated or removed. None of these operations alters the content, the links or the bookmarks that the existing pages already have.

### Appending and Inserting Pages

```csharp
// Insert a blank page of the chosen size before the first page. The existing pages
// are shifted and keep their content, links and bookmarks
int coverPageNumber = pdfEditor.InsertPage(1, PdfPageSize.A4, PdfPageOrientation.Portrait);

// Add a blank page at the end of the document, with the size of the last page
int lastPageNumber = pdfEditor.AddPage();
```

### Moving Pages

```csharp
// Move a page to another position; the pages in between are shifted
pdfEditor.MovePage(movePageNumber, moveToPageNumber);
```

### Rotating Pages

```csharp
// Rotate the page clockwise by a multiple of 90 degrees. The rotation is added to the
// current rotation of the page; SetPageRotation would set an absolute rotation instead.
// A page is rotated before content is added to it
pdfEditor.RotatePage(rotatePageNumber, 90);

// A note at the bottom of the rotated page, placed in the page as it is displayed:
// a rotation of 90 or 270 degrees swaps its width and height
PdfPageInfo rotatedPageInfo = pdfEditor.GetPdfPageInfo(rotatePageNumber);
bool turned = rotatedPageInfo.Rotation % 180 != 0;
float displayedWidth = turned ? rotatedPageInfo.PageSize.Height : rotatedPageInfo.PageSize.Width;
float displayedHeight = turned ? rotatedPageInfo.PageSize.Width : rotatedPageInfo.PageSize.Height;
PdfTextElement rotatedPageText = new PdfTextElement("This page was rotated by 90 degrees", noteFont)
{
    X = 36,
    Y = displayedHeight - 60,
    Width = displayedWidth - 72
};
pdfEditor.AddText(rotatePageNumber, rotatedPageText);
```

### Removing Pages

```csharp
// The pages are removed first, so the ranges refer to the pages of the loaded document. The
// ranges are 1-based, for example "2,4-5" or "3-" for the pages from the third one to the end
pdfEditor.RemovePages("2,4-5");
```

The 5 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-insert-move-rotate-and-remove-pdf-pages.htm

## Page boxes of an existing PDF

A box of a page is set, or removed, with `PdfEditor.SetPageBox`. The box is named by a `PdfPageBox` value, which is `MediaBox`, `CropBox`, `BleedBox`, `TrimBox` or `ArtBox`. Give the rectangle as a `PdfRectangleF` in points. It is measured from the top left corner of the media box, with the page not yet rotated, exactly as `GetPdfPageInfo` reports the boxes. Passing null takes the box away. Page content stays as it is. The media box and the crop box of a page have to be set ahead of any content that the editor adds to that page.

### Set or Remove a Box

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

PdfRectangleF mediaBox = pdfEditor.GetPdfPageInfo(1).MediaBox;

// The rectangle is measured from the top left corner of the media box
pdfEditor.SetPageBox(1, PdfPageBox.CropBox, new PdfRectangleF(0, 0, mediaBox.Width, mediaBox.Height / 2));

byte[] outPdfBytes = pdfEditor.Save();
```

### Set or Remove a Box

```csharp
// The page is displayed again with its whole media box
pdfEditor.SetPageBox(1, PdfPageBox.CropBox, null);
```

The 3 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/set-page-boxes-of-existing-pdf.htm

## Rules for all the samples in this skill

- A converter instance can be used only once. Each conversion needs its own new converter, because
  calling the same instance a second time throws an exception.
- Assign the static field `Licensing.LicenseKey` a single time in each process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
