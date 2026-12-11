---
name: winnovative-pdf-next-google-cloud
description: "Deploy Winnovative PDF Next to Google Cloud: a Linux container image served by Cloud Run in either the first or the second generation execution environment, together with Artifact Registry, and the same image on Google Kubernetes Engine. Covers the Dockerfile, sizing, timeouts and how CPU is allocated during PDF conversion."
---

# Winnovative PDF Next on Google Cloud

Applications hosted in Google Cloud Run and in Google Kubernetes Engine can use the Winnovative PDF Next for .NET library to create PDF documents and to process them.

The namespace is `Winnovative.Pdf.Next`. Install the one NuGet package that matches the target platform, for example
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Deploying to Cloud Run
- Image: `mcr.microsoft.com/dotnet/aspnet:10.0` (or `8.0`) plus the four HTML to PDF packages (`libnss3
  libatk-bridge2.0-0 libcairo2 libpango-1.0-0`), the publish folder and `chmod +x` for the runtimes. Listen on 8080,
  the default port for requests from Cloud Run. Cloud Run needs x86_64 images, so build
  with `docker build --platform linux/amd64`.
- Push the image to Artifact Registry, into a Docker repository (`REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/IMAGE:TAG`).
- The deployment command is `gcloud run deploy ... --memory 2Gi --cpu 2 --timeout 300 --execution-environment gen2`.
  The recommended minimum is 2 vCPUs with 2 GiB, and conversions are faster in the second generation environment.
- Cloud Run allocates CPU only during request handling. Add `--no-cpu-throttling` for conversions that continue in
  background tasks after the response.
- A new instance answers its first request more slowly, because the converter starts then too.

## Running in Google Kubernetes Engine
GKE runs this same image with the standard manifest from the `winnovative-pdf-next-kubernetes` skill. Pulling the image
requires the Artifact Registry Reader role on the node pool service account; without it the pull events show a
403 Forbidden.

## Deployment rules
- Keep the license key out of the image: supply it as an environment variable or as a Secret Manager secret.
- When the deployment says the container is not listening on the expected port, make `ASPNETCORE_URLS` in the
  Dockerfile match the service port, or pass `--port`.

The overview page is at https://www.winnovative-software.com/html-to-pdf-converter-google-cloud

## Winnovative PDF Next for .NET in Google Cloud Run

`references/examples.md` holds all 7 samples of this topic in full.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-google-cloud-run.htm

## Rules for all the samples in this skill

- A converter instance serves a single conversion; a second call on it throws, so create a new converter each time.
- Assign the static field `Licensing.LicenseKey` once per process, ahead of any conversion.
- Each conversion method also exists in an asynchronous form, named with the `Async` suffix, that accepts a `CancellationToken`.

## Code you can run

The samples above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
