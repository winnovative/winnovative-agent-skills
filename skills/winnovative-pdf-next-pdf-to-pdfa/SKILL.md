---
name: winnovative-pdf-next-pdf-to-pdfa
description: "Bring existing PDF documents to PDF/A in .NET using PdfStandardConverter from Winnovative PDF Next: the PDF/A-2b, PDF/A-3b and PDF/A-3u standards, fonts embedded where they were missing, an output color profile, removal of content the standard forbids, sources protected by a password, and a result with the changes made and the issues left."
---

# Winnovative PDF Next: how to convert a PDF to PDF/A

Use the `PdfStandardConverter` class when an existing PDF document must become a PDF/A document, fit for long term archiving. After the conversion the document declares its standard, carries its fonts and an output color profile, and no longer holds what the standard forbids: scripts, a password or hidden annotations, for instance. The converter then tells you what it changed and what it could not bring to the standard. You receive the document in either case, with or without open issues.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

## Types in this skill

- **`PdfStandardConverter`**: Brings an existing PDF document to a PDF/A standard for long term archiving and reports what was changed and what remains
- **`PdfStandardConversionResult`**: The outcome of one conversion to a PDF standard: the embedded fonts, what was removed and the issues still open

In total: 2 types, 17 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## The standard, the methods and the result

| What you need | Member to use |
|---|---|
| Pick the standard | `PdfStandard`, set to `PdfStandard.PdfA2b` (the default), to `PdfStandard.PdfA3b`, which preserves attached files, or to `PdfStandard.PdfA3u` |
| A converted document in memory | `Convert(pdfBytes, password)` or `Convert(pdfFile, password)`, both returning `byte[]` |
| A converted document in a file | `ConvertToFile(pdfBytes, outputFile, password)` or `ConvertToFile(pdfFile, outputFile, password)` |
| The report of the conversion | `Result`, of type `PdfStandardConversionResult`. It is null until the first conversion and after a failed one |

- The fonts that the converter embedded are in `FontsEmbedded`, and those it could not embed are in
  `FontsNotEmbedded`. A font absent from the source is looked up among the fonts installed on the machine, which is
  why the machines that convert should have the fonts of your documents installed.
- The numbers of removed items are in `ActionsRemoved`, `AnnotationsRemoved` and `SignaturesRemoved`, and
  `AnnotationsWithoutAppearance` counts the annotations that were given an appearance. The names of removed attached
  files are in `AttachmentsRemoved`. `EncryptionRemoved` is true for a source that had a password.
- Every entry of `RemainingIssues` names one thing that stops the document from conforming. Test
  `HasRemainingIssues` before you archive the document.
- PDF/A-2b drops the attached files. Pick PDF/A-3b when they must stay, as for an electronic invoice.
- Signature values do not survive the conversion, since its output is a new document.
- When the PDF/A document is made from HTML or from code, the standard is set on the converter or on the document:
  the `winnovative-pdf-next-pdf-standards` skill shows how.

## Converting a PDF to PDF/A

### Convert the Document

```csharp
PdfStandardConverter standardConverter = new PdfStandardConverter();

// PDF/A-3b keeps the files attached to the document
standardConverter.PdfStandard = PdfStandard.PdfA3b;

byte[] pdfaBytes = standardConverter.Convert(inputPdfBytes, null);
```

### Read the Result of the Conversion

```csharp
PdfStandardConversionResult result = standardConverter.Result;

if (result.HasRemainingIssues)
{
    // The document was converted, but it does not fully conform to the standard
    foreach (string issue in result.RemainingIssues)
        Console.WriteLine("Remaining issue: " + issue);
}

Console.WriteLine("Fonts embedded: " + string.Join(", ", result.FontsEmbedded));
Console.WriteLine("Signatures removed: " + result.SignaturesRemoved);
```

The 3 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-pdf-to-pdfa.htm

## Rules valid for all the samples in this skill

- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
