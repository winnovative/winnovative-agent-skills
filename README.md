<p align="center">
  <a href="https://www.winnovative-software.com/winnovative-pdf-next-dotnet"><img src="https://raw.githubusercontent.com/winnovative/winnovative-files/main/next/winnovative-pdf-next-pdf-library-logo.png" alt="Winnovative PDF Next" height="72"></a>
</p>

<h1 align="center">Agent skills for Winnovative PDF Next</h1>

<p align="center">
  Instructions that make an AI coding assistant write <b>Winnovative PDF Next</b> code that compiles and runs: in .NET, in Java, Python, Node.js, PHP and Go, and when it moves a <b>Winnovative Classic</b> application to the new library.<br>
  For Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI, Windsurf, and for any chat where you can paste instructions.
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/Winnovative.Pdf.Next"><img src="https://img.shields.io/nuget/v/Winnovative.Pdf.Next?label=Winnovative.Pdf.Next&logo=nuget" alt="NuGet"></a>
  <a href="https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/"><img src="https://img.shields.io/badge/docs-winnovative--software.com-1E6FB8" alt="Documentation"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-555" alt="Platforms">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"></a>
  <a href="https://deepwiki.com/winnovative/winnovative-agent-skills"><img src="https://img.shields.io/badge/Ask-DeepWiki-blue" alt="Ask DeepWiki"></a>
</p>

---

## Why these files exist

An assistant that has not read the API of a library fills the gaps with names that sound right. For Winnovative PDF Next the usual mistakes are a converter object used for two conversions, a license key set on the converter, page sizing options of the Classic product, and a Windows-only setup for a library that also runs on Linux and macOS. The files here state the packages, the namespace, the members and the rules, so the assistant has them in front of it when it writes the code.

## The files

| Path | What it is for |
|---|---|
| [`AGENTS.md`](AGENTS.md) | The general instructions. Codex, Gemini CLI, the Copilot coding agent, Cursor and other tools read this file |
| [`CLAUDE.md`](CLAUDE.md) | What Claude Code opens first; it sends the reader to `AGENTS.md` |
| [`skills/`](skills) | 48 **Agent Skills**, each a `SKILL.md` with a `references/` folder, one for each kind of task |
| [`.claude-plugin/`](.claude-plugin) | The plugin manifest for Claude Code, so one command installs all the skills |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | The instructions for GitHub Copilot, in Chat and in the coding agent |
| [`.cursor/rules/`](.cursor/rules), [`.windsurf/rules/`](.windsurf/rules) | The rule files of Cursor and Windsurf |
| [`llms.txt`](llms.txt), [`llms-full.txt`](llms-full.txt) | The index and the whole text, for tools that read llms.txt |

### The 48 skills

