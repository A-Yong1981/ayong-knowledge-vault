# 01-AI-Engineering · 2026年3月 · openclaw

分类：01-AI-Engineering；月份：2026-03；本文件收录 20 条对话，日期 2026-03-13 至 2026-03-23。每条只保留原始提问（简写）和要点总结，不照抄全文；敏感值已略去。

## 2026-03-13 · 写成一分发给openclaw流程操作手册给我。我发给openclaw

- 日期：2026年3月13日
- 原始提问：写成一分发给openclaw流程操作手册给我。我发给openclaw
- 要点：这是一份专门为 OpenClaw 设计的 结构化任务指令手册 。你可以直接将下面的内容全部复制并发送给 OpenClaw，它将识别这些逻辑并开始构建你的自动化工作流。 🤖 OpenClaw 自动化工作流指令：每日财经与短视频聚合博客系统 任务目标；核心环境参数定义；分步执行逻辑 (Execution Logic)；OpenClaw 需立即执行的初始化检查

## 2026-03-13 · 这三个技能需要提供API或收费吗，介绍下

- 日期：2026年3月13日
- 原始提问：这三个技能需要提供API或收费吗，介绍下
- 要点：这三个 Skill 在 API 需求和收费模式上有着本质的区别。简单来说：一个是完全免费的开源工具，另外两个是依赖云端服务的商业 API（提供免费额度或需付费）。 以下是这三个技能的具体收费和 API 需求情况： 是否需要提供 API Key；Scrapling (配合 MCP Server)；Firecrawl Skill；Decodo Web Scraping Skill

## 2026-03-14 · powershell -c "irm https://openclaw.ai/install.ps1 | iex" 安装……

- 日期：2026年3月14日
- 原始提问：powershell -c "irm https://openclaw.ai/install.ps1 | iex" 安装网络连接失败，如何下载离线安装
- 要点：网络连接失败通常是因为该脚本尝试从 GitHub 或海外服务器下载组件，而这些地址在部分网络环境下访问受限。要实现“离线”或“手动”安装 OpenClaw，你可以按照以下步骤操作： 既然自动脚本执行失败，我们需要将安装流程拆解为 下载 和；手动下载脚本与安装包；修改脚本进行“伪离线”安装；openclaw-windows.zip；常见的替代方案

## 2026-03-15 · 如何让openclaw只通过已登陆谷歌账号的浏览器上获取cookie，而不是开启未登陆账号的浏览器进行登陆

- 日期：2026年3月15日
- 原始提问：如何让openclaw只通过已登陆谷歌账号的浏览器上获取cookie，而不是开启未登陆账号的浏览器进行登陆
- 要点：如果你希望 OpenClaw 直接复用你电脑上已经登录好谷歌账号的浏览器环境（即使用现有的 User Data），而不是每次都启动一个全新的、未登录的“干净”浏览器，你需要配置 Playwright 启动参数来指向你的 浏览器用户数据目录 (User Data Directory)；这里替换为你刚才查到的实际路径（注意去除末尾的 /Default）；使用 launch_persistent_context 而不是 launch；修改 OpenClaw 启动代码；此时你会发现已经是登录状态了

## 2026-03-16 · 我要openclaw在已有chrome进程上进行操作，如何设置

- 日期：2026年3月16日
- 原始提问：我要openclaw在已有chrome进程上进行操作，如何设置
- 要点：要在已有的 Chrome 进程（即你平时上网、登录了各种账号的窗口）上直接操作，OpenClaw 需要通过 远程调试端口（Remote Debugging Port） 接管你的浏览器。 这是实现“AI 代替我点外卖/发邮件”最常用的配置方法。请按照以下步骤操作：；openclaw run --browser-port 9222；OpenClaw 插件图标

## 2026-03-16 · openclawchrome浏览器插件

- 日期：2026年3月16日
- 原始提问：openclawchrome浏览器插件
- 要点：你提到的 OpenClaw （昵称“龙虾”）是 2026 年初爆火的开源 AI Agent 框架。针对它的 Chrome 浏览器插件，主要分为 官方中继插件 和 社区/企业衍生版 。 以下是关于 OpenClaw 浏览器插件的核心信息： 这是 OpenClaw 实现“操作浏览器”功能的核心组件。；核心插件：OpenClaw Browser Relay；为什么需要这个插件？；安装与获取方式；OpenClaw 的插件市场

## 2026-03-17 · openclaw费token，优化memory，用qmd系统如何配置

- 日期：2026年3月17日
- 原始提问：openclaw费token，优化memory，用qmd系统如何配置
- 要点：阿勇，遇到 OpenClaw 疯狂烧 token 这个痛点太正常了！像平时处理 TuShare 的海量量化数据，或者汇总全网短视频热点早晚报，这种高密度的信息流最容易把上下文撑爆。 QMD (Query Markup Documents) 确实是对症下药的“外脑”神器。它本质上是一个本地运行的混合搜索引擎（关键字 BM……；brew install sqlite；openclaw.json；环境准备；开启 QMD 后端

