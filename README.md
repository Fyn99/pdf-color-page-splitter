# PDF Color Splitter / 论文打印分流

Windows release downloads for PDF Color Splitter, a local tool that splits a PDF into color-print pages and black-and-white-print pages.

PDF Color Splitter 是一个本地 Windows 工具，用来识别 PDF 中的彩色页和黑白页，并导出适合分开打印的 PDF 文件。

![PDF Color Splitter interface](docs/screenshot.png)

## Download / 下载

Download the latest Windows package from:

[PDFColorSplitter-Windows.zip](https://github.com/Fyn99/pdf-color-page-splitter/releases/latest)

中文步骤：

1. 打开 [Releases 页面](https://github.com/Fyn99/pdf-color-page-splitter/releases/latest)。
2. 下载 `PDFColorSplitter-Windows.zip`。
3. 解压 ZIP 文件。
4. 双击 `PDFColorSplitter.exe`。
5. 浏览器会自动打开本地界面。

If Windows shows a security warning for the unsigned exe, choose **More info** and then **Run anyway** only if you downloaded it from this official GitHub repository.

如果 Windows 提示未签名应用，请确认文件来自本官方 GitHub 仓库，再选择“更多信息”->“仍要运行”。

## What It Does / 功能

- Processes PDFs locally on `127.0.0.1`; files are not uploaded to a remote server.
- Detects visible color pages from page previews.
- Supports single-sided and double-sided print grouping.
- Supports treating the first page as a separate cover.
- Lets you manually correct page classifications.
- Exports color-print PDF, black-and-white-print PDF, page lists, and CSV classification details.

## License / 许可证

Copyright (c) 2026 Felix. All rights reserved.

This software is provided for personal, academic, and other non-commercial purposes under the PolyForm Noncommercial License 1.0.0.

Commercial use requires prior written authorization from the copyright holder. You may not sell this software, sell a hosted version, bundle it into a paid product or service, or use it as part of paid document-processing / printing services without written permission.

本软件基于 PolyForm Noncommercial License 1.0.0 供个人、学术和其他非商业用途使用。

未经版权持有人事先书面授权，不允许销售本软件或托管版本，不允许打包进付费产品或服务，也不允许用于收费的文档处理、打印、出版或办公自动化服务。

See:

- [LICENSE.txt](LICENSE.txt)
- [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md)
- [NOTICE.txt](NOTICE.txt)

## Source Code / 源码

This public repository is a release-only download page. It intentionally does not contain the application source code.

本公开仓库仅用于发布下载包，不包含应用源码。
