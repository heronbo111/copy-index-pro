# 文案检索 Pro（CopyIndex Pro）

![文案检索 Pro](./docs/assets/banner.png)

<p align="center">
  <a href="https://github.com/heronbo111/copy-index-pro/releases/latest"><img src="https://img.shields.io/badge/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-v1.0.8-2563eb?style=flat-square" alt="版本 v1.0.8"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%2F11%20%7C%20macOS-111827?style=flat-square" alt="平台">
  <img src="https://img.shields.io/badge/%E6%9E%B6%E6%9E%84-x64%20%7C%20arm64-4f46e5?style=flat-square" alt="架构">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" alt="License MIT"></a>
  <a href="https://github.com/heronbo111/copy-index-pro#%E9%9A%90%E7%A7%81%E8%AF%B4%E6%98%8E"><img src="https://img.shields.io/badge/%E6%9C%AC%E5%9C%B0%E8%BF%90%E8%A1%8C-%E9%9A%90%E7%A7%81%E4%B8%8D%E4%B8%8A%E4%BC%A0-0891b2?style=flat-square" alt="本地运行 隐私不上传"></a>
</p>

**文案检索 Pro** 是一款跑在本地的视频文案工具箱：把电脑里的课程录屏、口播素材、访谈视频丢进文件夹，自动转成逐字稿、标好每一个字的时间点。之后想找哪句话，搜一下就能秒级定位到几分几秒，一键复制单句，或者只把那一句话裁成独立视频片段。

视频和文案都在你自己电脑上处理，**不上传到任何云端**。

## 立即下载

