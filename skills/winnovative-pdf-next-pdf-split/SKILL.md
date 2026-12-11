---
name: winnovative-pdf-next-pdf-split
description: "Split existing PDF documents and extract their pages in .NET using PdfSplit from Winnovative PDF Next: extraction of one page, of a range or of page ranges like 1,3-5,8-, splitting by page ranges or by a number of pages, removal of pages, sources protected by a password, security and document information for the extracted documents."
---

# Winnovative PDF Next: how to split PDF documents

With the `PdfSplit` class you take pages out of an existing PDF document, remove pages from it, or divide it into several documents according to page ranges or to a number of pages. Annotations, form fields, bookmarks, links and content are preserved on the extracted pages. Load the document from memory or from a file, with its password if it is protected. Read its page count from `PdfSplit.PageCount`.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

## Types in this skill

- **`PdfSplit`**: Builds new PDF documents out of pages taken from a PDF document: pages in a range, pages that page ranges select, or the document divided into parts of a given size

In total: 1 type with 14 public members. `references/api.md` lists all members with their shipped
summaries; never invent a member name absent from that file.

## Which method to call

| What you need | Method to call | Returned value |
|---|---|---|
| One page | `ExtractPage(pageNumber)` | `byte[]` |
| Pages in a range | `ExtractPages(firstPage, lastPage)`, `ExtractPagesToFile(...)` | a file or `byte[]` |
| Pages chosen with page ranges, returned in the order the ranges have | `ExtractPages("1,3-5,8-")` | `byte[]` |
| The document without certain pages | `RemovePages("2,4-")` | `byte[]` |
| Parts that each have a fixed number of pages | `SplitByPageCount(pagesPerPart)`, `SplitByPageCountToFiles(...)` | a document for every part |
| A part for every page ranges text | `SplitByPageRanges(...)` | a document for every part |

Pages are numbered 1-based. Write a page ranges text as page numbers and ranges with commas between them. A
range with no end, as in `8-`, runs up to the last page. Each extracted document receives the `PdfDocumentInfo`,
`PdfSecurityOptions` and `PdfViewerPreferences` values; where you set none, the loaded document supplies its own.
Because `PdfSplit` is disposable, construct it inside a `using` statement. Use `PdfEditor`
(`winnovative-pdf-next-pdf-edit`) when pages must be inserted, moved, rotated or removed in place, and `PdfMerge`
(`winnovative-pdf-next-pdf-merge`) when documents must be joined.

## Splitting PDF Documents

### Extracting and Removing Pages

```csharp
using PdfSplit pdfSplit = new PdfSplit(inputPdfBytes, null);

// One page, a range of pages and the pages of several ranges
byte[] pagePdf = pdfSplit.ExtractPage(2);
byte[] pagesPdf = pdfSplit.ExtractPages(2, 4);
byte[] rangesPdf = pdfSplit.ExtractPages("1,3-4,6-");

// The loaded document without some pages
byte[] remainingPdf = pdfSplit.RemovePages("2,5");
```

### Splitting into Several Documents

```csharp
// Two pages per document
List<byte[]> parts = pdfSplit.SplitByPageCount(2);

// One document for each range
List<byte[]> chapters = pdfSplit.SplitByPageRanges(new[] { "1-2", "3-5", "6-" });
```

The 3 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/split-pdf-documents.htm

## Rules valid for all the samples in this skill

- A converter instance works for one conversion only. Build a new one each time; calling the same
  instance again throws.
- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.
- All conversion methods come with an asynchronous form named with the `Async` suffix, which accepts a `CancellationToken`.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
