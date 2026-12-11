---
name: winnovative-pdf-next-pdf-metadata
description: "Control the description stored in a PDF document and the way viewers open it with Winnovative PDF Next: the title, author, subject, keywords, creator, dates and language of the document, the page layout and the page mode, behaviour in full screen, text order, the print scaling that the print dialog proposes, and the remaining viewer preference flags."
---

# Winnovative PDF Next: PDF document description and viewer preferences

With Winnovative HTML to PDF Converter you can define PDF viewer preferences, which a PDF viewer applies when it displays the generated PDF document. The menu and the toolbar of the viewer can be hidden. The viewer can be told to show the bookmarks, the thumbnails or the attachments at first. The page layout can be set to one column or to two columns.

The types are in the `Winnovative.Pdf.Next` namespace. Each target platform has its own NuGet package and you
install one of them, for example `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfDocumentInfo`**: Groups the options that control the description of the PDF document (title, author, keywords, etc)
- **`ViewerPreferences`**: The viewer preferences of the PDF document that the HTML to PDF converter generates
- **`ViewerPageLayout`**: A name object that gives the page layout to use when the document is opened.
- **`ViewerPageMode`**: A name object that gives the way the document should be displayed when it is opened.
- **`ViewerFullScreenExitMode`**: A ViewerPreferences value that says how the document is displayed after full-screen mode is left
- **`ViewerTextOrder`**: A ViewerPreferences value that gives the predominant reading order of text.
- **`ViewerPrintScaling`**: A ViewerPreferences value that gives the page scaling preselected in the print dialog of the viewer application.

This skill covers 7 types with 38 public members. `references/api.md` lists every member together with
its shipped summary. If a member name is not in that list, do not guess it.

## Viewer Preferences of the Generated PDF Document

### Print Scaling Preference

```csharp
htmlToPdfConverter.PdfViewerPreferences.PrintScaling = ViewerPrintScaling.None;
```

The page scaling that the print dialog of the viewer proposes is chosen with `ViewerPreferences.PrintScaling`.
With `ViewerPrintScaling.None` the pages print at actual size, which forms, labels and other documents measured on
paper require. The default value is `ViewerPrintScaling.AppDefault`; it lets the viewer decide the scaling.

`references/examples.md` has the full code of the 3 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/set-pdf-viewer-preferences.htm

- Topic on setting the PDF viewer preferences of the generated PDF document: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/set-pdf-viewer-preferences.htm

## Rules for all the samples in this skill

- A converter instance works for a single conversion only. Calling it a second time throws, so make a new
  converter each time you convert.
- Set the static field `Licensing.LicenseKey` once in each process, and do so before the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
