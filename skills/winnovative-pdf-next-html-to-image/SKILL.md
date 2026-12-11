---
name: winnovative-pdf-next-html-to-image
description: "Capture an HTML string or a URL as a PNG, JPEG or WebP image in .NET using HtmlToImageConverter from Winnovative PDF Next: size of the viewport, capture of the entire page, type and quality of the image, DPI resolution, proxy server, selectors for elements."
---

# Winnovative PDF Next: images from HTML

HTML strings and HTML pages can also be converted by Winnovative PDF Next for .NET into raster images, in WebP, JPG or PNG format, and a few lines of code are enough for it. This section presents the basic converter settings.

Everything is in the `Winnovative.Pdf.Next` namespace. Reference a single NuGet package, the one built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

## Types in this skill

- **`HtmlToImageConverter`**: Class whose methods build a raster image out of an HTML string or out of the web page found at a URL. The image it produces can then be saved
- **`ImageType`**: Lists the image formats that can be chosen
- **`CaptureEntirePageMode`**: Enumeration with the available ways to capture an image of the whole HTML page and not only of the viewport that is visible

This skill covers 3 types that have 55 public members. `references/api.md` lists every member together with
its shipped summary. When a member name is absent from that file, do not invent it.

The image resolution in DPI is set by `Resolution`, and its default is 96. The pixel size of the image equals the size of
the content times `Resolution / 96`, while the page layout stays as it is. A value of 192 therefore produces the same page
as a sharper image.

Some pages load first and then fill in their content from JavaScript. For them, set `WaitForSelector`: the conversion
begins once an element that matches the given CSS selector exists in the HTML document. The alternative is
`ConversionDelay`, which waits for a number of seconds.

## Overview of the HTML to Image Converter

The 1 sample of this topic is given in full in `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-image-converter-overview.htm

## Selecting the HTML Elements to Convert to Image

A CSS selector lets you limit the conversion to chosen parts of an HTML page. With it you decide precisely what content the image will contain, and whether the elements that were not selected are removed or merely hidden.

The 1 sample of this topic is given in full in `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-convert-to-image.htm

## Selecting the HTML Elements to Exclude from Image

A CSS selector also lets you keep chosen parts of an HTML page out of the image. With it you decide precisely what content the image will leave out, and whether the excluded elements are removed or merely hidden.

The 1 sample of this topic is given in full in `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-exclude-from-image.htm

- Overview page of the HTML to Image Converter: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/html-to-image-converter-overview.htm
- Page about selecting the HTML elements to convert to image: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-convert-to-image.htm
- Page about selecting the HTML elements to exclude from image: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/select-html-elements-to-exclude-from-image.htm

## Rules valid for all the samples in this skill

- A converter instance serves one conversion only. Build a new converter each time, because calling the same
  instance a second time throws.
- Assign the static field `Licensing.LicenseKey` a single time in the process, ahead of the first conversion.
- For each conversion method there is an asynchronous counterpart with the `Async` suffix, and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available as code that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
