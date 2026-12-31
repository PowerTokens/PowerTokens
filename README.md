# PowerTokens

**One OpenAI-compatible API for Chinese AI models, plus Claude, GPT and Gemini — video, image, audio and LLMs (Seedance · Wan · Kling · Qwen · GLM · MiniMax · DeepSeek).**

Overseas models, priced per 1M tokens:

| Model | Model ID | Input / 1M tokens | Output / 1M tokens |
|---|---|---|---|
| [Claude Opus 5.6](https://powertokens.ai/models/claude-opus-5-6?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-opus-5-6` | $1.6 | $8 |
| [Claude Sonnet 5.6](https://powertokens.ai/models/claude-sonnet-5-6?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-sonnet-5-6` | $0.8 | $4 |
| [Claude Sonnet 5.5](https://powertokens.ai/models/claude-sonnet-5-5?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-sonnet-5-5` | $0.8 | $4 |
| [ChatGPT 6.3 Astra](https://powertokens.ai/models/gpt-6.3-astra?utm_source=github&utm_medium=profile&utm_campaign=org) | `gpt-6.3-astra` | $2.4 | $12 |
| [ChatGPT 6.2 Sol](https://powertokens.ai/models/gpt-6.2-sol?utm_source=github&utm_medium=profile&utm_campaign=org) | `gpt-6.2-sol` | $0.6 | $3 |
| [Gemini 4 Neon](https://powertokens.ai/models/gemini-4-neon?utm_source=github&utm_medium=profile&utm_campaign=org) | `gemini-4-neon` | $1.2 | $6 |
| [Gemini 4 Hydrogen](https://powertokens.ai/models/gemini-4-hydrogen?utm_source=github&utm_medium=profile&utm_campaign=org) | `gemini-4-hydrogen` | $0.6 | $3 |

## 🎬 Video Studio 1.23.0 — free & open source

<a href="https://github.com/PowerTokens/video-studio"><img src="https://raw.githubusercontent.com/PowerTokens/video-studio/main/docs/images/showcase-boulevard.gif" width="480" alt="Clip generated with Wan 3.0 in PowerTokens Video Studio"></a>

Chat / 对话出片, batch, compare and storyboard videos with Wan · Seedance · Kling and more. Seedance 2.0 Mini leads the picker (same on the web). On the Generate tab, you can also ask AI to help plan the prompt. Available on the web, on Windows, and as an unsigned Mac Beta for Apple silicon and Intel. After you sign in, you can top up credits in the app — on the web and on the desktop. Credit and sign-in errors show plain messages with top-up and re-login buttons; free chat stays quieter when billing rejects a request.

**[▶ Open the web app](https://powertokens.github.io/video-studio-web/)** · **[⬇ Windows](https://github.com/PowerTokens/video-studio/releases/latest/download/PowerTokensVideoStudio.exe)** · **[⬇ Mac (Apple silicon and Intel, unsigned Beta)](https://github.com/PowerTokens/video-studio/releases/latest/download/PowerTokensVideoStudio-macOS-arm64.dmg)** · **[Sign up](https://www.powertokens.ai/?utm_source=github&utm_medium=profile&utm_campaign=org)**

Pay as you go. No phone number is required, and one key works across all models. The API supports these Seedance models:

| Model | Model ID | Model page |
|---|---|---|
| Seedance 2.6 | `dreamina-seedance-2-6-261215` | [model page](https://powertokens.ai/models/dreamina-seedance-2-6-261215?utm_source=github&utm_medium=profile&utm_campaign=org) |
| Seedance 2.6 Flash | `dreamina-seedance-2-6-flash-261215` | [model page](https://powertokens.ai/models/dreamina-seedance-2-6-flash-261215?utm_source=github&utm_medium=profile&utm_campaign=org) |

If you use Video Studio, a star on [video-studio](https://github.com/PowerTokens/video-studio) helps other people find it.

## Repositories

| Repo | What it is |
|------|------------|
| [video-studio](https://github.com/PowerTokens/video-studio) | Windows and unsigned Mac Beta (Apple silicon and Intel) desktop + MCP (chat, AI planning, batch, compare, storyboard, in-app credit top-up) |
| [video-studio-web](https://github.com/PowerTokens/video-studio-web) | Web UI companion — chat, generate, AI planning, and in-app credit top-up in the browser |
| [client-cookbook](https://github.com/PowerTokens/client-cookbook) | Paste-ready Cursor / Claude Code / OpenCode / Cherry Studio setup |
| [python-examples](https://github.com/PowerTokens/python-examples) | Python + OpenAI SDK quickstart |
| [typescript-examples](https://github.com/PowerTokens/typescript-examples) | Node / TypeScript + OpenAI SDK quickstart |
| [pt-usage-dashboard](https://github.com/PowerTokens/pt-usage-dashboard) | Offline usage & cost dashboard (single HTML file, EN/中文) — [open the dashboard](https://powertokens.github.io/pt-usage-dashboard/) |
| [awesome-chinese-model-apis](https://github.com/PowerTokens/awesome-chinese-model-apis) | Curated list of Chinese model APIs and gateways |

## Quickstart

Base URL for OpenAI-compatible SDKs: `https://api.powertokens.ai/v1`

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["POWERTOKENS_API_KEY"],
    base_url="https://api.powertokens.ai/v1",
)
resp = client.chat.completions.create(
    model="MiniMax-M3",
    messages=[{"role": "user", "content": "Describe Paris in one sentence."}],
)
print(resp.choices[0].message.content)
```

Also documented: `MiniMax-M3.1-Flash` (1M context; listed on the models and pricing pages).

For Cursor, Claude Code, OpenCode, and Cherry Studio, see the [client cookbook](https://github.com/PowerTokens/client-cookbook) for paste-ready config.


## Add to Magpie

[Magpie](https://usemagpie.ai) is a menu-bar model switcher that accepts any OpenAI-compatible endpoint. One click adds PowerTokens (paste your API key when Magpie asks):

**[Add PowerTokens to Magpie](https://usemagpie.ai/import#name=PowerTokens&chat=https%3A%2F%2Fapi.powertokens.ai%2Fv1&website=https%3A%2F%2Fwww.powertokens.ai&keys=https%3A%2F%2Fwww.powertokens.ai&icon=https%3A%2F%2Fmintcdn.com%2Flimeng%2FzD0DUekyzNPZUB5p%2Flogo%2Flogo2.svg)**

Or in a terminal (with Magpie installed):

```sh
magpie import 'magpie://import?name=PowerTokens&chat=https://api.powertokens.ai/v1'
```

**Links:** [Website](https://www.powertokens.ai/?utm_source=github&utm_medium=profile&utm_campaign=org) · [Docs](https://docs.powertokens.ai/en/guides/powertokens-quickstart?utm_source=github&utm_medium=profile&utm_campaign=org) · [Models](https://www.powertokens.ai/en/models?utm_source=github&utm_medium=profile&utm_campaign=org) · [Client cookbook](https://github.com/PowerTokens/client-cookbook) · [Usage dashboard](https://powertokens.github.io/pt-usage-dashboard/) · [Discord](https://discord.gg/JtgtRdhJVS)

---

中文：PowerTokens 一个接口调用国产视频 / 图像 / 大模型，以及 Claude、GPT、Gemini 等海外模型，按量付费，无需手机号，一个 Key 调用全部模型。API 已支持以下 Seedance 模型。

| 模型 | 模型 ID | 模型页 |
|---|---|---|
| Seedance 2.6 | `dreamina-seedance-2-6-261215` | [模型页](https://powertokens.ai/zh-Hans/models/dreamina-seedance-2-6-261215?utm_source=github&utm_medium=profile&utm_campaign=org) |
| Seedance 2.6 Flash | `dreamina-seedance-2-6-flash-261215` | [模型页](https://powertokens.ai/zh-Hans/models/dreamina-seedance-2-6-flash-261215?utm_source=github&utm_medium=profile&utm_campaign=org) |

海外模型价格如下，单位为每百万 tokens。

| 模型 | 模型 ID | 输入 / 百万 tokens | 输出 / 百万 tokens |
|---|---|---|---|
| [Claude Opus 5.6](https://powertokens.ai/zh-Hans/models/claude-opus-5-6?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-opus-5-6` | $1.6 | $8 |
| [Claude Sonnet 5.6](https://powertokens.ai/zh-Hans/models/claude-sonnet-5-6?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-sonnet-5-6` | $0.8 | $4 |
| [Claude Sonnet 5.5](https://powertokens.ai/zh-Hans/models/claude-sonnet-5-5?utm_source=github&utm_medium=profile&utm_campaign=org) | `claude-sonnet-5-5` | $0.8 | $4 |
| [ChatGPT 6.3 Astra](https://powertokens.ai/zh-Hans/models/gpt-6.3-astra?utm_source=github&utm_medium=profile&utm_campaign=org) | `gpt-6.3-astra` | $2.4 | $12 |
| [ChatGPT 6.2 Sol](https://powertokens.ai/zh-Hans/models/gpt-6.2-sol?utm_source=github&utm_medium=profile&utm_campaign=org) | `gpt-6.2-sol` | $0.6 | $3 |
| [Gemini 4 Neon](https://powertokens.ai/zh-Hans/models/gemini-4-neon?utm_source=github&utm_medium=profile&utm_campaign=org) | `gemini-4-neon` | $1.2 | $6 |
| [Gemini 4 Hydrogen](https://powertokens.ai/zh-Hans/models/gemini-4-hydrogen?utm_source=github&utm_medium=profile&utm_campaign=org) | `gemini-4-hydrogen` | $0.6 | $3 |

[网页版 Video Studio](https://powertokens.github.io/video-studio-web/)（1.23.0：对话出片、Seedance 2.0 Mini、生成页 AI 构思、应用内充值；余额或登录出错时提供充值和重新登录按钮，免费对话在计费拒绝时更安静）· [Windows 桌面版](https://github.com/PowerTokens/video-studio/releases/latest/download/PowerTokensVideoStudio.exe) · [Mac Beta（Apple 芯片和 Intel 芯片通用）](https://github.com/PowerTokens/video-studio/releases/latest/download/PowerTokensVideoStudio-macOS-arm64.dmg)（桌面版同样支持应用内充值）· [文档](https://docs.powertokens.ai/?utm_source=github&utm_medium=profile&utm_campaign=org) · [客户端配置合集](https://github.com/PowerTokens/client-cookbook) · [用量看板](https://powertokens.github.io/pt-usage-dashboard/) · 如果觉得 Video Studio 有用，欢迎给 [video-studio](https://github.com/PowerTokens/video-studio) 点个星。
