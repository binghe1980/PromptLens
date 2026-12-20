<p align="center"><a href="./README.md">简体中文</a>　·　<strong><a href="./README.en.md">English</a></strong></p>

<p align="center">
  <img src="assets/promptlens-banner.png" alt="PromptLens — Turn Images Into Prompts" width="100%">
</p>

<p align="center">
  <a href="https://github.com/binghe1980/PromptLens/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/binghe1980/PromptLens?display_name=tag&amp;style=plastic&amp;color=007ec6"></a>
  <a href="#install-or-update"><img alt="Platform: Chrome | Edge" src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge-007ec6?style=plastic"></a>
  <a href="https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip"><img alt="ZIP Size: 417 KiB" src="https://img.shields.io/badge/ZIP%20Size-417%20KiB-4c1?style=plastic"></a>
  <a href="#choose-services-independently"><img alt="Mode: API | CLI" src="https://img.shields.io/badge/Mode-API%20%7C%20CLI-007ec6?style=plastic"></a>
  <a href="LICENSE"><img alt="License: Proprietary" src="https://img.shields.io/badge/License-Proprietary-4c1?style=plastic"></a>
</p>

**PromptLens for desktop Chrome and Edge** turns a webpage image, local file or pasted screenshot into editable Chinese, English and JSON prompts. Generate on the same page or open the studio to compare versions, reuse a style and export the result. The interface is in Chinese.

[Download 1.5.0](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip) · [Upgrade](#install-or-update) · [Set up vision and generation](#choose-services-independently) · [Kie AI example](#kie-ai-vision-setup)

![Two versions of a portrait compared side by side in PromptLens](assets/studio.png)

### Install or update

- **New installation** — [Download the standard 1.5.0 ZIP](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0.zip). Extract it to a permanent location. Enable Developer mode in `chrome://extensions` or `edge://extensions`, choose Load unpacked and select the inner **PromptLens** directory containing `manifest.json`. Refresh open tabs.
- **Upgrading from public 1.0.x, 1.1.x or any upgrade-1.x package** — [Use the in-place upgrade ZIP](https://github.com/binghe1980/PromptLens/releases/download/v1.5.0/PromptLens-v1.5.0-upgrade-1.x.zip). Back up important images separately. Keep the browser open with Developer mode enabled. Close the studio and settings, replace the contents of the existing extension directory without changing its path, then reload the extension. Check that its ID is unchanged. Do not uninstall first. Users of the 1.4.0 standard ZIP or a fixed-ID Dev build should follow the same steps with the standard ZIP.
- Only the optional CLI bridge requires an Apple Silicon Mac. API users can skip both command files. Keep a working 1.4.0 bridge. Update older bridges using the included installer. GitHub’s source archives contain documentation and screenshots only.

### Choose services independently

Open Settings (设置). You can use a vision API and a CLI image generator together or configure only the task you need. PromptLens uses only the provider you select for each task. The settings page also includes automatic generation and storage management.

<p align="center"><img src="assets/settings.png" width="640" alt="Independent vision and generation controls, automatic generation and storage settings"></p>

| Task | Required API support |
| --- | --- |
| Vision and style extraction | Chat Completions with `image_url` input. Comparison requires two images |
| Text to image | Synchronous `/images/generations` with Base64 or an HTTPS image URL |
| Reference and revision | `/images/edits` with image permissions |

Enter the base URL, your key and model ID. Remote endpoints require HTTPS and must respond directly. Vision settings are saved after a randomized image test. Saving generation settings does not generate an image. Testing generation submits a billable request after confirmation.

### Kie AI vision setup

> [!TIP]
> **[Get an API key from Kie AI](https://kie.ai?ref=c901b57c3461c56c8bb112b98a9c81c4) · Promotional link**
>
> Select **外部 API** under **识图方式**. Choose one of these pairs.
>
> **Try Gemini 3.6 Flash first**<br>
> API Base URL　`https://api.kie.ai/gemini-3-6-flash-openai/v1`<br>
> Vision model　`gemini-3-6-flash-openai`
>
> **Or try Gemini 4 Hydrogen**<br>
> API Base URL　`https://api.kie.ai/gemini-4-hydrogen-openai/v1`<br>
> Vision model　`gemini-4-hydrogen-openai`
>
> **Switching from `gpt-5-2`? Change both fields.** Stop at `/v1` in the URL. Re-enter your API key and click **测试并保存识图 API**. The test sends a small image and may use credits.

These are candidate vision settings. Kie shows hosted images in its examples, while PromptLens sends inline image data. Check the image test before relying on either model. Configure image generation separately. The promotional link includes a referral parameter. Check pricing, model access and privacy terms with Kie AI.

### Use a local CLI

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

![Drag the slider to compare two versions](assets/wipe.png)

### Privacy and storage

The studio comparison shows two existing outputs from one revision workflow, reopened in a clean profile. No new images were generated for this guide. The original reference photograph and credentials are excluded.

Credentials stay in local extension storage, separate from the webpage. They are sent to your configured API for authentication. Protect the browser profile as local storage is not a password vault. Vision requests use re-encoded pixels without source URLs. Image edits may include original file metadata. Use trusted sites and services. Interrupted requests may still incur charges. Check the provider before retrying.

**我的创作** lists successful creations and separates drafts. Back up images before deleting records or uninstalling. Deleting a group removes local originals, previews and eligible linked history. CLI cleanup is separately opt-in and requires verification and confirmation. Only selected verified files are moved to macOS Trash. Check other browser profiles first. Exported files and cloud history stay separate.

<p align="center"><img src="assets/export.png" width="36%" alt="Export dimensions and format"> <img src="assets/projects.png" width="51%" alt="Saved projects with version counts and storage estimates"></p>

## License

**[Anthropic exclusion](LICENSE)** — Anthropic, PBC, its affiliates and those acting on their behalf receive no rights, including for scraping, retention, training or evaluation. Independent users may still choose Claude, Claude Code or other tools for their own permitted uses.

PromptLens is proprietary. Personal and internal use of unmodified official releases is permitted under the [license](LICENSE). Third-party notices are included with each ZIP.