👉 **[前往最新版本下载页（Releases Latest）](https://github.com/heronbo111/copy-index-pro/releases/latest)**

不知道自己电脑该下哪个包？看下面这张表就够了：

| 你的电脑 | 下载哪个文件 | 说明 |
| --- | --- | --- |
| Windows 10 / 11（64 位） | `CopyIndexPro-1.0.8-x64-setup.exe` | 双击安装即可，桌面自动创建圆角图标快捷方式 |
| Mac（M1 / M2 / M3 / M4 等 Apple 芯片） | `CopyIndexPro-1.0.8-arm64.dmg` | 打开后把 App 拖进「应用程序」文件夹 |
| Mac（老款 Intel 芯片） | `CopyIndexPro-1.0.8-x64.dmg` | 打开后把 App 拖进「应用程序」文件夹 |
| Mac 在线更新专用包 | `CopyIndexPro-1.0.8-arm64.zip` / `x64.zip` | 软件内自动更新时使用，手动安装下载上面的 `.dmg` 即可 |

> 查看芯片类型：Mac 左上角苹果菜单 →「关于本机」，看到「芯片 Apple M…」就是选 `arm64`，看到「处理器 Intel」就选 `x64`。

## 核心亮点

- 🎙️ **本地语音转写**：内置 SenseVoice 与 R2T2 引擎，中文口播、课程讲解转写准确快速，全部在本机完成。
- ⏱️ **逐字时间戳对齐**：不仅知道一句话在几分几秒，还能精确到每个字。配有 NVIDIA 显卡时自动走显卡加速，大幅提高校准速度。
- 🔍 **全文秒级检索**：几千条素材里搜一个词，立刻列出所有命中句子并黄色高亮，支持按目录、分类、时长、发布日期筛选。
- ✂️ **单句精准裁切与复制**：详情页每一句话旁边都有「复制」和「裁切」，「裁出这一句」完成后会直接弹出资源管理器并选中生成的视频文件。
- 🖼️ **原比例封面，舒朗排版**：素材封面严格按原视频宽高比完整展示，不裁切、不拉伸、不挤压，素材再多也不密集。
- 🗑️ **单条删除与批量删除**：素材卡片悬停就能删、多选一键批量删；转写队列和详情页也能直接删。默认只删软件里的记录、保留电脑上的原视频，也可选连原视频文件一起删掉。
- 🌗 **顺手好用的细节**：浅色 / 深色主题平滑切换、右上角统一风格提示卡片、归类目录完整保留、在线更新提醒。

## 界面预览

### 素材库首页（按原素材比例完整展示封面）

![素材库首页](./docs/screenshots/home-light.png)

### 全文检索与句中 / 句首精准高亮

![全文检索](./docs/screenshots/search-light.png)

### 深色模式详情页（逐字时间轴、单句复制与裁切）

![详情页深色模式](./docs/screenshots/detail-dark.png)

## 快速上手

1. **添加素材文件夹**：点击首页左侧「添加文件夹」或「导入音视频」，选择存放视频的目录。
2. **等待自动识别**：软件会自动读取视频首帧封面并进行语音转写、逐字时间戳对齐；已经识别过的素材下次打开直接加载，不会重复校准或重新生成封面。
3. **搜索想要的句子**：在顶部搜索框输入记得的那句话或关键词，回车即可看到所有命中的原句与时间点。
4. **取用文案或片段**：点进素材详情页，可一键复制单句文案、复制全部文案；点「裁出这一句」即可剪出对应片段并在资源管理器中直接看到结果。

## 安装与首次打开提示

- **Windows**：运行 `setup.exe` 按提示安装。若出现 Windows SmartScreen 蓝色提示，点击「更多信息」→「仍要运行」即可。
- **macOS（首次打开）**：安装包未做 Apple 付费开发者签名，首次打开如果被拦截，可在「应用程序」里**右键点击 App → 打开**，或在「系统设置 → 隐私与安全性」里点「仍要打开」。
- **显卡加速组件（可选）**：首次在带 NVIDIA 显卡的电脑上启用加速时，软件会自动下载所需的显卡加速组件并显示下载进度，下载一次后长期使用。没有独立显卡会自动使用 CPU 运行，基础转写和检索功能完全不受影响。
- **显卡对齐运行库（独立组件包）**：独立对齐运行库压缩包 `aligner-runtime-win.zip` 保留在 [v1.0.0 Release](https://github.com/heronbo111/copy-index-pro/releases/tag/v1.0.0) 中，需要手动部署对齐运行环境的用户可前往下载。

## 在线更新说明

软件内点击右上角 `…` →「检查更新」，即可自动下载并安装新版本。

> **从 v1.0.6 升级到 v1.0.7 的小提示**：因为在线更新脚本是由旧版本（v1.0.6）负责启动的，这一次升级的最后一步仍会弹出一次命令行黑窗，属于预期现象，稍等片刻软件会自动重新打开。升到 v1.0.7 后，以后升级到更新版本时就不会再弹黑窗了。
> 如果不想看到这一次窗口，也可以直接下载 `CopyIndexPro-1.0.8-x64-setup.exe` 双击覆盖安装，素材库数据会完整保留。

## 文件完整性校验（SHA-256）

每个正式版本的下载页都附带 `SHA256SUMS.txt`，可用于核对安装包下载是否完整：

- **Windows**：在文件所在目录打开终端运行 `certutil -hashfile CopyIndexPro-1.0.8-x64-setup.exe SHA256`，对比输出的哈希值。
- **macOS**：在终端进入下载目录运行 `shasum -a 256 CopyIndexPro-1.0.8-arm64.dmg`，对比输出的哈希值。

## 更新日志

完整历史版本更新条目请查看 [CHANGELOG.md](./CHANGELOG.md)。

## 隐私说明

所有视频文件、逐字稿和索引数据库均保存在你的本地电脑上，语音识别与时间戳对齐在本地推理完成，不会把素材内容上传到外部服务器。

## 仓库说明与许可

本仓库用于发布文案检索 Pro 官方桌面安装包、版本更新日志与产品文档。

本仓库文档与说明文件基于 [MIT License](./LICENSE) 提供。
