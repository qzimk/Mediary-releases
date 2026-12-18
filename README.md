# Mediary Releases

Mediary 的内测发布仓库：**只有可分发的产物、发布说明和校验和，没有源码**。

- 源码仓库不公开，这里不提供源码、不接收代码 PR。
- 本仓所有二进制均为内测包，仅供测试与反馈，不承诺向后兼容。
- 问题反馈走 [Issues](https://github.com/qzimk/Mediary-releases/issues)。

下载页：<https://qzimk.github.io/Mediary-releases/>

## 最新版本

| 项 | 值 |
| --- | --- |
| 版本 | `0.1.0-alpha.1` |
| 构建号 | `1` |
| 通道 | 内测（alpha） |
| 发布日期 | 2026-12-19 |
| Windows 10/11 x64 | 可下载（见 Releases） |
| Linux x64 | 由 CI 构建（GitHub Actions · ubuntu-latest），产物就绪后更新 |
| macOS arm64 | 由 CI 构建（GitHub Actions · macos-latest），未签名未公证 |

## 下载

- 全部版本：<https://github.com/qzimk/Mediary-releases/releases>
- 本版（产物上传后生效）：<https://github.com/qzimk/Mediary-releases/releases/tag/v0.1.0-alpha.1>
- 带界面的下载页（版本、平台状态、校验和、安装说明）：<https://qzimk.github.io/Mediary-releases/>

产物命名固定为：

```
Mediary-<版本>-win-x64.zip
Mediary-<版本>-linux-x64.tar.gz
Mediary-<版本>-macos-arm64.zip
```

Windows 包解压后双击 `start-mediary.bat`（会先拉起本机索引服务）。macOS 未签名，首次打开需右键 →「打开」，或 `xattr -dr com.apple.quarantine /Applications/Mediary.app`。

## 校验和

每个 Release 附带 `SHA256SUMS.txt`，同内容归档在 `checksums/<版本>.sha256`。

```powershell
Get-FileHash .\Mediary-0.1.0-alpha.1-win-x64.zip -Algorithm SHA256
```

```bash
shasum -a 256 Mediary-0.1.0-alpha.1-win-x64.zip
```

## 已知问题（摘要）

- **Windows / NVIDIA 驱动族崩溃**：切页、快速滚动、截图时小概率进程直接退出，dump 指向 `nvwgf2umx.dll`（`0xC0000005`，驱动自建线程空指针），代码侧不可规避；可换 GPU 偏好后重启、更新/回退驱动（优先 Studio）、关闭图形覆盖层来降低触发概率。
- **Windows 只有 Impeller 一个渲染后端**，`enable-impeller=false` 实测无效。
- **超大库首次扫描耗时**：十万级文件首次需等待，扫描在后台服务进程里跑，之后走增量。

完整说明见每次 Release 的正文与 `release-notes/<版本>.md`。

## 目录

```
docs/            GitHub Pages 站点（下载页）
release-notes/   每个版本的发布说明
checksums/       每个版本的 SHA-256 归档
```

## 反馈

请在 [Issues](https://github.com/qzimk/Mediary-releases/issues) 提交，并附上：

- 版本号（应用内「设置 → 关于」）
- Windows / Linux / macOS 版本与显卡型号
- 崩溃时 `%LOCALAPPDATA%\CrashDumps` 里最新的 dump **文件名**（不用贴内容）
- 已知的驱动族崩溃请标注「驱动族」，会被单独归类
