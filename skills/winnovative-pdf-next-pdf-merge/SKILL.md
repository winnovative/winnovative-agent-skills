---
name: winnovative-pdf-next-pdf-merge
description: "Merge PDF files in .NET using PdfMerge from Winnovative PDF Next: complete documents or chosen ranges of pages, image pages and blank pages, keeping annotations, bookmarks, internal links and form fields, adding an open action and new bookmarks, a footer on each page, a signature and security for the merged PDF, rendering several HTML documents into one PDF through PdfDocument.AddHtml, and wrapping a generated PDF in existing documents with AddStartPdf and AddEndPdf."
---

# Winnovative PDF Next: combining and merging PDF documents

Use the `PdfMerge` class to build a single PDF document out of images, blank pages and PDF documents or chosen pages from them. Scripts, internal links, annotations, bookmarks and form fields of the source documents survive the merge. There is also `PdfDocument.AddHtml`, which renders several HTML documents in sequence into a single PDF, so no separate PDF has to be produced for each of them first.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package, the one for the platform you target, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfMerge`**: Builds a single PDF document out of images, blank pages and PDF documents or chosen pages from them. Kept are the form fields, bookmarks, annotations, internal ...
- **`PdfMergeInfo`**: The PdfMerge class exposes an object of this type. It reports details, for example how many pages were produced in total and how many pages came from each...

This skill covers 2 types with 41 public members. `references/api.md` lists all of them together with
their shipped summaries. If a member name is missing from that file, it must not be guessed.

| What to do | Member to use |
|---|---|
| Append a complete document together with its password, read from a file or from memory | `AddPdf` |
| Append only chosen pages, given as a range or as page ranges like `"1,3-5,8-"` | `AddPdfPages` |
| Insert a page that holds an image, or a blank page | `AddBlankPage`, `AddImagePage` |
| When field names repeat across the merged documents, keep their form fields apart | `KeepFieldsSeparate = true` |
| Keep or remove the bookmarks of the source documents; create new bookmarks | `KeepSourceBookmarks`, `Bookmarks` |
| Set the open action, the document information, the security, the viewer preferences and the signature | `OpenAction`, `PdfDocumentInfo`, `PdfSecurityOptions`, `PdfViewerPreferences`, `DigitalSignature` |
| Put a stamp or a footer on all pages | `AddHtmlTemplate` |
| Make the form fields static | `Flatten = true` |

An add method returns the 1-based position, in the merged document, of the first page it added.
The open action or a bookmark can point to that page. `PageCount` holds the page count of the merged document.
Splitting or extracting pages is done with `PdfSplit` (`winnovative-pdf-next-pdf-split`).

## Multiple HTML Documents Merged into a PDF

The 1 sample for this topic is given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/merge-multiple-html-to-pdf.htm

- Multiple HTML Documents Merged into a PDF: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/merge-multiple-html-to-pdf.htm

## Merging PDF Documents

PDF documents, chosen pages of PDF documents, images and blank pages all go into a single PDF document through the `PdfMerge` class. The merge keeps what the source documents contain: form fields, bookmarks, annotations, internal links and scripts. Source documents may be protected by a password. The resulting document can receive a document information, security options, viewer preferences, bookmarks, an open action and a digital signature of its own. HTML templates, such as a footer showing the page numbers, can be drawn on every page of it.

### Adding Pages and Documents

```csharp
using PdfMerge pdfMerge = new PdfMerge();

// The add methods return the number of the first added page in the merged document
int firstDocumentPage = pdfMerge.AddPdf(firstPdfBytes);

// A blank page between the documents
int blankPage = pdfMerge.AddBlankPage(PdfPageSize.A4, PdfPageOrientation.Portrait);

// Selected pages of the second document, in the order of the ranges
int secondDocumentPage = pdfMerge.AddPdfPages(secondPdfBytes, "1,3-", null);

byte[] mergedPdf = pdfMerge.Save();
```

### Bookmarks and Form Fields

```csharp
pdfMerge.KeepFieldsSeparate = true;
pdfMerge.KeepSourceBookmarks = true;
pdfMerge.Bookmarks.Add("First document", firstDocumentPage, PdfLinkPageLocation.FitPage());
pdfMerge.Bookmarks.Add("Second document", secondDocumentPage, PdfLinkPageLocation.FitPage());
```

### Settings of the Merged Document

```csharp
pdfMerge.PdfDocumentInfo.Title = "Merged Document";
pdfMerge.OpenAction = new PdfGoToPageAction(secondDocumentPage, PdfLinkPageLocation.FitPage());

PdfHtmlTemplate footer = pdfMerge.AddHtmlTemplate(0, 0, 300, 30,
    "<div style=\"font-family: Arial; font-size: 10px;\">Page {page_number} of {total_pages}</div>", null);
footer.HorizontalAlign = PdfTemplateHorizontalAlign.Center;
footer.VerticalAlign = PdfTemplateVerticalAlign.Bottom;
```

The 5 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/merge-pdf-documents.htm

## Document properties and attached files of the sources

Set `PdfMerge.KeepFirstDocumentProperties` when the result of the merge should carry the document properties, the viewer preferences and the open action of the first source; any document property assigned on the `PdfMerge` object wins over the one of that first source. Set `PdfMerge.KeepSourceAttachments`, false by default, when the files attached to the sources must be preserved. They are placed ahead of the files added through `AddFileAttachment`.

## Rules common to all samples in this skill

- A converter instance can run only one conversion. Calling it again throws, so each
  conversion needs a newly created converter.
- Set the static field `Licensing.LicenseKey` a single time in the process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Samples that compile

The samples shown above exist in a compilable form at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
