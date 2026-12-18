---
name: winnovative-pdf-next-pdf-redaction
description: "Redact existing PDF documents for good in .NET with the Winnovative PDF Next PdfRedactor: delete text located by a search or a regular expression, personal data like email addresses, phone numbers, IBANs and payment card numbers, areas and entire pages, apply a fill color, an overlay text or an image, strip hidden content, metadata, scripts and attachments, use redaction annotations for a review and read the redaction result; how to get the text lines and the words of a page along with their positions."
---

# PDF redaction with Winnovative PDF Next

Use the `PdfRedactor` class to delete for good the text, the images and the graphics found in chosen areas of an existing PDF document. It can search every page for the texts to delete. It recognizes personal data, such as email addresses, phone numbers, bank accounts and payment card numbers, by the structure of the value. A fill color and an overlay text then cover each redacted area. Content hidden under a shape drawn over the page can still be recovered, but content removed this way cannot be recovered from the saved document.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package that matches the platform you
target, such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfRedactor`**: Deletes the text, images and graphics that lie in areas of PDF document pages. An area loses its content, it is not just covered: te...
- **`PdfRedactionArea`**: A page area that PdfRedactor empties. Its position and size are given in points, starting at the top left corner of the displayed page
- **`PdfRedactionResult`**: Reports the things the redaction took out of the document. Read it from Result once the document has been saved
- **`PdfPersonalDataTypes`**: The categories of personal data that FindPersonalData can look for. Several values can be combined
- **`PdfTextMatch`**: One text that FindText or FindPersonalData located in a page. It carries the covered areas, an area per line, in points starting at the top left corner of th...
- **`PdfTextLine`**: A text line of a page from GetTextLines, holding its words and its place on the page in points from the top left corner
- **`PdfTextWord`**: A word of a text line, holding its place on the page in points from the top left corner

This skill covers 7 types with 82 public members. `references/api.md` lists every member together with
its shipped summary. A member name that is missing from that file must not be guessed.

## Steps of a redaction

1. Open the document with `new PdfRedactor(pdfBytes)` or with a file path. Pass the password when the document is protected.
2. Select the content to delete with these methods: `RedactText` for a text or a regular expression,
   `RedactPersonalData`, `AddRedaction` for a page area or for the matches returned by `FindText`, `RedactPage` and
   `RedactPages`, and `AddRedactionAnnotations` for the redaction annotations that a reviewed document contains.
3. Set the appearance if you need to. `FillColor` is black by default, and null leaves the area empty. The other
   settings are `OverlayText`, `OverlayTextColor`, `OverlayFontSize`, `RepeatOverlayText` and `SetOverlayImage`. A
   single area can replace these values through its `PdfRedactionArea`.
4. Clean the remaining parts of the document if you need to, with `RemoveHiddenContent`, `RemoveMetadata`,
   `RemoveJavaScript` and `RemoveEmbeddedFiles`. `RemoveIntersectingAnnotations` is already on by default.
5. Call `Save` or `SaveToFile` to apply the redactions. After that, `Result` tells what was removed.

Calls to `FindText` and `FindPersonalData` mark nothing. They return `PdfTextMatch` objects, which lets you
review the matches before you redact them. `SaveRedactionMarks` removes no content either. It writes the marks
as redaction annotations so that somebody can review them in a PDF viewer, and `AddRedactionAnnotations` redacts
the reviewed document afterwards. One redactor can save only once, so every document needs a new redactor. If a
document is signed, the signatures that no longer match the redacted content are removed
(`PdfRedactionResult.RemovedSignatures`).

## Text and personal data redaction in PDF

### Texts

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// Every occurrence of a name, as a whole word
pdfRedactor.RedactText("Jane Smith", false, true);

// The texts that match a regular expression, for example the customer numbers
pdfRedactor.RedactText(new Regex(@"C-\d{4}-\d{5}"));

byte[] redactedPdf = pdfRedactor.Save();
```

### Personal data

```csharp
// All the email addresses, phone numbers and bank accounts
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.EmailAddress | PdfPersonalDataTypes.PhoneNumber |
    PdfPersonalDataTypes.Iban);

// The payment card numbers found, reviewed one by one
foreach (PdfTextMatch match in pdfRedactor.FindPersonalData(PdfPersonalDataTypes.PaymentCardNumber))
{
    if (match.PageNumber == 1)
        pdfRedactor.AddRedaction(match);
}
```

