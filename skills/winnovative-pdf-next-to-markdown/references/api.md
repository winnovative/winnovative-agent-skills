# Convert to Markdown: complete API surface

Generated from the XML documentation shipped in the Winnovative PDF Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## HtmlToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_HtmlToMarkdownConverter.htm

Converts a web page at a given URL or a HTML string to Markdown. The headings, paragraphs, lists, tables, links, images, quotes and code of the HTML document are written with the Markdown syntax. The resulting Markdown text can be returned as a string or written to a file. The HTML to Markdown conversion requires the same runtime as the HTML to PDF conversion

### Properties

- `AllowInsecureContent`: Allows loading insecure HTTP content in secure HTTPS pages. The default value is false
- `AuthenticationOptions`: This property can be set with a username and password to authenticate with the web server before accessing the HTML page
- `BlockedHosts`: A list of hosts the converter is not allowed to access when loading the page and its resources. An entry also blocks the subdomains of the host. Hosts are compared by name, so blocking an IP address does not block the host names that resolve to it
- `ConversionDelay`: An additional time in seconds to wait for asynchronous items to be completely loaded or for a web page redirect to finish before starting the conversion in HTML to Markdown converter. It is used when the conversion triggering mode is Auto. Default value is 0
- `ConvertedElementsSelector`: Gets or sets the CSS selector used to identify the elements to include in the Markdown output. If this is not set or matches no elements, the entire HTML document will be converted
- `DisableWebSecurity`: Disables web security features such as CORS and same-origin policy. The default value is false
- `EnableElevatedRendering`: Enables the HTML renderer to inherit the elevated privileges of the application using the library when the application is running elevated on Windows. The default value is true
- `EnableSiteIsolation`: Enables site isolation, which renders the frames of a page that come from different sites in separate processes. The default value is false
- `EnableSoftwareGpuRendering`: When set to true, hardware GPU rendering is disabled and software rendering is used. When set to false, hardware GPU rendering is allowed and is further controlled by GpuRenderingEnabled and GpuCompositingEnabled. The default value is false
- `EncodeHttpPostFields`: When true (default), the converter applies application/x-www-form-urlencoded encoding to the names and values in the HttpPostFields collection when building the POST request body. Set to false only if the names and values are already form-urlencoded
- `ExcludedElementsSelector`: Gets or sets the CSS selector used to identify elements that should be excluded from the Markdown output
- `GpuCompositingEnabled`: A flag indicating if hardware GPU compositing is enabled in the HTML to Markdown converter. This property has effect only when EnableSoftwareGpuRendering is false. The default value is false
- `GpuRenderingEnabled`: A flag indicating if hardware GPU rendering is enabled in the HTML to Markdown converter. This property has effect only when EnableSoftwareGpuRendering is false. The default value is false
- `HtmlLoaderFilePath`: Sets the full path of the HTML loader file
- `HtmlViewerHeight`: Gets or sets the HTML viewer height in pixels. The default value is 2048 pixels
- `HtmlViewerWidth`: Gets or sets the HTML viewer width in pixels. A responsive HTML document shows the content it has for this width. The default value is 1024 pixels
- `HttpPostFields`: Returns the collection of HTTP POST fields to be used when accessing a web page in HTML to Markdown converter. Each entry contains a parameter name and value. By default the converter form-urlencodes the names and values when building the POST body; see EncodeHttpPostFields if the values are already encoded
- `HttpRequestCookies`: Gets a collection of custom HTTP cookies to be sent by the HTML to Markdown converter to the web server when the web page to convert and the resources referenced by the web page are requested
- `HttpRequestHeaders`: Gets a collection of custom HTTP headers to be sent by the HTML to Markdown converter to the web server when the web page is requested from a URL
- `IgnoreCertificateErrors`: Ignores certificate validation errors such as expired, self-signed or invalid certificates. The default value is false
- `ImageMode`: Gets or sets how the images of the HTML document are written in Markdown. The default value is Link
- `IncludeLinks`: A flag indicating if the links of the HTML document are written as Markdown links. When false only the text of the links is written. The default value is true
- `JavaScriptEnabled`: A flag indicating if JavaScript execution is enabled in HTML to Markdown converter. The default is true
- `LazyImagesLoadMode`: The lazy content loading mode used by the HTML to Markdown converter. This property has effect only if LoadLazyImages is also true. The default mode is Browser
- `LoadLazyImages`: A flag indicating if the content loaded only when it becomes visible, like the lazy images, is loaded before the conversion. The default value is true
- `LocalFilesEnabled`: This property controls if the converter can convert local file. The default value is true
- `LocalhostEnabled`: This property controls if the converter can convert URLs from localhost. The default value is true
- `MaxHtmlViewerHeight`: Gets or sets the maximum HTML viewer height in pixels used to load the lazy content. Value 0 means unlimited. The default value is 32000 pixels
- `MaxJsRedirects`: Gets or sets the maximum number of JavaScript-initiated redirects to follow in the main frame after the initial page load and before starting the conversion. Set this value to 0 to disable following JavaScript redirects. The default value is 10
- `MediaType`: Gets or sets the media type of the HTML document used by the HTML to Markdown converter. By default is not set to any value and the 'screen' CSS media is used
- `NavigationTimeout`: The HTML to Markdown converter navigation timeout in seconds. Default value is 120
- `PersistentHttpRequestHeaders`: This property can be set to true to send the custom headers defined by the HttpRequestHeaders property whenever an external resource referenced by the web page is requested. The default value of this property is false
- `ProxyOptions`: The network proxy used to load the HTML page and its resources. By default no proxy is set and the network settings of the system are used
- `ScriptToExecuteAfterLoad`: A JavaScript code to execute immediately after the page was loaded. It can be used to automatically click buttons or for other operations before conversion. By default this property is null
- `TriggeringMode`: The conversion triggering mode used by the HTML to Markdown converter. The default value is Auto
- `UncPathEnabled`: This property controls if the converter can convert files from local network. The default value is true
- `WaitForAfterLoadScript`: A flag indicating if the HTML to Markdown converter should wait for the script specified by ScriptToExecuteAfterLoad to finish execution before continuing conversion. By default, this flag is set to false and the conversion continues immediately after the script is started
- `WaitForSelector`: Gets or sets the CSS selector of an element to wait for before starting the conversion. The conversion starts when the HTML document contains an element matching the selector and ends with a navigation timeout error if no such element appears. By default this property is null
- `WriteHtmlToFileBeforeConvert`: When true, the HTML string is first written to a temporary file before conversion. When false, the HTML string is passed directly to the converter without file system involvement. The default value is false

