# Convert PDF to PDF/A: complete API surface

Generated from the XML documentation shipped in the Winnovative PDF Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.
## PdfStandardConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfStandardConverter.htm

Converts an existing PDF document to a PDF standard for long term archiving. The converted document declares the standard, has its fonts embedded and an output color profile, and keeps nothing the standard does not allow, such as scripts, encryption or hidden annotations. What changed and what could not be brought to the standard is given by Result

### Properties

- `PdfStandard`: The standard of the converted document: PdfA2b, which is the default, PdfA3b, which also keeps the files attached to the document, or PdfA3u, which also asks for every font to give the text of its characters
- `Result`: What changed in the last converted document and what could not be brought to the standard. It is null before the first conversion and after a conversion that failed

### Methods

- `Convert`: Converts a PDF document from a file
- `Convert`: Converts a PDF document from a memory buffer
- `ConvertToFile`: Converts a PDF document from a file and saves the converted document to a file
- `ConvertToFile`: Converts a PDF document from a memory buffer and saves the converted document to a file

## PdfStandardConversionResult

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfStandardConversionResult.htm

What changed in a document when it was converted to a PDF standard and what could not be brought to the standard

### Properties

- `ActionsRemoved`: The number of actions removed because the standard does not allow them, such as scripts, form reset actions and actions that start applications
- `AnnotationsRemoved`: The number of annotations removed because the standard does not allow them, such as sounds, movies and hidden annotations
- `AnnotationsWithoutAppearance`: The number of annotations that had no appearance in the source document and received an empty one
- `AttachmentsRemoved`: The names of the attached files removed because the standard does not allow them. The PDF/A-3 standards keep the attached files
- `EncryptionRemoved`: True when the source document was protected with a password. The converted document is not protected, as the standard requires
- `FontsEmbedded`: The names of the fonts that were not embedded in the source document and are embedded in the converted document
- `FontsNotEmbedded`: The names of the fonts that could not be embedded. A document with such fonts does not conform to the standard
- `HasRemainingIssues`: True when RemainingIssues has at least one entry
- `PdfStandard`: The PDF standard the document was converted to
- `RemainingIssues`: What is known to keep the converted document from conforming to the standard, and what the converted document cannot show as the source document did, such as the pages of a dynamic form. The list is empty when nothing of this kind was found
- `SignaturesRemoved`: The number of digital signatures removed. A converted document is a new document, so the signatures of the source document cannot be kept. What a signature shows on its page stays on the page
