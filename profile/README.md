<p align="center">
  <a href="https://ornadoc.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ornadoc/.github/main/profile/img/logo-white.svg">
      <img src="https://raw.githubusercontent.com/ornadoc/.github/main/profile/img/logo.svg" alt="Ornadoc" width="240">
    </picture>
  </a>
</p>

<h2 align="center">Write in Markdown. Ship a designed document.</h2>

<p align="center">
  One text file becomes a print-ready PDF, a PowerPoint deck or a web page. A folder of them becomes a website.<br>
  Free, open source and in <a href="https://ornadoc.com/beta/">public beta</a>.
</p>

<p align="center">
  <a href="https://ornadoc.com"><b>Website</b></a> ·
  <a href="https://editor.ornadoc.com"><b>Try it in your browser</b></a> ·
  <a href="https://ornadoc.com/docs/getting-started/"><b>Get started</b></a> ·
  <a href="https://ornadoc.com/templates/"><b>Templates</b></a> ·
  <a href="https://ornadoc.com/plugins/"><b>Plugins</b></a>
</p>

## What you can make

<table>
  <tr>
    <td width="33%" align="center" valign="middle">
      <a href="https://ornadoc.com/examples/sales-review.pdf"><img src="https://raw.githubusercontent.com/ornadoc/.github/main/profile/img/sales-review.webp" alt="A sales review with KPI cards and two charts"></a>
    </td>
    <td width="33%" align="center" valign="middle">
      <a href="https://ornadoc.com/templates/"><img src="https://raw.githubusercontent.com/ornadoc/.github/main/profile/img/aurora.webp" alt="A traction slide with an area chart, from a pitch deck"></a>
    </td>
    <td width="33%" align="center" valign="middle">
      <a href="https://ornadoc.com/examples/product-page/"><img src="https://raw.githubusercontent.com/ornadoc/.github/main/profile/img/product-page.webp" alt="A product landing page with a hero and three cards"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>Reports and PDFs</b><br>
      Cards, charts and tables, ready to print
    </td>
    <td align="center" valign="top">
      <b>Slide decks</b><br>
      Present in the browser or export to PowerPoint
    </td>
    <td align="center" valign="top">
      <b>Web pages and sites</b><br>
      One page, a blog or full documentation
    </td>
  </tr>
</table>

## Tools

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://github.com/ornadoc/ornadoc">Ornadoc</a></h3>
      The <code>orna</code> command line tool and Go library that turn <code>.orna</code> and Markdown files into HTML, PDF and PowerPoint.
    </td>
    <td width="50%" valign="top">
      <h3>✏️ <a href="https://editor.ornadoc.com">Online editor</a></h3>
      Write on the left, see the result on the right. Nothing to install, and documents never leave your device. <a href="https://github.com/ornadoc/editor">Source</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧩 <a href="https://github.com/ornadoc/vscode-ornadoc">VS Code extension</a></h3>
      Syntax highlighting, suggestions and errors as you type, a live preview, and export to HTML and PDF.
    </td>
    <td width="50%" valign="top">
      <h3>🤖 <a href="https://github.com/ornadoc/skills">Agent skills</a></h3>
      Teach AI coding agents, such as Claude Code, to write documents, build websites and make plugins.
    </td>
  </tr>
</table>

## Plugins

| Plugin | What it adds |
|--------|--------------|
| [mermaid](https://github.com/ornadoc/plugin-mermaid) | Flowcharts, sequence, Gantt and other Mermaid diagrams, offline and in PDFs |
| [fontawesome](https://github.com/ornadoc/plugin-fontawesome) | More than 2,000 free Font Awesome icons in your text |
| [sitemap](https://github.com/ornadoc/plugin-sitemap) | A `sitemap.xml` on every website build, and a block that lists your pages |
| [google-analytics](https://github.com/ornadoc/plugin-google-analytics) | Google Analytics on every page, with an optional cookie consent banner |

Need something else? [Write your own plugin](https://ornadoc.com/dev/plugins/), no Go needed.

## Quick start

[Download `orna`](https://github.com/ornadoc/ornadoc/releases) for Linux, macOS or Windows, then:

```sh
orna new report.orna -type report     # start from a template
orna preview report.orna              # see it live as you type
orna build report.orna -o report.pdf  # build the PDF
```