| Skill | Use it for |
|---|---|
| **winnovative-pdf-next-html-to-pdf** | Turn URLs and HTML strings into PDF in .NET with the HtmlToPdfConverter of Winnovative PDF Next |
| **winnovative-pdf-next-page-setup** | Set the PDF page size and the way the HTML is laid out and scaled on that page using the layout methods of Winnovative PDF Next |
| **winnovative-pdf-next-rendering-modes** | Configure how Winnovative PDF Next runs its Chromium rendering process |
| **winnovative-pdf-next-html-loading** | Configure the way Winnovative PDF Next loads the HTML |
| **winnovative-pdf-next-untrusted-html** | Secure Winnovative PDF Next for HTML supplied by users |
| **winnovative-pdf-next-headers-footers** | Put HTML headers, footers and stamps on PDF pages with Winnovative PDF Next |
| **winnovative-pdf-next-bookmarks-and-toc** | Build PDF bookmarks and a table of contents with Winnovative PDF Next |
| **winnovative-pdf-next-html-element-mapping** | Pick the parts of an HTML page to convert or to leave out with CSS selectors in Winnovative PDF Next, and find the place each element got in the PDF |
| **winnovative-pdf-next-html-to-image** | Capture an HTML string or a URL as a PNG, JPEG or WebP image in .NET using HtmlToImageConverter from Winnovative PDF Next |
| **winnovative-pdf-next-document-converters** | Turn DOCX, XLSX, RTF and Markdown files into PDF from .NET using Winnovative PDF Next |
| **winnovative-pdf-next-to-markdown** | Generate Markdown from HTML, Word, Excel, RTF and PDF sources in .NET using Winnovative PDF Next |
| **winnovative-pdf-next-pdf-create** | Create new PDF documents in .NET code using the Core PDF API of Winnovative PDF Next |
| **winnovative-pdf-next-pdf-edit** | Edit a PDF that already exists in .NET using PdfEditor from Winnovative PDF Next |
| **winnovative-pdf-next-pdf-inspect** | Inspect an existing PDF with Winnovative PDF Next before you process it |
| **winnovative-pdf-next-pdf-merge** | Merge PDF files in .NET using PdfMerge from Winnovative PDF Next |
| **winnovative-pdf-next-pdf-split** | Split existing PDF documents and extract their pages in .NET using PdfSplit from Winnovative PDF Next |
| **winnovative-pdf-next-pdf-optimize** | Make existing PDF files smaller in .NET using PdfOptimizer from Winnovative PDF Next |
| **winnovative-pdf-next-pdf-annotations** | Annotate generated or existing PDFs with Winnovative PDF Next |
| **winnovative-pdf-next-pdf-attachments** | Attach files to a PDF using Winnovative PDF Next |
| **winnovative-pdf-next-pdf-forms** | Handle interactive PDF forms with Winnovative PDF Next |
| **winnovative-pdf-next-pdf-redaction** | Redact existing PDF documents for good in .NET with the Winnovative PDF Next PdfRedactor |
| **winnovative-pdf-next-fonts** | Use fonts in PDF documents made with Winnovative PDF Next |
| **winnovative-pdf-next-pdf-standards** | Generate PDF documents that comply with standards using Winnovative PDF Next |
| **winnovative-pdf-next-pdf-to-pdfa** | Bring existing PDF documents to PDF/A in .NET using PdfStandardConverter from Winnovative PDF Next |
| **winnovative-pdf-next-pdf-tagging** | Make existing PDF documents accessible in .NET with the Winnovative PDF Next PdfTagger |
| **winnovative-pdf-next-electronic-invoices** | Create electronic invoices in Factur-X, ZUGFeRD and XRechnung form and Order-X electronic orders with Winnovative PDF Next |
| **winnovative-pdf-next-security-signatures** | Secure and digitally sign PDF files with Winnovative PDF Next |
| **winnovative-pdf-next-pdf-metadata** | Control the description stored in a PDF document and the way viewers open it with Winnovative PDF Next |
| **winnovative-pdf-next-pdf-processor** | Read content out of existing PDF documents using the PDF Processor of Winnovative PDF Next |
| **winnovative-pdf-next-pdf-print** | Send PDF documents to a system printer without any dialog from .NET code using PdfPrinter from Winnovative PDF Next, on Windows, Linux and macOS |
| **winnovative-licensing** | Set the license key of Winnovative PDF Next in a .NET application, learn what demo mode and its watermark are, and find the place for the key in services and web applications. |
| **winnovative-pdf-next-deployment** | Set up and ship Winnovative PDF Next |
| **winnovative-pdf-next-docker** | Deploy Winnovative PDF Next inside Docker containers for Linux and Windows |
| **winnovative-pdf-next-azure** | Deploy Winnovative PDF Next to Azure |
| **winnovative-pdf-next-aws** | Deploy Winnovative PDF Next to AWS |
| **winnovative-pdf-next-google-cloud** | Deploy Winnovative PDF Next to Google Cloud |
| **winnovative-pdf-next-kubernetes** | Deploy Winnovative PDF Next to a Kubernetes cluster |
| **winnovative-pdf-next-self-hosted-service** | Run and configure the Winnovative PDF Next Self-hosted Service used by Java, Python, Node.js, PHP and Go applications |
| **winnovative-pdf-next-client-libraries** | Reach Winnovative PDF Next from code in Java, Python, Node.js, PHP or Go, or from .NET through the Winnovative PDF Next Client |
| **winnovative-pdf-next-java** | Call Winnovative PDF Next from Java code |
| **winnovative-pdf-next-python** | Call Winnovative PDF Next from Python code |
| **winnovative-pdf-next-nodejs** | Integrate Winnovative PDF Next into a Node.js application |
| **winnovative-pdf-next-php** | Call Winnovative PDF Next from PHP code |
| **winnovative-pdf-next-go** | Call Winnovative PDF Next from Go code |
| **winnovative-pdf-next-dotnet-client** | Work with the Winnovative PDF Next Client for .NET in places where the Winnovative PDF Next library cannot be used, for example Alpine Linux containers |
| **winnovative-pdf-next-troubleshooting** | Find the cause of Winnovative PDF Next failures |
| **winnovative-classic-to-next-migration** | Migrate .NET code from Winnovative Classic (Winnovative namespace) to Winnovative PDF Next by one of two routes |
| **winnovative-pdf-next-wkhtmltopdf-migration** | Move from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to Winnovative PDF Next in .NET |

