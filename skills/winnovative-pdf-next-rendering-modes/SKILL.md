---
name: winnovative-pdf-next-rendering-modes
description: "Configure how Winnovative PDF Next runs its Chromium rendering process: the default PersistentProcess mode compared with ProcessPerConversion, the GlobalSettings.PersistentRenderer settings, warm start, recycling by idle time and by lifetime, MaxParallelConversions, telemetry of restarts and health checks. Apply it to questions about throughput, memory and services that run for a long time."
---

# Winnovative PDF Next: the persistent engine and the rendering modes

The HTML to PDF and HTML to Image converters hand the HTML pages to a separate process for rendering. This process is the HTML rendering engine, a headless Chromium browser that ships with the library. On behalf of the application the library manages this process in one of two ways, named rendering modes. The mode is set globally in the library. It governs all the HTML conversions of the application, and that includes converting the HTML templates of headers and footers.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

## Types in this skill

- **`GlobalSettings`**: Holds the global settings that control how the library behaves inside the application
- **`HtmlRendererMode`**: Selects the way the HTML renderer process is managed when the application converts HTML.
- **`PersistentRendererSettings`**: Settings at process level for the persistent HTML renderer process, which is in use when HtmlRendererMode is set to PersistentProcess. Every HTML conversion is subject to them
- **`PersistentRendererStatus`**: Reports the state of the persistent HTML renderer process so that health checks and diagnostics can use it.
- **`PersistentRendererRestartReason`**: Tells why a persistent HTML renderer process was stopped or replaced.
- **`PersistentRendererRestartedEventArgs`**: Carries the PersistentRendererRestarted event data.

In total: 6 types with 40 public members. `references/api.md` lists all members with their shipped
summaries; never invent a member name absent from that file.

## The Persistent Rendering Engine and the HTML to PDF Rendering Modes

### Two Modes of Rendering

```csharp
// The default: one rendering engine process for the application
GlobalSettings.HtmlRendererMode = HtmlRendererMode.PersistentProcess;

// A rendering engine process for each conversion
GlobalSettings.HtmlRendererMode = HtmlRendererMode.ProcessPerConversion;
```

### How to Monitor the Persistent Process

```csharp
GlobalSettings.PersistentRendererRestarted += (sender, e) =>
    logger.LogWarning("HTML rendering engine replaced: {Reason}, new process {ProcessId}", e.Reason, e.ProcessId);

var status = GlobalSettings.PersistentRendererStatus;
if (status.IsRunning)
    logger.LogInformation("Engine process {ProcessId}: {Sent} conversions sent, {InFlight} in progress",
        status.ProcessId, status.ConversionsSent, status.ConversionsInFlight);
```

### The Persistent Process in an ASP.NET Core Application

```csharp
var app = builder.Build();

app.Lifetime.ApplicationStarted.Register(() => GlobalSettings.StartPersistentRenderer());
app.Lifetime.ApplicationStopping.Register(() => GlobalSettings.StopPersistentRenderer());
```

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-pdf-rendering-modes.htm

## Parallel Conversion of Multiple HTML Pages to PDF

Several HTML documents can be converted to PDF at the same time with Winnovative PDF Next. Run the asynchronous HTML to PDF methods, for example `HtmlToPdfConverter.ConvertUrlAsync(String, CancellationToken)`, in parallel tasks, then join the PDFs they return by calling the `PdfMerge.AddPdf(Byte[], String)` method on the `PdfMerge` class. On the PDF that results, the PdfMerge class lets you apply a digital signature, configure the PDF viewer preferences and set security options.

The 1 complete sample of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-multiple-html-to-pdf-in-parallel.htm

## Rules valid for all the samples in this skill

- A converter instance works for one conversion only. Build a new one each time; calling the same
  instance again throws.
- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.
- All conversion methods come with an asynchronous form named with the `Async` suffix, which accepts a `CancellationToken`.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
