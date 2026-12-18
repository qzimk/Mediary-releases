# Mediary 0.1.0-alpha.1 · 内测发布说明

**发布日期**：2026-12-19
**版本**：`0.1.0-alpha.1`（构建 `1`）
**通道**：内测（alpha）
**平台**：Windows 10/11 x64 已提供；Linux / macOS 由 CI 构建，产物就绪后在本页更新

> 这是 Mediary 第一次对外发可执行包，通道是**内测**。
> 版本号没有新造：`app/pubspec.yaml` 一直是 `0.1.0+1`，本包就是在主号后加通道标识 `-alpha.1`。
> 功能已经能日常用，但它仍是 alpha：请按文末方式反馈，别把它当成唯一的文件管理器。

---

## 一、这一版做了什么

### 1. 盘 = scope 的加载模型

侧栏不再是一份"全库列表"，而是按操作系统真实存在的盘/卷枚举（Windows 盘符、macOS 卷、Linux 挂载点）。选中某块盘就是选定一个 **scope**：列表、计数、搜索、集合、筛选全部只在这块盘内计算，「全部文件」仍是跨盘视图。

好处是确定的：插拔移动硬盘、只有一块 C 盘、多块盘加起来几十万文件，都不再让整页重算；每块盘的计数与内容互不干扰。

### 2. 托盘常驻 + 单实例

- 关闭窗口 = 收进托盘，索引与缩略图任务继续，再次打开是热启动；
- 真正退出走托盘菜单的「退出」；
- 双击第二次不会起第二个实例，而是把已有窗口叫到前台（两个实例会抢同一份索引与缩略图缓存，互相踩）。

### 3. 内容寻址的缩略图磁盘缓存

缓存键是 `SHA-256(路径 + 大小 + mtime + 格式版本 + 目标尺寸/裁剪方式)`：

- 原文件被替换、尺寸改了、裁剪方式换了，键自然变化，旧图不会冒充新图；
- 不需要"清缓存"来修脏数据，也不需要写迁移逻辑；
- 同一张图在瀑布流与网格里要求不同宽度时，各自命中各自的成品，不互相覆盖。

### 4. 预览与滚动的性能

- 交互期（滚动、拖拽、点击）后台任务主动让出一帧，重活分片跑，不和手势抢主线程；
- 列表与设置页按组虚拟化，首屏不创建屏外控件；
- 大图解码与缩略图重编码在独立 isolate；PDF 用本机 pdfium 渲染，不依赖浏览器；
- 本机压测（同一 Release 构建、冷启动 + 首屏静置 25 秒、6 轮）：首屏 <60fps 帧占比约 **16%**，最大单帧约 1.2 秒（首帧建链）。这组数字只代表这台机器的冷启动，不代表你的机器。

### 5. UI 规则统一

间距、圆角、字号、颜色、状态色全部收口到一套 design token，按钮/行/分组/状态栏只有一种写法；《UI 全量规则与违规清单》里的存量违规逐条收敛。最直接的变化是：同样的控件在任何页面里长得一样、点起来一样。

---

## 二、已知问题

### 1. Windows：NVIDIA 驱动族崩溃（进程直接消失）

- **现象**：切页、快速滚动、截图时，小概率进程直接退出，Dart 侧没有任何异常，只剩一个退出码。
- **证据**：`%LOCALAPPDATA%\CrashDumps` 里多份 minidump 的出错模块都是 NVIDIA D3D 用户态驱动 `nvwgf2umx.dll`，异常码 `0xC0000005`，访存地址落在近空指针（`addr=0x0`）；崩溃发生在驱动自建的线程上，调用栈里没有 Mediary 的 Dart 逻辑。
- **定性**：属于「引擎（Impeller/ANGLE）→ NVIDIA 驱动」这一层的访问违例。**代码侧不可规避**——我们不能在 Dart 里 try/catch 一个驱动线程的空指针；同一负载下也无法稳定复现（28 次启动只出现 1 次）。
- **能做的**（都是降低触发概率，不是修复）：
  1. 换一次 GPU 偏好：Windows「设置 → 系统 → 显示 → 图形 → 添加 mediary.exe → 选项」，在「高性能 / 省电」之间切换后**重启应用**（偏好只在进程启动时读取）；
  2. 更新或回退显卡驱动：优先试 NVIDIA **Studio** 驱动（比 Game Ready 保守）。本仓库没有"某个版本一定不崩"的实测数据，所以不指定版本号，只给方向；
  3. 关掉图形覆盖层（GeForce Experience 覆盖、RTSS 等），它们会和 D3D 用户态驱动同栈；
  4. 避免"快速连续切页 + 同时触发截图"这类高频组合，这是历史上最容易命中的负载。
- **反馈**：附 `%LOCALAPPDATA%\CrashDumps` 里最新的 dump 文件名即可（不用贴内容），并标注"驱动族"，它会被单独归类，不当作新缺陷。

### 2. Windows：只有 Impeller 一个渲染后端，关不掉

当前 Flutter 3.50.1 的 Windows GL embedder 只有 Impeller 一条 GL 路径。实测三种写法全部无效，启动日志仍是 `Using the Impeller rendering backend (OpenGLESSDF)`：

