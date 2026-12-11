---
name: winnovative-pdf-next-bookmarks-and-toc
description: "Build PDF bookmarks and a table of contents with Winnovative PDF Next: the document outline made by GenerateDocumentOutline from the HTML headings or from one CSS selector per level (OutlineHeadingSelectors), the automatic table of contents made by GenerateTableOfContents, styled through TableOfContentsOptions and its HeadingSelectors, bookmarks you add from code or read and edit in an existing PDF, the document open action, the table of contents of a document created from code, page counting and offsets, internal links."
---

# Bookmarks and table of contents in Winnovative PDF Next

Set the `PdfDocumentOptions.GenerateDocumentOutline` option and the Winnovative HTML to PDF Converter builds a bookmark hierarchy in the PDF from the H1 to H6 heading tags of the HTML document. The `HtmlToPdfConverter.PdfDocumentOptions` property returns the `PdfDocumentOptions` object that carries this option.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package that matches the platform you
target, such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`TableOfContentsOptions`**: Settings for the table of contents that the converter builds in the PDF out of the HTML heading tags (H1 to H6) or out of any elements...
- **`PdfBookmarkCollection`**: A list of bookmarks kept in order, either the top level of a document outline or the child bookmarks of one bookmark
- **`PdfBookmark`**: One entry of the document outline. It leads to a place in a page or to a web address and accepts child bookmarks
- **`PdfDocumentTableOfContents`**: For a document built from code, its table of contents. It uses the headings of the HTML content placed in the document (H1 to H6 tags plus elements marked...
- **`PdfFieldAction`**: What the PDF viewer does on a form field event, for example a push button click. Static methods of the class create the available...
- **`PdfGoToPageAction`**: Shows one page of the document when it runs
- **`PdfGoToNamedDestinationAction`**: Shows a named destination of the document when it runs
- **`PdfOpenUrlAction`**: Makes the web browser open a URL
- **`PdfNamedAction`**: An action built into the PDF viewer, for example a jump to the next page or the print dialog
- **`PdfNamedActionType`**: Lists the actions that a PDF viewer has built in
- **`PdfJavaScriptAction`**: Makes the PDF viewer execute JavaScript code

This skill covers 11 types with 70 public members. `references/api.md` lists every member together with
its shipped summary. A member name that is missing from that file must not be guessed.

| What you need | API to use |
|---|---|
| Turn the H1 to H6 headings of the HTML into bookmarks | `PdfDocumentOptions.GenerateDocumentOutline = true` |
| Take the bookmarks from other elements, with a CSS selector for each level | `PdfDocumentOptions.OutlineHeadingSelectors = new[] { "h1.chapter", ".section-title" }` |
| Build a table of contents out of the headings | `PdfDocumentOptions.GenerateTableOfContents = true`, with the style set in `TableOfContentsOptions` |
| Take the table of contents entries from other elements | `TableOfContentsOptions.HeadingSelectors`, which is independent of the selectors used for bookmarks |
| Add bookmarks from code, placed behind the generated ones | `PdfDocumentOptions.Bookmarks.Add(title, pageNumber, location)`, `AddUrl(title, url)` |
| Make the document open at a page, a zoom, a named destination, a script or a URL | `PdfDocumentOptions.OpenAction = new PdfGoToPageAction(2, PdfLinkPageLocation.FitWidth(0))` |
| Do the same for a document built from code | `PdfDocument.Bookmarks`, `PdfDocument.OpenAction`, `PdfDocument.TableOfContents` (`PdfDocumentTableOfContents`) |
| In an existing PDF, read, modify, move or delete bookmarks | `PdfEditor.Bookmarks` (`Find`, `Insert`, `Remove`, `Children`), `PdfEditor.OpenAction` |
| Handle the bookmarks when documents are merged | `PdfMerge.KeepSourceBookmarks`, `PdfMerge.Bookmarks` |

A `PdfBookmark` either opens a URL or leads to a page. For a page, a `PdfLinkPageLocation` gives the target:
`FitPage()`, `FitWidth(top)`, `FitHeight(left)` or `AtCoordinates(left, top, zoom)`, all measured from the top left
corner of the page. The bookmark can own `Children`, and its title can be `Bold`, `Italic` or drawn in a `Color`.
When the converter numbers the pages for its bookmarks, the table of contents is counted, and so are the PDF
documents placed ahead of the HTML content.

## Create hierarchical bookmarks automatically

`references/examples.md` has the full code of the 3 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/auto-create-hierarchical-bookmarks.htm

## Create a table of contents automatically

Set the `PdfDocumentOptions.GenerateTableOfContents` option and the Winnovative HTML to PDF Converter builds a table of contents in the PDF from the H1 to H6 heading tags of the HTML document. You reach the `PdfDocumentOptions` object through the `HtmlToPdfConverter.PdfDocumentOptions` property. Use the following code to switch on the generation of the table of contents for the PDF document.

```csharp
// Create a HTML to PDF converter object with default settings
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();

// Enable or disable the automatic creation of a table of contents in the PDF document based on H1 to H6 HTML tags
htmlToPdfConverter.PdfDocumentOptions.GenerateTableOfContents = true;
```

### Title of the table

```csharp
// Set the table of contents title
htmlToPdfConverter.PdfDocumentOptions.TableOfContents.Title = "Table of Contents";
```

### Table of contents placed inline

```csharp
                  // Create the table of contents inline
htmlToPdfConverter.PdfDocumentOptions.TableOfContents.CreateInline = true;
```

`references/examples.md` has the full code of the 10 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/auto-create-table-of-contents.htm

## Internal HTML links become internal PDF links

Every internal link of the HTML is turned into an internal link of the PDF by the Winnovative HTML to PDF Converter, without any setting.

`references/examples.md` has the full code of the 1 sample that belongs to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-internal-links-from-html-to-pdf.htm

## Bookmarks and an open action for the generated PDF

A PDF document generated by the HTML to PDF converter gets its bookmarks in two ways. The converter derives them from the headings of the HTML document, as the topic describes. Code can also append them to the `PdfDocumentOptions.Bookmarks` collection, where they follow the ones derived from the headings. Each bookmark either opens a web address or leads to a page, at a location and a zoom that you choose. Its title can be bold, italic or colored, and it accepts child bookmarks.

### Bookmarks added from code

```csharp
PdfBookmarkCollection bookmarks = htmlToPdfConverter.PdfDocumentOptions.Bookmarks;

PdfBookmark contentBookmark = bookmarks.Add("HTML content", 1, PdfLinkPageLocation.FitPage());
contentBookmark.Open = true;
contentBookmark.Bold = true;
contentBookmark.Color = PdfColor.DarkBlue;
contentBookmark.Children.Add("Second page at 150%", 2, PdfLinkPageLocation.AtCoordinates(0, 0, 1.5f));

// A bookmark that opens a web address in the browser
bookmarks.AddUrl("Product web site", "https://www.winnovative-software.com");

// Display the bookmarks panel when the document is opened
htmlToPdfConverter.PdfViewerPreferences.PageMode = ViewerPageMode.UseOutlines;
```

### The open action

```csharp
// The viewer opens the document at the second page, fitted to the window width
htmlToPdfConverter.PdfDocumentOptions.OpenAction = new PdfGoToPageAction(2, PdfLinkPageLocation.FitWidth(0));
```

`references/examples.md` has the full code of the 3 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-bookmarks-and-open-action.htm

## Rules valid for all the samples of this skill

- A converter instance serves one conversion only. Each conversion needs a new converter, because the
  second call made on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