### Methods

- `ConvertHtml`: Converts a HTML string to Markdown using a base URL to resolve external resources and returns the Markdown text. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertHtmlAsync`: Asynchronously converts a HTML string to Markdown using a base URL to resolve external resources and returns the Markdown text. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertHtmlToFile`: Converts a HTML string to Markdown using a base URL to resolve external resources and writes the Markdown text into a file encoded as UTF-8. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertHtmlToFileAsync`: Asynchronously converts a HTML string to Markdown using a base URL to resolve external resources and writes the Markdown text into a file encoded as UTF-8. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertUrl`: Converts an URL to Markdown and returns the Markdown text. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertUrlAsync`: Asynchronously converts an URL to Markdown and returns the Markdown text. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertUrlToFile`: Converts an URL to Markdown and writes the Markdown text into a file encoded as UTF-8. A new instance of HtmlToMarkdownConverter must be created for each call to this method
- `ConvertUrlToFileAsync`: Asynchronously converts an URL to Markdown and writes the Markdown text into a file encoded as UTF-8. A new instance of HtmlToMarkdownConverter must be created for each call to this method

## MarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_MarkdownImageMode.htm

This enumeration defines how the images of a HTML document are written in Markdown

### Fields and values

- `Embed`: The images are written with their alternative text and data, which makes the Markdown text independent of the location of the images. An image that cannot be read is written with its URL
- `KeepSource`: The images are written with their alternative text and the source they have in the HTML document, which is an URL or the data of the image
- `Link`: The images are written with their alternative text and URL. An image that has its data inside the HTML document is written as its alternative text
- `None`: The images are not written in Markdown

## WordToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_WordToMarkdownConverter.htm

Converts Word (.docx) documents to Markdown text with their headings, lists, tables, links, notes and pictures

### Properties

- `ImageFileName`: The name of the image files saved when ImageMode is File, without number and extension. The default value is "image"
- `ImageMode`: The way the pictures of the document are written in Markdown. The default value is None
- `ImagesFolder`: The folder where the images are saved as files when ImageMode is File
- `ImagesLinkPath`: The path written before the image file names in the Markdown links when ImageMode is File. By default it is the name of the images folder
- `OpenPassword`: Gets or sets the password to open the Word document, when the document is protected with a password

### Methods

