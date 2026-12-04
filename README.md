# 节点管理器 · Windows 热更包

不用重新安装 40MB 的整包，只要更新这里的 `app_src-x.y.zip`。

## 两种用法

1. **手动**：下载 `app_src-x.y.zip`，解压出的 `.py` 覆盖到程序目录的 `app_src\` 下，重启程序。
2. **自动**：程序启动时读取云端 `meta.app_win`，发现新版本会自动下载、校验 sha256、备份旧代码到 `app_src.bak\` 后应用，重启生效。
   设置页「检查更新」也可以手动触发。

## 文件

- `app_src-<ver>.zip` — 业务代码（明文 .py + version.txt），约 50 KB
- `latest.json` — 版本、sha256、下载地址（含国内镜像）

## 回滚

把 `app_src.bak\` 改回 `app_src\` 即可。
