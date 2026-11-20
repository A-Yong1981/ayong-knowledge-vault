# 01-AI-Engineering · 2026年4月 · openclaw

分类：01-AI-Engineering；月份：2026-04；本文件收录 19 条对话，日期 2026-04-09 至 2026-04-17。每条只保留原始提问（简写）和要点总结，不照抄全文；敏感值已略去。

## 2026-04-09 · openclaw 调用lm studio本地模型设置

- 日期：2026年4月9日
- 原始提问：openclaw 调用lm studio本地模型设置
- 要点：要将 OpenClaw （一个强大的本地自治 AI 智能体框架）连接到 LM Studio 运行的本地模型，主要分为两个阶段：在 LM Studio 中启动服务器，以及在 OpenClaw 的配置文件中进行映射。 以下是详细的设置步骤： 首先，你需要确保 LM Studio 正在通过 OpenAI 兼容的 API 格式……；OpenClaw 通过配置文件管理模型提供商。你需要编辑；修改 OpenClaw 配置文件；进阶优化建议（避坑指南）；curl http://127.0.0.1:1234/v1/models

## 2026-04-11 · CLI Proxy API Management Center 忘记登陆密码

- 日期：2026年4月11日
- 原始提问：CLI Proxy API Management Center 忘记登陆密码
- 要点：你好！我是阿勇知识库的智能助手（基于 Gemini）。如果你在使用 CLI Proxy API Management Center 时忘记了登录密码（Management Key），可以通过修改后端的 config.yaml 配置文件来进行强制重置。；docker stop <容器名>；docker-compose down；找到并编辑配置文件；停止运行的服务

## 2026-04-11 · openclaw agents add axin 这是openclaw增加agents命令，删除agents命令如何操作

- 日期：2026年4月11日
- 原始提问：openclaw agents add axin 这是openclaw增加agents命令，删除agents命令如何操作
- 要点：在 OpenClaw 中，删除 agent 的官方命令是 delete 。如果你想删除名为 axin 的 agent，可以通过以下几种方式操作： 在终端中输入以下命令： openclaw agents delete axin 执行该命令后，系统会；基础删除命令（推荐）；openclaw agents delete axin --force；openclaw agents unbind --agent axin --all；强制删除（跳过确认提示）

## 2026-04-11 · openclaw onboard --install-daemon 这是下一条命令

- 日期：2026年4月11日
- 原始提问：openclaw onboard --install-daemon 这是下一条命令
- 要点：看起来你正在尝试安装 OpenClaw （一个用于高性能计算或分布式任务的工具）的后台守护进程（Daemon）。 这条命令的具体含义如下： 命令拆解 openclaw : 调用 OpenClaw 的命令行工具。 onboard : 这是该工具的一个子命令，通常用于初始化、配置或将当前机器“加入”到某个集群/系统中。；看起来你正在尝试安装；OpenClaw

## 2026-04-11 · openclaw二个agents，一个已连接飞书，第二个如何配置

- 日期：2026年4月11日
- 原始提问：openclaw二个agents，一个已连接飞书，第二个如何配置
- 要点：在 OpenClaw 中配置第二个 Agent 的核心逻辑是 多实例并行 。由于你已经成功连接了一个飞书 Agent，配置第二个的过程主要是通过增加配置项并指定不同的监听/运行参数来实现。 你可以按照以下步骤进行操作： OpenClaw 通常依赖配置文件（如；复制并重命名配置文件；python main.py --config config_agent2.yaml；docker-compose.yml；飞书后台配置 Webhook

## 2026-04-12 · openclaw调用chrome-mcp时只使用现有登陆google账号的实例进程，不单独开无登陆信息的实例

- 日期：2026年4月12日
- 原始提问：openclaw调用chrome-mcp时只使用现有登陆google账号的实例进程，不单独开无登陆信息的实例
- 要点：要让 OpenClaw 调用 Chrome MCP 时只接管你现有（已登录 Google 账号）的 Chrome 实例，而不启动一个全新的无状态（Managed）进程，你需要将 OpenClaw 的浏览器驱动配置为 existing-session；openclaw browser --browser-profile user status

## 2026-04-12 · npx -y @larksuite/openclaw-lark install 这是openclaw安装飞书官方插件命令……

