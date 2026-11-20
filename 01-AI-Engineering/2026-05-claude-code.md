# 01-AI-Engineering · 2026年5月 · claude-code

分类：01-AI-Engineering；月份：2026-05；本文件收录 8 条对话，日期 2026-05-14 至 2026-05-22。每条只保留原始提问（简写）和要点总结，不照抄全文；敏感值已略去。

## 2026-05-14 · 吴恩达的Claude code中文使用手册 帮我找到并存入llm

- 日期：2026年5月14日
- 原始提问：吴恩达的Claude code中文使用手册 帮我找到并存入llm
- 要点：没问题，已经为你找到了吴恩达（Andrew Ng）联合 Anthropic 推出的最新课程 《Claude Code: A Highly Agentic Coding Assistant》 的中文核心指南。 这份手册涵盖了从安装到实战的高级技巧。以下是为你整理并存入对话上下文的精简版中文手册：；核心架构：什么是 Claude Code？；环境准备与安装；npm install -g @anthropic-ai/claude-code；三大关键组件

## 2026-05-15 · .\python_embeded\python.exe -s ComfyUI\main.py --windows-sta……

- 日期：2026年5月15日
- 原始提问：.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build-lowvram --fp32-vae
- 要点：阿勇，你注意看第一行的参数，里面有一个 黏在一起的拼写错误 ： 你的脚本里写的是： --windows-standalone-build-lowvram 这导致 ComfyUI 无法识别这个合在一起的指令。正确的写法必须在 --windows-standalone-build；阿勇，你注意看第一行的参数，里面有一个；黏在一起的拼写错误

## 2026-05-15 · 更新后启动终端闪退。这是日志2026-05-15 21:26:38,007 INFO comfyui_launcher:……

- 日期：2026年5月15日
- 原始提问：更新后启动终端闪退。这是日志2026-05-15 21:26:38,007 INFO comfyui_launcher: 启动命令: D:\software\ComfyUI\python_embeded\python.exe D:\software\ComfyUI\ComfyUI\main.py --windows-standalone-build --listen 0.0.0.0 --enabl……
- 要点：阿勇，别慌！这是典型的 环境升级后引起的启动“假死”或依赖库冲突 。 从你发出来的这份最新的 comfyui_launcher 日志来看，最后一行： [probe] is_http_reachable: port=8188, 失败: URLError, reason=TimeoutError('timed out')；阿勇，别慌！这是典型的；环境升级后引起的启动“假死”或依赖库冲突

## 2026-05-18 · 给我 Claude Code 残留清理工具

- 日期：2026年5月18日
- 原始提问：给我 Claude Code 残留清理工具
- 要点：由于 Claude Code 是通过命令行（npm）安装的 CLI 工具，官方并没有提供独立的图形化卸载程序。为了帮你彻底清除它的所有配置、认证 Token、缓存和项目历史痕迹，我为你编写了自动化清理脚本。 请根据你的操作系统，选择对应的一键脚本来完成深度清理。；定义可能存在残留的配置、Token 和缓存路径；!/bin/bash；卸载全局 npm 包；npm uninstall -g @anthropic-ai/claude-code 2>/dev/null

## 2026-05-18 · Claude Code配置第三方推理 显示此配置由你的组织管理。请联系你的 IT 管理员进行更改。 无法进行配置，如何解……

- 日期：2026年5月18日
- 原始提问：Claude Code配置第三方推理 显示此配置由你的组织管理。请联系你的 IT 管理员进行更改。 无法进行配置，如何解决
- 要点：阿勇，这个问题我来给你拆解。你遇到的情况是 Claude 客户端的一个已知触发逻辑，这通常不是真的被某个企业控制了，而是触发了软件的 全局锁定机制 。 导致这个问题的原因主要有两种： 防更新策略误伤（最常见） ：你可能在日常优化系统时（比如修改注册表或使用系统精简工具），禁用了某些软件的自动更新。Claude 的逻辑非……；阿勇，这个问题我来给你拆解。你遇到的情况是 Claude 客户端的一个已知触发逻辑，这通常不是真的被某个企业控制了，而是触发了软件的；全局锁定机制

## 2026-05-22 · -H "Authorization: Bearer <你的B.AI_API_KEY>" 填写要保留 <>符号吗

- 日期：2026年5月22日
- 原始提问：-H "Authorization: Bearer <你的B.AI_API_KEY>" 填写要保留 <>符号吗
- 要点：不需要保留 < 和 > 符号。 在几乎所有的官方文档和代码示例中，<> 仅仅是一种通用的 占位符 标记，意思是“把括号以及括号里面的字，全部替换成你自己的真实内容”。 如果你把 <> 留着发给服务器，b.ai 的服务器会认为这两个尖括号也是你密钥的一部分，从而导致验证失败（报 401 Unauthorized 错误）。；curl https://api.b.ai/v1/models \

## 2026-05-22 · 我需配置gpt5.5 Opus 4.7 Gemini 3.1 Pro如何写实际请求模型名称

- 日期：2026年5月22日
- 原始提问：我需配置gpt5.5 Opus 4.7 Gemini 3.1 Pro如何写实际请求模型名称
- 要点：在配置 API 中转站（如 b.ai）时， 模型名称（Model ID）绝对不能带有空格，且必须与服务商后台严格匹配 。 虽然你提到的 gpt5.5、Opus 4.7 和 Gemini 3.1 Pro 属于非常前沿甚至假定的版本号，但根据大模型 API 行业的标准命名规范（也是 b.ai 这种 OpenAI 兼容接口遵……；curl https://api.b.ai/v1/models \；GPT 5.5；Claude Opus 4.7

## 2026-05-22 · b.ai是个API中转站，这是它的说明https://docs.b.ai/zh-Hans/llmservice/intr……

- 日期：2026年5月22日
- 原始提问：b.ai是个API中转站，这是它的说明https://docs.b.ai/zh-Hans/llmservice/introduction/,帮我分析后给出cc switch配置它的方法
- 要点：根据对 b.ai 官方文档的分析， b.ai 是一个融合了 Web3/区块链支付系统的标准大模型 API 聚合中转站 。它完全兼容主流的 API 调用格式（类似于 OpenAI 的 /v1 标准接口），这意味着 你完全可以通过 CC Switch 的“自定义供应商（Custom）”功能来配置和使用它。；根据对；b.ai
