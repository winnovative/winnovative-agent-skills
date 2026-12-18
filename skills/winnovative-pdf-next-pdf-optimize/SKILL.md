---
name: winnovative-pdf-next-pdf-optimize
description: "Make existing PDF files smaller in .NET using PdfOptimizer from Winnovative PDF Next: objects written in compressed groups, compression for data that has none, a single copy of fonts and images that merged documents repeat, removal on request of thumbnails and private application data, sources protected by a password, and a result that gives the size before and the size after."
---

# Winnovative PDF Next: how to reduce the size of a PDF

With the `PdfOptimizer` class an existing PDF document becomes smaller and its pages look as before. The optimizer writes the document compactly, keeps a single copy of data that occurs several times, for instance fonts and images repeated by a merge, and compresses whatever was stored uncompressed. No image is resampled and no content is taken out. Pass the document from memory or from a file and, if it is protected, pass its password too.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

## Types in this skill

- **`PdfOptimizer`**: Shrinks an existing PDF document while its pages keep their look: compact writing, a single copy of repeated data and compression of data that had none
- **`PdfOptimizationResult`**: The outcome of one optimization: the sizes before and after and what was done

In total: 2 types, 14 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## What you can set and what you get back

| Property | Effect | Default value |
|---|---|---|
| `CompressObjects` | The objects go into compressed groups. This form belongs to PDF 1.5 and every current viewer reads it; an older document is saved as PDF 1.5 | true |
| `CompressStreams` | Data that the document holds uncompressed gets compressed | true |
| `MergeDuplicates` | Data that occurs several times is stored a single time | true |
| `RemovePrivateData` | Page thumbnails and the private data left by the authoring applications are dropped | false |

Call `Optimize` to receive the smaller document as a `byte[]`, or `OptimizeToFile` to have it written to a file.
The source is a byte array or a file path, and the final parameter is the password of a protected document, or null.
Once the call returns, read `Result`: a `PdfOptimizationResult` whose members are `OriginalSize`, `OptimizedSize`,
`DuplicatesMerged`, `StreamsCompressed` and `EncryptionRemoved`. `Result` is null until the first optimization and
after a failed one.

- Merged documents and documents saved without compression shrink the most.
- When no reduction is possible the source comes back unchanged and `OptimizedSize` is the same as `OriginalSize`.
- A document with a password is opened with it, and the document you get back has no protection.
- Signed documents are rejected: a rewrite would make their signatures invalid.
- For PDF/A out of an existing document, the class is `PdfStandardConverter` (`winnovative-pdf-next-pdf-to-pdfa`).

## Reducing the size of a PDF file

### Optimize the Document

```csharp
PdfOptimizer pdfOptimizer = new PdfOptimizer();

// Also remove the page thumbnails and the private data of the applications that made the document
pdfOptimizer.RemovePrivateData = true;

byte[] optimizedPdf = pdfOptimizer.Optimize(inputPdfBytes, null);

PdfOptimizationResult result = pdfOptimizer.Result;
Console.WriteLine("{0} bytes reduced to {1} bytes", result.OriginalSize, result.OptimizedSize);
```

The 2 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/reduce-pdf-file-size.htm

## Rules valid for all the samples in this skill

- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
