---
name: winnovative-pdf-next-pdf-tagging
description: "Make existing PDF documents accessible in .NET with the Winnovative PDF Next PdfTagger: auto tag an untagged PDF so that headings, paragraphs, lists, tables, figures, captions, links and form fields follow the reading order, write the result as PDF/UA-1 or PDF/UA-2, choose the language, the title and the alternative text for images, charts and diagrams, create bookmarks out of the headings and inspect the tagging result."
---

# Accessibility tagging of PDF documents with Winnovative PDF Next

An existing PDF document without tags, for example one written by an application that has no accessibility support, receives its tags from the `PdfTagger` class. The class locates in the pages the headings, paragraphs, lists, tables, images, captions, footnotes, table of contents entries, links and form fields. It writes them in reading order as the document structure and marks page headers, page footers and decorations as artifacts. Tagging does not change how the pages look. You can save the document as PDF/UA-1 or PDF/UA-2.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfTagger`**: Tags a PDF document that carries no tags. Headings, paragraphs, lists, tables, images, links and form fields that the pages contain...
- **`PdfTaggingResult`**: Reports the things that tagging put into the document. Read it from Result once AutoTag has run
- **`PdfTaggedImage`**: A drawing or an image that received a figure tag

In total: 3 types, 48 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## Steps of the tagging

1. Open the document with `new PdfTagger(pdfBytes)` or with a file path. When the document is protected, its password goes in the
   optional second argument. Read `IsTagged` to learn whether the opened document is a tagged PDF already, and `PageCount` for its pages.
2. Configure the options ahead of `AutoTag`. `PdfStandard` is `PdfStandard.PdfUa1` by default and also accepts `PdfUa2`, or `None`
   when you want a tagged PDF that is not identified as following a standard. `Language` and `Title` serve a document that declares
   neither. `ImageAlternativeText` is `Image` by default, and `ImageAlternativeTextProvider` supplies a separate text per figure.
   `DrawingsAsFigures` makes charts and diagrams figures. `ImagesAsArtifacts` is meant for images that only decorate.
   `FirstTableRowIsHeader` and `AddBookmarks` are both `true` by default.
3. Call `AutoTag()` or `AutoTagAsync(cancellationToken)`. The call detects the document structure and tags the content. Page
   analysis may run for at most `RunTimeoutSec` seconds, and the default is 120.
4. Read the `PdfTaggingResult` from `Result`. It counts the headings, paragraphs, lists, tables, captions, footnotes, links and form
   fields, reports the added bookmarks and returns the figures as `PdfTaggedImage` objects, each with the alternative text it got.
   `PagesWithoutText` holds the pages where only an image is shown, which is the case of scanned pages. `UntaggedPages` holds the pages
   that were not changed. `FontsNotEmbedded` and `FontsWithoutUnicode` hold the fonts that must be embedded or must have Unicode values under PDF/UA.
5. Write the tagged document with `Save()`, `SaveToFile(path)` or the `Async` forms of these methods. From then on `Result.Title` and
   `Result.Language` contain the title and the language stored in the file. One tagger can save only once, so each document needs a new tagger.
   Because `PdfTagger` is disposable, put its creation in a `using` statement.

If the document is a tagged PDF already, the tagger does not touch it unless you set `ReplaceExistingTags`. With a standard
selected, standard fonts that the document uses but does not embed give way to embedded fonts, and the text stays at the
same positions. Set `KeepStandardFonts` to leave those fonts alone, and call `PdfFontManager.SetStandardFontSubstitute` to choose
the replacement of a standard font. The Core component contains `PdfTagger`, and a PDF Toolkit PRO or Toolkit Total license key is required for it (`winnovative-licensing`).

Documents that the library generates should get the standard when they are created: use `PdfDocumentOptions.PdfStandard` of
the converters, or `PdfDocument` (`winnovative-pdf-next-pdf-standards`). `TaggedPdfToMarkdownConverter` turns a tagged document into
Markdown by means of its tags (`winnovative-pdf-next-to-markdown`).

## Automatic tagging of a PDF for accessibility

Use the `PdfTagger` class when an existing PDF document has no tags, which happens with documents coming from applications that lack accessibility support. It adds the tags. Headings, paragraphs, lists, tables, images, captions, footnotes, table of contents entries, links and form fields are detected in the pages and stored, in reading order, as the structure of the document. Decorations, page headers and page footers become artifacts. Figure tags are possible for charts and diagrams as well. After tagging, the pages keep their look, and PDF/UA-1 or PDF/UA-2 can be chosen when the document is saved.

### Tagging a PDF document

```csharp
// Load the PDF document to tag
using PdfTagger pdfTagger = new PdfTagger("report.pdf");

// Find the structure of the document and tag its content
pdfTagger.AutoTag();

// Save the tagged document to a file
pdfTagger.SaveToFile("report_tagged.pdf");
```

### Title, language and PDF standard

```csharp
// Write the tagged document as PDF/UA-2
pdfTagger.PdfStandard = PdfStandard.PdfUa2;

// The language and the title, for a document that does not declare them
pdfTagger.Language = "en-US";
pdfTagger.Title = "Annual Review";
```

### Diagrams, charts and images

```csharp
pdfTagger.ImageAlternativeText = "Illustration";

// Tag the charts and the diagrams as figures
pdfTagger.DrawingsAsFigures = true;

// A text of its own for each chart
pdfTagger.ImageAlternativeTextProvider = figure =>
    figure.IsDrawing ? "Chart on page " + figure.PageNumber : null;
```

### Result of the tagging

```csharp
pdfTagger.AutoTag();

PdfTaggingResult result = pdfTagger.Result;
Console.WriteLine($"Headings: {result.Headings}, tables: {result.Tables}, figures: {result.Images.Length}");

// The scanned pages have no text to tag
if (result.PagesWithoutText.Length > 0)
    Console.WriteLine("Pages without text: " + string.Join(", ", result.PagesWithoutText));
```

`references/examples.md` holds in full the 5 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/auto-tag-pdf-for-accessibility.htm

## Rules for all the samples of this skill

- One `PdfTagger` object handles a single document, which it tags and saves. Every other document needs its own new object.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Asynchronous forms of `AutoTag`, `Save` and `SaveToFile` exist. Their names end in `Async`, and they accept a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
