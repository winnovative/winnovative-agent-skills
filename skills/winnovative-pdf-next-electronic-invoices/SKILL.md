---
name: winnovative-pdf-next-electronic-invoices
description: "Create electronic invoices in Factur-X, ZUGFeRD and XRechnung form and Order-X electronic orders with Winnovative PDF Next: the result is a PDF/A-3 document whose visible invoice comes from HTML or from a Word document and whose embedded file is the invoice XML, for every profile and document type (credit notes, corrected and self-billed invoices), made accessible with PDF/UA-1, built from HTML, from Word or from code, or added to a PDF/A-3 that already exists."
---

# Electronic invoices with Winnovative PDF Next

With Winnovative HTML to PDF Converter you can produce electronic invoices in Factur-X and ZUGFeRD format, the XRechnung profile included, as well as electronic orders in Order-X format. Such an invoice is a PDF/A-3 document. A person reads the invoice on its page, and accounting software reads that same invoice automatically from an XML file that the document carries.

The classes are in the `Winnovative.Pdf.Next` namespace. For the platform you target, a single NuGet package is installed, such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`ElectronicInvoice`**: Holds an electronic invoice in Factur-X / ZUGFeRD form (a credit note, a corrected invoice and the remaining invoice types included) or an electronic order in Order-X form: the XML in the...
- **`ElectronicInvoiceProfile`**: Names the profile that a Factur-X / ZUGFeRD electronic invoice or an Order-X electronic order has. The guideline identifier of the XML is where the profile is read from...
- **`ElectronicDocumentType`**: Tells what type an electronic document is. The value is taken from the document type code (UNTDID 1001) found in the invoice XML of Factur-X / ZUGFeRD or in the order XML of Order-X

The 3 types have 32 public members. `references/api.md` lists every member together with its shipped summary. A member name that is absent from that file must not be guessed.

## An invoice created from HTML

```csharp
ElectronicInvoice invoice = ElectronicInvoice.FromFile("factur-x.xml");   // or FromXml(byte[]) / FromXml(string)

var converter = new HtmlToPdfConverter();
converter.PdfDocumentOptions.PdfStandard = PdfStandard.PdfA3b;           // PdfA3b, PdfA3u, PdfA3a or PdfUa1PdfA3a
converter.PdfDocumentOptions.AddElectronicInvoice(invoice);
byte[] pdf = converter.ConvertHtml(invoiceHtml, baseUrl);
```

- The XML supplies the profile, the document type and the number, available as `invoice.Profile`, `invoice.DocumentType`, `invoice.InvoiceNumber` and `invoice.IsOrder`. No other setting is needed, and the XML is embedded exactly as passed.
- Invoice profiles are `Minimum`, `BasicWL`, `Basic`, `EN16931` (ZUGFeRD COMFORT), `Extended` and `XRechnung`. Order profiles are `OrderXBasic`, `OrderXComfort` and `OrderXExtended`. There is no support for ZUGFeRD 1.0 or for UBL invoices.
- PDF/A-3 is mandatory for the document. For invoices that go to consumers, `PdfStandard.PdfUa1PdfA3a` also makes the invoice page accessible. In that case the HTML should contain headings, header cells in tables and alternate text on images.
- The default of `Relationship` is `PdfAttachmentRelationship.Alternative`. MINIMUM and BASIC WL differ: their attachment is `Data` in every case.
- A document holds one electronic invoice at most. Use `PdfDocumentOptions.AddFileAttachment` when other files have to be attached.
- To let the reader see the XML, set `PdfViewerPreferences.PageMode = ViewerPageMode.UseAttachments`, which opens the Attachments panel.
- `AddElectronicInvoice` is also a method of `PdfDocument`, for a document built in code, and of `PdfEditor`, for an existing document that already is PDF/A-3. The Word, Excel, RTF and Markdown converters have it on their document options too: there the invoice page comes from a document, and `PdfStandard` on those options is set to one of the PDF/A-3 levels.
- You may add a digital signature on that same converter. PDF/A-3 conformance of the document is preserved.

## Create Factur-X, ZUGFeRD and XRechnung Electronic Invoices

`references/examples.md` contains the complete code of all 1 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-electronic-invoice-pdf.htm

## Create Electronic Invoices from Word

Starting from a Word document, the Word to PDF Converter produces Factur-X and ZUGFeRD electronic invoices (the XRechnung profile among them) and Order-X electronic orders. The result is a PDF/A-3 document: people read the invoice on a page, and accounting software automatically reads the identical invoice from an XML file carried by the document. The visible page is taken from the Word document. The invoice XML is embedded without any change.

For the complete code of all 1 samples in this topic, open `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-electronic-invoices-from-word.htm

## Rules for every sample above

- Use a converter instance once. A new converter is created for each conversion, since the same instance throws on a second call.
- `Licensing.LicenseKey`, a static field, is assigned a single time per process, and no conversion may run before that.
- All conversion methods come with an asynchronous variant as well; its name has the `Async` ending and it takes a `CancellationToken`.

## Samples you can compile

Versions of the above samples that compile are at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
