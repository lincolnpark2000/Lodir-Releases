<p align="center">
  <img src="./images/logo.png" alt="" width="76">
</p>

<h1 align="center">Lodir</h1>

<p align="center"><strong>把 NAS 变成家庭网盘，原来的目录结构不变。</strong></p>

<p align="center">
  <a href="#快速安装"><strong>快速安装</strong></a> ·
  <a href="./compose.yaml">Compose 模板</a> ·
  <a href="#局域网投屏">局域网投屏</a> ·
  <a href="#意见反馈">意见反馈</a> ·
  <a href="https://github.com/lincolnpark2000/Lodir-Releases/releases">下载发行版</a>
</p>

Lodir（Local Directory）是一款自托管的网页文件管理器。挂载 NAS 上已有的目录，全家就能用浏览器打开。**电脑上整理文件，手机上翻相册、刷短视频，同一份文档在两种屏幕上都能直接看。**

![Lodir 桌面端浅色网格，左侧是快捷目录、智能分类和容量，右侧是文件夹、照片与视频封面](./images/desktop-grid.jpg)

<p align="center">
  <a href="#家庭网盘">家庭网盘</a> ·
  <a href="#文件管理">文件管理</a> ·
  <a href="#照片墙">照片墙</a> ·
  <a href="#全屏刷视频">全屏刷视频</a> ·
  <a href="#搭配-mediasync">MediaSync</a> ·
  <a href="#文件预览">文件预览</a> ·
  <a href="#断点续传">断点续传</a> ·
  <a href="#文件分享">分享</a> ·
  <a href="#存储空间与回收站">空间清理</a>
</p>

