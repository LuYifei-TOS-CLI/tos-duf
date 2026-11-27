# duf for TerraMaster TOS

使用 `duf` 查看已挂载的文件系统、使用率与剩余空间。上游开发者为 Christian Muehlhaeuser，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-duf/releases)

第一条命令查看挂载情况，第二条查询指定路径所属的文件系统。将 `/Volume1` 替换为自己的存储卷路径。

```sh
duf
duf /Volume1
```

## 隐私与来源

命令读取系统中的挂载和容量信息并将结果显示在终端。如果选择了已挂载的网络文件系统，读取其统计信息可能访问该挂载。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/muesli/duf) · [对应上游源码](https://github.com/muesli/duf/tree/v0.9.1)
