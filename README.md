<p align="center">
  <img src="assets/promptlens-banner.png" alt="PromptLens — Turn Images Into Prompts" width="100%">
</p>

<p align="center">
  <a href="https://github.com/binghe1980/PromptLens/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/binghe1980/PromptLens?display_name=tag&amp;style=plastic&amp;color=007ec6"></a>
  <a href="#安装与升级"><img alt="Platform: Chrome | Edge" src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge-007ec6?style=plastic"></a>
  <a href="https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip"><img alt="ZIP Size: 417 KiB" src="https://img.shields.io/badge/ZIP%20Size-417%20KiB-4c1?style=plastic"></a>
  <a href="#配置识图和生图"><img alt="Mode: API | CLI" src="https://img.shields.io/badge/Mode-API%20%7C%20CLI-007ec6?style=plastic"></a>
  <a href="LICENSE"><img alt="License: Proprietary" src="https://img.shields.io/badge/License-Proprietary-4c1?style=plastic"></a>
</p>

**看图提取提示词，改完就在原网页生图。** 适用于桌面版 Chrome 和 Edge。

[下载 1.5.0 正式版](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip) · [从旧版升级](#安装与升级) · [选 API 还是 CLI](#配置识图和生图) · [常见问题](#常见问题) · [English](#english)

**1.5.0 新增悬停识图**　鼠标停在网页大图上，点右上角带橙色圆点的 PromptLens 图标，就能在原页提取提示词。移开鼠标，图标随即隐藏。[查看识图过程和结果](#从第一张图开始)

![新版创作页中橙色背景人像的两次生成结果，左为 V1，右为修改后的 V2](assets/studio.png)

这组人像展示了一次真实的修改。第一张图生成后，用户想让人物脸部在画面里小一点，保留原图的质感。用「调整这张」得到 V2 后，点左上角选 V1，对照两张图里的脸部大小、肩线和留白。喜欢上一版，点下方缩略图就能回到那一版。

> 图中的两张作品和修改要求来自同一次创作流程。截图在独立的新版浏览器环境中用已有作品和文字重新打开，未重新生图。示例用的是两张生成结果，未公开最初的参考照片。设置截图使用空白配置。

## 这次更新能帮你做什么

| 想做的事 | 从哪里开始 | 会发送什么 |
| --- | --- | --- |
| 只想拿到一段提示词 | 悬停点图标，或右键选择 PromptLens，识图后点「复制」 | 识图服务收到图片，复制不调用模型 |
| 想马上看看提示词的效果 | 在浮窗改词，点橙色「生图」 | 普通生图只发送当前文字及生成要求 |
| 画面大致满意，只想改一处 | 「调整这张」→ 写下要改和要保留的部分 →「生成新版」 | 当前生成图和修改要求发给生图服务 |
| 想找出哪里不像 | 选两张不同的图，点「分析差异」并确认 | 两张图发给识图服务，采纳建议不会自动生图 |
| 喜欢画风，想换个主体 | 创作页 →「提取风格」→ 写新主体 | 提取时发送原图，生图时可选仅文字或附图 |
| 想从零开始 | 插件图标 →「自由创作」，也可从设置打开创作页 | 打开页面不会生成图片，点击生成才提交 |

## 安装与升级

从下表选**一个**压缩包。GitHub 自动附带的 Source code 压缩包只有公开说明和配图，不能加载为插件。

| 你的情况 | 下载与操作 |
| --- | --- |
| 第一次安装，或想用全新配置 | [标准包 · PromptLens-v1.5.0.zip](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip)，解压后加载里面的 **PromptLens** 子文件夹 |
| 正在用 1.0.x / 1.1.x 公开版，或上次使用了 upgrade-1.x 包 | [原位升级包 · upgrade-1.x.zip](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0-upgrade-1.x.zip)，按下方步骤替换，保留原目录 |
| 正在用 1.4.0 标准包或固定 ID 的 Dev 版 | 用标准包原位替换。请先另存重要作品，避免开启另一份插件 |

**新安装**　解压到长期保留的位置。在 Chrome 打开 `chrome://extensions` 或在 Edge 打开 `edge://extensions`，启用开发者模式，点击「加载已解压的扩展程序」或「加载解压缩的扩展」。选择直接包含 `manifest.json` 的 **PromptLens** 文件夹。固定到工具栏，刷新已打开的网页。

**原位升级**　先另存重要作品、备份原文件夹并记下扩展 ID。保持浏览器打开、开发者模式开启，关掉设置和创作页，把新包中 **PromptLens 子文件夹里的内容**替换到原加载文件夹，保持 `manifest.json` 的完整路径不变。在扩展管理页点「重新加载」，核对版本 1.5.0 与原 ID，再刷新网页。本版与 1.4.0 使用相同的浏览器权限。

- **请勿先卸载。** 配置和作品保存在浏览器中，备份插件文件夹并不能备份作品。路径或 ID 改变可能看到空白历史。此时先停用新副本，核对原浏览器配置和原扩展，勿清空存储。
- 两种包功能一致。标准包使用固定 ID，旧版升级包沿用原目录对应的 ID。已安装 1.4.0 连接组件且检测正常的用户可以继续使用。仍在用更早版本组件的用户请运行新版安装程序。
- 只用 API 到这里就装好了。Windows、Intel Mac 和 Linux 用户无需运行 `.command`。附带的可选本机组件仅适用于 Apple 芯片 Mac。

## 配置识图和生图

在普通网页点击插件图标，点浮窗右上角「设置」。**只做识图就只配置识图**。想要生图，再单独选择生图方式并保存。两边可以用不同服务，例如识图用 API，生图用 Codex。切换方式会保留另一边的配置，失败时不会替你切换或重试。

<details>
<summary>查看新版设置页，包含两个独立开关、自动生图和存储管理</summary>

<img src="assets/settings.png" width="640" alt="设置页示例，两个密钥框均为空">

</details>

### 有自己的 API

1. 在「识图方式」选「外部 API」。填入服务商提供的 Base URL、API Key 和视觉模型 ID，点「测试并保存识图 API」。测试会发送带随机图形和数字的小图，通过才保存。
2. 在「生图方式」选「外部 API」。填写生图地址、密钥和模型 ID，点「保存生图设置」。**保存不会生成图片。**「测试生图」确认后才会提交，可能产生费用。
3. 两个服务地址完全一致时，可点「从已保存的识图配置复制同一服务的密钥」。请确认该密钥也有生图权限。更换地址时密钥框会清空，避免把旧密钥发错地方。

| 用途 | 服务需要支持 |
| --- | --- |
| 识图、提取风格 | OpenAI 兼容的 `/chat/completions` 和 `image_url` 图片输入。分析差异还要能同时读两张图 |
| 仅提示词生图 | `/images/generations`，同步返回 `data[0].b64_json` 或可下载的 HTTPS 图片地址 |
| 参考原图、调整这张 | `/images/edits` 和图片编辑权限。只返回异步任务编号的服务暂不适用 |

Base URL 填到服务根路径，例如 `https://api.openai.com/v1`。不要再拼接上表的请求路径，也不要把密钥写进地址。远程服务须使用 HTTPS，本机回环服务可使用 HTTP。接口应直接响应，带密钥的请求不跟随重定向。

<details>
<summary>一个识图配置示例 · Kie AI</summary>

曾用 [Kie AI](https://kie.ai?ref=c901b57c3461c56c8bb112b98a9c81c4) 的 `https://api.kie.ai/gpt-5-2/v1` 搭配 `gpt-5-2` 做识图。请填自己的密钥，以账号当前可用模型和测试结果为准。这个例子仅用于说明识图配置，生图请另行确认协议和权限。链接含推荐参数，可能用于推广统计。价格和隐私条款以服务商为准。

</details>

### 已有 Codex 或 Antigravity CLI

1. 在 Apple 芯片 Mac 上先安装并登录要用的 CLI，二选一即可。PromptLens 不会帮你安装 CLI，也不用把它的登录凭据填进插件。
2. 在设置里选「本机 CLI」，选择 Codex 或 Antigravity（agy）。首次安装组件时，标准包用户双击压缩包解压后的「安装连接组件.command」。**旧版原位升级包**用户先点「复制插件 ID」，安装时粘贴。
3. 切回设置自动检测，或点「重新检测」。检测只检查工具与登录状态，不会花生图额度。再分别保存识图、生图选择。Codex 默认快速识图，遇到密集文字可勾选「精细识图」。
4. 组件按需运行，在当前系统用户的 Chrome 和 Edge 中注册。组件只有临时签名，未经 Apple 公证。如果系统阻止运行，请保留安全设置，改用 API。双击「卸载连接组件.command」可移除当前用户的共享连接，不会删除 CLI 或图片。

本机 CLI 仍可能联网并将图片、文字发送到云端，使用对应账号的模型、额度和工具权限。实际可用模型、耗时和结果取决于服务。安装检测通过不能保证具有生图或编辑权限。

## 从第一张图开始

### 1. 在网页上选图

把鼠标停在一张大图上，点右上角的 **PromptLens 小图标**。遇到网站自带的「保存」按钮，图标会尽量让开。移开鼠标、滚动页面或按 Esc 即可隐藏。单纯悬停不会上传图片，也不消耗模型额度。

也可以右键图片选择 **PromptLens**。有些推荐卡片上方盖着详情页链接，右键菜单里可能只有「复制链接」。这时先把鼠标停在图上，等小图标出现再点它。插件只会尝试识别指针下能明确匹配的图片。

### 2. 等待识图完成

点击后，网页上会显示「分析图像」、当前步骤和已用时间。请保留这个标签页，等待识图服务返回结果。

<p align="center"><a href="assets/analyzing.png"><img src="assets/analyzing.png" width="100%" alt="网页上的 PromptLens 分析图像浮窗，正在理解画面，已用 1 秒"></a></p>

### 3. 编辑、复制或继续生图

识图完成后，可以在浮窗里直接改词。底部「中 / EN / J」切换中文、英文和 JSON，点「复制」取走当前内容。负面提示词可以展开查看、单独复制。点右上角「历史」，可以从右侧缩略图重新打开之前的结果。

<p align="center"><a href="assets/prompt-history.png"><img src="assets/prompt-history.png" width="760" alt="识图完成后的浅蓝礼裙人像提示词，右侧展开历史，底部可复制或选择 768px 生图"></a></p>

想试试改好的提示词，点橙色按钮右侧的尺寸即可设置比例和分辨率。默认跟随原图比例，手动分辨率会记住。调整参数不提交请求，也不会改动要复制的正文。点左侧「生图」才会开始手动生成。

生成后，可在原网页拖动滑杆比较原图与新图。「再生成」按当前提示词重新画一张。「调整这张」适合想保留当前构图、只修改局部细节的情况。更多版本和风格功能在「创作页 ↗」。

自动生图默认关闭。打开后，每次**新的识图成功**会把提示词发给所选生图服务，使用默认尺寸并消耗额度。查看历史、打开创作页或「我的创作」都不会触发这个流程。

## 让下一张更接近目标

![创作页拖动滑杆对照同一作品的 V1 和 V2](assets/wipe.png)

- **对照修改。** 点底部缩略图选中要调整的版本，左上角选原图或另一版。用并排、滑杆、放大或全屏检查细节。「调整这张」可写成“保持发型、背景和光线，把取景放宽一点，露出更多肩部”。生成成功后保留旧版。
- **分析差异。** 左图是目标，右图是当前结果。确认后分析两张图，勾选有用的建议并采纳，再检查文字、手动生成。按钮灰色时看旁边的提示，通常是只有缩略图、两边选中同一版或正在生成。可添加原图，或直接选两个有原件的版本。
- **保留画风，换个主体。** 在创作页添加原图 → 提取风格 → 提取原图风格。检查描述，勾选「锁定风格描述」，写入新主体。搭配「仅提示词」可以减少旧主体的影响。锁定保护的是风格文字，生成结果仍会变化。常用的描述可以存入风格库。
- **没有参考图。** 选「自由创作」，直接写要求。尚未出图的内容可从「草稿」找回。空白页面不会新增作品。

## 尺寸、保存与空间

<p align="center"><img src="assets/export.png" width="36%" alt="将 1024 × 1536 的版本导出为 533 × 800 WebP">　<img src="assets/projects.png" width="51%" alt="我的创作显示版本数量和估算占用"></p>

**想让文件小一点？** 已有满意的图时，点「另存为」选择 WebP 和长边 800，不用再花额度生图。上面的 1024 × 1536 示例会导出为 533 × 800。也可保留原文件或选 PNG、JPEG、自定义长边。等比例缩小，不放大，JPEG 透明区域填白。首次另存可能需要允许下载权限，然后选择文件名和位置。

**想控制生成尺寸？** 自动交给服务决定。轻量、1K、2K、4K 对应目标长边约 768、1024、2048、3840 像素。使用 `gpt-image-2` 且指定有效比例时，插件会按支持范围计算请求尺寸。CLI 和其他模型主要靠文字表达目标。以出图后显示的实际宽高为准，小尺寸不保证更快或更便宜。

| 数据 | 在哪里管理 | 删除的影响 |
| --- | --- | --- |
| 识图历史 | 浮窗 → 历史 | 最近 20 条普通记录，收藏单列。普通清空保留收藏，删除历史不会删除已生成作品 |
| 作品和草稿 | 创作页 → 我的创作 | 成功出图才收录。可删当前版本、单组、多选或一键清理当前列表。先看确认框，收藏、任务待确认或其他页面占用的项目受保护 |
| CLI 留存的图片 | 删除时点「核对 CLI 原图」，或设置 → 存储空间管理 → 扫描残留图片 | 默认不勾选。核实后选择并确认，只把所选原图移入 Mac 废纸篓，不清空废纸篓 |

**请先另存重要图片。** 删除最后一版会移除整组和关联的本地副本、预览及版本信息。新作品关联且未被其他作品使用的非收藏识图记录会一起清除。插件内删除无法撤销。已另存的文件、风格库、CLI 会话和云端记录不会随之移除。

插件可保留本地来源凭据供日后核对，不含提示词和图片。主动勾选「同时追溯旧版 Codex 图片」才会检查历史会话和文件。无可靠凭据的旧 agy 图片、被改动或归属不明的文件会保留。扫描只了解当前浏览器配置的作品，使用多个浏览器时请逐张核对。占用量为估算值。

## 常见问题

- **看不到悬停图标。** 先重新加载扩展并刷新网页。小头像、画布、受保护图片或多张图片重叠的卡片可能没有入口。可以在普通网页点工具栏的 PromptLens，选择本地图片或按 ⌘V / Ctrl+V 粘贴有权使用的截图，再点「开始识图」。本地单张上限 20 MB。
- **识图成功，生图报错。** 先检查生图方式是否单独保存，模型是否有 Images 权限。普通生图成功而改图失败，优先检查编辑接口和图片权限。
- **等了很久或提示额度不足。** 请保留发起任务的网页或创作页。可收起预览，稍后查看。停止等待、断网或超时后服务端仍可能扣费，先核对服务记录。额度恢复后再试，或自行切换服务。
- **升级后按钮没变化。** 在扩展管理中确认加载的是 1.5.0，重新加载扩展并刷新原网页。确认只启用了一个版本。
- **找不到原图。** 历史通常只有压缩预览。需要原件的比较或参考操作，请在创作页重新添加图片。

## 隐私和权限

- API Key 存在当前浏览器配置的扩展本地存储中，仅供受信任的扩展环境使用。它不是独立加密的密码库。不要共享浏览器配置、完整日志或包含密钥的截图。
- 识图前重新编码图片，不在识图请求中附带网页或图片来源地址。参考生图和改图可能发送原始文件，敏感图片请先自行移除元数据。不要在不可信网页输入、上传或粘贴敏感内容，可在独立创作页工作。
- 网站访问和脚本权限用于浮窗、读取所选图片及访问自定义接口。剪贴板用于主动粘贴，后台文档用于接收原页生图文件，下载权限在另存时申请，本机通信连接可选助手。没有作者自建中转或广告统计 SDK。了解 [Chrome 扩展本地存储](https://developer.chrome.com/docs/extensions/reference/api/storage) 和[本机通信](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging)。
- 只使用你信任的服务并确认有权处理和分享图片。PromptLens 不提供模型额度。API、CLI 的费用、留存与隐私规则由相应服务决定。

---

## English

**PromptLens for desktop Chrome and Edge** turns a webpage image, local file or pasted screenshot into editable Chinese, English and JSON prompts. Generate on the same page or open the studio to compare versions, reuse a style and export the result. The interface is in Chinese.

### Install or update

- **New installation** — [Download the standard 1.5.0 ZIP](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip). Extract it to a permanent location. Enable Developer mode in `chrome://extensions` or `edge://extensions`, choose Load unpacked and select the inner **PromptLens** directory containing `manifest.json`. Refresh open tabs.
- **Upgrading from public 1.0.x, 1.1.x or any upgrade-1.x package** — [Use the in-place upgrade ZIP](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0-upgrade-1.x.zip). Back up important images separately. Keep the browser open with Developer mode enabled. Close the studio and settings, replace the contents of the existing extension directory without changing its path, then reload the extension. Check that its ID is unchanged. Do not uninstall first. Users of the 1.4.0 standard ZIP or a fixed-ID Dev build should follow the same steps with the standard ZIP.
- Only the optional CLI bridge requires an Apple Silicon Mac. API users can skip both command files. Keep a working 1.4.0 bridge. Update older bridges using the included installer. GitHub’s source archives contain documentation and screenshots only.

### Choose services independently

Open Settings (设置). You can use a vision API and a CLI image generator together or configure only the task you need. No automatic provider switching.

| Task | Required API support |
| --- | --- |
| Vision and style extraction | Chat Completions with `image_url` input. Comparison requires two images |
| Text to image | Synchronous `/images/generations` with Base64 or an HTTPS image URL |
| Reference and revision | `/images/edits` with image permissions |

Enter the base URL, your key and model ID. Remote endpoints require HTTPS and must respond directly. Vision settings are saved after a randomized image test. Saving generation settings does not generate an image. Testing generation submits a billable request after confirmation. The [Kie AI](https://kie.ai?ref=c901b57c3461c56c8bb112b98a9c81c4) link in this guide includes a referral parameter. Verify compatibility and pricing with your provider.

For CLI use, sign in to Codex or Antigravity (agy) first. Run `安装连接组件.command` once. With the legacy upgrade ZIP, copy the extension ID from Settings and paste it when prompted. Return to Settings, check connectivity and save each selection. The helper has an ad hoc signature and is not notarized by Apple. If blocked, keep system protections enabled and use the API option. CLI tools can still transmit data to cloud services and consume account quota.

### Hover to extract a prompt

Hover over a large image and click the **PromptLens icon with the orange dot** near the upper-right corner. It disappears when you move away, scroll or press Esc. Hovering alone never sends an image to a model or uses your quota. The icon also works on some linked cards where the browser shows only link actions.

The first screenshot shows analysis in progress. The second shows the editable prompt and the open history panel. Open either image to see the full screenshot.

<p align="center"><a href="assets/analyzing.png"><img src="assets/analyzing.png" width="52%" alt="Analysis in progress with elapsed time"></a> <a href="assets/prompt-history.png"><img src="assets/prompt-history.png" width="33%" alt="Editable prompt, negative prompt, history and generation size"></a></p>

### Create, compare and keep the results

1. You can also right-click an image and choose PromptLens. If the icon is missing on a canvas, small image or layered card, open the toolbar panel to select a local file or paste a screenshot you have permission to use. Edit the prompt, switch languages or copy negative prompts separately.
2. Click the right side of the orange button to choose ratio and target size. Click the left side to generate. Automatic generation is off by default and only applies to new successful analyses. Opening history or the studio never starts a generation.
3. Use **调整这张** to submit the selected image with a change request. Each success keeps a new version. Compare side by side or drag the slider. **分析差异** sends both images to your vision service. Review the suggested edits before manually generating again.
4. In style mode, extract the style from a reference, lock its description and change the subject. The lock protects the text and cannot guarantee identical results. Save styles for later or start from a blank prompt.
5. **另存为** exports the original, PNG, JPEG or WebP. Choose a destination and optionally shrink the long edge without upscaling. Requested generation sizes are targets. Check actual dimensions on the result.

### Privacy and storage

The studio comparison shows two existing outputs from one revision workflow, reopened in a clean profile. No new images were generated for this guide. The original reference photograph and credentials are excluded.

Credentials stay in local extension storage, separate from the webpage. They are sent to your configured API for authentication. Protect the browser profile as local storage is not a password vault. Vision requests use re-encoded pixels without source URLs. Image edits may include original file metadata. Use trusted sites and services. Interrupted requests may still incur charges. Check the provider before retrying.

**我的创作** lists successful creations and separates drafts. Back up images before deleting records or uninstalling. Deleting a group removes local originals, previews and eligible linked history. CLI cleanup is separately opt-in and requires verification and confirmation. Only selected verified files are moved to macOS Trash. Check other browser profiles first. Exported files and cloud history stay separate.

## 授权 · License

PromptLens 采用[专有使用许可](LICENSE)，允许个人及内部工作流使用未修改的正式版本。未经授权不得转售、再分发、修改或衍生开发。随附第三方组件按各自许可使用，见包内 THIRD-PARTY-NOTICES.txt。

PromptLens is proprietary. Personal and internal use of unmodified official releases is permitted under the [license](LICENSE). Third-party notices are included with each ZIP.
