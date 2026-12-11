---
name: winnovative-pdf-next-html-element-mapping
description: "Pick the parts of an HTML page to convert or to leave out with CSS selectors in Winnovative PDF Next, and find the place each element got in the PDF: ConvertedElementsSelector, ExcludedElementsSelector, HtmlElementsInfo, the positions in HtmlElementInfo, iframes and hidden elements."
---

# Winnovative PDF Next: choosing HTML elements and getting their position in the PDF

A CSS selector limits the conversion to chosen parts of an HTML page. With it you decide precisely what content goes into the PDF, and whether the elements that were not selected are removed or only hidden.

The types are in the `Winnovative.Pdf.Next` namespace. Each target platform has its own NuGet package and you
install one of them, for example `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`HtmlElementInfo`**: Detailed information on the style and the content of one HTML element
- **`HtmlElementInfoCollection`**: A collection of HTML elements that also offers lookup

This skill covers 2 types with 10 public members. `references/api.md` lists every member together with
its shipped summary. If a member name is not in that list, do not guess it.

## Converting Only Selected HTML Elements

`references/examples.md` has the full code of the 1 sample for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-convert-to-pdf.htm

## Excluding Selected HTML Elements from the PDF

A CSS selector can also name the parts of an HTML page that the conversion to PDF must leave out. You decide precisely what content stays out of the PDF, and whether the excluded elements are removed or only hidden.

The 1 sample that belongs to this topic is given in full in `references/examples.md`.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-exclude-from-pdf.htm

## Positions of HTML Elements in the PDF

To learn where HTML elements are placed in the PDF, give a CSS selector that matches those elements. Besides the PDF position, the converter returns further data for each element, for example its ID, tag name, CSS class and text content. The data can drive several kinds of post-processing of the PDF document generated from HTML, and it shows how particular HTML elements are rendered in the final PDF. The code sample draws a colored border around each retrieved element in the PDF, with the color chosen by tag name. Other uses exist as well, for instance attaching a PDF annotation to a particular HTML element.

`references/examples.md` has the full code of the 2 samples for this topic.

Help page of the topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/retrieve-html-element-positions-in-pdf.htm

- Choosing the HTML elements that are converted to PDF: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-convert-to-pdf.htm
- Choosing the HTML elements that are left out of the PDF: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-exclude-from-pdf.htm
- Getting the PDF positions of HTML elements: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/retrieve-html-element-positions-in-pdf.htm

## Rules for all the samples in this skill

- A converter instance works for a single conversion only. Calling it a second time throws, so make a new
  converter each time you convert.
- Set the static field `Licensing.LicenseKey` once in each process, and do so before the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
