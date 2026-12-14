<div align="center">

<img src="assets/logo.png" alt="Nothiz Product Desk" width="96" />

# Nothiz Product Desk

**From product sourcing to listing details, in one desktop app.**<br />
Alibaba.com sourcing · product image collection with sharpness checks · bilingual (Chinese and English) titles and descriptions in bulk

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/NothiZ/Product-Details-Generation-2.0/releases)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](#run-from-source)
[![AI](https://img.shields.io/badge/AI-DeepSeek%20%7C%20Gemini-2563EB)](docs/user-guide.md#3-details-generation)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue)](LICENSE)

[简体中文](README.zh-CN.md) · **English**

[**Download for Windows**](https://github.com/NothiZ/Product-Details-Generation-2.0/releases/download/v2.1.0/Nothiz.Product.Desk-win-x64.zip) ·
[Quick start](#quick-start) ·
[User guide](docs/user-guide.md) ·
[Run from source](#run-from-source)

<br />

<table>
  <tr>
    <td align="center"><a href="assets/screenshots/search-complete.png"><img src="assets/screenshots/search-complete.png" alt="Product search finished" width="100%" /></a></td>
    <td align="center"><a href="assets/screenshots/image-collection-complete.png"><img src="assets/screenshots/image-collection-complete.png" alt="Image collection finished" width="100%" /></a></td>
    <td align="center"><a href="assets/screenshots/details-complete.png"><img src="assets/screenshots/details-complete.png" alt="Details generation finished" width="100%" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>① Product search</b></sub></td>
    <td align="center"><sub><b>② Image collection</b></sub></td>
    <td align="center"><sub><b>③ Details generation</b></sub></td>
  </tr>
</table>

<sub>Click a screenshot to view it full size. The app interface is in Chinese.</sub>

</div>

## What it does

```mermaid
flowchart LR
    A["<b>Product search</b><br/>Find candidates by keyword"] --> B["<b>Candidate image wall</b><br/>Tick items in the browser"]
    B --> C["<b>Image collection</b><br/>Download and check sharpness"]
    C --> D["<b>Details generation</b><br/>Chinese and English copy"]
    D --> E["<b>Excel + images</b><br/>Hand off for retouching and upload"]
```

- **One code, end to end**: the product code assigned on import names the image folder and appears in the details sheet.
- **Stop any time, resume later**: "Stop and save" finishes the current product and lets you continue next time.
- **Self-contained**: the release bundles Python, dependencies and Chromium (hence the few hundred MB download).

## Quick start

1. Download the Windows archive from [Releases](https://github.com/NothiZ/Product-Details-Generation-2.0/releases) and extract the whole thing.
2. Run `Nothiz Product Desk.exe` (keep the `_internal` folder next to it). On first launch, choose where to store app data.
3. To source from Alibaba.com, log in under "Product search" and follow the [workflow](docs/user-guide.md#workflow). If you already have a sheet of product links, open "Details generation" directly.
4. Enter your DeepSeek or Gemini API key, choose a model and template, then click "Start generation" (开始生成).

> [!NOTE]
> An internet connection is required, and AI usage is billed to your account with the provider you choose.

## Supported platforms

| Platform | Product search | Image collection | Details generation |
| --- | :---: | :---: | :---: |
| Alibaba.com | ✅ | ✅ | ✅ |
| Taobao | — | — | ✅ |
| Tmall | — | — | ✅ |

Details generation takes full product detail links under `alibaba.com`, `taobao.com` or `tmall.com`. Taobao and Tmall share one login flow; see the [guide](docs/user-guide.md#taobao-and-tmall-login) for verification codes.

## Privacy and security

> [!WARNING]
> If you tick "Remember API key on this computer", the key is stored in **plain text** in the local `settings.json`. Remove it before sharing the data folder or screenshots.

- The release does not contain the developer's API keys, login state or real product sheets.
- When generating details, product information is sent to the AI service you choose (DeepSeek or Gemini).
- Please follow each platform's terms of service and keep search pages and collection volume reasonable.

## Run from source

Windows 64-bit and Python 3.12 are recommended. In PowerShell, from the project folder:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PLAYWRIGHT_SKIP_BROWSER_GC = "1"
.\venv\Scripts\python.exe -m patchright install chromium
.\venv\Scripts\python.exe desktop_app.py
```

Command-line usage, packaging and tests are covered in the [developer docs](docs/dev/README.md) (Chinese).

## Documentation

- [User guide](docs/user-guide.md): full workflow, where files are saved, FAQ, roadmap
- [Desktop usage notes](DESKTOP_USAGE.txt) (Chinese): details generation, review flags, stop and resume
- [Developer docs](docs/dev/README.md) (Chinese)

## License

The project code is licensed under GPL-3.0-only. Third-party dependencies keep their own license terms. See [LICENSE](LICENSE).
