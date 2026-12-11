---
name: winnovative-pdf-next-azure
description: "Deploy Winnovative PDF Next to Azure: Azure Functions and App Service with Windows or Linux, AKS and Azure Container Apps. Covers the size of the plan, the system packages for Linux, configuration of the runtime, and deployment as a container image, which requires no setup when the application starts."
---

# Winnovative PDF Next on Azure

Applications hosted on Azure App Service, Azure Functions, Azure Container Apps and Azure Kubernetes Service can create and process PDF documents once the Winnovative PDF Next for .NET library is integrated into them.

The namespace is `Winnovative.Pdf.Next`. Reference the single NuGet package of your target platform, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

Winnovative PDF Next works in Linux containers and in 64-bit Azure App Service and Azure Functions on both Windows and Linux.
Windows requires nothing extra. On Linux, the HTML to PDF Converter depends on four system packages. Install them at startup,
or deploy a container image that contains them already; for production the documentation recommends the image.

## Size of the plan (as the documentation gives it)
- Converting HTML to PDF is heavy on memory and CPU. App Service Windows: at least **B1** at low volume, **B2** to develop,
  **P1v3** or above in production; Free and Shared do not fit. App Service Linux: F1 to test, B2 to develop,
  P1v3 or above in production.
- For Azure Functions use an **App Service plan or Premium**. **Neither the Consumption nor the Flex Consumption plan is suitable**.
  The minimum is B1 on Windows and B2 on Linux. On Linux the publish profile of Visual Studio is set to the *Portable* target runtime.
- For Azure Container Apps give every replica **2 vCPUs and 4 GiB** or more. A replica stays ready when `--min-replicas 1` is set.

## Windows: App Service and Functions
Add a reference to `Winnovative.Pdf.Next.Windows` or to single components, write `using Winnovative.Pdf.Next;` and publish. Nothing else has to be configured.

## Linux: App Service
Add a reference to `Winnovative.Pdf.Next.Linux`. Packages installed in App Service are gone after a restart. Reinstall them on
each start through the **Startup Command** (Portal > Configuration > Stack settings), placed ahead of the dotnet command:
```
apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0 && dotnet MyApp.dll
```
The same can be done in code, ahead of the first conversion:
```csharp
Installation.ConfigureRuntime(false, null, "apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0");
```
For production the recommended alternative is a container image, built the same way as for Container Apps. Deploy it with
`az webapp create ... --container-image-name myregistry.azurecr.io/pdf-app:1` and then set `WEBSITES_PORT=8080`. This removes
both the Startup Command and the runtime configuration in code.

## Linux: Azure Functions
When Visual Studio publishes a function app, the app runs from its package (`WEBSITE_RUN_FROM_PACKAGE=1`). The application folder
is then read-only, and execute permission is missing on the runtime files. Before the first conversion, copy the runtime to a
writable location; a later call has no effect until a restart:
```csharp
// HTML to PDF: installs the packages and copies the runtime to a writable location
Installation.ConfigureRuntime(true, null, "apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0");
// PDF Processor (text, search, images)
PdfProcessorInstallation.ConfigureRuntime(true, null);
```
- If the function app was created with the Azure CLI and deployed through `az functionapp deployment source config-zip`, it runs
  from the extracted folder. Call `Installation.ConfigureRuntime(false, null, "apt update && ...")` in that case. No configuration
  is required for the PDF Processor.
- If the function app is deployed as a container image based on `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated10.0`
  and the packages are installed in it, the code contains no configuration. This is the recommended setup for production.

## AKS and Azure Container Apps
Start the Linux image from `mcr.microsoft.com/dotnet/aspnet:10.0`. Install the four packages, apply `chmod +x` to the
runtimes and make the application listen on port 8080 (`ENV ASPNETCORE_URLS=http://+:8080`). Push the image to Azure Container Registry.
Then create the application with `az containerapp create ... --ingress external --target-port 8080 --cpu 2 --memory 4Gi`.
The port in `ASPNETCORE_URLS` and the value of `--target-port` have to be equal. AKS uses the same image; the
`winnovative-pdf-next-kubernetes` skill covers it. `references/examples.md` has the Dockerfile.

## Deployment rules
- Do not count on conversions working in the Free tier or on a Consumption or Flex Consumption plan.
- An App Setting (environment variable) supplies `Licensing.LicenseKey`; source code never does.
- Choose a realistic `NavigationTimeout`. Azure must be allowed to make outbound calls to the site being converted.

Page with the overview: https://www.winnovative-software.com/html-to-pdf-converter-azure

- Azure App Service for Windows with Winnovative PDF Next for .NET: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-azure-app-service-windows.htm
- Azure Functions on Windows with Winnovative PDF Next for .NET: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-azure-function-windows.htm

## Azure App Service for Linux with Winnovative PDF Next for .NET

Find the 5 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-azure-app-service-linux.htm

## Azure Functions on Linux with Winnovative PDF Next for .NET

Find the 14 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-azure-function-linux.htm

## Azure Container Apps with Winnovative PDF Next for .NET

Find the 7 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-azure-container-apps.htm

## Rules common to all samples in this skill

- A converter instance can run only one conversion. Calling it again throws, so each
  conversion needs a newly created converter.
- Assign the static field `Licensing.LicenseKey` once in the process, ahead of all conversions.
- Conversion methods also come in an asynchronous form, named with an `Async` ending and accepting a `CancellationToken`.

## Samples that compile

The samples above, in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
