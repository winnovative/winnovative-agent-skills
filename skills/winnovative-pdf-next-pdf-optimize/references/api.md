# Reduce PDF file size: complete API surface

Generated from the XML documentation shipped in the Winnovative PDF Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.
## PdfOptimizer

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfOptimizer.htm

Makes an existing PDF document smaller without changing how its pages look: the document is written in a compact form, the data stored more than once is kept once and the data stored without compression is compressed. Images are not resampled and no content is removed. When the document cannot be made smaller it is returned as it was, unless its password protection or its private data was removed. A signed document is refused, because rewriting it would invalidate its signatures, and so is a document with usage rights that extend the features of Adobe Reader for it. A password protected document is opened with its password and returned without protection. A document prepared for fast web view is returned without that preparation

### Properties

- `CompressObjects`: Writes the objects of the document in compressed groups, a form defined by the version 1.5 of the PDF format and read by all current PDF viewers. A document of an older version is written as a version 1.5 document. A PDF/A-1 document is not written this way. The default value is true
- `CompressStreams`: Compresses the data that the document stores without compression. The default value is true
- `MergeDuplicates`: Keeps one copy of the data stored more than once in the document, like the fonts and the images repeated in documents made by merging. The default value is true
- `RemovePrivateData`: Removes the page thumbnails and the private data kept in the document by the applications that made it. Such an application may not be able to edit the document as before. The default value is false
- `Result`: What the last optimization did; null before the first optimization and after an optimization that failed

### Methods

- `Optimize`: Optimizes a PDF document from a file. A password protected document is returned without protection and a document whose private data was asked to be removed is returned without it, even when the returned document is not smaller. Any other document that cannot be made smaller is returned as it was
- `Optimize`: Optimizes a PDF document from a memory buffer. A password protected document is returned without protection and a document whose private data was asked to be removed is returned without it, even when the returned document is not smaller. Any other document that cannot be made smaller is returned as it was, in a new array
- `OptimizeToFile`: Optimizes a PDF document from a file and writes the result to a file
- `OptimizeToFile`: Optimizes a PDF document from a memory buffer and writes the result to a file

## PdfOptimizationResult

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfOptimizationResult.htm

What an optimization of a PDF document did

### Properties

- `DuplicatesMerged`: The number of repeated copies of the same data, like fonts and images stored more than once, that were replaced by one copy
- `EncryptionRemoved`: True when the source document was password protected: the returned document is not protected
- `OptimizedSize`: The size of the returned document in bytes. It equals OriginalSize when the document could not be made smaller and was returned as it was. It can be larger than OriginalSize when the password protection or the private data asked to be removed was taken out of the document: such a document is returned even when it is not smaller
- `OriginalSize`: The size of the source document in bytes
- `StreamsCompressed`: The number of pieces of data that were stored without compression and were compressed