| 方式 | 结果 |
| --- | --- |
| `FLUTTER_ENGINE_SWITCHES=1` + `FLUTTER_ENGINE_SWITCH_1=enable-impeller=false` | 未生效 |
| `FLUTTER_ENGINE_SWITCH_1=--enable-impeller=false` | 未生效 |
| 再加 `FLUTTER_ENGINE_SWITCH_2=--enable-software-rendering` | 未生效 |

所以"关掉 Impeller 回退 Skia"不是本版可用的开关，别按网上教程改环境变量了。A/B 对照（28 次启动：独显 18 / 核显 4 / 自动 4 / 探针 2）只出现 1 次崩溃，样本量不足以判断哪种 GPU 偏好更稳——**默认交给 Windows 自动选择**，遇到闪退再手动切换试。

### 3. 超大库首次扫描耗时

首次扫描是顺序遍历目录 + 读元数据，10 万级文件量需要等；期间界面可正常操作（扫描在后台服务进程里跑，不占首屏）。之后是增量更新，只处理变化的目录。进度在「设置 → 本机扫描」里可见。

### 4. 平台状态

| 平台 | 状态 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | **已提供** | 主力平台，本版唯一实测环境 |
| Linux x64 | CI 构建，尚未验证 | GitHub Actions `ubuntu-latest` 出 `tar.gz`；`media_kit_libs_linux` 未加入依赖，视频预览预计不可用 |
| macOS arm64 | CI 构建，尚未验证 | GitHub Actions `macos-latest` 出 `zip`；未签名未公证，首次打开需放行；`media_kit_libs_macos` 同样未加入，视频预览预计不可用 |

PDF 预览所用的 `pdfium` 目前只随 Windows 包分发，Linux/macOS 上 PDF 预览走降级路径。

---

## 三、安装

### Windows

1. 下载 `Mediary-0.1.0-alpha.1-win-x64.zip`；
2. **解压到任意目录**（不要直接在压缩包里双击 exe，`data\`、`service\` 与 dll 必须同级）；
3. 双击 `start-mediary.bat`：先确认本机索引服务在 `127.0.0.1:8790`，再拉起界面；
4. 首次启动没有索引，去「设置 → 本机扫描」触发一次扫描；
5. 卸载 = 删目录；偏好与缓存在 `%APPDATA%\Mediary`，要彻底清干净连它一起删。

> 未做代码签名，SmartScreen 可能提示"未知发布者"。确认来源是 Release 链接后再点「更多信息 → 仍要运行」。

### macOS（CI 产物就绪后）

未签名 + 未公证，首次打开会被 Gatekeeper 拦：

```bash
# 方式一：右键点 Mediary.app → 打开 → 再点「打开」
# 方式二：命令行去掉隔离属性
xattr -dr com.apple.quarantine /Applications/Mediary.app
```

首次打开后去「设置 → 磁盘权限」，把 Mediary 加进「完全磁盘访问权限」，再重启索引服务——macOS 把这份授权记在负责进程的签名身份上，不重启服务等于没授权。

### Linux（CI 产物就绪后）

```bash
tar -xzf Mediary-0.1.0-alpha.1-linux-x64.tar.gz
cd Mediary-0.1.0-alpha.1-linux-x64
./start-mediary.sh
```

没装 `zenity` 时"选择文件夹"会静默返回"用户取消"，装一下即可。

---

## 四、校验和（发布时填充）

产物上传后把 SHA-256 填进下表；下载页 `docs/site/index.html` 的 `RELEASE` 常量同步一份。**当前是占位，不要拿旧值去比对。**

| 文件 | SHA-256 |
| --- | --- |
| `Mediary-0.1.0-alpha.1-win-x64.zip` | `TBD` |
| `Mediary-0.1.0-alpha.1-linux-x64.tar.gz` | `TBD` |
| `Mediary-0.1.0-alpha.1-macos-arm64.zip` | `TBD` |

```powershell
Get-FileHash .\Mediary-0.1.0-alpha.1-win-x64.zip -Algorithm SHA256
```

```bash
shasum -a 256 Mediary-0.1.0-alpha.1-win-x64.zip
```

---

## 五、版本号怎么来的、以后怎么升

本版没有新造数字：`app/pubspec.yaml` 一直是 `0.1.0+1`，本包就是在主号后加通道标识 `-alpha.1`。

规则一句话：**对外版本 = pubspec 主号 + 通道标识 + 序号；内测 `-alpha.N`、公测 `-beta.N`、候选 `-rc.N`、正式版无后缀；每出一个可分发包 `N` +1，加功能升 MINOR 并重置为 `.1`，只修 bug 升 PATCH，内测转公测只把 `alpha` 换成 `beta`，`+构建号` 每次出包递增。**

升版只动三处：`app/pubspec.yaml`、`docs/site/index.html` 的 `RELEASE` 常量、`app/lib/src/version.dart`（设置页"关于"读它）。

---

## 六、反馈

- 仓库：<https://github.com/qzimk/Mediary>
- Issue 请带上：版本号（设置 → 关于）、系统版本、显卡型号；
- 崩溃请附 `%LOCALAPPDATA%\CrashDumps` 里最新的 dump 文件名；
- 已知的驱动族崩溃请标注"驱动族"，它会单独归类。
