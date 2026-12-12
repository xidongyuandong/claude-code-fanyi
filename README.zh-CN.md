# Fanyi

[English](README.md) | **简体中文**

一个 [Claude Code mod](https://code.claude.com/docs/en/plugins/mods/overview)：你用自己的语言和 Claude Code 交流，Claude 仍然用英文工作。

- **你的提示词：** 用你的语言写的提示词，会先翻译成英文再交给 Claude。消息行显示你输入的原文，下面用暗色显示实际发送的英文。本来就是英文的提示词按原样发送。
- **Claude 的回复：** 回复中的每个文本块下方都有一个暗色框，显示译成你的语言的内容。译文随生成实时流式显示，并按 Markdown 渲染。本来就是你的语言的文本块不加译文框。
- **提问与工具行：** Claude 向你提问时（AskUserQuestion 对话框），问题下方一行显示译文，每个选项的说明后面用箭头接上译文，标题标签也会翻译。选项的标签就是 Claude 收到的答案，所以保留英文；它的译文放在说明译文的开头。工具行的标题（Bash 命令或子代理的描述）下方同样显示译文。记录你回答的那一行（`User answered Claude's questions`）也会以中英双语显示每个问题。
- **手动输入的回答：** 你作为回答输入的文字（在 "Other" 下，或在文本类问题中），会像提示词一样先翻译成英文再交给 Claude；回答行显示你输入的原文，英文放在括号里。直接选中的选项按原样发送。
- **简体 ⇄ 繁体中文：** 把“你的语言”设为简体中文、“Claude 的语言”设为繁體中文（或反过来），你用简体输入的内容会以繁体交给 Claude，Claude 的繁体回复、提问和工具行下方会附上简体版本。转换按词进行，不只是逐字（软件 ↔ 軟體、信息 ↔ 資訊、内存 ↔ 記憶體）。转换在本机完成，使用 [OpenCC](https://github.com/BYVoid/OpenCC) 的词典，外加一张补充 OpenCC 缺失或转错的软件术语表（运行时 ↔ 執行階段、抽象类 ↔ 抽象類別、实例 ↔ 實例；工作階段 → 会话、協定 → 协议）：即时生效，不调用 API，也不需要 key。代码块、行内代码、链接目标和 URL 保持不变；你输入内容中引号里的文字（`"读取配置文件失败"`、`「默认配置」`）同样保持不变，这样你要求使用的消息或字符串会原样到达 Claude。如果 Claude 仍用英文回答，引擎会先把回复译成 Claude 的书写体，再转换成你的书写体，与处理 Claude 的中文回复方式相同；如果译文返回的是其他语言，视为翻译失败。
- **对话本身仍是英文。** 回复的译文只用于显示，Claude 读取的历史记录不会改变。会改变的是你的输入：Claude 收到的是你的提示词和你输入的回答的英文版本。

## 环境要求

- Claude Code v2.1.287 或更高版本（`claude --version`）
- Node.js 18 或更高版本，用于运行内置的翻译服务
- 使用 **API** 引擎时：一个兼容 OpenAI Chat Completions 接口的 API key。默认配置通过 [OpenCode Go](https://opencode.ai/docs/go/) 订阅使用 DeepSeek V4.1 Flash。
- 使用 **Apple 本机**引擎和本机语言检测时：macOS 15 或更高版本，并安装 Xcode 命令行工具（`xcode-select --install`）。辅助程序会在第一次需要时在你的 Mac 上编译。

## 安装

```bash
claude plugin marketplace add JrCx7scC/claude-code-fanyi
claude plugin install fanyi@claude-code-fanyi
```

重启 Claude Code，然后运行 `/fanyi settings`，填写 API 地址和 key 并选择模型。也可以在安装时用 `--config api_key=<your-key>` 直接传入 key。

mod 会调用它自带的翻译服务的工具。如果 Claude Code 请求你批准 `plugin:fanyi:translator` 工具，请允许；或者在 `~/.claude/settings.json` 的 `permissions.allow` 中加入 `"mcp__plugin_fanyi_translator"`。Claude 本身无法调用这些工具：mod 会拒绝它的调用。

## 设置

提示词上方有一行 `Fanyi ● On · ⚙`。点击 `On` / `Off` 开关翻译，点击 `⚙` 打开设置面板。没有鼠标时，先按 `Ctrl+X` 再按 `Tab` 聚焦到这一行，按 Enter 触发。`/fanyi` 切换开关，`/fanyi on` 和 `/fanyi off` 直接设置，`/fanyi settings` 打开面板。

面板中的每项选择都会立即生效，并在会话之间保留：

| 设置 | 选项 |
| :- | :- |
| 翻译 | 开或关。关闭时，提示词按原样发送，回复不翻译。 |
| 引擎 | **API**：使用你配置的模型，流式输出。**Apple 本机**：使用 Apple 的 Translation 框架，内容不会离开你的 Mac，一条回复不到一秒即可译完，但技术术语的译文质量较差。需要在“系统设置 → 通用 → 语言与地区 → 翻译语言”中下载语言包。 |
| 你的语言 | 提示词从这种语言翻译、回复翻译成这种语言。更改后，译文会以新语言重新生成。 |
| Claude 的语言 | 提示词以哪种语言交给 Claude：**English**（默认）、**繁體中文**或**简体中文**。选择你不使用的那种中文书写体，就会在本机进行简繁转换；提示词上方那一行会显示 `简→繁`（或 `繁→简`）。 |
| 语言检测 | **在这台 Mac 上**：由 NaturalLanguage 判断文本语言，不调用 API。**询问模型**：由 API 模型判断，需要一次简短调用。 |
| API 地址 | 任意兼容 OpenAI Chat Completions 的 API 的 Base URL，不含 `/chat/completions`。默认 `https://opencode.ai/zen/go/v1`。 |
| API key | 粘贴后按 Enter。面板只显示最后四个字符。key 保存在 macOS 钥匙串中；在其他系统上保存在只有你能读取的文件里。提交空值即可删除。 |
| 模型 | 从 API 的 `/models` 返回的列表中选择，`↻ Refresh` 可重新获取。如果 API 不提供模型列表，直接输入模型 id。 |

插件选项（用 `/plugin configure fanyi@claude-code-fanyi` 设置）是初始值：

| 选项 | 默认值 | 作用 |
| :- | :- | :- |
| `api_key` | （无） | API key，在面板中没有填写 key 时使用。保存在系统的安全凭据存储中。 |
| `base_url` | `https://opencode.ai/zen/go/v1` | 在面板中修改之前使用的 API 地址 |
| `model` | `deepseek-v4.1-flash` | 在面板中选择其他模型之前使用的模型 |
| `disable_thinking` | `true` | 发送 `thinking: { type: "disabled" }`。在 DeepSeek 上可把首个 token 的等待时间从 6–15 秒降到约 1.5 秒。对于必须开启推理才能运行的模型，第一次被拒绝时会自动识别，之后的请求不再携带该字段。 |

每个 API 请求都带有 `claude-code-fanyi/<version>` User-Agent，以及值为 Claude Code 会话 id 的 `x-opencode-session` 请求头。OpenCode Go 要求这两项，其他服务商会忽略它们。

### 判断文本是否需要翻译

按以下顺序检查，第一个能做出判断的步骤决定结果：

1. **书写系统**：适用于非拉丁字母书写的语言（中文、日语、韩语、俄语、阿拉伯语……）。提示词中含有你的语言的文字时翻译；回复中属于你的语言文字的字母不到一半时翻译。即时完成。
2. **本机检测**：选中该方式且在 Mac 上时使用。太短而无法判断的文本（如 `ok` 或文件路径）保持原样。耗时几毫秒。
3. **模型**：其余情况。文本已是目标语言时，模型返回一个标记而不是译文。

你的语言设为英文时，不翻译任何内容。

## 工作原理

```
.claude-plugin/plugin.json   清单：userConfig 和翻译 MCP 服务
hooks/register.js            mod 本体：Claude Code 事件钩子、开关和设置面板
mcp/translator.mjs           无依赖的 stdio MCP 服务：语言检测和两种引擎
mcp/markdown.mjs             避免代码和 Markdown 结构被机器翻译
mcp/chinese.mjs              本机简体 ⇄ 繁体中文转换，按词和按字
mcp/opencc/                  chinese.mjs 使用的 OpenCC 词典（Apache 2.0）
mcp/terms/ITPhrases.txt      两岸用法不同的软件术语，优先于 OpenCC 的词典
apple/FanyiApple.swift       本机辅助程序：NaturalLanguage 语言检测、Translation 框架
```

- `prompt.submit` 把每条提示词发给翻译服务，由它译成英文，或判断无需翻译。
- `tool.call` 作用于 `AskUserQuestion` 时，会在 Claude 读取之前把你输入的回答译成英文。
- `session.append` 在每个回复文本块保存后启动翻译。翻译在后台进行，不会阻塞 Claude 的下一步。
- `ui.render` 作用于 `AssistantMessage` 时，保留 Claude Code 原有的回复绘制，并在下方加上译文框，随译文流式输出不断重绘。
- `ui.render` 作用于 `UserMessage` 时，显示你的原始提示词，英文放在下方。
- `ui.render` 作用于 `AskUserQuestion` 和 `ToolUse` 时，用译文改写对话框中的问题和工具行的描述。同一次绘制中的短字符串在一次请求中翻译；已保存的译文直接从存储中读取。
- `ui.render` 作用于 `AbovePrompt` 时绘制开关，作用于 `Pane` 时绘制设置面板。
- 当 Claude 调用翻译工具时，`tool.call` 会拒绝。这些工具只供 mod 使用。

mod 本身不发出任何网络请求。所有 API 流量都经由插件的 MCP 服务，因此设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时 mod 仍可使用。

使用 Apple 引擎时，Markdown 会在翻译前拆分：代码块、行内代码、链接目标、URL、列表符号、标题、引用和表格竖线都保持原样，只翻译正文。

## 局限

- 用你的语言写的提示词，在发送前会多等约 1.5–5 秒（API）或不到一秒（Apple）用于翻译。
- Apple 引擎不支持流式输出；回复的译文一次性整体显示。
- Apple 引擎要求你的语言是列表中的语言标签，并已下载对应的语言包。
- 刚启动或执行 `/resume` 后，回复会（静默地）等待翻译服务连接，最多 60 秒，然后才开始翻译。
- 提示词会翻译成英文，或在选择了中文书写体时转换成 Claude 的书写体。Claude 通常用提示词的语言回答，所以会用该书写体回复，但这不是强制的：在 7 条提示词的试验中，它 6 次用繁体回复，1 次用英文回复（如上所述由引擎翻译，这需要 API key 或 Apple 引擎）。Claude 写进代码的注释跟随对话语言，因此也会使用 Claude 的书写体。
- 简繁转换依靠词典：词典中没有的词会逐字转换，少数一对多的字可能转错。同时具有日常含义的软件术语（支持、协议、项目、宏）只在复合词中（如 网络协议）才按台湾用法转换，所以 `我支持你` 保持不变。一段文本来回转换一次，可能会改变某个词（运行 → 執行 → 执行）。
- 以 `/` 或 `!` 开头的提示词不会翻译。
- 子代理的回复不会翻译。
- Claude Code 在工具调用前绘制的暗色 `summary` 行是一个思考块，插件无法重绘，因此保持英文。问题的选项标签也保持英文（见上文）。
- 问题对话框和工具行在译文到达前（约一秒后）先显示英文。
- 完成的译文按引擎和语言保存在插件自己的存储中，所以重启或 `/resume` 后，之前翻译过的回复直接从存储中读取。最多保留约 3 MB 最新的译文。
- 翻译失败会重试两次（间隔 2 秒和 6 秒），之后在本次会话中不再翻译该内容，而不是每次重绘都重试；同时最多进行 3 个翻译。

## 开发

```bash
claude --plugin-dir ./           # 在本次会话中加载这份代码；保存后自动重新加载
claude plugin validate .claude-plugin/plugin.json        # 校验清单以及 mod 注册的钩子
claude plugin validate .claude-plugin/marketplace.json   # 校验 marketplace 条目
claude plugin test ./            # 运行 tests/*.test.ts
```

## 许可证

[MIT](LICENSE)
