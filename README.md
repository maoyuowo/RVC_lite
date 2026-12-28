# RVC Realtime 使用与升级完整指南（Lite 版 / Full 版）

欢迎使用 **RVC Realtime** 实时变声套件。本仓库提供最新版本的发布包下载与在线更新服务：

- **最新下载页**：[GitHub Releases](https://github.com/maoyuowo/RVC_lite/releases)
- **本指南内容**：
  - [一、Lite 版与 Full 版有什么区别？（如何选择）](#一lite-版与-full-版有什么区别如何选择)
  - [二、Releases 发布的包体说明与用途速查](#二releases-发布的包体说明与用途速查)
  - [三、首次启动与运行环境要求（必看：界面错乱 / WebView2 / 缺权重）](#三首次启动与运行环境要求必看界面错乱--webview2--缺权重)
  - [四、在线升级教程（Lite & Full 通用）](#四在线升级教程lite--full-通用)
  - [五、手动升级教程（离线包 / 扩展组件 / 备份还原）](#五手动升级教程离线包--扩展组件--备份还原)
  - [六、日志与诊断包获取教程（反馈问题必看）](#六日志与诊断包获取教程反馈问题必看)
  - [七、常见问题 FAQ](#七常见问题-faq)

---

## 一、Lite 版与 Full 版有什么区别？（如何选择）

两个版本共用同一套现代化 Web GUI 界面，但底层引擎和适用场景完全不同：

| 对比维度 | RVC Realtime Lite（轻量原生版） | RVC Realtime Full（完整 Python 版） |
| :--- | :--- | :--- |
| **底层内核** | 纯 C++ 原生引擎（ONNX Runtime + Win32 WebView2） | Python + PyTorch（兼容 `RVC20260723Nvidia` / `RVC20261227Nvidia` 整合包） |
| **Python 环境** | **无需 Python**，零环境依赖，开箱即用 | 需要原版整合包内的 `runtime\python.exe` |
| **显卡兼容性** | **全显卡通用**（内置 DirectML FP16，支持 N 卡 / A 卡 / Intel 核显）；N 卡可按需导入 CUDA 加速包 | 主要面向 **NVIDIA 显卡**（CUDA 11.8 / 12.x + CUDA Graph） |
| **基础包体积** | 约 **395 MB**（压缩包），启动快、内存占用低 | 依赖完整整合包（数 GB）；本仓发布的升级包仅约 **6 MB** |
| **主要功能** | 实时变声、离线文件转换、双机局域网模式、声音盒子、基础模型融合、Match EQ、**VST3 插件** | 实时变声、AI 翻唱、UVR5 人声分离、模型融合、**完整模型训练（1227 训练栈 / 多说话人）**、双机局域网、**OBS 零拷贝插件**、**VST3 插件** |
| **更新渠道** | Release 标签 `vX.Y.Z`（`latest.json`） | Release 标签 `full-vX.Y.Z` / `full-latest`（`latest_full.json`） |
| **适合人群** | 只想快速开麦变声、A 卡/核显/轻薄本用户、追求轻量免折腾 | 已有 N 卡整合包、需要训练自己的音色模型、使用翻唱/分离/OBS 插件的进阶用户 |

### 快速选型决策图

```mermaid
flowchart TD
    A["开始选择版本"] --> B{"是否需要训练模型 / AI 翻唱 / OBS 插件?"}
    B -- "是" --> C["选择 Full 版<br/>(需 NVIDIA 显卡 + 0723/1227 整合包底座)"]
    B -- "否，主要用于实时变声 / 机架 VST3" --> D{"显卡类型?"}
    D -- "AMD / Intel / 核显 / 轻薄本" --> E["选择 Lite 版<br/>(直接使用自带 DirectML FP16)"]
    D -- "NVIDIA 独显" --> F["选择 Lite 版<br/>(追求轻量可按需叠加 CUDA 加速包)<br/>或 Full 版 (已装整合包时)"]
```

---

## 二、Releases 发布的包体说明与用途速查

前往 [Releases 页面](https://github.com/maoyuowo/RVC_lite/releases) 时，可能会看到以下不同文件。**请按需要下载，切勿混装！**

### 1. Lite 版相关文件（标签 `vX.Y.Z`）

| 文件名格式 | 大小参考 | 是否需手动下载 | 用途与使用方式 |
| :--- | :--- | :--- | :--- |
| `RVCRealtimeLite-vX.Y.Z-Base-Win64.zip` | ~395 MB | **首次使用必下** | **Lite 完整基础包**（含主程序、DirectML 引擎、内置 VST3、`hubert_base` 通用编码器与 `astraf0`/`rmvpe`/`fcpe` 基础资产）。解压到英文/无权限限制目录即可双击 `RVCRealtimeLite.exe` 运行。 |
| `RVCRealtimeLite-vX.Y.Z-Patch-Win64.zip` | ~2–7 MB | 老版本升级选下 | **Lite 轻量增量补丁包**。只包含本次变更的文件；使用前须确保本地基础版本不低于说明中的 `min_base_version`（例如从 v1.2.2 升 v1.2.3）。推荐直接用软件内在线更新自动拉取。 |
| `RVCRealtimeLite-CUDA12-Runtime-Win64.zip` | ~1.5 GB | **N 卡按需选下** | **可选 NVIDIA CUDA 12 + cuDNN 9 加速包**。下载后在 Lite「常规设置 → CUDA 加速包 → 导入本地 CUDA.zip」导入一次即可；后续升级主程序无需重复下载。 |
| `RVCRealtimeLite-encoder-*.zip` / `encoders-cn-all.zip` | ~167 MB / ~669 MB | 按模型需求选下 | **可选中文专用编码器包**（`hubert_base_chinese`、`hubert_base_chinese_vox`、`hubert_base_K5`、`hubert_xx_hf`）。仅当你的 `.pth` 模型绑定了对应中文编码器时才需要导入。 |
| `SHA256SUMS.txt` | < 1 KB | 可选校验 | 各个 zip 文件的 SHA-256 校验值，用于人工核对下载是否完整、未被篡改。 |
| `latest.json` | < 1 KB | **无需下载** | 专供 Lite 客户端在线更新程序自动读取的版本元数据文件。 |

### 2. Full 版相关文件（标签 `full-vX.Y.Z` / `full-latest`）

| 文件名格式 | 大小参考 | 是否需手动下载 | 用途与使用方式 |
| :--- | :--- | :--- | :--- |
| `RVC-Full-Upgrade-vX.Y.Z.zip`（或 `RVC_WebGUI_升级包_vX.Y.Z_*.zip`） | ~6 MB | **Full 升级必下** | **Full 覆盖式升级包**（同时兼容 `RVC20260723Nvidia` 与 `RVC20261227Nvidia` 整合包）。内含 Web GUI、推理代码、预编译 `RVC-Realtime.exe` / `RVC-Server.exe`、`升级工具\`、`一键升级.bat` 及 `插件\RVCRealtime.vst3`。**不含整合包底模与 Python runtime**。 |
| `rmvpe.pt` / `assets_f0.json`（标签 `assets-f0`） | ~173 MB | **1227 缺 RMVPE 时选下** | **共享 RMVPE 音高权重**。原版 `RVC20261227Nvidia` 精简后仅自带 `astraf0`；可在 `一键升级.bat` 选 **`[7]`** 自动下载（支持镜像前缀与 SHA-256 校验），无需手动塞进每次升级包。 |
| `SHA256SUMS.txt` | < 1 KB | 可选校验 | Full 升级包的 SHA-256 校验值。 |
| `latest_full.json` | < 1 KB | **无需下载** | 专供 Full 客户端在线更新程序自动读取的版本元数据文件（位于 `full-latest` 标签下，不会干扰 Lite 的 `latest` 通道）。 |

> **提示**：Lite 版的增量/完整包与 Full 版的升级包**不能互相导入**。如果只在软件内点击「在线更新」，程序会自动匹配自己对应的通道，无需手动挑选文件。

---

## 三、首次启动与运行环境要求（必看）

### 1. 界面样式错乱、按钮失效或白屏？（缺少 WebView2 Runtime）

Lite 版与 Full 版的图形界面均基于 **Microsoft Edge WebView2 Runtime** 渲染。部分精简版 Windows 10/11 系统未预装此组件，会导致打开后样式错乱或空白窗口。

- 自 **Lite v1.2.3** 与 **Full v1.2.91** 起，启动器（`RVC-Realtime.exe` / `RVC-Client.exe`）与主程序在创建窗口前都会**自动检测 WebView2 Runtime**。
- 若检测到缺失，会弹出警告框说明原因，点击「是」即可直接打开微软官方下载页：
  - 官方下载直链：[Microsoft Edge WebView2 Runtime Evergreen Bootstrapper](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
- 安装完成后重新启动程序即可恢复正常界面。

### 2. Full 版提示缺少 `assets/rmvpe/rmvpe.pt`？（从 1227 升级必看）

原版 `RVC20261227Nvidia` 默认仅保留 `AstraF0`；当从干净 1227 升级后：
- 若未检测到 `assets\rmvpe\rmvpe.pt` 且存在 `assets\astraf0.pt`，程序启动时会自动回退默认音高算法为 **`astraf0`**（开箱即可变声，不报错）。
- 若主动切到 `rmvpe` 但缺少权重，或缺少 `fcpe`/`pm` 依赖，启动变声前会**立即拦截并给出中文提示**（不再反复刷报错）。

**补齐方式（任选其一）**：
1. **一键补齐（推荐）**：双击升级包里的 `一键升级.bat`，选择 **`[7] 下载 / 补齐音高算法权重与依赖`**（自动从 `assets-f0` 下载并校验 `rmvpe.pt`，并按需通过清华源补齐 `torchfcpe` / `praat-parselmouth`）。
2. **手动复制**：从旧版整合包把 `assets\rmvpe\rmvpe.pt` 复制到 `<RVC根目录>\assets\rmvpe\rmvpe.pt`。
3. **免下载使用**：直接选用自带的 **`astraf0`**（4.1 MB）。

### 3. 解压路径建议

- 尽量解压到 **纯英文路径** 且 **非系统保护目录**（例如 `D:\RVC\RVCRealtimeLite` 或 `E:\RVC20261227Nvidia`），避免放在 `C:\Program Files\` 下导致无法写入配置、日志或临时更新文件。

---

## 四、在线升级教程（Lite & Full 通用）

两个版本均支持后台静默检查更新、SHA-256 完整性校验、路径穿越防护（Zip Slip）以及下载后自动重启完成升级，**全程不会覆盖个人配置与音色模型**。

### 在线升级流程图

```mermaid
flowchart LR
    A["启动软件 (约3秒后静默检查)<br/>或手动点「检查在线更新」"] --> B{"发现新版本?"}
    B -- "否" --> C["提示已是最新版本"]
    B -- "是" --> D{"是否已忽略该版本?"}
    D -- "是 (启动检查)" --> E["静默跳过弹窗"]
    D -- "否" --> F["弹出更新提示框<br/>立即更新 / 稍后提醒 / 忽略此版本"]
    F -- "立即更新" --> G["下载更新包<br/>(优先使用镜像前缀)"]
    G --> H["SHA-256 校验与解压校验"]
    H --> I["自动退出 → 独立助手覆写/升级 → 自动重启"]
```

### 方式 A：启动后自动检测弹窗

打开软件约 3 秒后，如果存在新版本且未被你忽略过，会自动弹出更新提醒窗口：

![启动自动检查更新弹窗指引](docs/images/01-startup-update-modal.png)

- **`1` 忽略此版本**：将当前版本号写入配置（`skipped_update_version`），后续启动不再重复弹出此版本的提醒。**下次发布更高版本时会恢复提醒**，你也可以随时去「常规设置」手动检查更新。
- **`2` 稍后提醒**：仅关闭本次弹窗（按 `Esc` 或点击空白遮罩同样生效），下次启动仍会提醒。
- **`3` 立即更新**：自动跳转「常规设置 → 程序更新」并开始下载、校验与自动重启升级。

### 方式 B：常规设置中手动检查与镜像设置

进入左侧导航 **常规设置**，找到 **「程序更新与扩展组件」** 卡片：

![程序更新与扩展组件面板指引](docs/images/02-update-and-addons-panel.png)

- **`1` 检查在线更新 / 下载并更新**：点击「检查在线更新」拉取最新信息；有新版时会出现「下载并更新至 vX.Y.Z」，点击即可开始下载（期间会显示进度条，也可点击「取消任务」）。
- **`2` 导入本地更新包 (.zip)**（Lite 专属）：无网络或想离线更新时使用，详见下一节。
- **`3` 更新镜像前缀（国内网络推荐）**：留空时直连 GitHub；若直连速度慢或超时，可填写可用的 GitHub 代理前缀（例如 `https://gh-proxy.com`，程序会自动拼接下载链接，失败时仍会回退直连）。
- **`4` 启动时自动检查更新**：取消勾选后，每次启动不再自动联网检查版本。
- **`5` VST3 / 编码器 / CUDA 扩展组件管理**（Lite 专属）：在此一站式安装/更新系统 VST3 插件、导入或卸载编码器与 CUDA 加速包。

> **关于安全校验**：如果下载过程中网络中断或文件损坏，SHA-256 校验会直接拦截并放弃安装，不会破坏当前可运行的程序。Full 版升级日志保存在 `logs\online_updater.log`，Lite 版升级日志保存在 `logs\updater.log`。

---

## 五、手动升级教程（离线包 / 扩展组件）

### 1. RVC Lite 手动升级与扩展组件导入

1. 前往 [Releases 页面](https://github.com/maoyuowo/RVC_lite/releases) 下载：
   - 主程序升级：`RVCRealtimeLite-vX.Y.Z-Patch-Win64.zip`（或完整 `Base-Win64.zip`）
   - 按需可选：`RVCRealtimeLite-CUDA12-Runtime-Win64.zip` / `RVCRealtimeLite-encoder-*.zip`
2. 打开 Lite 版 → 左侧 **常规设置** → **「程序更新与扩展组件」**（见上方示意图 2）：
   - **升级主程序**：点击 **`导入本地更新包 (.zip)`**，选择 Patch 或 Base 包 → 校验通过后自动重启覆写升级（配置、模型缓存、已装编码器与 CUDA 均会保留）。
   - **安装 / 更新 VST3 插件**：点击 **`安装 / 更新 VST3 插件（管理员）`**，在弹出的 UAC 窗口中点「是」即可部署至 `C:\Program Files\Common Files\VST3\RVCRealtimeLite.vst3`。升级时若插件被机架/DAW 占用，新版会暂存待手动更新。
   - **导入编码器**：点击 **`导入本地编码器 (.zip)`**，选择对应的编码器压缩包；非默认编码器可随时点「卸载」释放空间（默认 `hubert_base` 受保护不可卸载）。
   - **导入 CUDA 加速包（仅 N 卡）**：点击 **`导入本地 CUDA.zip`**，完成后即可在「音频设备 / 推理显卡」中切换至 `cuda:0`，并可随时点「卸载释放空间」。

### 2. RVC Full 手动升级（`一键升级.bat`）

Full 版升级包必须先**解压为独立子文件夹**后再运行 `一键升级.bat`，**切勿直接把 zip 内容拖进 RVC 根目录强行覆盖**！

![Full 版手动升级解压方式与菜单示意图](docs/images/04-full-upgrade-guide.png)

**详细操作步骤**：
1. 先完全关闭正在运行的 RVC 主程序（包括托盘右键「退出程序」）和占用 VST3 插件的机架/DAW。
2. 将 `RVC-Full-Upgrade-vX.Y.Z.zip` 解压到 RVC 根目录下的**新子文件夹**内（如上图左侧「正确示范」）。
3. 进入解压后的子文件夹，双击 **`一键升级.bat`**，按菜单提示操作：
   - **`[1]` 安装 / 检查 pip 依赖**：首次跨大版升级或报错缺模块时运行（支持默认源、清华镜像、离线 wheels 目录）。
   - **`[2]` 升级并备份被替换的文件**（**日常推荐**）：校验包内 `升级清单.json` 的 SHA-256，把将被覆盖的旧文件备份到 `<RVC根目录>\升级工具\备份\<时间戳>\`，再执行安全替换。绝不触碰 `web_gui\config.json` 与个人模型。
   - **`[3]` 从备份完全还原**：升级后若遇到异常，选此项可完整回退到升级前状态（自动删除升级新增的文件并恢复旧文件）。
   - **`[4]` 目标目录体检**：确认自动探测到的 RVC 根目录是否正确、磁盘空间与写入权限是否正常。
   - **`[5]` 仅安装客户端**：给局域网双机模式中只运行前端的电脑使用（跳过服务端文件）。
   - **`[6]` 安装 / 更新 VST 插件（可选）**：将包内 `插件\RVCRealtime.vst3` 安装到系统通用 VST3 目录。
   - **`[7]` 下载 / 补齐音高算法权重与依赖（RMVPE / FCPE / PM）**：适合从 `RVC20261227Nvidia` 升级的用户，支持在线下载 `rmvpe.pt`（含镜像前缀与 SHA-256 校验）、本地复制 `rmvpe.pt` 以及通过清华源按需补齐 `torchfcpe` / `praat-parselmouth`。

---

## 六、日志与诊断包获取教程（反馈问题必看）

向作者或群内反馈问题时，**请务必附上诊断包或对应日志文件**，这样能立刻定位根因，无需反复截图猜测。

### 日志定位流程图

```mermaid
flowchart TD
    A["遇到问题需要反馈"] --> B{"还能正常打开主界面吗?"}
    B -- "能" --> C["常规设置 → 维护与诊断<br/>先点「环境自检」，再点「导出诊断包」"]
    C --> D["点「打开所在文件夹」<br/>把生成的 diag_*.zip 发给维护者"]
    B -- "不能 (闪退 / 白屏 / 报错退出)" --> E{"使用的哪个版本?"}
    E -- "Full 版" --> F["1. 双击 debug-start.bat 截图控制台报错<br/>2. 打包 logs\\realtime_gui.log 与 logs\\online_updater.log"]
    E -- "Lite 版" --> G["打开 <程序目录>\\logs\\<br/>(若无则看 %LOCALAPPDATA%\\RVCRealtimeLiteGUI\\logs\\)<br/>打包日志与 updater.log / 崩溃报告"]
```

### 方式 A：界面内一键导出（能进界面时推荐）

进入左侧 **常规设置**，找到 **「维护与诊断」** 卡片：

![维护与诊断面板指引](docs/images/03-diagnostics-and-env-check.png)

1. **`3` 环境自检**：点击后会在下方立即输出 `WebView2 Runtime`、`VC++ 运行库`、`Web GUI 静态资源` 以及 `F0 音高权重` 的检测结果（`[正常]` / `[缺失]` / `[提示]`），一眼看清是不是缺了系统组件或底模。
2. **`1` 导出诊断包**：自动把运行日志、配置、显卡与环境信息、崩溃记录以及自检结论打包为本地 zip 文件。**纯本机生成，不会自动上传任何数据，且不含录音与封面缓存**。
3. **`2` 打开所在文件夹**：直接打开 `logs\diagnostics\` 目录，把最新生成的 `diag_YYYYMMDD_HHMMSS_*.zip` 文件发送给维护者即可。

### 方式 B：进不去界面 / 启动即闪退时手动获取

- **Full 版**：
  1. 在 RVC 根目录下双击 **`debug-start.bat`**（它保留黑色控制台窗口），启动报错会直接停在窗口里，请**完整截图**。
  2. 手动打包以下文件（存在哪个发哪个）：
     - `<RVC根目录>\logs\realtime_gui.log`（主运行日志）
     - `<RVC根目录>\logs\online_updater.log`（在线升级日志）
     - `<RVC根目录>\logs\diagnostics\`（历史诊断包 / 崩溃记录）
- **Lite 版**：
  1. 打开 `<Lite程序目录>\logs\`（如果程序目录无写入权限，则自动落在 `%LOCALAPPDATA%\RVCRealtimeLiteGUI\logs\`）。
  2. 手动打包该目录下的运行日志、`updater.log` 及崩溃报告文件。

---

## 七、常见问题 FAQ

- **Q：在线检查更新很慢或报错连接失败怎么办？**
  - A：在「常规设置 → 更新镜像」中填入可用镜像前缀（如 `https://gh-proxy.com`）后重试；或直接到 [Releases 页面](https://github.com/maoyuowo/RVC_lite/releases) 用浏览器下载对应 zip 进行手动升级。
- **Q：软件启动后弹窗提示缺少 WebView2，或界面排版完全错乱？**
  - A：安装微软官方 [WebView2 Runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703) 后重新启动程序即可。
- **Q：Full 版提示缺少 `assets/rmvpe/rmvpe.pt`？**
  - A：这是原版整合包的 RMVPE 权重文件（约 173 MB），请从原版整合包补回 `assets\rmvpe\rmvpe.pt`；或者先将「音高算法」切换为 **`astraf0`** / **`fcpe`** / **`pm`** 即可立即正常使用。
- **Q：日志里提示 `热键 Ctrl+Alt+R 注册失败：快捷键已被其他程序占用`？**
  - A：通常被 NVIDIA App / GeForce Experience 等浮层软件占用，在「热键」页改换一个不冲突的快捷键即可，不影响变声功能。
- **Q：点「忽略此版本」之后后悔了，还能升级吗？**
  - A：可以。忽略只屏蔽启动自动弹窗，随时去「常规设置 → 检查在线更新」仍可手动升级到最新版本。
- **Q：升级后遇到问题想回退怎么办？**
  - A：Full 版重新双击解压包里的 `一键升级.bat`，选 **`[3] 从备份完全还原`** 即可；Lite 版可在「常规设置 → 导入本地更新包」导回上一版本的 `Base-Win64.zip`。
