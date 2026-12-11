---
name: winnovative-pdf-next-pdf-inspect
description: "Inspect an existing PDF with Winnovative PDF Next before you process it: the page count and the page boxes, the PDF version, whether it is tagged, signed or linearized, whether it contains a form, JavaScript or embedded files, the encryption and permission flags, signature metadata, the document information and viewer preferences found in the file, bookmarks, the open action and form fields."
---

# Winnovative PDF Next: examining a PDF you were given

The namespace is `Winnovative.Pdf.Next`. Install the single NuGet package that matches your target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfPageInfo`**: Describes one page of a loaded document by its size, rotation and boxes. Dimensions are given in points, and the boxes are relative to the t...
- **`PdfSecurityInfo`**: Security-related information read out of a loaded PDF document, with the encryption status, the permission flags and encryption algorithm de...
- **`PdfSignatureInfo`**: Digital signature information read out of a loaded PDF document. It tells whether signatures are present and gives their metadata, but does NOT validate ...
- **`PdfCertificationLevel`**: The certification levels of a PDF

Covered here: 4 types with 29 public members. `references/api.md` lists every member
with its shipped summary. Never guess a member name that is missing from that list.

## Examining a PDF ahead of processing

Open the existing document with `PdfEditor` to learn what it is before you change anything.
None of the calls in this skill alters the file. Call `Save` only when saving is what you intend.

```csharp
using var editor = new PdfEditor(pdfBytes, null);   // the owner password of a protected PDF, or null

int pages = editor.PageCount;
string version = editor.PdfVersion;

bool tagged = editor.IsTaggedPdf;
bool signed = editor.IsSigned;
bool linearized = editor.IsLinearized;
bool hasForm = editor.ContainsForm;
bool hasScript = editor.ContainsJavaScript;
bool hasAttachments = editor.ContainsEmbeddedFiles;
```

## Geometry of the pages

```csharp
for (int i = 1; i <= editor.PageCount; i++)
{
    PdfPageInfo page = editor.GetPdfPageInfo(i);
    // page.PageSize, page.Rotation, page.MediaBox, page.CropBox,
    // page.BleedBox, page.TrimBox, page.ArtBox
}
```

Every box is expressed in points. The value of `Rotation` is 0, 90, 180 or 270, and the rotation is applied
on top of the box. A page whose `MediaBox` is A4 portrait can therefore appear as landscape in a viewer.

## Permissions and encryption

```csharp
PdfSecurityInfo security = editor.SecurityInfo;
if (security.IsEncrypted)
{
    // security.IsOwnerPasswordUsed tells you whether you opened it with full permissions
    // security.EncryptionAlgorithm, security.KeySize
    // security.CanPrint, security.CanEditContent, security.CanCopyContent,
    // security.CanEditAnnotations, security.CanFillFormFields,
    // security.CanAssembleDocument, security.CanCopyAccessibilityContent
}
```

## Signatures

```csharp
PdfSignatureInfo signature = editor.SignatureInfo;
// signature.IsSigned, signature.SignatureCount, signature.IsCertified,
// signature.CertificationLevel, signature.ContainsTimestamp
```

From `PdfSignatureInfo` you learn whether signatures are present and what their metadata is. Cryptographic
integrity, certificate trust chains and revocation are not verified by it. Never tell a user that
"the signature is valid" on the basis of its result.

## Viewer preferences and metadata in a loaded document

Properties read from the loaded document are kept apart from those written on saving:

| What the loaded document contained | What saving writes |
|---|---|
| `editor.DocumentInfo` (`Title`, `AuthorName`, `Subject`, `Keywords`, `CreatedDate`) | `editor.PdfDocumentInfo`; a value that is not set keeps the one that was read |
| `editor.ViewerPreferencesInfo` | `editor.PdfViewerPreferences` |
| `editor.SecurityInfo` | `editor.PdfSecurityOptions` |
| `editor.SignatureInfo` | `editor.DigitalSignature` |

You can read and change the bookmarks (`editor.Bookmarks`), the open action (`editor.OpenAction`) and the form fields (`editor.Form`)
that the loaded document has. The `winnovative-pdf-next-bookmarks-and-toc` and `winnovative-pdf-next-pdf-forms` skills cover them.

## Rules for all the samples in this skill

- A converter instance works only once. Each conversion needs a new converter, because
  a second call on one instance throws.
- Assign the static field `Licensing.LicenseKey` a single time per process, ahead of the first conversion.
- Each conversion method also has an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.
