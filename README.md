# zfind for TerraMaster TOS

使用 `zfind` 按类 SQL 条件搜索文件。上游开发者为 Christian Zangl，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-zfind/releases)

将目录换成自己的位置。该查询只匹配扩展名为 `log` 的文件。

```sh
zfind 'ext = "log"' /Volume1/日志
```

## 隐私与来源

本地搜索读取指定目录下的文件名或元数据。选用归档内搜索时，工具还会读取归档内容。结果显示在终端。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/laktak/zfind) · [二进制发行](https://github.com/laktak/zfind/releases/tag/v0.4.7)
