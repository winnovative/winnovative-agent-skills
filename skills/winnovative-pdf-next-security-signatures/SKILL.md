---
name: winnovative-pdf-next-security-signatures
description: "Secure and digitally sign PDF files with Winnovative PDF Next: encryption, passwords and permissions; PAdES signatures of level B-B, B-T, B-LT or B-LTA that embed revocation data, where the key is in a PFX file, in a Windows store certificate, on a smartcard or USB token, or inside a hardware security module or cloud key service; long-term validation, signatures on existing PDFs, one signature field per signer, signature appearance and certification levels; how the signatures of an existing PDF are read and how to tell that the signed content is unchanged."
---

# Winnovative PDF Next: digital signatures, passwords, permissions and encryption

With Winnovative HTML to PDF Converter a generated PDF document can carry permissions, for example for printing and editing. A user password and a separate owner password can protect it as well.

Every digital signature the library produces is a PAdES signature. One `PdfDigitalSignature` object serves all cases: HTML converted to PDF
(`HtmlToPdfConverter.DigitalSignature`), a document built from code (`PdfDocument.DigitalSignature`) and a PDF that already exists
(passed to the `PdfEditor` constructor). The signing keys, the signature levels and the appearance options do not differ between these cases.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package, the one for the platform you target, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfSecurityOptions`**: Holds the security settings of a PDF document, such as password protection, encryption and permissions
- **`EncryptionAlgorithm`**: Enumeration of the algorithms that can encrypt a PDF document
- **`EncryptionKeySize`**: Enumeration of the key lengths available when a PDF document is encrypted
- **`PdfDigitalSignature`**: Holds the settings of the digital signature that a PDF document receives
- **`PdfDigitalSignatureAppearance`**: Holds the settings that decide how the digital signature of a PDF document looks
- **`PdfDigitalSignatureProfile`**: Selects the PAdES baseline profile, specified in ETSI EN 319 142-1, that the digital signature of a PDF document follows. A higher profile embeds progressively more...
- **`PdfSignatureDigestAlgorithm`**: Selects the digest algorithm that a digital signature uses
- **`IExternalDigitalSignature`**: Interface to implement when the private key must stay outside the application process and the signature value is computed elsewhere, as with a hardware security module...
- **`PdfLongTermValidationOptions`**: Settings that AddLongTermValidation reads when it puts long-term validation data into the signatures of a PDF document. If TimestampServerUrl has a value, a document...
- **`PdfSignatureField`**: A signature field added empty to a document page. A digital signature that carries the same field name signs it later. A form that has a field for...
- **`PdfSignatureDetails`**: A digital signature or a document time stamp found in an existing PDF document, given by GetSignatures of the editor

This skill covers 11 types with 78 public members. `references/api.md` lists all of them together with
their shipped summaries. If a member name is missing from that file, it must not be guessed.

If neither `EncryptionAlgorithm` nor `KeySize` is assigned, the defaults depend on the PDF version. A PDF 1.x document gets RC4
encryption and a 128 bit key. A PDF 2.0 document (PDF/UA-2, PDF/A-4, WTPDF) gets AES encryption and a 256 bit key.

## Levels of signature and sources of the signing key

| `PdfDigitalSignature.Profile` | What you get | Requires |
|---|---|---|
| `Auto` (the default) | B-B, or B-T if `TimestampServerUrl` has a value | |
| `PadesBaselineB` | authenticity and integrity; the signer declares the time of signing | |
| `PadesBaselineT` | a trusted timestamp on top of that | `TimestampServerUrl` |
| `PadesBaselineLT` | also embeds the chain of certificates with the revocation information for it (OCSP or CRL), so verification works offline even when the certificates have expired | `TimestampServerUrl`, access to the network, and a certificate from an issuer that publishes revocation information |
| `PadesBaselineLTA` | for archiving, also puts a document timestamp over the validation data | the same as for LT |

An encrypted document cannot be signed at the LT or LTA level. The digest is chosen with `DigestAlgorithm`: SHA-256, which is the default, SHA-384 or SHA-512.
If the signing certificate does not bring its whole chain, supply the missing part through `TrustedCaCertificates`.

```csharp
// PFX file
var signature = new PdfDigitalSignature("signing.pfx", pfxPassword);
// X509Certificate2: Windows certificate store, smartcard, USB token (RSA or ECDSA); the key stays in its store
var signature2 = new PdfDigitalSignature(certificate);
// Hardware security module or cloud key service (Azure Key Vault, AWS KMS): implement IExternalDigitalSignature
var signature3 = new PdfDigitalSignature(new MyKeyVaultSignature(), new[] { signerCertificate.RawData });

signature.Profile = PdfDigitalSignatureProfile.PadesBaselineLT;
signature.TimestampServerUrl = timestampServerUrl;
signature.Reason = "Approved";

var converter = new HtmlToPdfConverter();
converter.DigitalSignature = signature;
byte[] pdf = converter.ConvertUrl(url);
```

The `IExternalDigitalSignature` interface declares two members. `GetSignatureAlgorithmName()` must return "RSA", "RSASSA-PSS", "DSA" or
"ECDSA". `Sign(byte[] message)` receives the DER encoded signed attributes and must return their signature value, calculated with the
digest that was configured. A Windows server that has no user profile, such as an IIS application pool or Azure App Service, needs the
`X509KeyStorageFlags.MachineKeySet` flag when a PFX is loaded into an `X509Certificate2`. The constructor that takes a PFX file works without that flag.

## Signing a PDF that exists, multiple signers and validation over the long term

```csharp
// Sign an existing PDF; signatures already in the document stay valid
using (var editor = new PdfEditor(pdfBytes, password, signature))
    signedPdf = editor.Save();

