---
name: winnovative-pdf-next-aws
description: "Deploy Winnovative PDF Next to AWS: Elastic Beanstalk with Linux (Amazon Linux 2023 on x86_64 or Graviton) or with Windows Server, a container image in AWS Lambda, Fargate under Amazon ECS, and Amazon EKS. Covers the Dockerfiles, the configuration files, sizing, and limits that affect PDF conversion."
---

# Winnovative PDF Next on AWS

Applications hosted in AWS Elastic Beanstalk, AWS Lambda, Amazon ECS on AWS Fargate and Amazon EKS can create and process PDF documents once the Winnovative PDF Next for .NET library is integrated into them.

The namespace is `Winnovative.Pdf.Next`. Reference the single NuGet package of your target platform, such as
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Linux on Elastic Beanstalk
Use the .NET platform for Linux built on Amazon Linux 2023, on x86_64 or arm64 (for Graviton, reference `Winnovative.Pdf.Next.Linux.Arm64`).
Put two files into the project root and copy both to the publish folder:
- `.ebextensions/winnovative.config` lists `nss`, `at-spi2-atk`, `cairo`, `pango` and the DejaVu font packages under `packages: yum:`,
  writes a fontconfig file making DejaVu Sans the sans-serif font, and has `container_commands` running `chmod +x` on the two
  runtimes in `winnovative_runtimes/linux-x64/native/` (on Graviton, `linux-arm64`). Use spaces to indent.
- `.platform/nginx/conf.d/winnovative.conf` sets `proxy_read_timeout 300;` and `client_max_body_size 50M;`, which uploads and
  long conversions need; the defaults of nginx are 60 seconds and 1 MB.
```xml
<ItemGroup>
  <None Include=".ebextensions\**" CopyToPublishDirectory="PreserveNewest" />
  <None Include=".platform\**" CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```
Run `dotnet publish -c Release -r linux-x64 --self-contained false -o publish`, then zip what the publish folder contains
so that it sits at the archive root; a Procfile is not required. An archive with backslashes in its paths is not extracted.

## Windows on Elastic Beanstalk
On the ".NET on Windows Server" platform (IIS 10 with Windows Server 2022 or 2025) no installation is required. Publish for
`win-x64` and zip the publish folder content into `site.zip`. The application bundle is another zip holding `site.zip` plus
an `aws-windows-deployment-manifest.json`, which declares the site under `aspNetCoreWeb` through `"appBundle": "site.zip"`.

## Functions in AWS Lambda
Deploy the function as a **container image**, because the HTML to PDF runtime exceeds the 250 MB that a zip deployment allows.
Base the image on `public.ecr.aws/lambda/dotnet:10` (or `:8`), run `dnf install -y nss at-spi2-atk cairo pango` and add fonts,
copy the publish folder to `${LAMBDA_TASK_ROOT}` and apply `chmod +x` to the runtime. The only writable location in Lambda is `/tmp`,
which the documented Dockerfile takes into account.
- The build command is `docker build --platform linux/amd64 --provenance=false --sbom=false` (single-manifest images are what
  Lambda accepts). For an arm64 function, reference `Winnovative.Pdf.Next.HtmlToPdf.Linux.Arm64` and set the build platform to `linux/arm64`.
- Give the function **2048 MB or more** of memory, since CPU grows with memory, and a timeout of **2 minutes or more**.
  The converter also has to start during the first request that reaches a new execution environment. A newly created function
  begins with 128 MB and 3 seconds.
- A response cannot exceed 6 MB, and a binary body is sent as base64, which leaves room for a PDF of roughly 4.5 MB.
  Bigger documents go back by way of Amazon S3.

## Fargate with Amazon ECS
Start the Linux image from `mcr.microsoft.com/dotnet/aspnet:10.0`. Add the four packages (`libnss3 libatk-bridge2.0-0 libcairo2
libpango-1.0-0`) and the `chmod +x` lines, make it listen on 8080 and push it to Amazon ECR.
The task definition needs **2 vCPUs ("cpu": "2048") and 4 GB ("memory": "4096")** as a minimum, and its logs go to CloudWatch.
In production, put an ECS service behind an Application Load Balancer. EKS uses the same image; the
`winnovative-pdf-next-kubernetes` skill covers it.

## Deployment rules
- A zip archive is never the way to deploy the HTML to PDF Converter to Lambda.
- The license key must not be stored in the bundle or the image. Supply it through a secret or an environment variable.
- Do not remove the `chmod +x` steps: a publish folder that was created on Windows has lost the execute permissions.

Page with the overview: https://www.winnovative-software.com/html-to-pdf-converter-aws

## AWS Elastic Beanstalk on Linux with Winnovative PDF Next for .NET

Find the 4 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-aws-elastic-beanstalk-linux.htm

## AWS Elastic Beanstalk on Windows with Winnovative PDF Next for .NET

Find the 2 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-aws-elastic-beanstalk-windows.htm

## AWS Lambda with Winnovative PDF Next for .NET

Find the 7 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-aws-lambda.htm

## Amazon ECS on AWS Fargate with Winnovative PDF Next for .NET

Find the 9 complete samples of this topic in `references/examples.md`.

Complete topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-amazon-ecs.htm

## Rules common to all samples in this skill

- A converter instance can run only one conversion. Calling it again throws, so each
  conversion needs a newly created converter.
- Assign the static field `Licensing.LicenseKey` once in the process, ahead of all conversions.
- Conversion methods also come in an asynchronous form, named with an `Async` ending and accepting a `CancellationToken`.

## Samples that compile

The samples above, in compilable form: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
