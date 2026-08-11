# Tongji University Recommendation Letter Template

[English](README.md) | [简体中文](README.zh-CN.md)

An anonymized, one-page LaTeX recommendation-letter template using Tongji University visual elements.

## Preview

<p align="center">
  <a href="tongji-template.pdf">
    <img src="assets/tongji-template-preview.png" alt="Rendered preview of the Tongji University recommendation letter template" width="680">
  </a>
</p>

Click the preview to open the compiled PDF.

## Features

- A4 letter layout
- Tongji University wordmark and pale seal watermark
- Generic gray placeholders instead of personal information
- Public campus addresses in the footer
- Editable XeLaTeX source and a compiled PDF preview

## Build

Install a TeX distribution with XeLaTeX, then run:

```bash
xelatex -interaction=nonstopmode -halt-on-error tongji-template.tex
```

The output is `tongji-template.pdf`.

## Customization

Replace every gray item in square brackets with verified information from the recommender. The body text is intentionally generic and should be revised to use concrete, firsthand evidence.

## Trademark notice

The MIT License applies to the LaTeX source and repository documentation only. Tongji University names, logos, seals, and other institutional marks remain the property of their respective owner and are not granted under the MIT License. See [NOTICE.md](NOTICE.md).
