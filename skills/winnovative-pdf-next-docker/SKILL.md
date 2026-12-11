---
name: winnovative-pdf-next-docker
description: "Deploy Winnovative PDF Next inside Docker containers for Linux and Windows: the base images to use, the native dependencies that are required, the layout of the Dockerfile and how to publish the ASP.NET demo."
---

# Winnovative PDF Next in Docker

Here you learn to build and run a Docker container on Linux for a published ASP.NET Core application that uses Winnovative PDF Next.

The namespace is `Winnovative.Pdf.Next`. Reference a single NuGet package, built for your target platform:
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, for instance.

The topic here is a .NET application whose own container loads the library. The `winnovative/winnovative-next-service` image is a different thing. It is the Winnovative PDF Next Self-hosted Service, which applications in Java, Python, Node.js, PHP and Go use; the `winnovative-pdf-next-self-hosted-service` skill covers it.

The complete Dockerfiles from the documentation, ready to copy, are in `references/dockerfiles.md`: Linux x64 and ARM64 (Ubuntu 24.04 with ASP.NET Core 10, Debian 12 and Ubuntu 22.04 with ASP.NET Core 8) and Windows (Windows Server LTSC 2025 and 2022, Windows Server Core with the ASP.NET Core runtime).

## The pattern for a Linux container
1. Run a Linux publish of the application with `dotnet publish -c Release -r linux-x64 -o publish` (`-r linux-arm64` is also possible). The root of the `publish` folder has to hold the app DLL and `winnovative_runtimes/`.
2. As base image take any `mcr.microsoft.com/dotnet/aspnet:<version>`; being multi-arch, it picks the host architecture automatically.
3. Install the four dependencies of HTML to PDF, copy `publish/`, apply `chmod +x` to the two native runtimes, then expose the port.

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
RUN apt-get update && apt-get install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY publish/ .
RUN chmod +x /app/winnovative_runtimes/linux-x64/native/winnovative_loadhtml \
 && chmod +x /app/winnovative_runtimes/linux-x64/native/winnovative_pdfprocessor
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```
```bash
docker build -t myapp .
docker run -d -p 8080:8080 --name myapp myapp
# ARM64 image built on an x64 host:
docker build --platform linux/arm64 -t myapp-arm64 .
docker run -d --platform linux/arm64 -p 8080:8080 myapp-arm64
```
On ARM64, use `winnovative_runtimes/linux-arm64/native/` as the runtime folder.

## The pattern for a Windows container
Start from `mcr.microsoft.com/dotnet/aspnet:10.0-windowsservercore-ltsc2025` (`8.0-windowsservercore-ltsc2022` is the alternative), or from a Windows Server image and install the ASP.NET Core runtime in the Dockerfile. Winnovative needs no dependencies installed here. However, **almost no fonts come with Server Core images**, so put the fonts of your documents in `C:\Windows\Fonts` and add them to the registry, as the reference Dockerfile shows.

## Rules when generating Dockerfiles
- A license key must never be stored in the image. Supply it through an environment variable (`Licensing.LicenseKey = Environment.GetEnvironmentVariable("WINNOVATIVE_LICENSE_KEY")`).
- Leave the two `chmod` lines and the four `apt` packages in place, since the documented Dockerfiles need both.
- Installing Chrome or Chromium in the image is wrong: the NuGet package already contains the rendering engine of the application.

Documentation: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-docker-on-linux.htm, https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-docker-on-windows.htm, https://www.winnovative-software.com/html-to-pdf-converter-docker

## Publishing the Winnovative PDF Next ASP.NET Demo to Docker on Linux

The 14 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-docker-on-linux.htm

## Publishing the Winnovative PDF Next ASP.NET Demo to Docker on Windows

Here you learn to build and run a Docker container on Windows for a published ASP.NET Core application that uses Winnovative PDF Next.

The 9 complete samples of this topic: `references/examples.md`.

Documentation page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-docker-on-windows.htm

## Rules valid for all the samples in this skill

- A converter instance works for one conversion only. Build a new one each time; calling the same
  instance again throws.
- Set the static field `Licensing.LicenseKey` once in each process, ahead of all conversions.
- All conversion methods come with an asynchronous form named with the `Async` suffix, which accepts a `CancellationToken`.

## Code you can run

The above samples in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
