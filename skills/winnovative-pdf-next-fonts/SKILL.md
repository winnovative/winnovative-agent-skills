---
name: winnovative-pdf-next-fonts
description: "Use fonts in PDF documents made with Winnovative PDF Next: the 14 standard PDF fonts, registering TrueType and OpenType fonts from files and directories, the font directories of the system, CJK base fonts, font styles, and subsetting by Unicode range."
---

# Winnovative PDF Next: working with fonts

The namespace is `Winnovative.Pdf.Next`. Install the single NuGet package that matches your target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`PdfFontManager`**: Has the methods that load, register and create PDF fonts
- **`PdfFont`**: A font with which text is rendered in a PDF document
- **`PdfBaseFont`**: A base font from which styled fonts can be created
- **`PdfStandardFont`**: The standard PDF fonts, which are built in and which PDF readers always have. No embedding is needed for these fonts, and they are useful for small file si...
- **`PdfFontStyle`**: Flags for the font style applied when text is rendered
- **`PdfUnicodeRanges`**: Predefined ranges of Unicode characters to pass to CreateBaseFont. A range is an array of two integers that give the inclusive start and ...

Covered here: 6 types with 77 public members. `references/api.md` lists every member
with its shipped summary. Never guess a member name that is missing from that list.

## Fonts come in three kinds

**Standard fonts** are 14 fonts that all PDF readers have. Because they are not embedded, they add
nothing to the file size. The lack of embedding also rules them out for PDF/A and PDF/UA documents.
For such documents, create the fonts from a font file.

```csharp
PdfFont font = PdfFontManager.CreateStandardFont(PdfStandardFont.Helvetica, 12f);
var title = new PdfTextElement("Report", font) { X = 20, Y = 20 };
```

**Registered fonts** come from TrueType or OpenType files that you provide. A file is registered a
single time, and after that fonts are created by the name of the family.

```csharp
PdfFontManager.RegisterFont("fonts/Inter-Regular.ttf");
PdfFontManager.RegisterFontDirectory("fonts");
PdfFontManager.RegisterSystemFontDirectories();

PdfFont body = PdfFontManager.CreateRegisteredFont("Inter", 11f, PdfFontStyle.Normal);
```

To find out at run time which fonts are available, use `PdfFontManager.IsFontRegistered`, `GetRegisteredFamilies()`
and `GetRegisteredFonts()`. This is important in a container whose host has no installed fonts.

**CJK base fonts** are for Chinese, Japanese and Korean.

```csharp
PdfBaseFont cjkBase = PdfFontManager.CreateCjkBaseFont("STSong-Light", "UniGB-UCS2-H");
PdfFont cjk = PdfFontManager.CreateFont(cjkBase, 12f);
```

## Standard fonts in documents that already exist

An existing document may use standard fonts and not embed them. If such a document is written for a PDF standard
where embedded fonts are required, an embedded font takes the place of every standard font. `PdfTagger` does this
when it saves a PDF/UA document (`winnovative-pdf-next-pdf-tagging`). Call `PdfFontManager.SetStandardFontSubstitute`
to choose the font that replaces a standard font. A default font is used when no substitute has been chosen.

```csharp
PdfBaseFont substitute = PdfFontManager.CreateBaseFont("fonts/LiberationSans-Regular.ttf", true, null);
PdfFontManager.SetStandardFontSubstitute(PdfStandardFont.Helvetica, substitute);
```

When a bold or italic standard font has no substitute of its own, it gets the substitute that was set for the
regular font of the same family. To remove a substitute that was set earlier, pass `null` as the font.

## Font subsetting

A font file is loaded with `PdfFontManager.CreateBaseFont(path, subset, unicodeRanges)`. When `subset` is set,
the document receives only the glyphs it uses. Form fields that can be edited require the full font.
The `unicodeRanges` argument limits the ToUnicode map of a font that has a large character set, such as CJK,
and `PdfUnicodeRanges` provides predefined ranges for it.

## Fonts used by HTML

As in a browser, HTML takes the fonts it references from those installed on the machine or from `@font-face`
rules in the page. `PdfFontManager` does not supply them.

The Core PDF API is where `PdfFontManager` applies. That means text which you draw yourself with `PdfTextElement`
in a `PdfDocument`, a `PdfEditor` or a `PdfTemplate`.

## Text measurement

Call `PdfFont.GetTextWidth(text)` to get the width, in points, that a text has when it is written with the font on a
single line. `Ascent` and `Descent` give how far the top and the bottom of the line box are from the baseline. With these
values you can fit or align text before adding it. For Word documents the fonts are selected on the converter through
`UseEmbeddedFonts`, `FontFiles` and `FallbackFontFiles` (`winnovative-pdf-next-document-converters`).

## Characters that a font cannot show

Pass a text to `PdfFont.GetMissingCharacters` and you receive those of its characters that the font has no shape for. Text written in a font that lacks its characters does not show in the document. Test the text ahead of writing it, and switch to a different font if the returned value is not empty.

## Rules for all the samples in this skill

- A converter instance works only once. Each conversion needs a new converter, because
  a second call on one instance throws.
- Assign the static field `Licensing.LicenseKey` a single time per process, ahead of the first conversion.
- Each conversion method also has an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.
