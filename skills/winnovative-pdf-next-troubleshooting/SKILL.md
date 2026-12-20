---
name: winnovative-pdf-next-troubleshooting
description: "Find the cause of Winnovative PDF Next failures: what the PdfException messages mean, errors at startup and in the native runtime, permission problems, output that is blank or incomplete, timeouts, proxies, fonts and images that are missing, and the exception about a reused converter instance."
---

# Troubleshooting Winnovative PDF Next

Use this guide to identify and solve the problems that can appear while you work with Winnovative PDF Next for .NET. It holds the information needed for that. When the guide has no solution for your problem, contact our support, which is available at any time and will help you solve it.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

The library reports its errors as `PdfException` objects. Check the message before anything else: it names the operation that failed and, if the input or the environment caused the failure, the fault as well.

Start by asking which call is used (`ConvertUrl` / `ConvertHtml`), on which platform, whether Chrome renders the page correctly and what the exception text is. Next, find the symptom in the table. Unless a row says otherwise, the members belong to `HtmlToPdfConverter`; `o` = `converter.PdfDocumentOptions`.

| What you see | Why | What to do |
|---|---|---|
| Demo watermark in spite of a purchased license | no key in the converting process, or the samples' evaluation key still in the code | assign `Licensing.LicenseKey = "..."` a single time at startup, ahead of the first conversion; look for other assignments in the code |
| "Navigation timeout", or the page load never ends | slow page, blocked resource or endless script | increase `NavigationTimeout` (in seconds); verify on the server that a browser loads the URL; shut out third-party hosts through `BlockedHosts` |
| HTML **string** converted without its CSS and images | no base for the relative URLs | give the base URL: `ConvertHtml(html, "https://www.example.com/")`; local files are loaded by default (`LocalFilesEnabled`); take the folder as base or write `file:///` URLs |
| No AJAX content, charts or lazy content | scripts still running when the conversion began | `ConversionDelay = 2` (in seconds); or `WaitForSelector = "#ready"`, which begins once the page holds an element that matches the CSS selector; or `TriggeringMode = TriggeringMode.Manual` with the page calling `winnovativeConverter_startConversion()` when ready; leave `JavaScriptEnabled = true`; the default of `LoadLazyImages` is `true` |
| Browser shows larger content | a new converter makes the layout in a browser window of 1024 pixels and, on A4, draws it at 77.47 percent (`FitBrowserWindowToPage`) | no scaling, print at page width: `converter.LayoutAtPageWidth(PdfPageSize.A4)`; page of the window size: `converter.PageWidthFromBrowserWindow()` |
| A wide table or image makes all the content smaller | the browser window widens to the content, then the entire layout is scaled to the page (`AutoResizeHtmlViewerWidth`, true unless changed); the drawn zoom is in `ConversionInfo.PrintZoom` | use a wider page for the wide content: `converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape)`, or a page with the content width: `converter.PageWidthFromBrowserWindow(1400)` |
| Additional margin on top or left | the HTML body margin adds to the page margins | assign `o.TopMargin`/`o.LeftMargin` in points, and put `body { margin: 0 }` into the HTML |
| Bad page breaks; images split across pages | the HTML has no break rules | CSS rules: `break-before/after: page`, and `break-inside: avoid` (or `page-break-*`) for elements that must stay together; `o.RepeatTableHeaderFooter = true` makes `<thead>`/`<tfoot>` repeat |
| Screen styles only, `@media print` has no effect | screen is the default media type | `MediaType = "print"` |
| Substituted fonts, boxes for Unicode text | the server lacks the font | add the fonts to the server, or embed web fonts in the HTML (`@font-face`, WOFF2); fonts in use are embedded as subsets by the converter automatically |
| Right-to-left text, Arabic, Indic, Thai | - | the Chromium engine supports them; set `dir="rtl"` / the right `lang`, with fonts that have the glyphs |
| Certificate error on an HTTPS page | internal CA or self-signed certificate | add the CA to the server; keep `IgnoreCertificateErrors = true` for development and for your own pages only |
| Page reachable only via a proxy | proxy not configured | `converter.ProxyOptions.Type = NetworkProxyType.Http`, `HostName`, `PortNumber`, plus `Username`/`Password` if the proxy asks for authentication |
| Login required by the page | credentials missing | user name and password in `AuthenticationOptions`, or pass the session on: `HttpRequestCookies.Add(...)`, `HttpRequestHeaders.Add("Authorization", ...)`; the browser session is **not** shared with the converter automatically |
| Blocked mixed content | HTTP resources loaded by an HTTPS page | serve those resources over HTTPS, or set `AllowInsecureContent = true` when you trust the page |
| Unwanted links in the PDF | - | links are taken from the HTML: delete the anchors or neutralise them in CSS/HTML ahead of the conversion |
| Landscape or a custom size | - | `converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape)`; a custom size is `new PdfPageSize(width, height)` in points, given to the layout method |
| Other PDFs joined to the result | - | `o.AddStartPdf(pdfBytes)` / `o.AddEndPdf(pdfBytes)` ahead of the conversion, or `PdfMerge` after it (the `winnovative-pdf-next-pdf-merge` skill explains this) |
| Exception "converter instances are not reusable" | one converter object ran a second conversion | make a new converter per conversion, in loops and cached services too |
| Linux: runs on Windows but not on Linux | system packages or execute permissions are missing | apply the Linux section of the `winnovative-pdf-next-deployment` skill, in the order given there |

Open the page in Chrome before any other test, because Winnovative PDF Next outputs what Chrome renders. A problem that Chrome shows as well must be fixed in the HTML/CSS.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/, Support Q&A page: https://www.winnovative-software.com/faq

- Troubleshooting topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/troubleshooting.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
