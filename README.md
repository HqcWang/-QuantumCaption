# -QuantumCaption
为量子信息邻域英文视频搭建的谷歌插件
# Quantum Caption · 量子双语字幕

**在 YouTube 听英文量子课时，把中文翻译、英文原句和专业术语放在同一屏。** 遇到没跟上的推导，点时间回听，点星号收藏。下课前可把双语笔记连同视频时间链接一起导出。

Chrome Manifest V3 · 英语 → 简体中文 · 431 条术语 · 12 篇 RMP 专题文章 · 无需 API Key

![自制课件演示。播放器上显示中英双语字幕，右侧面板提供回听和收藏](docs/preview.png)

*截图使用自制的模拟课件和字幕，中文由 Chrome 本机翻译与扩展词表共同生成。*

## 快速开始

1. 下载本仓库并解压。在桌面 Chrome 的地址栏输入 `chrome://extensions`。
2. 开启右上角的**开发者模式**，点击**加载已解压的扩展程序**，选择直接包含 [manifest.json](manifest.json) 的文件夹。加载后请保留该文件夹。
3. 打开 [MIT 8.04 第一讲 · Introduction to Superposition](https://www.youtube.com/watch?v=lZ3bPUKo5zc) 或其他英文 YouTube 视频。点击工具栏拼图里的 **Quantum Caption**。可将它固定到工具栏。
4. 选择下表中的来源，点击**开始翻译**。首次使用时，Chrome 需要联网下载对应语言包。在页面上等候进度提示，之后可以随时停止。

也可以先在 Chrome 打开解压目录中的 [guide.html](guide.html)，用六个例句或自己的原句试译。仅在 GitHub 网页中浏览 HTML 源码不会运行扩展。

| 你在看的视频 | 选择 | 准备工作 |
| --- | --- | --- |
| 课程有人工或自动生成的英文字幕 | **英文 CC** | 在 YouTube 齿轮菜单选择英语，关闭 YouTube 自带的自动翻译 |
| 报告没有 CC，或 CC 不可用 | **音轨听译**（实验） | 先播放英语音轨并打开声音，浏览器须支持本机英语语音识别 |
| 有与视频配套的英文字幕文件 | **字幕文件** | 选取 UTF-8 编码的 SRT 或 WebVTT，单个文件不超过 5 MB |

建议使用最新版**桌面 Google Chrome**。扩展最低版本设为 139，实际功能取决于设备、浏览器策略、语言包和视频播放权限。无需安装 Node.js、Python 或其他翻译服务。[Chrome 加载本地扩展说明](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked)

## 学术报告怎么用

- **让开板书。** 拖动深蓝色标题栏，点减号收起浮窗。字幕可在视频上方和下方切换，字号可调，英文与术语行可分别隐藏。
- **回听一个推导。** 点字幕旁的时间，从该句前约一秒开始播放。音轨识别的时间是估计值，直播是否可回退取决于播放器。
- **保存难句。** 点 ☆ 后在“收藏”页导出选中的句子。在“字幕”页点“导出笔记”保存全部已记录内容。Markdown 文件包含中英对照、术语表及回到视频时间点的链接。
- **自己定译法。** 在“术语库”搜索中英文、按 RMP 文章筛选或点击论文年份。展开“添加或覆盖术语”，输入词条并保存。移除自定义项会恢复内置译法。文章筛选只改变浏览列表，翻译始终使用完整词表。

**请在切换视频、刷新或关闭面板前导出笔记。** 字幕和收藏只在当前视频的内存中保留。停止翻译或收起面板会保留记录。导出的内容从点击开始后算起，音轨模式仅收录识别器已确认的句子。

## 术语从哪里来

[基础词表](src/terms.js) 有 250 条。[RMP 专题词表](docs/RMP.md) 参考 2022–2026 年 *Reviews of Modern Physics* 的 12 篇综述及 Colloquium，去重后新增 181 条。每篇文章都列有英文题名、DOI 和相应词条。中文译名由项目整理，未经期刊审定。

| 英文 | 本项目常用译法 | 使用场景 |
| --- | --- | --- |
| partial trace | 偏迹 | 对子系统求偏迹，得到约化态 |
| trace distance | 迹距离 | 比较量子态 |
| joint measurability | 联合可测性 | 测量不相容性 |
| quantum error mitigation | 量子误差缓解 | 含噪量子计算 |
| dual-unitary circuit | 对偶酉电路 | 量子多体动力学 |

例如，`Take the partial trace over the second qubit.` 在本机测试中显示为“对第二个量子比特求偏迹。”

扩展优先匹配较长的短语，处理部分复数、变音符号与连字符。开启术语优先后，程序在整句翻译前临时标记术语，再按标记还原中文。如果标记缺失或重复，会用原句重新翻译。QFT 可能指量子傅里叶变换，也可能指量子场论，因此只做提示，不默认展开。若确定课程语境，可自定义覆盖。

## 兼容性和隐私

- 本扩展使用 [Chrome Translator API](https://developer.chrome.com/docs/ai/translator-api) 进行本机翻译。听译通过 [SpeechRecognition.start(audioTrack)](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition/start) 读取当前视频音轨，并要求 [processLocally](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition/processLocally) 为真。无本机支持时会提示失败。代码没有麦克风或云端识别的回退分支。
- 仅申请 [activeTab](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab)、`scripting` 和 [storage](https://developer.chrome.com/docs/extensions/reference/api/storage) 权限。点击扩展图标后才会向当前 YouTube 视频页注入脚本。扩展不内置统计或远程代码，本机保存显示偏好和自定义术语。网络视频、浏览器语言包下载和自行打开的文章链接仍需联网。
- 术语保护无法纠正所有语音误听、句子截断和数学符号。英文字幕滚动更新时可能有重复片段。请结合原文、公式和论文核对重要结论。

### 常见问题

**英文 CC 没有结果。** 检查播放器是否实际显示英语。YouTube 的页面结构、区域及字幕可用性都会影响读取。如果播放器提示无法显示字幕，切换到音轨听译或选取本地字幕文件。

**听译不可用。** 确认英语音轨在播放且未静音。部分视频会限制音轨捕获。另可在 `chrome://settings/accessibility` 开启 Chrome 自带的实时字幕和实时翻译，选择英语和简体中文。这个独立的备用功能会把字幕文字发送给 Google，详见 [Google 官方说明](https://support.google.com/chrome/answer/10538231?hl=zh-Hans)。

**更新代码后没有变化。** 在扩展管理页点重新加载，刷新已打开的视频，再次点击工具栏图标。

## 验证范围

在 Windows 桌面 Chrome 159 的独立测试环境中，将播放器脚本注入 MIT 公开课播放页。约 20 秒的音轨测试观察到中文持续更新并生成两条已确认记录。测试时两节公开课的播放器都提示 CC 不可用。英文 CC 的渲染、时间回听、全屏、收藏、术语覆盖和字幕文件同步使用模拟播放器验证。测试未覆盖从扩展管理页到工具栏点击的完整安装流程，也未评估长时间听译的准确率。

开发者可使用 Node.js 20 或更高版本运行下列回归测试，无需安装依赖。

```sh
node --test tests/core.test.cjs
```

[核心匹配与翻译逻辑](src/core.js) · [播放器与面板](src/app.js) · [专题词条与文献数据](src/rmp.js) · [测试用例](tests/core.test.cjs)

## 制作署名

**AI GPT-6.3Astra 制作**

“AI GPT-6.3Astra”为项目作者指定的署名。项目使用 OpenAI Codex 辅助开发，该署名不作为具体模型版本的认证。运行时使用 Chrome 的本地模型，无需调用 GPT 服务。
