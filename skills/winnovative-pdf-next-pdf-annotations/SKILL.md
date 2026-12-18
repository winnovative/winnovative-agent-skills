---
name: winnovative-pdf-next-pdf-annotations
description: "Annotate generated or existing PDFs with Winnovative PDF Next: clickable link annotations and sticky-note text annotations, destinations on internal pages, external URLs, styles of the border and of the highlight, icons of the notes, colour and opacity; how PdfEditor reads, changes and deletes the annotations an existing PDF already has."
---

# Link annotations and text annotations in Winnovative PDF Next

With a link annotation, any rectangle of a page becomes a hotspot that the user can click. A click either opens an external URL or goes to a destination within the same document. The annotation describes nothing more than the target of the click. What the user sees, usually blue underlined text or a button with a border, has to be rendered on the same area in a separate step, with AddText or AddRectangle.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfLinkAnnotation`**: A hyperlink annotation on a PDF page that can be clicked. Build the link with a static factory method (FromUrl, ToPage or ToPageLocation), then...
- **`PdfLinkBorderStyle`**: The style of the border around the hotspot of a PdfLinkAnnotation. None is the default, the usual choice for text hyperlinks, whose clickable area is implied by the under...
- **`PdfLinkHighlightMode`**: The visual feedback given at the moment the user activates the hotspot of a PdfLinkAnnotation
- **`PdfLinkPageFit`**: The kind of page fit with which PdfLinkPageLocation says how the target page is shown once the link is followed
- **`PdfLinkPageLocation`**: Sets the position and the zoom of the target page for the moment a PdfLinkAnnotation made with ToPageLocation is followed. Pick a static factory...
- **`PdfTextAnnotation`**: An annotation in the style of a sticky note. It appears as an icon that can be clicked, on a given page of the PDF. A click on the icon opens a popup with the note t...
- **`PdfTextAnnotationIcon`**: The icon that a sticky-note text annotation shows on the surface of the page
- **`PdfAnnotationInfo`**: An annotation found in an existing PDF document, given by GetAnnotations of the editor; its properties are changed with UpdateAnnotation and it is deleted with RemoveAnnotation

In total: 8 types, 59 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## Link annotations in PDF documents you create

### Links to external URLs

```csharp
PdfTextElement t = new PdfTextElement("Visit winnovative-software.com", linkFont) { X = 0, Y = crtYPos };
var info = pdfDocument.AddText(t);
var b = info.LastPageRectangle.Bounds;

PdfLinkAnnotation link = PdfLinkAnnotation.FromUrl(
    url: "https://www.winnovative-software.com",
    pageNumber: 1,
    x: b.X, y: b.Y, width: b.Width, height: b.Height);
link.Description = "Winnovative homepage";
link.BorderStyle = PdfLinkBorderStyle.None;

pdfDocument.AddLinkAnnotation(link);
```

`references/examples.md` holds in full the 3 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-link-annotations.htm

## Link annotations in an existing PDF

Use the `PdfEditor` class to put new content into an existing PDF while the rest of the document is not rewritten. Create the editor from the bytes or the file path of the source PDF, and optionally a password. The editor inherits the existing page geometry of the source document and the standard that the document claims. The dedicated Add methods place content at absolute coordinates of a page. Those that draw page content, for example AddText, AddImage or AddHtml, receive the number of the target page as their first argument. When content is too large for the page, it goes on in the next pages of the document if the element is set to continue, or in pages inserted behind the current page if InsertContinuationPages is true. Call `PdfEditor.Save` to get the modified PDF that results.

### Links to external URLs

```csharp
PdfTextElement t = new PdfTextElement("Visit winnovative-software.com", linkFont) { X = 0, Y = crtYPos };
var info = pdfEditor.AddText(currentPage, t);
var b = info.LastPageRectangle.Bounds;

PdfLinkAnnotation link = PdfLinkAnnotation.FromUrl(
    url: "https://www.winnovative-software.com",
    pageNumber: currentPage,
    x: b.X, y: b.Y, width: b.Width, height: b.Height);