> 截图使用 `v1.1.0` 界面、演示数据和 [Unsplash](https://unsplash.com/license) 风景照片。独立照片墙、最近记录和新版手机导航从 `v1.1.0` 开始提供。

## 家庭网盘

**文件留在原处，家人各用自己的账号。** 假设家里的照片已经按年份放在 `/srv/media/家庭相册`，把 `/srv/media` 挂载到容器的 `/folder` 就能直接浏览。不用重新上传、导入图库或改名，以前通过文件共享访问的路径也保持不变。

| 服务器上的原文件 | 在 Lodir 里看到的位置 |
| --- | --- |
| `/srv/media/家庭相册/2026/雪山日落.jpg` | 全部文件 → 家庭相册 → 2026 → 雪山日落.jpg |
| `/srv/media/旅行影像/海浪入镜.mp4` | 全部文件 → 旅行影像 → 海浪入镜.mp4 |

第一次接入可以把 [Compose 模板](./compose.yaml) 里的 `files:/folder` 换成 `/srv/media:/folder:ro`，先用只读模式浏览原片。需要从手机上传时，去掉末尾的 `:ro`，给相应账号授予上传权限，并确认容器对该目录可写。修改挂载后重新部署即可生效。

在「设置 → 用户管理」给家人新建账号，分别指定可访问的目录和权限。比如给长辈开放「家庭相册」的查看和下载权限，让一起出游的家人还能「创建/上传」，只给负责整理的人开放修改和删除权限。

<details>
<summary>查看家庭相册的账号权限示例</summary>

<p align="center">
  <img src="./images/family-access.png" width="540" alt="家庭相册限定在指定子目录，家人可以查看、下载和上传，不能修改、移动或删除">
</p>

</details>

收藏、智能分类和照片墙只改变浏览方式。**在 Lodir 里重命名、移动、编辑或删除，操作的就是服务器上的原文件**，其他访问同一目录的应用也会看到变化。

## 文件管理

电脑上，常用目录和收藏放在左侧，选中文件后，批量操作栏才会出现。日常整理用列表，按大小、类型或时间排序。挑照片时切到网格，找视频时把鼠标停在封面上，就能静音试看。每个文件夹可以单独记住视图，打开「工作文档」仍是列表，回到「旅行影像」还是瀑布流。

- **整理一批文件**　鼠标框选，或用 `Shift` 连选、`Ctrl` / `⌘` 加选。选中后可以移动、复制、下载、收藏、分享或放入回收站。在不同文件夹之间也能用 `Ctrl / ⌘ + C` 和 `Ctrl / ⌘ + V` 复制粘贴。
- **快速找到常用内容**　把文件夹拖进侧栏的「快捷目录」，把单个文件加入收藏。按 `Ctrl / ⌘ + K` 搜索，也可以在当前目录按格式筛选，或把子目录的文件一起列出来。
- **让文件自动归类**　在「智能分类」旁点 `+`，选择「满足全部条件」，把「文件类型是视频」和「修改时间最近 7 天」存为一组。以后点「最近 7 天的视频」就能找到新片，原文件仍留在各自目录。

![列表中同时选中一张照片、一段视频和两份文档，底部操作栏展开移动与复制菜单](./images/desktop-selection.png)

<details>
<summary>刚才看到哪儿了？查看最近记录和阅读进度</summary>

打开 `/overview`，可以在「最近看过」和「最近保存」之间切换。视频和文本会显示已看、已读的百分比，点右侧文件夹可以回到原目录。浏览记录保存在当前浏览器里，点眼睛图标可以隐藏或显示记录。

![概览页的分类入口、智能分类、最近看过的文件与进度](./images/overview.png)

</details>

## 照片墙

手机备份按月份存，相机原片按行程存，剪好的短片又在另一个目录。打开「照片墙设置」，把这几个文件夹选上，勾选「包含子文件夹内容」，就能把同一次旅行的照片和视频放在一起看。**不用搬文件，也不用再存一份。**

![Lodir 深色照片墙，横图、竖图和带时长角标的视频按原始比例交错排列](./images/photo-wall.jpg)

- **选择内容**　最多添加 50 个文件夹，可选「照片和视频」「仅图片」「仅视频」或自定义类型。想看带封面的电子书，也可以把文档加进来。
- **调整布局**　手机上点右上角 `…` 切换 1 到 4 列。可以按创建时间、修改时间、名称或大小排序，也可以随机翻翻旧照片。文件名、文件信息和视频时长角标都能单独开关。
- **外观与主题**　支持浅色、深色和跟随系统，主题色有靛蓝、天蓝、紫罗兰和翠绿。手机底栏可以选贴底或悬浮样式，支持 PWA 的浏览器还可以把 Lodir 添加到主屏幕。

## 全屏刷视频

手机上，从文件夹或「照片墙」点开一段视频，就能全屏播放。**左滑看下一条，右滑回上一条。** 照片和视频混在一起也没关系，滑动时只在当前列表的视频之间切换，不用每看完一条就退回文件夹。

<p align="center">
  <img src="./images/mobile-files.jpg" width="31%" alt="手机文件列表和底部悬浮导航">
  <img src="./images/mobile-wall.jpg" width="31%" alt="两列照片墙，图片和视频混排">
  <img src="./images/mobile-video.jpg" width="31%" alt="全屏竖屏视频，显示进度条、播放模式和列表入口">
</p>

单击画面收起或唤出控件，双击暂停或继续。想让短片自己播下去，可以选「列表循环」或「随机」。想反复看一个镜头，就切到「单个循环」。

横屏片源在竖屏上可以选「适应」看全画面，或选「填充」铺满屏幕。长视频支持 **0.25× 到 4×** 倍速和睡眠定时。设备支持时还能用画中画、隔空播放，或通过 [DLNA](#局域网投屏) 投到电视上。

## 搭配 MediaSync

用 [MediaSync](https://github.com/lincolnpark2000/MediaSync) 把视频、图集和音频下载到 NAS，再用 Lodir 挑片、看图、整理和分享。两个服务只要能访问同一份文件就可以配合，无需额外插件。

```mermaid
flowchart LR
    A["MediaSync 服务器下载"] --> C["NAS 媒体目录"]
    B["MediaSync 直播录制"] --> C
    C --> D["Lodir"]
    D --> E["手机看图和全屏播放"]
    D --> F["电脑整理、查重和分享"]
```

假设两套服务都跑在同一台 NAS 上，Lodir 挂载 `/srv/media:/folder`。给 MediaSync 的两个输出目录分别做如下映射。

| MediaSync 用途 | MediaSync 的卷映射 | 在 Lodir「全部文件」中打开 |
| --- | --- | --- |
| 服务器下载 | `/srv/media/MediaSync/downloads:/downloads` | `MediaSync/downloads` |
| 直播录制 | `/srv/media/MediaSync/live_recordings:/live_recordings` | `MediaSync/live_recordings` |

在 MediaSync 的「设置中心 → 下载路径」填 `/downloads`，录制目录填 `/live_recordings`。让两个容器用户拥有各自需要的读写权限，只把要展示的媒体目录挂给 Lodir。

- **刷收藏**　将 `MediaSync/downloads` 加到照片墙，开启子文件夹，选择「仅视频」。按修改时间倒序看新内容，切成随机排序就能重温旧收藏。
- **挑素材**　用网格看封面，把喜欢的片段加入收藏。要交付时，勾选成片、字幕和封面，生成一个分享链接。
- **整理录播**　把 `live_recordings` 加到快捷目录。用「存储空间」找出占用最多的录播文件，再决定哪些要长期保留。

## 文件预览

### 同一份 Word 文档，在电脑和手机上打开

下面是同一份《周末旅行手册》。电脑上，文档居中显示，右侧可以直接打印、下载或分享。手机竖屏时，页面按可用宽度缩放，标题、照片和行程表一起适配，三列行程都能看全。

<p align="center">
  <img src="./images/desktop-docx.png" width="68%" alt="电脑上的 DOCX 预览，图文和行程表居中排版，右侧有打印、下载和分享工具">
  <img src="./images/mobile-docx.jpg" width="27.5%" alt="同一份 DOCX 在手机上缩放到屏幕宽度，完整保留图片和三列表格">
</p>

### 照片 EXIF、长文阅读和压缩包

想知道拍日落那天用的哪支镜头？选中照片，点「更多 → 查看详细信息」。原片保留了 **EXIF** 时，Lodir 会把拍摄时间和文件的创建、修改时间分开显示，还能查看相机型号、镜头、焦距、快门、光圈、ISO 和曝光补偿。下图「拍摄参数」一栏的示例值为 24 mm、1/125 秒、f/5.6、ISO 200。

<p align="center">
  <img src="./images/mobile-exif.jpg" width="31%" alt="照片 EXIF 详情里的拍摄时间、机身、镜头、快门、光圈和 ISO">
  <img src="./images/mobile-reader.jpg" width="31%" alt="TXT 阅读器的护眼背景、进度条、章节导航和朗读按钮">
  <img src="./images/mobile-zip.jpg" width="31%" alt="ZIP 内部的文件夹、文件名编码选项和解压入口">
</p>

打开 TXT，点「目录」可以跳到指定章节，点「Aa」能调字号和背景。解压前想确认压缩包里有没有原片，点开 ZIP 就能逐层查看，还可以切换文件名编码。

### 常用预览格式

| 类型 | 常见格式 | 可以做什么 |
| --- | --- | --- |
| 图片与相机原片 | JPG、PNG、GIF、WebP、AVIF、HEIC、DNG | 滑动翻图、放大查看。文件带有拍摄信息时，可查时间、设备、镜头和曝光参数 |
| 视频与音频 | MP4、MOV、WebM、MKV、MP3、FLAC、WAV、M4A | 看封面、播放、拖动进度。浏览器无法直接播放的部分视频可用服务端转码 |
| 办公文档 | PDF、DOCX、PPTX、XLSX | 查看文档、翻幻灯片，部分格式由服务端转换后预览 |
| 电子书与长文 | EPUB、TXT | 显示 EPUB 封面并打开阅读器。手机 TXT 阅读器支持章节目录、字号、背景和进度，在支持语音的浏览器里还可朗读 |
| 文本、代码与字幕 | Markdown、JSON、YAML、日志、SRT、VTT、ASS | 浏览内容，有修改权限时可在线编辑文本并保存 |
| 压缩包 | ZIP | 逐层浏览，预览支持的图片和文本，必要时切换文件名编码，再选择解压位置 |
| 3D 模型 | GLB、glTF、OBJ、STL、FBX | 在浏览器里旋转、缩放模型，查看细节 |

预览效果取决于文件编码、浏览器能力、账号权限和服务器设置。手机 TXT 阅读器支持最大 8 MiB 的文件，更大的文本可从更多操作打开原预览。管理员可在「设置 → 媒体」调整缩略图、格式转换和视频转码。

## 断点续传

拖进整个拍摄目录，Lodir 会保留子目录结构。图里的 1 GB 视频已经传了 648 MB，点「继续」后，浏览器会先向服务器确认已收进度，再从断点往后传。

<p align="center">
  <img src="./images/upload-queue.png" width="350" alt="上传队列中一个已暂停的 1 GB 视频和一组已完成的原片">
</p>

- 单个任务或整批任务都能暂停、继续和取消。短暂的网络错误会自动重试，处于「等待网络」的任务会在浏览器恢复联网时继续。
- 重新打开页面时，请使用原来的浏览器和账号。浏览器会从本地存储恢复队列。如果本地存储不足，按提示选回原文件或原文件夹即可匹配服务器保留的断点。

## 文件分享

选中照片、视频、路线 PDF 和旅行手记，点「分享」，就能把四个文件放到同一个链接里。接收方可以在线预览，按权限下载所选文件，或登录后保存到自己的网盘。

<p align="center">
  <img src="./images/share.png" width="440" alt="创建四个文件的组合分享，设置七天有效期和随机提取码">
</p>

有效期可以精确到小时。提取码可以随机生成、自己指定或关闭。想分开发链接和提取码，取消勾选「分享链接自动填充提取码」即可。还可以要求登录后访问、禁止下载，或在分享单个文件夹时允许对方上传。发出后可在「共享文件」调整权限或取消分享。

## 存储空间与回收站

点电脑侧栏底部的容量条，或在手机「我的」里打开「存储空间」。先看视频、相册、归档和文档各占多少，再按目录找大文件，或者筛出很久没修改的文件。

![存储空间按文件类型显示占用，并提供大文件、重复文件、久未修改文件和回收站四个清理入口](./images/storage.png)

**重复文件清理**会校验文件内容，把相同的副本分组。照片和视频可以对照缩略图与路径，点「改留此份」调整要保留的版本，确认后再清理。

**回收站**可以恢复到原位置。遇到重名时，先比较两个版本，再选择覆盖或重命名保留两份。此行为适用于 Lodir 网盘界面，原生界面和 WebDAV 的删除操作遵循文件引擎自身的规则。


## 快速安装

镜像适用于 `linux/amd64`。用 Dockge 可以[直接复制完整模板](#dockge-安装)，用命令行可以[下载对应版本的安装包](#docker-compose-安装包)。只用网盘功能时，一份 [compose.yaml](./compose.yaml) 就够了。

### 选好网盘目录

假设 NAS 上已有一个 `/srv/media` 目录。把下表中的 `/srv/media` 换成你的实际路径，**只保留一条挂到 `/folder` 的配置**。

| 想怎么用 | 在 `volumes` 中保留这一行 | 打开「全部文件」会看到什么 |
| --- | --- | --- |
| 从空网盘开始 | `- files:/folder` | 新建的 Docker 文件卷，首次打开为空 |
| 先看看家里的相册 | `- /srv/media:/folder:ro` | 已有目录和原片，可以浏览和下载，无法写入 |
| 和家人一起整理 | `- /srv/media:/folder` | 同一批文件。按账号和磁盘权限上传、改名、移动或删除 |

**先确认路径存在。** 使用短格式挂载时，路径拼错可能会得到一个空目录。容器内用户的 UID 为 `1000`，浏览需要对目录有读取和进入权限，对文件有读取权限。上传还需要写入目标目录。只想给部分家人开放上传时，使用读写挂载，再到「设置 → 用户管理」分别授权。

### Dockge 安装

在 Dockge 新建名为 `lodir` 的栈，粘贴下方模板。试用可以直接部署。已有文件按上表选好挂载行，端口冲突时只改 `18081:8080` 左边的数字。

```yaml
# Lodir 家庭网盘 · Docker Compose / Dockge（Linux x86-64）
# 可直接试用。运行 docker compose up -d 后，打开 http://服务器地址:18081。

services:
  lodir:
    image: lincolnpark2000/lodir:latest
    restart: unless-stopped
    ports:
      - "18081:8080" # 端口冲突时改左边
    volumes:
      - data:/var/lib/lodir/data
      - state:/var/lib/lodir/state

      # 指向 /folder 的挂载三选一。接入已有文件时，换成 NAS 上的实际路径。
      - files:/folder           # 从空网盘开始
      # - /srv/media:/folder    # 已有目录，读写
      # - /srv/media:/folder:ro # 已有目录，只读

# Docker 命名卷。升级时请保留这些卷，避免使用 docker compose down -v。
volumes:
  data:  # 账号、权限、配置和数据库
  state: # 界面偏好、分享、回收站记录和续传进度
  files: # 上传的照片、视频和文档
```

点击「部署」，在浏览器打开 `http://服务器地址:18081`，按[首次登录说明](#首次登录)进入网盘。如果改过端口，请使用新的端口。

<details>
<summary>展开带详细注释的 Compose 模板，查看端口、备份目录、只读相册和多硬盘挂载示例</summary>

这份模板和上面的简版默认配置相同，复制其中一份即可。示例中的备份目录和额外挂载默认关闭，使用前请先替换为自己的 NAS 路径。

```yaml
# Lodir 家庭网盘 · Docker Compose / Dockge（Linux x86-64）
#
# 直接试用时整份复制即可，不需要 .env，默认使用空白文件卷。
# 接入已有文件时，先看下方「3. 网盘文件」，修改 /folder 对应的那一行。
# 在本文件所在目录执行 docker compose up -d，再打开 http://服务器地址:18081
# 首次部署请先在可信局域网完成管理员设置。用 docker compose ps 查看运行状态。

services:
  lodir:
    # 1. 镜像与启动
    # latest 跟随稳定版。要锁定版本，请使用发行页提供的完整标签。
    # 修改版本时，若启用了投屏，也要同步修改 compose.dlna.yaml 的镜像。
    image: lincolnpark2000/lodir:latest
    # 随 Docker 自动启动。手动停止后保持停止，直到再次启动。
    restart: unless-stopped

    # 2. 网页端口
    # 左边是 NAS 端口，右边是容器端口。若冲突，可改成 "19081:8080"。
    # 默认监听所有网卡。如果反向代理运行在宿主机，可改为 "127.0.0.1:18081:8080"。
    # 使用局域网投屏时，电视需要能直接访问 NAS 的网页端口。
    ports:
      - "18081:8080"

    volumes:
      # 程序数据和网盘文件分开存放。下面两个卷都需要可写，升级时请保留。
      # data  保存账号、权限、配置、数据库和缓存。
      # state 保存界面偏好、组合分享、回收站记录和断点续传状态。
      - data:/var/lib/lodir/data
      - state:/var/lib/lodir/state
      #
      # 想让 NAS 的备份工具直接看到程序数据，可在首次部署前用下面两行替换上面两行。
      # 先创建这两个目录，授予 UID 1000 读写权限。请放在网盘目录以外，避免暴露账号数据。
      # - /srv/lodir/data:/var/lib/lodir/data
      # - /srv/lodir/state:/var/lib/lodir/state

      # 3. 网盘文件（以下三种方式只保留一条指向 /folder 的挂载）
      # A. 新建网盘。文件保存在 Docker 的 files 卷，适合先试用。
      - files:/folder

      # B. 管理已有目录。注释掉 A，取消下一行的注释。
      # 把 /srv/media 换成 NAS 上已存在的绝对路径，右边的 /folder 保持不变。
      # - /srv/media:/folder
      #
      # C. 只读浏览。注释掉 A，取消下一行的注释，适合先试用家庭相册。
      # - /srv/media:/folder:ro
      #
      # 先核对 NAS 路径。短格式挂载在路径不存在时可能自动创建空目录。
      # 容器以 UID 1000 访问文件。浏览需要目录读取和进入权限，上传还需写入权限。
      # 读写挂载时，在网页上改名、移动、删除会直接影响 NAS 上的原文件。
      # 改挂载不会迁移旧文件。若要保留试用时上传的内容，请先从原卷导出。

      # 4. 额外挂载（可选）。把其他磁盘上的目录显示为网盘中的子文件夹。
      # 例如保留 A，再按需取消下方注释，分别展示只读相册和可整理的下载目录。
      # 先将左侧示例路径换成 NAS 上的实际目录，避免与已有子目录重名。
      # - /srv/photos:/folder/家庭相册:ro
      # - /srv/downloads:/folder/MediaSync

# 这些是 Docker 命名卷的声明，不需要替换为磁盘路径。
# 备份时同时保存 data、state 和实际网盘文件。不要用 docker compose down -v 升级。
volumes:
  data:
  state:
  files:
```

</details>

### Docker Compose 安装包

从 [GitHub Releases](https://github.com/lincolnpark2000/Lodir-Releases/releases) 下载 `lodir-vX.Y.Z-compose.zip`，解压后进入包含 `compose.yaml` 的目录。安装包已固定镜像版本。确认目录和端口后执行以下命令。

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
```

等 `lodir` 显示 `healthy`，打开 `http://服务器地址:18081`。如果一直无法访问，可以用 `docker compose logs --tail=100 lodir` 查看启动日志。

### 首次登录

新装时先在可信的局域网完成初始化。看到「创建管理员账号」后，设置用户名、密码并确认，再用这组凭据登录。已有实例升级后继续使用原账号。

> **使用 `v1.0.0` 的用户**　该版本的安装包用 `.env` 中的 `LODIR_FILES` 和 `LODIR_PORT` 设置目录与端口。首次登录请运行 `docker compose logs lodir`，找到 `Generated initial admin password`，用日志里的账号和初始密码登录后改密。

### 把相册和下载目录放在一起

照片在 `/srv/photos`，MediaSync 下载在 `/srv/downloads`，两者无需搬到同一块硬盘。保留主模板中的 `- files:/folder`，在它下方启用这两行，与原有挂载保持相同缩进。

```yaml
      - /srv/photos:/folder/家庭相册:ro
      - /srv/downloads:/folder/MediaSync
```

重新部署后，「全部文件」里会多出「家庭相册」和「MediaSync」两个入口。相册只读，下载目录可按权限整理。请用未被占用的子目录名，以免遮住原有内容。

## 局域网投屏

在 Linux 上，把 [compose.dlna.yaml](./compose.dlna.yaml) 和 [compose.yaml](./compose.yaml) 放到同一目录。两份文件使用同一镜像版本。投屏扩展通过宿主机网络发现设备，网盘文件仍由主服务读取。

| 配置 | 启动命令 |
| --- | --- |
| 主模板和投屏扩展 | `docker compose -f compose.yaml -f compose.dlna.yaml up -d` |
| `v1.0.0` 安装包 | `docker compose --profile dlna up -d` |

如果把网页端口改成了 `19081:8080`，请在主模板同目录的 `.env` 中写入 `LODIR_DLNA_PORT=19081`，再用上表第一条命令重新部署。默认端口无需此设置。

打开电视的 DLNA 接收功能，让服务器、浏览器和电视处于可互通的局域网。打开视频，在播放器中选择投屏设备。**找不到设备**时检查局域网是否允许 SSDP 组播。**能发现却播不出**时，先确认电视可以访问 NAS 的网页端口。

## 数据与备份

| 挂载位置 | 默认卷 | 需要保留的内容 |
| --- | --- | --- |
| `/var/lib/lodir/data` | `data` | 配置、账号、权限和数据库 |
| `/var/lib/lodir/state` | `state` | 界面偏好、组合分享、回收站记录和续传状态 |
| `/folder` 及额外挂载 | `files` 或 NAS 目录 | 家人的照片、视频、文档和其他原文件 |

- **备份与恢复**　先停止服务，一起备份上表中的数据和 Compose 配置。恢复时使用同一时间点的副本，沿用原栈名和卷。更换挂载路径不会自动复制原卷里的文件。
- **升级**　备份后再更新镜像。使用 `latest` 时，在原目录运行 `docker compose pull` 和 `docker compose up -d`。使用固定版本时先更新镜像标签。启用投屏时，两条命令都要带上两份配置。**不要用 `docker compose down -v` 升级**，它会移除命名卷。
- **WebDAV**　启用后，客户端可连接 `/dav/存储源名/`，使用 Lodir 用户名和「设置 → API 标记」生成的令牌。WebDAV 删除的文件可能无法从网盘回收站恢复。

## 意见反馈

桌面端打开「设置 → 意见反馈」，手机端打开「我的 → 意见反馈」。填写问题或建议后，Lodir 会打开预填的 GitHub Issue，登录 GitHub 后即可确认提交。也可以直接前往 [Lodir-Releases Issues](https://github.com/lincolnpark2000/Lodir-Releases/issues)。

如果管理员为实例配置了有权写入该仓库 Issues 的 GitHub 令牌，已登录 Lodir 的用户可以在页面内直接提交。两种方式提交的反馈都会公开显示在同一个仓库。

## 第三方组件

Go 文件引擎及原生查看器源自 [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser)。镜像内的 `/usr/share/doc/lodir/` 包含许可证和上游声明。各版本附件中的 `ffmpeg-source.zip` 提供镜像使用的 Alpine FFmpeg 源码、补丁和构建配方，`alpine-packages.tsv` 列出镜像内其余 Alpine 包的版本及源码提交。
