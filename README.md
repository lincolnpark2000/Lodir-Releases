# Lodir

Lodir（Local Directory）是一个自托管文件管理器，支持手机和桌面浏览器、文件预览、分享、收藏、回收站及断点续传。

## Dockge 安装

在 Dockge 新建 `lodir` 栈，粘贴以下配置后部署。`18081` 是访问网页的端口，可以按需更改。

```yaml
services:
  lodir:
    image: lincolnpark2000/lodir:latest
    restart: unless-stopped
    ports:
      - "18081:8080"
    volumes:
      - data:/var/lib/lodir/data
      - state:/var/lib/lodir/state
      - files:/folder

volumes:
  data:
  state:
  files:
```

部署后打开 `http://服务器地址:18081`。首次启动时，在 Dockge 的 `lodir` 日志中查找 `Generated initial admin password`，使用日志中的账号和初始密码登录，然后按提示修改密码。需要固定版本时，把镜像标签 `latest` 换成对应的版本号，例如 `v1.0.0`。

## Docker Compose 安装包

从 [GitHub Releases](https://github.com/lincolnpark2000/Lodir-Releases/releases) 下载并解压 `lodir-vX.Y.Z-compose.zip`。进入解压目录运行 `docker compose up -d`，然后打开 `http://服务器地址:18081`。在 `docker compose logs lodir` 中查找 `Generated initial admin password`，用该账号和初始密码登录后修改密码。

当前镜像面向 `linux/amd64`。安装包默认使用对应版本的镜像和 Docker 数据卷。若要管理服务器上的已有目录，可将 `files:/folder` 中的 `files` 改成目录的绝对路径，并给予容器用户 UID 1000 所需权限。

Linux 局域网投屏可用 `docker compose -f compose.yaml -f compose.dlna.yaml up -d` 启用。如果改了网页端口，将 `LODIR_DLNA_PORT` 设为同一个端口。`v1.0.0` 安装包使用 `docker compose --profile dlna up -d`。

## 第三方组件

Go 文件引擎及原生查看器源自 [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser)。镜像内的 `/usr/share/doc/lodir/` 包含许可证和上游声明。各版本附件中的 `ffmpeg-source.zip` 提供镜像使用的 Alpine FFmpeg 源码、补丁和构建配方，`alpine-packages.tsv` 列出镜像内其余 Alpine 包的版本及源码提交。