link.Description = "Winnovative homepage";
link.BorderStyle = PdfLinkBorderStyle.None;
pdfEditor.AddLinkAnnotation(link);
```

`references/examples.md` holds in full the 2 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-link-annotations-to-existing-pdf.htm

## Text annotations in PDF documents you create

A text annotation, also called a sticky note, is a small marker that sits on a PDF page. A click on it opens a popup that shows a text comment. This is the standard mechanism used for review feedback, for comments inside the document and for collaborative annotations.

### Identify the author and set the initial state of the popup

```csharp
PdfTextAnnotation ann = PdfTextAnnotation.Create(
    contents: "Please confirm the issue date before mailing.",
    pageNumber: 1, x: 30, y: 200);
ann.Icon = PdfTextAnnotationIcon.Comment;
ann.Author = "Jane Reviewer";
ann.Open = true;
pdfDocument.AddTextAnnotation(ann);
```

`references/examples.md` holds in full the 3 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-text-annotations.htm

## Text annotations in an existing PDF

New content can be added to an existing PDF through the `PdfEditor` class, and the remaining parts of the document are not rewritten. The constructor of the editor takes the source PDF as bytes or as a file path, plus a password that is optional. Both the page geometry already present in the source document and the standard it claims carry over to the editor. To add content, call the dedicated Add methods, which work with absolute page coordinates. AddText, AddImage, AddHtml and the other methods that draw page content expect the target page number in the first argument. Content larger than the page is continued: on the pages that follow in the document when the element is set to continue, or on pages inserted after the current one when InsertContinuationPages is true. `PdfEditor.Save` produces the modified PDF that results.

### Identify the author and set the initial state of the popup

```csharp
PdfTextAnnotation ann = PdfTextAnnotation.Create(
    contents: "Please confirm the issue date before mailing.",
    pageNumber: 1, x: 30, y: 200);
ann.Icon = PdfTextAnnotationIcon.Comment;
ann.Author = "Jane Reviewer";
ann.Open = true;
pdfEditor.AddTextAnnotation(ann);
```

`references/examples.md` holds in full the 2 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-text-annotations-to-existing-pdf.htm

## Annotations that an existing PDF already has

Call `PdfEditor.GetAnnotations` to receive, as `PdfAnnotationInfo` objects, the annotations that a page held at the moment the document was opened. Notes, links, text marks and drawings are in the list; form fields are not, and neither is anything the same editor added. An annotation is changed by assigning `Contents`, `Author`, `Subject`, `Color` or `Hidden` and then calling `UpdateAnnotation`. `RemoveAnnotation` deletes it, with its pop-up window and its replies. If the type of the annotation does not allow a change, an exception is thrown. Signed documents accept no change.

### Read the Annotations of a Page

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

for (int pageNumber = 1; pageNumber <= pdfEditor.PageCount; pageNumber++)
{
    foreach (PdfAnnotationInfo annotation in pdfEditor.GetAnnotations(pageNumber))
        Console.WriteLine("Page {0}: {1} by {2}: {3}", pageNumber, annotation.Type, annotation.Author, annotation.Contents);
}
```

### Change an Annotation

```csharp
foreach (PdfAnnotationInfo annotation in pdfEditor.GetAnnotations(1))
{
    if (annotation.Type == "Highlight")
    {
        annotation.Author = "Reviewer";
        annotation.Color = PdfColor.Yellow;
        pdfEditor.UpdateAnnotation(annotation);
    }
}
```

### Remove an Annotation

```csharp
foreach (PdfAnnotationInfo annotation in pdfEditor.GetAnnotations(1))
{
    if (annotation.Type == "Text" && annotation.Author == "Draft Reviewer")
        pdfEditor.RemoveAnnotation(annotation);
}

byte[] outPdfBytes = pdfEditor.Save();
```

The 4 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/read-update-and-remove-annotations-in-pdf.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