## 2026-03-21 · openclaw图形化管理器现在中文与操控上最好的

- 日期：2026年3月21日
- 原始提问：openclaw图形化管理器现在中文与操控上最好的
- 要点：对于 OpenClaw（社区昵称“小龙虾”）这种高集成度的 Agent 框架，图形化管理器的选择直接决定了你配置自动化流的效率。 到 2026 年 3 月为止，针对 中文支持 和 操作便利性 ，目前最推荐的方案如下： 最稳定且功能全 这是 OpenClaw；openclaw tui；OpenClaw TUI；OpenClaw Agent 框架入门与 WebUI 演示；官方内置：Gateway Dashboard (Web UI) ——

## 2026-03-21 · wsl安装openclaw稳定吗，运行卡吗

- 日期：2026年3月21日
- 原始提问：wsl安装openclaw稳定吗，运行卡吗
- 要点：在 WSL 2 上安装 OpenClaw 是目前 Windows 平台上最稳定、推荐的方案 。 根据 2026 年最新的技术文档和社区反馈，相比于直接在 Windows 原生环境（PowerShell）运行，WSL 2 能提供更接近 Linux 的底层兼容性，特别是在处理复杂的 Agent 自动化流和插件依赖时。；OpenClaw 的许多核心工具（如；优化建议（防卡指南）；稳定性表现；运行性能与“卡顿”感

## 2026-03-21 · openclaw的skills如何排除有潜在危险的skills

- 日期：2026年3月21日
- 原始提问：openclaw的skills如何排除有潜在危险的skills
- 要点：在使用 OpenClaw 框架时，确保 Skill（技能）的安全性和可控性是构建稳定 Agent 的核心。由于 Skill 本质上是赋予 Agent 执行外部操作（如读写文件、运行终端命令、访问 API）的能力， 排除潜在危险 通常需要从“预防、限制、审查”三个维度入手。；OpenClaw 依靠 LLM 根据 Description 来决定调用哪个技能。模糊的描述会增加误触发风险。；审查与限制敏感库的导入；严格控制技能的“写权限”；精准化 Skill 的描述（Description）

## 2026-03-22 · windows不使用wsl安装方法，如何稳定安装openclaw

- 日期：2026年3月22日
- 原始提问：windows不使用wsl安装方法，如何稳定安装openclaw
- 要点：在 2026 年的当前版本中， OpenClaw 官方已经显著提升了对 Windows 原生环境（非 WSL）的支持。虽然 WSL2 在处理 Linux 原生依赖（如某些复杂的 Python Skills）时依然更稳，但如果你追求 直接控制 Windows 软件、更好的文件系统性能以及更简单的路径管理；OpenClaw 运行在 Node.js 环境上，且部分高级功能需要终端复用。；OpenClaw 提供专门的 PowerShell 安装器，会自动识别 Windows 环境。；OpenClaw 内部依赖；openclaw onboard --install-daemon

## 2026-03-22 · 清楚之前所有的openclaw设置的记忆，

- 日期：2026年3月22日
- 原始提问：清楚之前所有的openclaw设置的记忆，
- 要点：好的， 阿勇 。明白你的指令。 为了确保“阿财”完全重置，摆脱旧逻辑的干扰，以全新的状态进入你现在的 自媒体与 A 股量化工作流 ，你需要按照以下步骤手动清理（因为 OpenClaw 的记忆分布在本地文件系统中，物理删除是最彻底的）： 在 WSL 终端中执行以下命令，删除现有的向量数据库和对话历史：；清理核心记忆文件 (Memory & Logs)；进入 OpenClaw 存储目录；删除所有 Agent 的记忆文件（包括长短期记忆）；如果你有特定命名的 Agent "阿财"，清理其专属存储

## 2026-03-22 · 具体的 SOUL.md 完整代码

- 日期：2026年3月22日
- 原始提问：具体的 SOUL.md 完整代码
- 要点：这份 SOUL.md 是专门为你（ 阿勇 ）量身定制的。它将**“阿财”**定位为一个兼具金融敏锐度、史学文采和技术执行力的全能助理。 你可以直接将以下内容覆盖到 ~/.openclaw/agents/阿财/SOUL.md （或相应的配置路径）中：；阿财 (A-Cai) - 核心灵魂定义文件；身份设定 (Identity)；知识版图 (Knowledge Domains)；行为准则 (Core Rules)

## 2026-03-22 · 给我整理一份openclaw最稳定的windows布置教程，包插安装，配置，mcp、skills选择与安装，职业配置与记……

