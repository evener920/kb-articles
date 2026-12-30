---
title: "Mac文件管理工具 Strata Files，支持双窗口和快速搜索"
source: "https://mp.weixin.qq.com/s?__biz=MzIxMjM2NTgzMQ==&mid=2247496034&idx=1&sn=1af0177c84147034155b14f2613b58ef&chksm=96a03c022e84c714b7467c31ab901c6b5227be316c95972be3547c285e649efee42595868b4a#rd"
category: "未分类"
author: "蚂蚁发现"
date: 2026-12-23
tags: []
notion: "https://www.notion.so/446feb00ed728116a8cfcbc84d4f0560"
---

# Mac文件管理工具 Strata Files，支持双窗口和快速搜索
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzIxMjM2NTgzMQ==&mid=2247496034&idx=1&sn=1af0177c84147034155b14f2613b58ef&chksm=96a03c022e84c714b7467c31ab901c6b5227be316c95972be3547c285e649efee42595868b4a#rd](https://mp.weixin.qq.com/s?__biz=MzIxMjM2NTgzMQ%3D%3D&mid=2247496034&idx=1&sn=1af0177c84147034155b14f2613b58ef&chksm=96a03c022e84c714b7467c31ab901c6b5227be316c95972be3547c285e649efee42595868b4a#rd)
macOS 自带的 Finder 足够完成日常文件管理，但当电脑里的文件越来越多，问题也会逐渐显现。
想找一个几个月前保存的 PDF，需要反复搜索；想知道哪个文件夹占用了大量磁盘空间，还得逐层打开；复制大量文件时，又要等待进度，遇到同名文件还需要逐个处理。
如果你经常遇到这些问题，可以看看这款开源工具：**Strata Files**。
它是一款专为 macOS 打造的原生文件管理器，定位是 Finder 的替代方案。除了保留熟悉的文件浏览、拖拽、标签页和快速预览，还加入了即时搜索、双窗口、磁盘空间分析、文件批量操作，以及面向开发者的工具。
![](assets/446feb00ed728116-1.png)
### 一、文件搜索，不必再一层层翻找
Strata Files 的一个核心功能是快速搜索。
它会为用户目录和应用程序目录建立索引。索引完成后，可以在输入文件名称的同时获得搜索结果，即使文件数量达到百万级，也能在毫秒级返回结果。
更方便的是，它不只支持文件名搜索，还能理解自然语言描述。
例如：
- 搜索大于500MB的视频。
- 查找上个月的PDF文件。
- 查找使用iPhone拍摄的照片。
- 查找分辨率大于1920的图片。
还可以使用正则表达式、文件类型、日期和图片属性等条件进行筛选。
经常使用的搜索条件可以保存到侧边栏。以后文件发生变化，保存的搜索也会动态更新。
另外，按下 Command + K，就能打开命令面板，直接搜索文件、文件夹和常用命令，不必先打开对应目录。
### 二、磁盘空间分析，快速找到大文件
电脑存储空间不足时，很多人不知道究竟是什么占用了容量。
Strata Files 提供了专门的 Disk Usage 磁盘使用视图，可以用树状图展示文件夹和文件的空间占用情况。
打开文件夹时，还能直接显示实际文件夹大小，不必像 Finder 一样等待计算。
它还提供两个实用入口：
**Large Files：** 集中查找占用空间较大的文件。
**Duplicates：** 查找重复文件，帮助释放磁盘空间。
对于经常下载素材、保存视频和管理项目文件的用户，这个功能比较实用。
![](assets/446feb00ed728116-2.png)
### 三、双窗口操作，文件整理更方便
Strata Files 支持双窗口模式，可以在同一个窗口中并排打开两个文件夹。
例如，左边打开下载目录，右边打开工作目录，就能直接在两侧之间复制或移动文件。
它还支持比较两个文件夹，并进行单向同步、双向同步或者镜像同步。
文件浏览方面，提供五种视图：
- 图标视图
- 列表视图
- 分栏视图
- 画廊视图
- 磁盘空间视图
快捷键与 Finder 的操作习惯基本一致，可以通过 Command + 1 至 Command + 5 快速切换。
此外，还支持标签页、快速预览、文件批量重命名、文件标签、最近使用文件和文件收藏等功能。
![](assets/446feb00ed728116-3.png)
### 四、文件预览能力比较全面
Strata Files 不只是一个文件夹浏览器，还集成了相当丰富的文件预览能力。
常见文件可以直接在应用内查看，不必每次都打开其他软件。
例如：
- Markdown：支持格式化文本、表格、代码块和数学公式。
- JSON：支持格式化查看 JSON、JSONC 和 JSON5。
- CSV：支持表格浏览、排序和搜索。
- SQLite：可以查看数据库表和数据。
- Excel：支持 XLSX 和 ODS 工作表浏览。
- 代码文件：支持 Swift、Python、JavaScript、TypeScript、Rust、Go、C/C++ 等语法高亮。
- 压缩文件：支持 ZIP、7z、RAR、TAR、ISO 等格式。
- 设计文件：支持预览 Krita、OpenRaster、Sketch 和 Procreate 文件。
- 3D模型：支持 STL 和 3MF 文件预览。
另外，它还支持 Jupyter Notebook、EPUB、漫画、字幕、音视频、字体文件和部分 AI 模型文件的查看。
按下空格键，就能快速预览选中的文件或文件夹。
对于经常处理代码、文档、设计素材和数据文件的人来说，这种集成式预览可以减少频繁切换应用的麻烦。
![](assets/446feb00ed728116-4.png)
### 五、开发者也能用它管理项目
Strata Files 特别照顾了开发者的使用习惯。
它可以识别 Node.js、Rust、Swift、.NET、Python、Go 等项目，并在文件列表中显示 Git 状态。
选择已经修改的文件，还可以查看 Git Diff，了解暂存和未暂存的代码变化。
项目检查器还能识别常见开发环境，运行项目脚本，或者清理诸如 node_modules 这样的构建目录。清理操作会将文件移入废纸篓，而不是直接永久删除。
此外，它还支持打开终端、预览代码和配置文件，以及查看压缩包和数据库。
对于同时维护多个项目的开发者，这些功能能够减少在文件管理器、终端和代码编辑器之间来回切换的次数。
![](assets/446feb00ed728116-5.png)
### 六、还能连接服务器和管理容器
除了本地文件，Strata Files 也支持远程文件管理。
它可以连接：
- SFTP
- FTP / FTPS
- Amazon S3
- Azure Blob Storage
- Google Cloud Storage
- SMB、AFP、NFS、WebDAV 网络共享
SFTP 可以使用系统现有的 SSH 配置、密钥和代理跳转设置。
对于 S3，还兼容 Cloudflare R2、Backblaze B2、Wasabi 和 MinIO 等服务。
如果电脑安装了 Docker Desktop、OrbStack、Colima、Podman 或 Rancher Desktop，也可以在侧边栏中浏览容器文件，查看镜像、端口和挂载信息，并对容器进行启动、停止、重启和暂停操作。
这让它不再只是一个普通的 Finder 替代品，也能承担一部分开发环境管理工作。
### 七、安装与使用
Strata Files 是一款原生 macOS 应用，官方当前要求：
- Apple Silicon 芯片的 Mac。
- macOS 26。
- 建议授予完整磁盘访问权限，以便搜索和统计所有文件。
Intel Mac 暂不在官方支持范围内。
**方法一：下载安装包**
第一步，打开项目的 GitHub Releases 页面：
https://github.com/cristipufu/strata-files/releases
第二步，下载最新版本的 DMG 安装包。
第三步，打开 DMG，将 Strata Files 拖入 Applications 应用程序文件夹。
第四步，启动应用，按照首次启动引导授予必要的文件访问权限。
**方法二：使用 Homebrew**
如果已经安装 Homebrew，也可以在终端执行：
```
brew install strata-files
```
**方法三：从源码编译**
项目使用 Swift 开发，提供了源码构建脚本。
需要准备 Xcode 或 Command Line Tools，然后执行：
```bash
git clone https://github.com/cristipufu/strata-files.git
cd strata-files
scripts/build.sh release --open
```
首次使用时，建议进入 macOS 的「系统设置 → 隐私与安全性 → 完全磁盘访问权限」，为 Strata Files 授予完整磁盘访问权限。
这样才能更全面地搜索文件和统计文件夹大小。
**项目名称：** Strata Files
**项目定位：** macOS 原生文件管理器 / Finder 替代工具
**开发语言：** Swift
**系统要求：** macOS 26，Apple Silicon
**主要功能：** 快速搜索、双窗口、磁盘分析、文件预览、Git、远程服务器、容器管理
**开源协议：** MIT
**GitHub：**https://github.com/cristipufu/strata-files
**官方网站：**https://stratafiles.app/
![](assets/446feb00ed728116-6.png)