// or set the signature after loading, for example after filling the form fields
using (var editor = new PdfEditor(pdfBytes))
{
    editor.Form.SetValue("Name", "John Smith");
    editor.DigitalSignature = signature;
    signedPdf = editor.Save();
}

// Prepare a form with an empty field for each signer, then sign the fields one by one by name
using (var editor = new PdfEditor(pdfBytes))
{
    editor.AddSignatureField(new PdfSignatureField("Manager", pageNumber, bounds));   // bounds: PdfRectangleF
    editor.AddSignatureField(new PdfSignatureField("Client", 1, 320, 700, 200, 50));
    prepared = editor.Save();
}
signature.FieldName = "Manager";   // placed in the field of that name, on its page and in its rectangle

// Add validation data (timestamped signatures reach B-LT) and, with TimestampServerUrl, a document timestamp (B-LTA)
using (var editor = new PdfEditor(signedPdf))
{
    editor.AddLongTermValidation(new PdfLongTermValidationOptions { TimestampServerUrl = timestampServerUrl });
    archivedPdf = editor.Save();
}
```

Once a document is signed, only a few changes are still possible: further signatures, long-term validation data, and values for
the form fields through `PdfEditor.Form` (the last of these not when the certification is `NoChanges`). The editor refuses new content,
pages, annotations, fields and security options, since any of them would break the existing signatures. Fields therefore have to be
in place before anyone signs. If a signature certifies the document, meaning its `CertificationLevel` is not `NotCertified`, apply it
before all others. After a `NoChanges` certification no other signature can be added. The PDF/A and PDF/UA conformance of a document
survives signing. To see which signatures a document already has, read `PdfEditor.SignatureInfo`. An encrypted document takes no
long-term validation data, and saving a document with such data requires access to the network.

## Password and Permissions of a Generated PDF

The 2 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/set-pdf-permissions-and-password.htm

## Digitally Signing a PDF Generated from HTML

A PDF produced by Winnovative HTML to PDF Converter can be digitally signed. Signing requires a certificate that holds both the public and the private key. Such a certificate normally comes as a .pfx or .p12 file in the PKCS#12 format, which may have a password. In code, a `PdfDigitalSignature` object stands for the signature. The HTML to PDF Converter class gives access to one through its `HtmlToPdfConverter.DigitalSignature` property.

The 2 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/digitally-sign-the-generated-pdf.htm

## Signing an Existing PDF Document

To sign a PDF document that already exists, use the `PdfEditor` class. Pass a `PdfDigitalSignature` object to the `PdfEditor.PdfEditor(Byte[], String, PdfDigitalSignature)` constructor or to the `PdfEditor.PdfEditor(String, String, PdfDigitalSignature)` constructor. The PDF creator and the HTML to PDF converter take this same object, and the appearance options, signing keys and signature levels covered in the Digital Signatures topic are available here too. The document is actually signed at the moment `PdfEditor.Save` writes it. Whatever PDF/A and PDF/UA conformance the source document has, the signed result has it as well.

The 3 samples for this topic are given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/digitally-sign-existing-pdf.htm

## Signature Fields Created from HTML Elements

When more than one person signs a document, every signer needs an empty signature field at the position the layout reserves for that signature. Such a document can be prepared from a HTML page with Winnovative HTML to PDF Converter together with the PDF editor. In the page, an element marks where each signature goes. After the conversion the converter reports on which page and in which rectangle that element was rendered, and a call to `PdfEditor.AddSignatureField(PdfSignatureField)` puts an empty signature field at that location. Later each signer signs the field prepared for them, using a digital signature with a matching field name as the topic describes. Signatures that the document already contains remain valid.

The 1 sample for this topic is given in full in `references/examples.md`.

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-signature-fields-from-html-elements.htm

- Password and Permissions of a Generated PDF: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/set-pdf-permissions-and-password.htm
- Digitally Signing a PDF Generated from HTML: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/digitally-sign-the-generated-pdf.htm
- Signing an Existing PDF Document: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/digitally-sign-existing-pdf.htm
- Signature Fields Created from HTML Elements: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-signature-fields-from-html-elements.htm

## Signatures that an existing PDF already has

The digital signatures and the document time stamps of an existing PDF document are listed by `PdfEditor.GetSignatures`, oldest first, each as a `PdfSignatureDetails` object. When `IsIntact` is true, nothing in the content covered by the signature changed after it was signed. When `CoversWholeDocument` is true, the signature covers the entire file. No check is made on the signing certificate. Your application decides if it is trusted, if it was valid when the document was signed and if it was revoked; `GetCertificate` hands it over in DER format for that purpose. The rest of the description is in `SignerName`, `SigningTime`, `TimestampTime`, `Reason`, `Location` and `FieldName`.

### What Is Verified and What Is Not

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

foreach (PdfSignatureDetails signature in pdfEditor.GetSignatures())
{
    string kind = signature.IsDocumentTimestamp ? "Time stamp" : "Signature of " + signature.SignerName;
    Console.WriteLine("{0}: intact {1}, covers the whole document {2}", kind, signature.IsIntact, signature.CoversWholeDocument);

    // The certificate is not verified by the library: check its chain and its revocation in your application
    byte[] certificateBytes = signature.GetCertificate();
    if (certificateBytes != null)
    {
        X509Certificate2 certificate = new X509Certificate2(certificateBytes);
        Console.WriteLine("Certificate valid until {0}", certificate.NotAfter);
    }
}
```

The 2 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/read-digital-signatures-of-pdf.htm

## Rules common to all samples in this skill

- A converter instance can run only one conversion. Calling it again throws, so each
  conversion needs a newly created converter.
- Set the static field `Licensing.LicenseKey` a single time in the process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Samples that compile

The samples shown above exist in a compilable form at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