- `ConvertToMarkdown`: Converts a Word document given as a byte array to Markdown
- `ConvertToMarkdown`: Converts a Word file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a Word document given as a byte array to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a Word file to Markdown
- `ConvertToMarkdownFile`: Converts a Word document given as a byte array to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFile`: Converts a Word file to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFileAsync`: Asynchronously converts a Word document given as a byte array to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFileAsync`: Asynchronously converts a Word file to Markdown and saves the text in a file in UTF-8 encoding

## WordToMarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_WordToMarkdownImageMode.htm

The way the pictures of a Word document are written in Markdown

### Fields and values

- `Embed`: The images are embedded in the Markdown text
- `File`: The images are saved as files in a folder and the Markdown text links to them
- `None`: The pictures are written with their alternative text, without the images

## ExcelToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_ExcelToMarkdownConverter.htm

Converts Excel (.xlsx) workbooks to Markdown text with the content of each worksheet written as tables

### Properties

- `ConvertOnlyFirstWorksheet`: Gets or sets a value indicating whether only the first worksheet of the workbook should be converted. When false, all worksheets in the workbook are converted. The default value is false
- `DisplayWorksheetTitle`: Gets or sets a value indicating whether the worksheet title is written as a heading before the content of each worksheet. The default value is true
- `ImageFileName`: The name of the image files saved when ImageMode is File, without number and extension. The default value is "image"
- `ImageMode`: The way the pictures of the workbook are written in Markdown, after the content of their worksheet. The default value is None
- `ImagesFolder`: The folder where the images are saved as files when ImageMode is File
- `ImagesLinkPath`: The path written before the image file names in the Markdown links when ImageMode is File. By default it is the name of the images folder
- `OpenPassword`: Gets or sets the password to open the Excel workbook, when the workbook is protected with a password
- `RecalculateFormulas`: Whether the formulas that have a value stored in the workbook are calculated again during the conversion. This is normally not needed. Set it for a workbook saved with values that are out of date or to have the functions that give the current date and time show the time of the conversion. The default value is false

### Methods

- `ConvertToMarkdown`: Converts an Excel file to Markdown
- `ConvertToMarkdown`: Converts an Excel workbook given as a byte array to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts an Excel file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts an Excel workbook given as a byte array to Markdown
- `ConvertToMarkdownFile`: Converts an Excel file to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFile`: Converts an Excel workbook given as a byte array to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFileAsync`: Asynchronously converts an Excel file to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFileAsync`: Asynchronously converts an Excel workbook given as a byte array to Markdown and saves the text in a file in UTF-8 encoding

## ExcelToMarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_ExcelToMarkdownImageMode.htm

The way the pictures of an Excel workbook are written in Markdown

### Fields and values

- `Embed`: The images are embedded in the Markdown text
- `File`: The images are saved as files in a folder and the Markdown text links to them
- `None`: The pictures are written with their alternative text, without the images

## RtfToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_RtfToMarkdownConverter.htm

Converts RTF documents to Markdown text with their headings, lists, tables, links, notes and pictures

### Properties

- `ImageFileName`: The name of the image files saved when ImageMode is File, without number and extension. The default value is "image"
- `ImageMode`: The way the pictures of the document are written in Markdown. The default value is None
- `ImagesFolder`: The folder where the images are saved as files when ImageMode is File
- `ImagesLinkPath`: The path written before the image file names in the Markdown links when ImageMode is File. By default it is the name of the images folder

### Methods

- `ConvertFileToMarkdown`: Converts an RTF file to Markdown
- `ConvertFileToMarkdownAsync`: Asynchronously converts an RTF file to Markdown
- `ConvertFileToMarkdownFile`: Converts an RTF file to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertFileToMarkdownFileAsync`: Asynchronously converts an RTF file to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertStreamToMarkdown`: Converts an RTF document read from a stream to Markdown
- `ConvertStreamToMarkdownAsync`: Asynchronously converts an RTF document read from a stream to Markdown
- `ConvertStreamToMarkdownFile`: Converts an RTF document read from a stream to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertStreamToMarkdownFileAsync`: Asynchronously converts an RTF document read from a stream to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertStringToMarkdown`: Converts an RTF document given as a string to Markdown
- `ConvertStringToMarkdownAsync`: Asynchronously converts an RTF document given as a string to Markdown
- `ConvertStringToMarkdownFile`: Converts an RTF document given as a string to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertStringToMarkdownFileAsync`: Asynchronously converts an RTF document given as a string to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdown`: Converts an RTF document given as a byte array to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts an RTF document given as a byte array to Markdown
- `ConvertToMarkdownFile`: Converts an RTF document given as a byte array to Markdown and saves the text in a file in UTF-8 encoding
- `ConvertToMarkdownFileAsync`: Asynchronously converts an RTF document given as a byte array to Markdown and saves the text in a file in UTF-8 encoding

## RtfToMarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_RtfToMarkdownImageMode.htm

The way the pictures of an RTF document are written in Markdown

### Fields and values

- `Embed`: The images are embedded in the Markdown text
- `File`: The images are saved as files in a folder and the Markdown text links to them
- `None`: The pictures are not written

## PdfToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfToMarkdownConverter.htm

Converts PDF documents to Markdown. The headings, paragraphs, lists, tables, code and links found in the text of the pages are written with the Markdown syntax. A converter instance can be used for a single conversion

### Properties

