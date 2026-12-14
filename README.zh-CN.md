<div align="center">

<img src="assets/logo.png" alt="Nothiz Product Desk" width="96" />

# Nothiz Product Desk

**从选品到详情，一个桌面程序完成。**<br />
阿里巴巴国际站选品 · 商品图片采集与清晰度检查 · 中英文标题与详情批量生成

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/NothiZ/Product-Details-Generation-2.0/releases)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](#源码运行)
[![AI](https://img.shields.io/badge/AI-DeepSeek%20%7C%20Gemini-2563EB)](docs/user-guide.zh-CN.md#3-详情生成)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue)](LICENSE)

**简体中文** · [English](README.md)

[**下载 Windows 版**](https://github.com/NothiZ/Product-Details-Generation-2.0/releases/download/v2.1.0/Nothiz.Product.Desk-win-x64.zip) ·
[快速开始](#快速开始) ·
[使用指南](docs/user-guide.zh-CN.md) ·
[源码运行](#源码运行)

<br />

<table>
  <tr>
    <td align="center"><a href="assets/screenshots/search-complete.png"><img src="assets/screenshots/search-complete.png" alt="选品搜索完成" width="100%" /></a></td>
    <td align="center"><a href="assets/screenshots/image-collection-complete.png"><img src="assets/screenshots/image-collection-complete.png" alt="图片采集完成" width="100%" /></a></td>
    <td align="center"><a href="assets/screenshots/details-complete.png"><img src="assets/screenshots/details-complete.png" alt="详情生成完成" width="100%" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>① 选品搜索</b></sub></td>
    <td align="center"><sub><b>② 图片采集</b></sub></td>
    <td align="center"><sub><b>③ 详情生成</b></sub></td>
  </tr>
</table>

<sub>点击截图查看原图</sub>

</div>

## 它能做什么

```mermaid
flowchart LR
    A["<b>选品搜索</b><br/>按关键词找候选商品"] --> B["<b>候选图片墙</b><br/>在浏览器里勾选"]
    B --> C["<b>图片采集</b><br/>下载并检查清晰度"]
    C --> D["<b>详情生成</b><br/>中英文标题与详情"]
    D --> E["<b>Excel + 图片</b><br/>交给修图和上架"]
```

- **编号贯穿全程**：导入时生成的商品编号，同时用于图片文件夹和详情表。
- **随时停止，断点续跑**：点击「停止并保存」会完成当前商品并保存，下次可继续。
- **自带运行环境**：发布包已包含 Python、依赖和 Chromium（所以下载包有几百 MB）。

## 快速开始

1. 在 [Releases](https://github.com/NothiZ/Product-Details-Generation-2.0/releases) 下载 Windows 压缩包并完整解压。
2. 运行 `Nothiz Product Desk.exe`，保留同目录的 `_internal`。首次启动时选择数据存放位置。
3. 从阿里巴巴国际站选品时，先在「选品搜索」登录，再按[使用流程](docs/user-guide.zh-CN.md#使用流程)操作。已有商品链接表时，可直接打开「详情生成」。
4. 填写 DeepSeek 或 Gemini 的 API Key，选择模型和模板，点击「开始生成」。

> [!NOTE]
> 需要联网。AI 调用费用按所选服务商的账号计费。

## 支持平台

| 平台 | 选品搜索 | 图片采集 | 详情生成 |
| --- | :---: | :---: | :---: |
| Alibaba.com 国际站 | ✅ | ✅ | ✅ |
| 淘宝 | — | — | ✅ |
| 天猫 | — | — | ✅ |

详情生成使用 `alibaba.com`、`taobao.com` 或 `tmall.com`（含子域名）下的完整商品详情链接。淘宝和天猫共用一次登录流程，验证码处理见[指南](docs/user-guide.zh-CN.md#淘宝和天猫登录)。

## 隐私与安全

> [!WARNING]
> 勾选「在本机记住 API Key」后，密钥会以**明文**保存到本地 `settings.json`。分享数据目录或截图前，请先移除。

- 发布包不包含开发者的 API Key、登录态或真实商品表。
- 生成详情时，商品信息会发送到你所选的 AI 服务（DeepSeek 或 Gemini）。
- 请遵守各平台的服务条款，合理设置搜索页数和采集数量。

## 源码运行

推荐使用 Windows 64 位和 Python 3.12。在项目目录打开 PowerShell：

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PLAYWRIGHT_SKIP_BROWSER_GC = "1"
.\venv\Scripts\python.exe -m patchright install chromium
.\venv\Scripts\python.exe desktop_app.py
```

命令行用法、打包和测试见[开发文档](docs/dev/README.md)。

## 更多文档

- [使用指南](docs/user-guide.zh-CN.md)：完整流程、文件保存位置、常见问题、待更新
- [桌面版使用说明](DESKTOP_USAGE.txt)：详情生成、需检查提示、停止与续跑
- [开发文档](docs/dev/README.md)

## 许可证

项目代码采用 GPL-3.0-only，第三方依赖保留各自的许可条款。详见 [LICENSE](LICENSE)。
