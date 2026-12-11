---
name: winnovative-pdf-next-untrusted-html
description: "Secure Winnovative PDF Next for HTML supplied by users: BlockedHosts, LocalFilesEnabled, LocalhostEnabled, UncPathEnabled, MaxJsRedirects, NavigationTimeout, PageNumberLimit, JavaScriptEnabled, EnableSiteIsolation, and the reasons to leave DisableWebSecurity, IgnoreCertificateErrors, AllowInsecureContent and EnableElevatedRendering turned off. Applies to questions about SSRF and resource limits."
---

# Winnovative PDF Next: safe conversion of HTML you do not trust

The types are in the `Winnovative.Pdf.Next` namespace. Pick the single NuGet package that matches the target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, and install it.

## Threat model

A real Chromium does the rendering. When a user supplies a URL or an HTML string, the engine
follows links, resolves `file://` references, reaches internal hosts and runs JavaScript. The settings
described below are properties of `HtmlToPdfConverter` and `HtmlToImageConverter`. `PdfHtmlTemplate` has
them too, for headers, footers and stamps. For the shared engine process, `GlobalSettings.PersistentRenderer`
also has the five browser security settings listed in the second table.

## Reducing the attack surface with settings

```csharp
var converter = new HtmlToPdfConverter();

// Refuse requests to hosts the document must never reach, each written as it appears in the URLs
converter.BlockedHosts.Add("169.254.169.254");
converter.BlockedHosts.Add("metadata.google.internal");

// Keep the renderer away from the file system and from the machine itself
converter.LocalFilesEnabled = false;
converter.LocalhostEnabled = false;
converter.UncPathEnabled = false;
converter.EnableElevatedRendering = false;

// Bound the work a single document can cause
converter.NavigationTimeout = 20;
converter.ConversionDelay = 0;
converter.MaxJsRedirects = 2;
converter.PdfDocumentOptions.PageNumberLimit = 200;

byte[] pdf = converter.ConvertHtml(untrustedHtml, null);
```

With `null` as the base URL, relative references cannot resolve against a host chosen by the
caller. A host added to `BlockedHosts` is blocked together with its subdomains. The comparison of hosts
is done on names. For that reason a blocked IP address leaves the host names that resolve to it unblocked.

## Settings that stay off when content is untrusted

The settings below are meant for first-party pages that you control. Every one of them either takes
away a protection of the browser or grants the document access that it has no need for.

| Setting | Default | What is given away |
| --- | --- | --- |
| `DisableWebSecurity` | false | CORS and the same-origin policy |
| `IgnoreCertificateErrors` | false | validation of TLS |
| `AllowInsecureContent` | false | the blocking of mixed content |
| `EnableElevatedRendering` | true | the elevated privileges of an application that runs elevated, on Windows |
| `LocalFilesEnabled` | true | local file access |
| `LocalhostEnabled` | true | access to the local machine |
| `UncPathEnabled` | true | network share access |

The default of `EnableSiteIsolation` is false. When it is true, frames of a page that come from different
sites are rendered in separate processes. This is the site isolation that a browser applies.

## Isolation by process

With `GlobalSettings.HtmlRendererMode = HtmlRendererMode.ProcessPerConversion` every conversion runs
in an operating system process of its own. A document that causes a crash or a hang then has no
effect on any other document. The price is that the engine starts up again for each conversion. With
untrusted input this price is usually acceptable. The rendering modes skill gives the difference in performance.

In `PersistentProcess` mode a conversion still gets a browser of its own and a private
context that has separate cookies, cache and storage. Conversions therefore share the process and
no state.

## Rules for all the samples in this skill

- A converter instance can be used only once. Each conversion needs its own new converter, because
  calling the same instance a second time throws an exception.
- Assign the static field `Licensing.LicenseKey` a single time in each process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.