### Marks saved for a review

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);
pdfRedactor.RedactText("Jane Smith", false, true);
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.All);
// The document with the redaction marks, to review before the content is removed
byte[] markedPdf = pdfRedactor.SaveRedactionMarks();
```

`references/examples.md` has the full code of the 5 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/redact-text-and-personal-data-in-pdf.htm

## Area and page redaction in PDF

With the `PdfRedactor` class you can also delete for good what chosen areas and pages of an existing PDF document contain. Text, images and graphics that lie inside an area are deleted. Content that lies only partly inside is cut where the area ends, which keeps the text characters and the image pixels located outside. Afterwards a fill color, an image and an overlay text cover the area.

### Areas

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// The payment details table of the first page
pdfRedactor.AddRedaction(1, new PdfRectangleF(36, 288, 525, 62));

// The signature, covered with an image that keeps its aspect ratio
PdfRedactionArea signatureArea = pdfRedactor.AddRedaction(1, new PdfRectangleF(50, 505, 200, 60));
signatureArea.SetOverlayImage(System.IO.File.ReadAllBytes("Redacted_Stamp.png"), true);

byte[] redactedPdf = pdfRedactor.Save();
```

### Pages

```csharp
// The second page loses all its content and receives its own overlay text
PdfRedactionArea pageArea = pdfRedactor.RedactPage(2);
pageArea.OverlayText = "PAGE REMOVED";
pageArea.OverlayFontSize = 24;
```

`references/examples.md` has the full code of the 3 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/redact-areas-and-pages-in-pdf.htm

## Redaction annotations applied to a PDF

A redaction annotation marks an area of a PDF document for redaction and leaves the content in place for now. Such annotations are created in a review done in a PDF viewer or by `PdfRedactor.SaveRedactionMarks`. To apply them, use the `PdfRedactor` class. It deletes for good the content of every marked area and covers the area with the fill color and the overlay text stored in the annotation. The saved document no longer contains the annotations.

### Apply the annotations

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// The areas marked in a PDF viewer
int markedCount = pdfRedactor.AddRedactionAnnotations();

// Other redactions can be added to the same operation
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.All);

byte[] redactedPdf = pdfRedactor.Save();
```

### Create the marks

```csharp
// First step: the marks, saved for a review
using (PdfRedactor marker = new PdfRedactor(inputPdfBytes, password))
{
    marker.OverlayText = "REDACTED";
    marker.RedactPersonalData(PdfPersonalDataTypes.All);
    marker.SaveRedactionMarksToFile("Document_with_Redaction_Marks.pdf");
}

// Second step: the reviewed marks, applied
using (PdfRedactor pdfRedactor = new PdfRedactor("Document_with_Redaction_Marks.pdf"))
{
    pdfRedactor.AddRedactionAnnotations();
    pdfRedactor.SaveToFile("Redacted_Document.pdf");
}
```

`references/examples.md` has the full code of the 3 samples that belong to this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/apply-redaction-annotations-in-pdf.htm

## Text lines and words of a page

`PdfRedactor.GetTextLines` takes a 1-based page number and gives the text of that page as `PdfTextLine` objects, in reading order. Each line offers `Text`, `Bounds`, a `Quad` whose four corners follow the direction of the text, and `Words`. A word is a `PdfTextWord` and has the same three properties. All positions are expressed in points and start at the top left corner of the page as displayed. They can therefore be passed on to the redaction of areas, or tell you where a form or an invoice prints a value.

### Get the Lines of a Page

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, null);

foreach (PdfTextLine line in pdfRedactor.GetTextLines(1))
{
    Console.WriteLine("{0} at ({1}, {2})", line.Text, line.Bounds.X, line.Bounds.Y);

    foreach (PdfTextWord word in line.Words)
        Console.WriteLine("    {0}: {1} x {2} points", word.Text, word.Bounds.Width, word.Bounds.Height);
}
```

### Read the Value Next to a Label

```csharp
string invoiceNumber = null;

foreach (PdfTextLine line in pdfRedactor.GetTextLines(1))
{
    for (int i = 0; i < line.Words.Count - 1; i++)
    {
        if (line.Words[i].Text == "Invoice:")
        {
            // The word that follows the label in reading order
            invoiceNumber = line.Words[i + 1].Text;
            break;
        }
    }

    if (invoiceNumber != null)
        break;
}
```

The 3 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/get-text-lines-and-words-from-pdf.htm

## Rules valid for all the samples of this skill

- A converter instance serves one conversion only. Each conversion needs a new converter, because the
  second call made on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
