<div align="center">

<img src="media/logo.png" alt="引力轴" width="66">

# 引力轴 · CiteAxis

**从一条连线找到论文，从一张截图写出 LaTeX。**

[**下载安装版**](https://github.com/CheeseToolMonkey/CheeseToolMonkey/raw/refs/heads/main/CiteAxis/downloads/CiteAxis-Personal-1.3.4-x64-Setup.exe)　·　[**下载免安装版**](https://github.com/CheeseToolMonkey/CheeseToolMonkey/raw/refs/heads/main/CiteAxis/downloads/CiteAxis-Personal-1.3.4-x64-Portable.zip)　·　[校验文件](downloads/SHA256SUMS)

<sub>Personal 1.3.4　/　Windows 10、11 x64　/　本地阅读无需登录</sub>

[知识图谱](#知识图谱)　·　[公式转 LaTeX](#公式转-latex)　·　[微信协同](#微信协同)　·　[安装说明](#安装说明)

</div>

## 知识图谱

**记得研究问题，却想不起论文标题？** 在「主题共现」里，点一下「资源分配」和「图强化学习」之间的连线。右侧列出的 3 篇论文都讨论了这两个主题。选中其中一篇，就能回到原文。

[![在知识图谱中放大高铁通信，点选两个主题之间的连线，再查看作者合作。](media/knowledge-map-hd.webp)](media/knowledge-map-hd.webp)

<sub>Windows 实录 · 16 篇示例题录 · 约 14 秒</sub>　[查看共同文献截图](media/topic-evidence.webp)

在「综合图谱」里可以从主题找到作者和论文。切换到「作者合作」，连线显示两位作者一起写过哪些论文。图谱依据本机题录生成，主题共现不代表引用关系。

## 公式转 LaTeX

从 PDF 预览框选两行公式，点击「AI 识别」。对照原式核对下标和转置符号，把代码插入光标位置，再用本机 TeX 编译预览。

[![框选示例公式，回放识别结果，插入 LaTeX 代码并对照原式与排版。](media/formula-to-latex-hd.webp)](media/formula-to-latex-hd.webp)

<sub>Windows 界面实录 · 约 17 秒</sub>　[查看识别窗口](media/formula-dialog-hd.webp)　·　[放大对照原式和排版](media/equation-comparison.webp)

演示中使用已有识别结果，原式和预览均由本机 pdfLaTeX 排版。实际识别需配置支持图片的模型。点击「AI 识别」后，软件会把选区和补充文字发送给你选定的服务。

## 微信协同

电脑不在身边时，在微信小程序里读论文、看图谱，或者记下灵感。绑定后，电脑关机时也可以发送 PDF 和笔记。请在 7 天内打开电脑版联网收取，核对后再确认入库。

<details>
<summary><b>查看小程序收件箱和首次绑定步骤</b></summary>

<p align="center"><img src="media/phone-inbox.webp" width="288" alt="引力轴小程序收件箱与扫码绑定按钮"></p>

1. 先确认你已获得「引力轴」小程序的使用入口。桌面版可以独立使用，下载安装包不会自动开通小程序。
2. 在自己的电脑点「手机联动 → 生成绑定码」。按提示选择与 `CiteAxis.exe` 同目录的 `citeSync-WeChat.zip`，由电脑在本机读取公钥。
3. 在自己的微信中打开小程序，点「扫码绑定」，扫描电脑上的绑定码。保持两端联网，等页面显示绑定成功。

请勿分享绑定码、配对文件或已运行过的程序目录。手机上的 PDF 和灵感保存在手机本地，电脑端文库不会整库自动上传。

</details>

## 1.3.4 · 找回上次编译的 PDF

- **项目位置**　在「LaTeX 项目」点「项目位置」，或右键某个项目点「打开所在位置」。软件旁的 `Library\projects\<项目 ID>.json` 保存源码、插图和编译设置。需要独立的 `.tex` 文件时，在编辑器里导出源码 ZIP。
- **继续阅读**　成功编译一次后，再次打开项目可直接看上次的 PDF。修改源码或编译失败不会抹掉上次的成功结果。双击 PDF 定位源码前请重新编译。预览保存在 `Library\previews\<项目 ID>.pdf`，不随源码导出。单份预览最多缓存 40 MiB。旧版本没有落盘的 PDF 需要首次重新编译。
- **AI 修正**　编译出错时点「AI 修正」，核对将发给写作模型的首条错误和附近最多 5 行源码，再点「生成修正建议」。对照原文，可编辑并点击「应用修正」。按 `Ctrl + Z` 撤销，按 `Ctrl + Enter` 重新编译。定位不清或原行经过脱敏时只显示建议。应用后自动编译和本次 Overleaf 自动同步暂停。
- **彻底删除**　右键项目移入回收站，进入项目列表上方的「回收站」，选择「恢复」或「彻底删除」。确认永久删除会移除该项目在当前文库中的 JSON、预览及专属恢复副本，无法撤销。导入原件、独立备份、文献和 Overleaf 远端项目不受影响。文献有独立的回收站。

单独删除项目内的文件会自动保存，文件无法从项目回收站恢复。文献回收站中的「彻底删除」也无法撤销。

## 安装说明

两种方式任选其一。电脑需要 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。本地文库、PDF 阅读和知识图谱可离线使用，编译 LaTeX 另需本机 TeX 环境。

| Personal 1.3.4 | 如何使用 |
| --- | --- |
| [**安装版 · EXE**](https://github.com/CheeseToolMonkey/CheeseToolMonkey/raw/refs/heads/main/CiteAxis/downloads/CiteAxis-Personal-1.3.4-x64-Setup.exe) | 运行安装向导，自选安装目录。首次使用且从未配置微信同步时，询问是否配置过同步请选「否」，再确认创建新身份。 |
| [**免安装版 · ZIP**](https://github.com/CheeseToolMonkey/CheeseToolMonkey/raw/refs/heads/main/CiteAxis/downloads/CiteAxis-Personal-1.3.4-x64-Portable.zip) | 完整解压到新的可写目录，保留空的 `Library` 文件夹，运行 `CiteAxis.exe`。开机后请手动启动。 |

**已有文库或微信绑定？** 升级前退出程序和托盘，备份原目录及实际文库，保留 `Library`、`CiteAxis.pair`、`citeSync-WeChat.zip`、已有的 `WeChat.png` 和手机本地数据。安装版沿用原安装目录。免安装版先复制原目录，在副本中复制新版 `CiteAxis.exe`、`CiteAxis.Engine.exe`、`Resources` 和 `Licenses`，只启动 `CiteAxis.exe`，保留自己的文库与配对文件。只运行一个副本。正常配对无需重绑，原有多人服务无需重新部署。 找不到原配对文件时，请先取消并找回备份。

<details>
<summary><b>校验下载文件</b>　SHA-256</summary>

此公开分发包仅含桌面客户端及运行资源，未附带云函数部署包和微信小程序工程。安装程序未进行代码签名。请对照本页的[校验文件](downloads/SHA256SUMS)，校验不一致时不要运行。

在下载目录打开 PowerShell，按你下载的文件选择一条命令。

```powershell
Get-FileHash .\CiteAxis-Personal-1.3.4-x64-Setup.exe -Algorithm SHA256
Get-FileHash .\CiteAxis-Personal-1.3.4-x64-Portable.zip -Algorithm SHA256
```

</details>