Each skill names the package, the namespace and the members to use, and was checked against the current API reference. No skill contains a license key.

## How to install

### Claude Code
```bash
# from the plugin marketplace in this repository
/plugin marketplace add winnovative/winnovative-agent-skills
/plugin install winnovative-pdf-next@winnovative
```
The skills CLI installs them for Claude Code and for the other agents it knows:
```bash
npx skills add winnovative/winnovative-agent-skills
```
You can also copy the skills by hand, to your personal skills folder or to the one of a project:
```bash
git clone https://github.com/winnovative/winnovative-agent-skills
cp -r winnovative-agent-skills/skills/* ~/.claude/skills/      # personal
# or: cp -r winnovative-agent-skills/skills/* .claude/skills/  # per project
```
When `CLAUDE.md` and `AGENTS.md` are in the root of your project, Claude Code reads them as well.

### Claude.ai and Claude Cowork
In **Settings > Skills** upload the folder of a skill (`skills/<name>/`). The other way is to add `llms-full.txt` to a Project as knowledge.

### GitHub Copilot
Put a copy of `.github/copilot-instructions.md` in your repository. Copilot Chat, the code review and the coding agent find it there without any setting.

### Cursor
Put a copy of `.cursor/rules/winnovative-pdf-next.mdc` in the `.cursor/rules/` folder of your project. Cursor applies the rule to `*.cs` and `*.csproj` files and to the source files of the other languages (`*.java`, `*.py`, `*.js`, `*.mjs`, `*.ts`, `*.php`, `*.go`).

### OpenAI Codex, Gemini CLI, Copilot coding agent, Aider, Windsurf, others
Copy `AGENTS.md` to the root of your repository (for Windsurf copy `.windsurf/rules/winnovative-pdf-next.md`). A tool that follows the AGENTS.md convention reads the file with no configuration.

### ChatGPT, Gemini, other chats
Send `llms-full.txt`, or one `SKILL.md`, as the first message, or set it as the instructions of a project. The file is plain Markdown of about 59,000 words. When you have one task, the `SKILL.md` of that task is enough.

## Check that it works
Give your assistant this request: *"Convert this HTML string to an A4 PDF with Winnovative PDF Next and add a footer with page numbers."* In a correct answer you find `Winnovative.Pdf.Next`, `Licensing.LicenseKey`, either the A4 layout of a new converter or `FitBrowserWindowToPage(PdfPageSize.A4)`, and `PdfHtmlFooter.Html` with `{page_number}` / `{total_pages}`.

Then try another language: *"Convert this HTML string to PDF with Winnovative PDF Next in Python."* A correct answer installs `winnovative-next-client`, gives the address of the Self-hosted Service once through `ServiceConnection.set_default` and calls `HtmlToPdfConverter().convert_html(...)`. It contains no licensing call, since the license key is a setting of the service.

## See also
- [The documentation of Winnovative PDF Next](https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/), [the components](https://www.winnovative-software.com/winnovative-pdf-next-dotnet), [the NuGet packages](https://www.nuget.org/profiles/Winnovative)
- [Winnovative PDF Next Self-hosted Service](https://www.winnovative-software.com/winnovative-pdf-next-service), with its libraries for [Java](https://www.winnovative-software.com/winnovative-pdf-next-client-java), [Python](https://www.winnovative-software.com/winnovative-pdf-next-client-python), [Node.js](https://www.winnovative-software.com/winnovative-pdf-next-client-node), [PHP](https://www.winnovative-software.com/winnovative-pdf-next-client-php) and [Go](https://www.winnovative-software.com/winnovative-pdf-next-client-go), and the [.NET client](https://www.winnovative-software.com/winnovative-pdf-next-client-dotnet)
- [Guide for moving from Classic to Next](https://www.winnovative-software.com/winnovative-classic-to-next-migration): keep the Classic code on the `Winnovative.HtmlToPdf.<Platform>` packages, or port it to the Next API
- [Guide for moving from wkhtmltopdf to Winnovative PDF Next](https://www.winnovative-software.com/wkhtmltopdf-to-winnovative-migration)
- Code that runs: [winnovative-next-samples](https://github.com/winnovative/winnovative-next-samples) has the quickstarts, the samples of the documentation, the demo applications and a program in each of Java, Python, Node.js, PHP and Go

## Contributing and support
Corrections and new scenarios are welcome as issues and pull requests; [CONTRIBUTING.md](CONTRIBUTING.md) has the rules. For questions about the product see https://www.winnovative-software.com/faq

## License
The content of this repository is under the MIT license. Winnovative PDF Next is commercial software, and its evaluation version is free with no time limit; see https://www.winnovative-software.com/buy.