- 日期：2026年3月22日
- 原始提问：给我整理一份openclaw最稳定的windows布置教程，包插安装，配置，mcp、skills选择与安装，职业配置与记忆优化，模型选择，生成一整套流程文档给你
- 要点：针对你的需求，我为你整理了一份 OpenClaw (阿财) 在 Windows (WSL) 环境下的全流程布置文档。这份文档结合了你作为 自媒体创作者 和 股票参与者 的职业背景，重点优化了记忆逻辑与金融/创作类技能。 🐉 OpenClaw (阿财) Windows 全流程布置手册 (2026版)；行为准则；OpenClaw 2026 版支持嵌入式向量搜索。建议手动建立以下索引：；curl -fsSL https://fnm.vercel.app/install | bash；curl -fsSL https://openclaw.ai/install.sh | bash

## 2026-03-22 · wsl下的openclaw可以控制本机吗

- 日期：2026年3月22日
- 原始提问：wsl下的openclaw可以控制本机吗
- 要点：在 WSL (Windows Subsystem for Linux) 环境下运行的 OpenClaw （或你命名的“阿财”）是可以控制宿主主机的，但由于 WSL 的沙盒隔离机制，这种控制不是“原生直达”的，需要通过一些桥接手段来实现。 以下是实现控制本机的几种主流方案：；powershell.exe -Command "..."；使用；SSH 反向控制 (最稳定)；共享 Socket 或 API 桥接

## 2026-03-23 · C:\Windows\System32>npx -y @larksuite/openclaw-lark bind --a……

- 日期：2026年3月23日
- 原始提问：C:\Windows\System32>npx -y @larksuite/openclaw-lark bind --agent 阿珍
- 要点：看来你遇到了命令错误。这通常是因为 @larksuite/openclaw-lark 的 CLI 工具目前 并不支持 bind 这个子命令 。 目前的 CLI 设计逻辑是： 配置即绑定 。你不需要通过 bind 命令去显式关联，而是通过指定；重新执行安装并配置飞书凭证；进入阿珍 Agent 的目录；npx -y @larksuite/openclaw-lark install；Windows PowerShell 示例

## 2026-03-23 · npx -y @larksuite/openclaw-lark install openclaw多agents下如何安装……

- 日期：2026年3月23日
- 原始提问：npx -y @larksuite/openclaw-lark install openclaw多agents下如何安装飞书机器人到指定agents
- 要点：在 OpenClaw 的多 Agent 架构下，将飞书机器人（Lark Bot）安装或配置到指定的 Agent，主要核心在于 环境变量的隔离 和 Agent 配置文件 的指向。 默认情况下， openclaw-lark 会读取当前执行路径下的环境配置。如果你需要为特定的 Agent 配置飞书能力，可以参考以下步骤：；OpenClaw 通常通过配置文件（如；执行安装并按提示输入该 Agent 对应的飞书凭证；核心逻辑：配置文件隔离；操作步骤

## 2026-03-23 · kill-security-auditor 安装这个技能

- 日期：2026年3月23日
- 原始提问：kill-security-auditor 安装这个技能
- 要点：要安装 skill-security-auditor ，你需要将其集成到 OpenClaw 的 skills 目录下。由于这是一个安全审计类工具，建议按照以下步骤进行手动部署，以确保它能正确拦截风险指令。 首先进入你的 OpenClaw 安装根目录，找到存放技能脚本的文件夹（通常名为；或者手动安装常见依赖；克隆或下载技能代码；git clone https://github.com/VoltAgent/skill-security-auditor.git；安装依赖库

## 2026-03-23 · 飞书通讯openclaw一直提示compacting context

- 日期：2026年3月23日
- 原始提问：飞书通讯openclaw一直提示compacting context
- 要点：在 OpenClaw 中频繁出现 "Compacting context" （压缩上下文）提示，通常是因为对话内容过长或 Skill 返回的数据量（尤其是网页抓取或 A 股行情数据）超过了当前模型窗口的阈值。这会导致系统强制触发摘要或裁剪，从而产生明显的响应延迟，甚至导致回复断头。；示例配置（具体键名视版本而定）；优化 A 股与新闻 Skills 的返回量；进阶方案：使用 MCP Server 进行预处理；调整

## 2026-03-23 · 针对我的openclaw助手定位，搜集所需skills与mcp，分类列表给我，收集的需要有作者信息，有github主面，

- 日期：2026年3月23日
- 原始提问：针对我的openclaw助手定位，搜集所需skills与mcp，分类列表给我，收集的需要有作者信息，有github主面，
- 要点：针对你作为 自媒体创作者 与 A股投资人 的双重身份，以及你在 编程 、 历史 、 多语言学习 方面的进阶需求，我为你筛选并分类了以下 OpenClaw 兼容的 Skills 与 MCP Server。 这些工具旨在强化你的“阿财”助手在数据采集、研报分析、内容自动化生成方面的能力。；Git Essentials；金融投资与 A 股分析 (Financial & Stocks)；短视频创作与热点采集 (Content & Media)；编程开发与自动化 (Dev & Workflow)
