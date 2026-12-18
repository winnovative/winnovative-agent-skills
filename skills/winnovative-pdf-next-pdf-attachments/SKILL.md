---
name: winnovative-pdf-next-pdf-attachments
description: "Attach files to a PDF using Winnovative PDF Next: attachments at document level, attachment annotations a reader can click, MIME types, icons for attachments, and the relationship values of PDF/A-3 and PDF/A-4f (Data, Source, Alternative, Supplement) that hybrid documents like electronic invoices need; how the files attached to an existing PDF are listed, extracted and removed."
---

# File attachments and embedded files in Winnovative PDF Next

Any file can be placed directly inside the PDF that Winnovative HTML to PDF Converter generates, as an attachment at document level. A viewer lists such files in its Attachments panel. They travel inside the document. Whoever receives it can do without access to the original source files.

Namespace: `Winnovative.Pdf.Next`. One NuGet package, chosen by target platform, has to be installed, for instance `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## The types described here

- **`PdfFileAttachment`**: A file that is attached to a PDF document. PDF viewers show the attachment in the Attachments panel of the document. To display in addition a clickable ...
- **`PdfFileAttachmentAnnotation`**: A file attachment that a specific page of the PDF shows as an icon the reader can click. A click on that icon opens the attached file or extracts it. The f...
- **`PdfAttachmentIcon`**: The icon that a PDF page displays for an attachment annotation
- **`PdfAttachmentRelationship`**: How an attached file relates to the PDF document hosting it, as the PDF/A-3 and PDF/A-4 specifications define it
- **`PdfEmbeddedFile`**: A file attached to an existing PDF document, given by GetEmbeddedFiles of the editor; its content is readable as long as the editor is open

There are 5 types with 43 public members. The shipped summaries and the complete list of members are in `references/api.md`. If a member name is not in that file, do not guess it.

## Attachments Added to a Generated PDF

### Embed In-Memory Data with FromBytes

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;

htmlToPdfConverter.PdfDocumentOptions.AddFileAttachment(xmlAttachment);
```

### Embed a File from Disk with FromFile

```csharp
string alphabetFilePath = Path.Combine(GetDemoTextsPath(), "Alphabet.txt");
var textAttachment = PdfFileAttachment.FromFile(alphabetFilePath);
textAttachment.MimeType = "text/plain";
textAttachment.Description = "Sample alphabet text";

htmlToPdfConverter.PdfDocumentOptions.AddFileAttachment(textAttachment);
```

`references/examples.md` has all 3 samples of the topic, complete.

Whole topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-attachments-to-generated-pdf.htm

## File Attachments Added to an Existing PDF

With the `PdfEditor` class, new content goes into an existing PDF and nothing else in the document is rewritten. To create the editor, pass the bytes of the source PDF or its file path, together with a password, which is optional. The editor takes over the page geometry that the source document has and the standard that it claims. You add content with the dedicated Add methods, at absolute coordinates on the page. AddText, AddImage, AddHtml and the other methods that draw on a page expect the number of the target page as their first argument. If content is too large for the page, it flows onto the next pages of the document, provided the element is set to continue; with InsertContinuationPages set to true it flows onto pages that are inserted after the current one. Call `PdfEditor.Save` to get the modified PDF.

### Document-Level Attachments

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;
pdfEditor.AddFileAttachment(xmlAttachment);
```

### Page-Level Annotations

```csharp
byte[] csvBytes = Encoding.UTF8.GetBytes(BuildSampleCsv());
var ann = PdfFileAttachmentAnnotation.FromBytes(
    csvBytes, "inventory.csv", pageNumber: 1, x: 30, y: 200);
ann.MimeType = "text/csv";
ann.Description = "Inline CSV inventory data";
ann.TooltipText = "Click to open inventory.csv";
ann.Icon = PdfAttachmentIcon.Paperclip;
// AddToAttachmentsPanel stays at the default false. Adobe Reader picks
// up the annotation and lists the file in the panel anyway. Setting true
// would produce a duplicate entry.
pdfEditor.AddFileAttachmentAnnotation(ann);
```

Complete code of all 3 topic samples: `references/examples.md`.

Whole topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-file-attachments-to-existing-pdf.htm

## PDF Documents Created with File Attachments

When `PdfDocument` builds a PDF from scratch, any files can be embedded in it next to the content it renders. For this the library offers two mechanisms that complement each other.

### Document-Level Attachments

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;
pdfDocument.AddFileAttachment(xmlAttachment);
```

```csharp
string alphabetFilePath = Path.Combine(GetDemoTextsPath(), "Alphabet.txt");
var textAttachment = PdfFileAttachment.FromFile(alphabetFilePath);
textAttachment.MimeType = "text/plain";
textAttachment.Description = "Sample alphabet text";
pdfDocument.AddFileAttachment(textAttachment);
```

All 4 samples of the topic are in `references/examples.md`, complete.

Whole topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-documents-with-file-attachments.htm

## Files that an existing PDF already carries

`PdfEditor.GetEmbeddedFiles` gives the files that were attached to the document when it was opened. Files of the Attachments panel and files shown as icons on pages are both included. Each one is a `PdfEmbeddedFile` with the `FileName`, `Description`, `MimeType`, `Relationship`, `InAttachmentsPanel` and `PageNumber` properties. Read its content with `GetData` or store it on disk with `SaveToFile`, and delete it from the document with `PdfEditor.RemoveEmbeddedFile`. When the files are stored in a folder, form the path out of the bare file name, `Path.GetFileName` being one way. `PdfMerge.KeepSourceAttachments` is the switch that preserves the attached files of documents joined by `PdfMerge`.

### Extract the Content of a File

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

foreach (PdfEmbeddedFile embeddedFile in pdfEditor.GetEmbeddedFiles())
{
    // Keep only the name part of the file name written in the document
    string safeName = Path.GetFileName(embeddedFile.FileName);
    embeddedFile.SaveToFile(Path.Combine(outputFolder, safeName));
}
```

### Remove an Attached File

```csharp
foreach (PdfEmbeddedFile embeddedFile in pdfEditor.GetEmbeddedFiles())
{
    if (embeddedFile.Relationship != PdfAttachmentRelationship.Source)
        pdfEditor.RemoveEmbeddedFile(embeddedFile);
}

byte[] outPdfBytes = pdfEditor.Save();
```

The 3 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/list-extract-and-remove-embedded-files.htm

## Rules the samples all follow

- A converter instance can be used a single time. Calling it again throws, so every conversion starts with a new converter.
- `Licensing.LicenseKey` is static. Give this field its value once per process, and do it before any conversion runs.
- Conversion methods all have an asynchronous variant, named with the `Async` ending, that takes a `CancellationToken`.

## Compilable samples

Code for the samples above that compiles is here: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
