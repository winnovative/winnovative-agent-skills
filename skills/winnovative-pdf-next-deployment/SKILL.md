---
name: winnovative-pdf-next-deployment
description: "Set up and ship Winnovative PDF Next: how to pick the NuGet package for each platform and architecture, the folder of the native runtime, the configuration of the runtime and the execute permissions, and how the demo applications are built and published."
---

# Installing and deploying Winnovative PDF Next

Winnovative PDF Next for .NET is a library for creating and processing PDF documents, and any kind of .NET application can integrate it.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`Installation`**: Holds installation instructions that apply globally and set how the library behaves inside the application

In total: 1 type, 9 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

## Pick the package
| Platform | Package with every component | Package with HTML to PDF alone |
|---|---|---|
| Windows x64 | `Winnovative.Pdf.Next.Windows` | `Winnovative.Pdf.Next.HtmlToPdf.Windows` |
| Windows ARM64 | `Winnovative.Pdf.Next.Windows.Arm64` | `Winnovative.Pdf.Next.HtmlToPdf.Windows.Arm64` |
| Linux x64 | `Winnovative.Pdf.Next.Linux` | `Winnovative.Pdf.Next.HtmlToPdf.Linux` |
| Linux ARM64 | `Winnovative.Pdf.Next.Linux.Arm64` | `Winnovative.Pdf.Next.HtmlToPdf.Linux.Arm64` |
| macOS (Apple Silicon) | `Winnovative.Pdf.Next.MacOS` | `Winnovative.Pdf.Next.HtmlToPdf.MacOS` |
| Windows x64 + Linux x64 | `Winnovative.Pdf.Next` | `Winnovative.Pdf.Next.HtmlToPdf` |
The packages of the remaining components are named by the same pattern (`WordToPdf`, `ExcelToPdf`, `RtfToPdf`, `MarkdownToPdf`, `Core`, `PdfProcessor`). A single project may reference more than one platform package.
Code written for Winnovative Classic stays unchanged with the `Winnovative.HtmlToPdf.<Platform>` packages: they put the
Classic API over the Next engine and use the same platform names (`winnovative-classic-to-next-migration`).

```
dotnet add package Winnovative.Pdf.Next.Windows
```
The library is not available everywhere, for example not in a container built on Alpine Linux. There a .NET application references the `Winnovative.Pdf.Next.Client` package and calls the Winnovative PDF Next Self-hosted Service. Applications in Java, Python, Node.js, PHP and Go call the service as well. Read the skills `winnovative-pdf-next-dotnet-client`, `winnovative-pdf-next-client-libraries` and `winnovative-pdf-next-self-hosted-service`.

## Notes about the runtime
- Nothing extra is required on Windows and macOS. On Linux the HTML to PDF Converter depends on four system packages, and the native runtimes must have execute permissions, as the Linux section of this skill explains. In containers apply the `winnovative-pdf-next-docker` skill, which has complete Dockerfiles.
- Cloud targets: Azure App Service, Azure Functions and Azure Container Apps (`winnovative-pdf-next-azure`), AWS Elastic Beanstalk, Lambda and
  Amazon ECS (`winnovative-pdf-next-aws`), Google Cloud Run (`winnovative-pdf-next-google-cloud`), and AKS, EKS and GKE (`winnovative-pdf-next-kubernetes`).
- The package contains the rendering engine, so the server needs no installation and an xcopy deployment is enough.

## The license key
```csharp
Licensing.LicenseKey = Environment.GetEnvironmentVariable("WINNOVATIVE_LICENSE_KEY");
```
The field is static: assign it a single time when the application starts. With no key the library runs in demo mode and watermarks the output. A key never expires, needs no activation call and works offline.

## Diagnosis
- A watermark on the output: either the converting process did not get the license key, or
  the code still holds the evaluation key that came with the samples.

Documentation pages: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-windows.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-linux.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-macos.htm, https://www.winnovative-software.com/html-to-pdf-converter-docker

## First steps with Winnovative PDF Next for .NET on Windows

### Import the Winnovative.Pdf.Next namespace

```csharp
// add this using statement at the top of your C# file
using Winnovative.Pdf.Next;
```

### HTML string to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtml("<b>Hello World</b> from Winnovative !", null);

// write the memory buffer to a PDF file
System.IO.File.WriteAllBytes("HtmlToMemory.pdf", htmlToPdfBuffer);
```

### URL to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// convert a URL to a memory buffer
string htmlPageURL = "http://www.winnovative-software.com";
byte[] urlToPdfBuffer = converter.ConvertUrl(htmlPageURL);

// write the memory buffer to a PDF file
System.IO.File.WriteAllBytes("UrlToMemory.pdf", urlToPdfBuffer);
```

### HTML string to PDF inside ASP.NET

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtml("<b>Hello World</b> from Winnovative !", null);

FileResult fileResult = new FileContentResult(htmlToPdfBuffer, "application/pdf");
fileResult.FileDownloadName = "HtmlToPdf.pdf";
return fileResult;
```

`references/examples.md` holds in full the 5 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-windows.htm

## Building and publishing the demo applications

The Winnovative website offers the Winnovative PDF Next ASP.NET demo applications as a ZIP download, and this topic shows how they are built and published. Read it once you have finished the Getting Started guide for Windows and the matching Getting Started guide for Linux. Its instructions cover the Windows, Linux, macOS and Cross-Platform demos, on x64 as well as on ARM64 architectures.

### Windows x64

```bash
cd publish/windows-x64-net10.0
dotnet Winnovative_Next_AspNetDemo_Windows_net10.0.dll
```

### Windows ARM64

```bash
cd publish/windows-arm64-net10.0
dotnet Winnovative_Next_AspNetDemo_Windows.Arm64_net10.0.dll
```

### Another target framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Linux x64

```bash
cd publish/linux-x64-net10.0
dotnet Winnovative_Next_AspNetDemo_Linux_net10.0.dll
```

`references/examples.md` holds in full the 33 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/build-and-publish-demo-applications.htm

## Overview of Winnovative PDF Next for .NET

### The Winnovative.Pdf.Next namespace

```csharp
// add this using statement at the top of your C# file
using Winnovative.Pdf.Next;
```

### C# sample that turns an HTML string into a PDF

```csharp
// create the converter object in your code where you want to run conversion
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtml("<b>Hello World</b> from Winnovative !", null);

// write the data from the memory buffer to a PDF file
System.IO.File.WriteAllBytes("HtmlToMemory.pdf", htmlToPdfBuffer);
```

### URL to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdfConverter converter = new HtmlToPdfConverter();

// convert a URL to a memory buffer
string htmlPageURL = "http://www.winnovative-software.com";
byte[] urlToPdfBuffer = converter.ConvertUrl(htmlPageURL);

// write the data from the memory buffer to a PDF file
System.IO.File.WriteAllBytes("UrlToMemory.pdf", urlToPdfBuffer);
```

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/winnovative-pdf-next-overview.htm

## First steps with Winnovative PDF Next for .NET on Linux

`references/examples.md` holds in full the 9 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-linux.htm

## First steps with Winnovative PDF Next for .NET on macOS

Use the Winnovative PDF Next for .NET library to create PDF documents and to process them, in a .NET application of any type.

`references/examples.md` holds in full the 5 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/getting-started-on-macos.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