- `DetectTables`: A flag indicating if the text arranged in rows and columns is written as Markdown tables. The default value is true
- `ImageFileName`: The name of the image files saved when ImageMode is File, without number and extension. The default value is "image"
- `ImageMode`: The way the images of the PDF document are written in Markdown. The default value is None
- `ImagesFolder`: The folder where the images are saved as PNG files when ImageMode is File
- `ImagesLinkPath`: The path written before the image file names in the Markdown links when ImageMode is File. By default it is the name of the images folder
- `IncludeLinks`: A flag indicating if the links of the PDF document are written as Markdown links. The default value is true
- `MaxPageCount`: Upper limit for the number of PDF pages to process. A value of 0 means there is no upper limit
- `OwnerPassword`: Owner password to open a password-protected PDF document
- `PdfLoaderFilePath`: Sets the full path of the PDF loader file
- `RemoveHeadersAndFooters`: A flag indicating if the text that repeats at the top and at the bottom of the pages, like the page headers, the page footers and the page numbers, is left out of the Markdown. The default value is true
- `RunTimeoutSec`: The maximum time in seconds allowed for a conversion. The default value is 60 seconds
- `UserPassword`: User password to open a password-protected PDF document. The owner password of the document is accepted here too

### Methods

- `ConvertToMarkdown`: Converts a range of pages of a PDF document in a stream to Markdown
- `ConvertToMarkdown`: Converts a range of pages of a PDF document to Markdown
- `ConvertToMarkdown`: Converts a range of pages of a PDF file to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF document in a stream to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF document to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF file to Markdown
- `ConvertToMarkdown`: Converts the pages of a PDF document in a stream to Markdown, starting from a given page
- `ConvertToMarkdown`: Converts the pages of a PDF document to Markdown, starting from a given page
- `ConvertToMarkdown`: Converts the pages of a PDF file to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF document in a stream to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF document to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF document in a stream to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF document to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF document in a stream to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF document to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF file to Markdown, starting from a given page

## PdfToMarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_PdfToMarkdownImageMode.htm

The way the images of a PDF document are written in Markdown

### Fields and values

- `Embed`: The images are embedded in the Markdown text
- `File`: The images are saved as PNG files in a folder and the Markdown text links to them
- `None`: The images are left out

## TaggedPdfToMarkdownConverter

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_TaggedPdfToMarkdownConverter.htm

Converts tagged PDF documents to Markdown. The headings, paragraphs, lists, tables, links, quotes and code of the document are written with the Markdown syntax. A document without tags is written as paragraphs of text

### Properties

- `DocumentStructureUsed`: Gets a value indicating whether the tags of the last converted document were used to produce the Markdown
- `ImageFileName`: The name of the image files saved when ImageMode is File, without number and extension. The default value is "image"
- `ImageMode`: The way the images of the figures of the document are written in Markdown. The default value is None
- `ImagesFolder`: The folder where the images are saved as PNG or JPEG files when ImageMode is File
- `ImagesLinkPath`: The path written before the image file names in the Markdown links when ImageMode is File. By default it is the name of the images folder
- `MaxPageCount`: Upper limit for the number of PDF pages to convert. A value of 0 means there is no upper limit
- `OwnerPassword`: Owner password to open a password-protected PDF document
- `UserPassword`: User password to open a password-protected PDF document

### Methods

- `ConvertToMarkdown`: Converts a range of pages of a PDF document in a memory buffer to Markdown
- `ConvertToMarkdown`: Converts a range of pages of a PDF document in a stream to Markdown
- `ConvertToMarkdown`: Converts a range of pages of a PDF file to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF document in a memory buffer to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF document in a stream to Markdown
- `ConvertToMarkdown`: Converts all pages of a PDF file to Markdown
- `ConvertToMarkdown`: Converts the pages of a PDF document in a memory buffer to Markdown, starting from a given page
- `ConvertToMarkdown`: Converts the pages of a PDF document in a stream to Markdown, starting from a given page
- `ConvertToMarkdown`: Converts the pages of a PDF file to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF document in a memory buffer to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF document in a stream to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts a range of pages of a PDF file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF document in a memory buffer to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF document in a stream to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts all pages of a PDF file to Markdown
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF document in a memory buffer to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF document in a stream to Markdown, starting from a given page
- `ConvertToMarkdownAsync`: Asynchronously converts the pages of a PDF file to Markdown, starting from a given page

## TaggedPdfToMarkdownImageMode

Reference: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/T_Winnovative_Pdf_Next_TaggedPdfToMarkdownImageMode.htm

The way the images of the figures of a tagged PDF document are written in Markdown

### Fields and values

- `Embed`: The images are embedded in the Markdown text
- `File`: The images are saved as PNG or JPEG files in a folder and the Markdown text links to them
- `None`: The figures are written with their alternative text, without the images
