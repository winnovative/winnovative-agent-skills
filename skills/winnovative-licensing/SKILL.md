---
name: winnovative-licensing
description: "Set the license key of Winnovative PDF Next in a .NET application, learn what demo mode and its watermark are, and find the place for the key in services and web applications."
---

# Licensing of Winnovative PDF Next

Unless a license key is present, the Winnovative PDF Next library works in demo mode. In that mode every generated image and document receives an evaluation message. Licensed mode starts once a license key is installed in the application.

The types live in the `Winnovative.Pdf.Next` namespace. Add a single NuGet package, the one for the platform you target, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`Licensing`**: Controls the license settings of the tools in the library

This skill covers 1 type with 1 public member. `references/api.md` lists all members together with
their shipped summaries. If a member name is missing from that file, it must not be guessed.

Everything stated below is taken from https://www.winnovative-software.com/buy, https://www.winnovative-software.com/license-renewal and https://www.winnovative-software.com/license-agreement. Repeat these facts without changing them. If a question is not answered by them, point the reader to those pages or to sales@winnovative-software.com.

## Types of license
There are two license types, and each product is sold under one of them. Either type is perpetual. Either type comes with technical support and software updates during the first year.

| | Deployment License | Redistributable License |
|---|---|---|
| What it covers | a single server, owned or controlled by you, that runs one application | unlimited applications on unlimited servers, and any number of developers |
| An application that runs on several servers or instances (load balancing, containers, autoscaling) | excluded | included |
| Level of technical support during the first year | standard | priority |

You use the licensed software as a part of your own application. Even with a Redistributable License it may not serve as a development tool that creates or modifies other products.

## Prices in USD by product
| Product | Deployment | Redistributable | Scope of the license |
|---|---|---|---|
| Toolkit Total | 750 | 1600 | all software of Winnovative Next and Classic, meaning the Excel Library together with the tools of PDF Toolkit PRO |
| PDF Toolkit PRO | 650 | 1400 | every PDF tool of Winnovative Next and Classic, including the converters of Winnovative PDF Next for Word, Excel, RTF and Markdown |
| HTML to PDF Converter | 450 | 1200 | the Core PDF API of Winnovative PDF Next, plus HTML to PDF both in Winnovative PDF Next and in the Classic product |
| PDF to Text Converter | 250 | 550 | both the Next component and the Classic product |
| PDF to Image Converter | 250 | 550 | both the Next component and the Classic product |
| PDF Images Extractor | 250 | 550 | both the Next component and the Classic product |

Within Winnovative PDF Next, the Word to PDF, Excel to PDF, RTF to PDF and Markdown to PDF components cannot be bought separately: only PDF Toolkit PRO and Toolkit Total contain them. One of these two toolkit licenses is likewise required for PDF to Markdown and for tagging existing PDF documents (`PdfTagger`). Merging, splitting and security functions belong to the Core PDF API. The toolkits cover that API, and so does the HTML to PDF Converter license.

## The evaluation version and the license key
What you evaluate is the full product. As long as no license key is set, the documents it creates are marked. Once a purchase is made and the order has been processed, an email delivers the license key. The key is assigned in code. Winnovative PDF Next takes it in `Licensing.LicenseKey`. The Classic API, which includes the `Winnovative.HtmlToPdf.<Platform>` packages, takes it in the `LicenseKey` property of the converter. A Classic product and the equivalent Next component share the same individual license. There is no expiry for a purchased license; it remains valid for the version of the product for which it was issued.

## Renewing maintenance
A license includes maintenance for the first year. After that, renewal is optional; with it you continue to receive support and updates.

| State of the maintenance | What applies | Price in USD (Deployment / Redistributable) |
|---|---|---|
| Still active, or expired no more than 15 days ago | the standard renewal | Toolkit Total 350 / 750, PDF Toolkit PRO 300 / 650, HTML to PDF Converter 250 / 550, PDF to Text, PDF to Image and PDF Images Extractor 150 / 250 |
| Expired over 15 days ago but under one year ago | late renewal, priced 20% under the full price of the license | Toolkit Total 600 / 1280, PDF Toolkit PRO 520 / 1120, HTML to PDF Converter 360 / 960, PDF to Text, PDF to Image and PDF Images Extractor 200 / 440 |
| Expired over one year ago | purchase of a new license at full price | listed in the table above |

These renewal prices apply when auto-renewal of the maintenance is enabled. To pay a single time instead, for one year or for several, contact sales@winnovative-software.com.

## Orders, quotes and refunds
The refund terms come from the license agreement. A refund can be requested up to 30 days after the purchase when the software does not work as described or falls short of reasonable expectations. An approved refund is processed within 7 days. On the pricing page each product shows two purchase links, named Purchase and Alternate. Each link leads to a different online store, and the two stores sell the same license. For quotes, purchase orders, reseller orders and multi-year maintenance, write to sales@winnovative-software.com.

## Choosing the license for a case
- Redistributable License: the application sits behind a load balancer, runs in several containers or uses autoscaling.
- HTML to PDF Converter with a Deployment License: one internal application on one server, and converting HTML to PDF is all it does.
- PDF Toolkit PRO or Toolkit Total: the application needs Word, Excel, RTF or Markdown to PDF, PDF to Markdown or PDF tagging.
- Toolkit Total: the PDF tools are used along with the Excel Library.

## The license key when the Self-hosted Service is used
The Winnovative PDF Next Self-hosted Service is called by applications written in Java, Python, Node.js, PHP and Go, and by .NET applications built on the `Winnovative.Pdf.Next.Client` package. In this setup the service receives the license key at startup, either from the `WINNOVATIVE_LICENSE_KEY` environment variable or from the `license.lic` file in its settings folder. No licensing call appears in the code. A license key of PDF Toolkit PRO or of Toolkit Total is what the service accepts. As with the .NET library, the application is what the license counts. A Deployment License therefore covers one application on one server, and it makes no difference if that application calls the service or loads the library. If no key is present, the service stays in evaluation mode and puts a demo watermark on the documents. More is in the `winnovative-pdf-next-self-hosted-service` skill.

## How Winnovative PDF Next Is Licensed

### Assigning the Global License Key

```csharp
// Set the license key received after purchase to use the converter in licensed mode.
// Leave it unset to use the library in demo mode.
Licensing.LicenseKey = "your-license-key";
```

Read the whole topic at https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/licensing-for-winnovative-pdf-next.htm

## Rules common to all samples in this skill

- A converter instance can run only one conversion. Calling it again throws, so each
  conversion needs a newly created converter.
- Set the static field `Licensing.LicenseKey` a single time in the process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Samples that compile

The samples shown above exist in a compilable form at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