- 日期：2026年4月12日
- 原始提问：npx -y @larksuite/openclaw-lark install 这是openclaw安装飞书官方插件命令，已运行安装过并配置默认agents上，现需要配置另一个agents第二个机器人，不影响默认agents的配置情况下如何操作
- 要点：在不影响默认 Agent 配置的情况下，为 OpenClaw 配置第二个飞书机器人，完美契合 OpenClaw 的 Multi-Agent（多智能体）和多账号路由架构 。OpenClaw 的 Gateway 原生支持同时运行多个隔离的 Agent，并且可以通过路由绑定（Bindings）将不同的渠道账号分发给对应的 A……；OpenClaw 是通过主配置文件进行多账号管理的。请使用文本编辑器打开你的 OpenClaw 主配置文件（通常位于；openclaw agents add bot2；配置多账号与路由绑定 (；openclaw.json

## 2026-04-12 · openclaw 添加lm studio本地模型

- 日期：2026年4月12日
- 原始提问：openclaw 添加lm studio本地模型
- 要点：要在 OpenClaw 中配置并使用 LM Studio 的本地模型，你需要通过 LM Studio 的本地服务器模拟 OpenAI 的 API 接口。 以下是详细的配置步骤： 第一步：配置 LM Studio 加载模型 ：在 LM Studio 中加载你想使用的模型（推荐使用 Qwen 2.5 或 Llama 3 等……；使用 OpenAI 兼容模式；LM Studio 的本地服务器地址；将主模型切换为本地模型；- id: "你的模型ID" # 填入第二步获取到的 ID

## 2026-04-14 · git clone https://github.com/NanmiCoder/MediaCrawler.git . 还……

- 日期：2026年4月14日
- 原始提问：git clone https://github.com/NanmiCoder/MediaCrawler.git . 还是没有Dockerfile
- 要点：这确实很奇怪，因为 MediaCrawler 的官方仓库根目录通常是包含 Dockerfile 的。出现这种情况，最可能的原因是该项目的 Docker 支持被放在了 分支 中，或者它使用了不同的部署策略。 经过确认，MediaCrawler 官方仓库的代码结构有时会发生变动。如果根目录下确实没有；安装系统依赖（Playwright 所需）；安装 Python 依赖 (使用清华源加速)；安装 Playwright 浏览器内核；启动命令（保持容器运行）

## 2026-04-14 · 如何用openclaw用普通语音进行调控edge-tts

- 日期：2026年4月14日
- 原始提问：如何用openclaw用普通语音进行调控edge-tts
- 要点：在 OpenClaw 中，由于它是一个具备强大理解能力的自主智能体（Agent），你 完全不需要死记硬背复杂的配置文件或代码 。你可以直接通过发语音消息，或者使用大白话（自然语言）来调控 Edge-TTS 插件。 只要你的 OpenClaw 已经正确挂载了；快捷斜杠命令 (最快的显式控制)；OpenClaw 接收到你的语音后，会先将其转录为文本，理解你的意图，然后自动在后台调用 Edge-TTS 的设置项进行修改。；语音直接控制 (Voice Wake / 语音消息)；自然语言文本调控

## 2026-04-14 · openclaw调用https://github.com/rany2/edge-tts进行语音生成

- 日期：2026年4月14日
- 原始提问：openclaw调用https://github.com/rany2/edge-tts进行语音生成
- 要点：在 OpenClaw 中调用 Edge TTS 进行语音生成非常方便。由于 OpenClaw 内置了对微软免费 Edge TTS 接口的支持（底层采用了类似 node-edge-tts 的封装方案，与 rany2/edge-tts 的请求逻辑完全一致），你不需要申请任何 API Key 即可使用它来生成高质量的语音回复……；openclaw.json；git clone https://github.com/clawdbot/edge-tts-skill.git /你的OpenClaw路径/skills/public/edge-tts；npm install；npx node-edge-tts --list-voices

## 2026-04-15 · 查找openclaw网关令牌token

- 日期：2026年4月15日
- 原始提问：查找openclaw网关令牌token
- 要点：要查找当前运行的 OpenClaw 网关 Token，你可以通过命令行直接提取，或者去本地配置文件中翻找。由于你目前是在 Windows 环境下操作，请参考以下几种最有效的方法： 方法一：通过 CLI 命令直接打印（推荐） 在你的 PowerShell 中（建议继续保持普通用户权限，避免路径错乱），输入以下命令来提取 ……；openclaw gateway init --force-new-token

## 2026-04-15 · PS C:\Windows\system32> openclaw nodes pending

- 日期：2026年4月15日
- 原始提问：PS C:\Windows\system32> openclaw nodes pending
- 要点：恭喜，命令敲对了！这只自带“mild sarcasm（轻度嘲讽）”的龙虾 🦞 成功执行了你的指令，但它告诉你： 当前没有任何等待配对的请求 。 既然命令没问题，那问题就出在“请求根本没送到”或者“你找错地方了”。结合你终端的提示符 PS C:\Windows\system32>；openclaw nodes pending；openclaw logs --follow；Windows 的“管理员权限”陷阱 (大概率是这个)；配对请求已超时 (TTL 过期)

## 2026-04-15 · C:\Windows\system32> openclaw nodes pairing

- 日期：2026年4月15日
- 原始提问：C:\Windows\system32> openclaw nodes pairing
- 要点：在命令行里敲错层级或拼错单词是非常常见的情况。这个报错其实非常智能，它已经把答案直接抛给你了： CLI 在 nodes 下找不到 pairing 这个指令，并猜出你真正想敲的其实是 pending 。 你之所以会遇到这个问题，是因为把**“设备节点管理”；openclaw nodes pending；openclaw devices list；查看聊天软件的待审批配对；openclaw pairing list <渠道名> # 例如：openclaw pairing list telegram

## 2026-04-15 · openclaw CLI 配对问题如何解决

- 日期：2026年4月15日
- 原始提问：openclaw CLI 配对问题如何解决
- 要点：解决 OpenClaw CLI 配对问题的核心在于理清你正在进行的 配对类型 ，并确保网关服务能够正确读取到你的请求状态。以下是针对该问题最常见的错误原因和排查解决步骤： OpenClaw 包含两种独立的配对系统，很多人会因为混用了命令而收到；OpenClaw 与 Telegram 完整配对流程详解；确认配对类型并使用正确的 CLI 命令（最常见错误）；openclaw pairing list telegram；openclaw pairing approve telegram <配对码>

## 2026-04-16 · openclaw在windows下高用docker desktop

- 日期：2026年4月16日
- 原始提问：openclaw在windows下高用docker desktop
- 要点：在 Windows 下通过 Docker Desktop 部署和使用 OpenClaw，最稳定且推荐的方式是利用 Docker Compose 。这种方法不仅能隔离运行环境，还能帮你免去手动配置 Node.js 依赖、反向代理和本地网络等繁琐步骤。；PowerShell；获取部署项目；docker-compose.yml；git clone https://github.com/phioranex/openclaw-docker.git

## 2026-04-17 · 编写针对特定平台（小红书的图文解析、微博热搜、抖音与B站）的详细 MCP Tool 完整代码

- 日期：2026年4月17日
- 原始提问：编写针对特定平台（小红书的图文解析、微博热搜、抖音与B站）的详细 MCP Tool 完整代码
- 要点：为了让 OpenClaw 能够精准、高效地处理小红书、微博、抖音和 B 站的数据，我们需要编写一个多平台的 MCP Server。 在编写供大模型（LLM）使用的工具时，有一个 极其重要的最佳实践 ： 绝不能直接返回 API 的原始 JSON 数据；调用小红书 Web 接口；提取核心数据；调用微博 Web 接口获取热搜；调用 B站 Web 接口

## 2026-04-17 · https://github.com/TikHub/TikHub-API-Python-SDK/blob/main/RE……

- 日期：2026年4月17日
- 原始提问：https://github.com/TikHub/TikHub-API-Python-SDK/blob/main/README_CN.md 如何让openclaw对接最稳定高效的方案
- 要点：结合 OpenClaw 🦞 （作为一个多平台接入的本地化 AI 助理）的架构特点，以及 TikHub Python SDK 的官方特性（从您提供的 README 中提取），要实现最稳定、高效的对接，主要面临两个挑战： 避免阻塞 OpenClaw 的 WebSocket 网关；OpenClaw 依赖 WebSocket 处理 Telegram、WhatsApp 等多个平台的并发消息。如果使用同步请求，会严重阻塞事件循环（Event Loop）。；配置日志以便在 OpenClaw 控制台追踪 API 状态；配置 max_retries=3 开启指数退避重试，保障极高稳定性；异步非阻塞调用，完全不影响 OpenClaw 的 Gateway 网关

## 2026-04-17 · docker-compose.yml 给优化的完整代码

- 日期：2026年4月17日
- 原始提问：docker-compose.yml 给优化的完整代码
- 要点：没问题，阿勇。为了确保你的短视频矩阵自动化流水线能够极致稳定地运行，我把之前所有的优化点（包括依赖梳理、端口修正、网络配置、Node.js 环境补充、消除硬链接警告以及解决 OpenCV 与 NumPy 的版本冲突）全部融合成了一个最终的终极版本。；使用轻量级 Python 镜像，减少空间占用；设置环境变量，确保 Python 输出不被缓存，不生成 .pyc；安装系统级依赖：；- libgl1 / libglib2.0-0: 供 OpenCV 处理验证码使用
