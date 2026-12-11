---
name: winnovative-pdf-next-html-loading
description: "Configure the way Winnovative PDF Next loads the HTML: authentication, cookies, custom HTTP headers, the GET and POST methods, proxy servers of HTTP and SOCKS5 type with their authentication and bypassed hosts, the current ASP.NET session, local files, UNC paths, localhost, lazy images, web fonts, redirects and the navigation timeout."
---

# How Winnovative PDF Next loads the HTML page

Several kinds of authentication can protect the web page that you need to convert. Integrated Windows Authentication, Forms Authentication and custom Login pages are the methods met most often. The Winnovative HTML to PDF Converter is able to resolve each of these authentication types.

The namespace is `Winnovative.Pdf.Next`. Add a single NuGet package chosen by the platform you target,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Types in this skill

- **`AuthenticationOptions`**: With the authentication options you give the username and the password for access to an HTML page
- **`NameValuePair`**: A pair made of a name and a value
- **`NameValuePairsCollection`**: A collection that holds NameValuePair objects
- **`LazyImagesLoadMode`**: An enumeration with the options available as loading mode of lazy images
- **`ProxyOptions`**: Describes the network proxy through which the HTML page and its resources are loaded. It takes effect if a host name is set and Type differs from None
- **`NetworkProxyType`**: Which kind of network proxy loads the HTML page and the resources of the page

In total: 6 types, 19 public members. `references/api.md` lists every member next to its shipped
summary. Never guess a member name that the file does not contain.

Configure a proxy server through `ProxyOptions`, reached as `HtmlToPdfConverter.ProxyOptions` or `HtmlToImageConverter.ProxyOptions`.
Its members are `Type` (`NetworkProxyType.Http` or `Socks5`), `HostName` and `PortNumber`, then `Username` and `Password` when
an HTTP proxy asks for authentication, and `BypassedHosts`, which names the hosts contacted without the proxy. If you set no
proxy, the system network settings apply.

## HTML pages that require authentication

### Code sample: authentication options set explicitly

```csharp
// Create the HTML to PDF converter
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();
// Set authentication options
htmlToPdfConverter.AuthenticationOptions.Username = username;
htmlToPdfConverter.AuthenticationOptions.Password = password;

// Create the HTML to Image converter
HtmlToImageConverter htmlToImageConverter = new HtmlToImageConverter();
// Set authentication options
htmlToImageConverter.AuthenticationOptions.Username = username;
htmlToImageConverter.AuthenticationOptions.Password = password;
```

### Code sample: Forms Authentication cookie set explicitly

```csharp
HtmlToPdfConverter htmlToPdfConverter = new HtmlToPdfConverter();

// Add the authentication cookie to request
htmlToPdfConverter.HttpRequestCookies.Add(AuthCookieName, AuthCookieValue);

htmlToPdfConverter.ConvertUrl(urlToConvert);
```

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-pages-with-authentication.htm

## Cookies for the HTML page request

HTTP cookies can be sent with the request for the HTML page by the Winnovative HTML to PDF Converter. Put them in the `HtmlToPdfConverter.HttpRequestCookies` collection, and the converter uses them at the moment it requests the page to convert.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-cookies-to-html-page-request.htm

## HTTP headers for the HTML page request

The request for the HTML page can carry HTTP headers that you add in the Winnovative HTML to PDF Converter. Several standard HTTP headers tell the web server important things about what the browser is capable of, for instance the content type, the encoding and the language it accepts, the connection mode and the user agent.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/add-http-headers-to-html-page-request.htm

## GET and POST HTTP methods for reaching a HTML page

A HTML page can be requested with the GET or with the POST HTTP method in the Winnovative HTML to PDF Converter. Unless you choose otherwise, the converter requests the page with GET. With GET, the query string can carry the parameters. With POST, the parameters are sent in the form of the HTTP request.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/access-html-pages-with-get-and-post.htm

## Same session conversion of a HTML page to PDF

A different page of the same application can be converted with the Winnovative HTML to PDF Converter. Values that you entered in the HTML form are passed on to that other HTML page, which uses them when it is converted to PDF.

### Code sample: session variables shown in the converted HTML page

```html
@model Winnovative_Next_AspNetDemo.Models.HTML_to_PDF.Convert_Page_in_Same_Session_ViewModel
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <base href="@Url.Content("~/")" />
    <link href="img/wnv.ico" rel="shortcut icon" />
    <link href="styles/styles.css" type="text/css" rel="stylesheet">
    <title>Display Session Variables</title>
</head>
<body>
    <div>
        <b style="font-size: 16px">The session variables</b><br />
        <br />
        <b>First Name:</b>&nbsp;<span id="firstNameLabel">@Model.FirstName</span><br />
        <b>Last Name:</b>&nbsp;<span id="lastNameLabel">@Model.LastName</span><br />
        <b>Gender:</b>&nbsp;<span id="genderLabel">@((Model.Gender == "Male") ? "Male" : "Female")</span><br />
        <b>I have a car:</b>&nbsp;<span id="haveCarLabel">@(Model.HaveCar ? "Yes" : "No")</span><br />
        <div id="carTypePanel" style="display : @(Model.HaveCar ? "inline" : "none")">
            <b>Car Type:</b>&nbsp;<span id="carTypeLabel">@Model.CarType</span><br />
        </div>
        <b>Comments:</b>&nbsp;<span id="commentsLabel">@Model.Comments</span><br />
    </div>
</body>
</html>
```

`references/examples.md` holds in full the 2 samples of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-page-to-pdf-in-same-session.htm

## Web fonts in HTML converted to PDF

Web fonts are fully supported by the Winnovative HTML to PDF Converter. A HTML page references them through @font-face rules, and the computer on which the converter runs does not need to have them installed. The fonts are downloaded by the converter automatically and then used in the PDF document it generates.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-with-web-fonts-to-pdf.htm

## Conversion through a proxy server

The HTML page and its resources can be loaded by the Winnovative HTML to PDF Converter through a proxy server of HTTP or SOCKS5 type. To configure the proxy, use the `ProxyOptions` object that the `HtmlToPdfConverter.ProxyOptions` property returns. No proxy is set by default, and in that case the system network settings apply.

`references/examples.md` holds in full the 1 sample of the topic.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/convert-html-through-proxy-server.htm

## Rules for all the samples of this skill

- A converter instance serves one conversion only. Make a new converter each time, because the
  second call on a used instance throws.
- The static field `Licensing.LicenseKey` is set one time in a process, ahead of the first conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
