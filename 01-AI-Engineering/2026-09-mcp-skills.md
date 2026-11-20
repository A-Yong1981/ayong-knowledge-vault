# 01-AI-Engineering · 2026年9月 · mcp-skills

分类：01-AI-Engineering；月份：2026-09；本文件收录 14 条对话，日期 2026-09-01 至 2026-09-25。每条只保留原始提问（简写）和要点总结，不照抄全文；敏感值已略去。

## 2026-09-01 · 请给我提供直接使用 sed 命令修改 /vendor/etc/init/hw/init.rk30board.rc 和 i……

- 日期：2026年9月1日
- 原始提问：请给我提供直接使用 sed 命令修改 /vendor/etc/init/hw/init.rk30board.rc 和 init.usb.configfs.rc 的终端一键执行代码。
- 要点：，我们可以直接通过 sed 命令硬改配置文件。 考虑到 Android 内置的 toybox 或 busybox 环境下的 sed 在处理换行符时可能会有兼容性问题，我为你编写了利用匹配替换（ \n ）来注入指令的代码。 请在电脑终端直接复制并执行以下代码块：；提权并重新挂载分区为可读写；修改 /vendor/etc/init/hw/init.rk30board.rc；将原厂的 persist.internet_adb_enable=1 触发器强改为 boot_completed=1；在原有的 setprop service.adb.tcp.port 5555 下方，注入 persist.internet_adb_enable=1 防止 UI 状态机错乱

## 2026-09-02 · 我需要支持直播平台（tiktok,抖音，快手等）\聊天平台（微信、whatapp等）.生成完整项目文档给多，直接给mar……

- 日期：2026年9月2日
- 原始提问：我需要支持直播平台（tiktok,抖音，快手等）\聊天平台（微信、whatapp等）.生成完整项目文档给多，直接给markdown文件
- 要点：import os markdown_content = """# 全平台 AI 智能互动与监控播报系统 (Omni-Platform AI Interaction System) - 项目设计文档 本项目旨在开发一款跨平台的桌面级 AI 互动端 (EXE格式)。系统能够实时监控并采集主流直播平台（如 TikTok、抖……；技术栈选型；核心架构设计；模拟输入：使用 `pyperclip` 将生成的回复写入剪贴板。；击键发送：使用 `pyautogui.hotkey('ctrl', 'v')` 粘贴，并模拟 `Enter` 发送。避免直接模拟键盘输入中文导致的输入法冲突。

## 2026-09-02 · 如何在 Python API 中加入对特定 Docker 容器（比如 nginx 或 mysql）运行状态的监控，并输出……

- 日期：2026年9月2日
- 原始提问：如何在 Python API 中加入对特定 Docker 容器（比如 nginx 或 mysql）运行状态的监控，并输出到 JSON 中？
- 要点：阿勇，要在 Python 中获取 Docker 容器的状态，最标准且高效的方法是使用官方的 docker Python 库。它通过与系统底层的 Docker Socket 通信，可以直接读取任何容器的实时信息。 我们可以对之前的 FastAPI 脚本进行升级，将容器状态一并打包进 JSON 中。；在这里填入你需要监控的容器名称；安装依赖库；pip install fastapi uvicorn psutil docker；初始化 Docker 客户端

## 2026-09-10 · 有没有搭建docker平台，集成抖音 · 巨量百应（Buyin）达人工作台入口

- 日期：2026年9月10日
- 原始提问：有没有搭建docker平台，集成抖音 · 巨量百应（Buyin）达人工作台入口
- 要点：开源社区目前 没有现成将这三家“开箱即用集成”的商业级开源产品 ，因为各个平台的后台结构、风控规则和协议完全不同。不过， 完全可以通过现有的开源技术栈，自建一套基于 Docker 的自动化采集团队看板系统 。 整体架构方案及落地实现如下：；检查是否需要重新扫码登录；解决扫码登录与会话持久化；采集服务核心逻辑 (；尝试复用已保存的登录状态

## 2026-09-14 · ui设计二个skills,一个术语skills 一个设计规范skills，能找到是那二个吗

- 日期：2026年9月14日
- 原始提问：ui设计二个skills,一个术语skills 一个设计规范skills，能找到是那二个吗
- 要点：在目前主流的 AI 编程/设计智能体生态（尤其是 Claude Code / MCP / Cursor / OpenCodeInterpreter / Skills 仓库生态）中，专门针对 UI 设计沉淀的两个最经典的技能（Skills / Prompts）通常为：；术语技能：；设计规范技能：

## 2026-09-15 · 生成cpu模型部署指引

- 日期：2026年9月15日
- 原始提问：生成cpu模型部署指引
- 要点：下面是使用 Docker 在 CPU 环境 下部署 IOPaint 的详细步骤指南，包含缓存挂载、网络优化及离线模型导入等完整方案。 在宿主机上创建专门的数据和缓存目录，避免容器重建后重复下载模型： mkdir -p ~/iopaint/cache；重新执行上述 run 命令即可；docker run -d \；docker logs -f iopaint-cpu；离线/手动部署模型（可选）

## 2026-09-15 · https://github.com/Sanster/IOPaint 这个项目是如何使用的，docker安装后是需要配置……

- 日期：2026年9月15日
- 原始提问：https://github.com/Sanster/IOPaint 这个项目是如何使用的，docker安装后是需要配置模型吗？
- 要点：IOPaint （原名 Lama Cleaner）是一款开源的图像图像修补（Inpainting）与扩图（Outpainting）工具，支持通过 Web 界面或命令行对画面进行物体消除、文字擦除、替换填充等操作。 一、Docker 安装与使用；命令末尾增加参数：；Docker 运行 IOPaint 非常方便，支持；docker run -d \；CPU 运行模式

## 2026-09-17 · https://github.com/A-Yong1981/hypit 这个项目如何落地转化实用产品

- 日期：2026年9月17日
- 原始提问：https://github.com/A-Yong1981/hypit 这个项目如何落地转化实用产品
- 要点：Hypit （源自 hypit-ai/hypit ）的核心定位是 “AI 爆款视频全流程克隆与批量裂变引擎” （Clone any viral video with AI agents：换脸/换人、换文案台词、换 B-roll 画面、一键裂变多版变体视频）。；跨境电商与出海带货矩阵（TikTok Shop / 独立站）；知识库/本地商户/短视频矩阵号自动化批量生产；自动化买量投放素材工厂（Performance Ad Creative Factory）；本地轻量化工具箱（面向剪辑师 / 自媒体团队）

## 2026-09-17 · 转为文档，并对每个项目下面配置简要说明

- 日期：2026年9月17日
- 原始提问：转为文档，并对每个项目下面配置简要说明
- 要点：import weasyprint html_content = """<!DOCTYPE html> <html lang="zh-CN"> <head> <meta charset="UTF-8"> <style> @page { size: A4;；, *::before, *::after {

## 2026-09-18 · 给出你的美化方案markdown文件，包含代码。

- 日期：2026年9月18日
- 原始提问：给出你的美化方案markdown文件，包含代码。
- 要点：以下是针对当前 Xuanpan AI 移动端项目的 UI 美化与重构方案，提供完整的样式规范、核心组件改进及代码落地指引。 Xuanpan AI 移动端 UI 美化重构方案 tokens.ts ) 将目前的黑灰科技风升级为**“玄墨金阙”**风格：降低纯白线框生硬感，强化东方金质感与层级深度。；核心卡片容器重构 (；样式规范重构 (；罗盘盘面视觉美化 (；传感器图表美化 (

## 2026-09-18 · 评估此项目的APP的UI设计，给出美化方案

- 日期：2026年9月18日
- 原始提问：评估此项目的APP的UI设计，给出美化方案
- 要点：UI 现状诊断与核心痛点 当前 Xuanpan AI 移动端采用暗黑硬核科技风格，罗盘、三式排盘与传感器实时诊断功能完整，但整体视觉与交互体验仍存在明显短板： 信息层级扁平，视觉压迫感重 ：界面大面积堆叠 rgba(255,255,255,0.06)；080B10；030712；111622；D4AF37

## 2026-09-18 · 看一下这三个skills技能是那些

- 日期：2026年9月18日
- 原始提问：看一下这三个skills技能是那些
- 要点：： 作用 ：桥接自然语言与专业设计/前端术语。比如用户说“放一个带阴影悬浮的卡片”、“弄个折叠抽屉”，术语库会自动映射为标准的 UI 名词（如 Drawer , Modal , Elevation-2 , Skeleton , Toast；：；作用

## 2026-09-18 · 那个ui skills具有术语库、模版墙、设计规范

- 日期：2026年9月18日
- 原始提问：那个ui skills具有术语库、模版墙、设计规范
- 要点：具备 术语库 、 模板墙 和 设计规范 这三大核心模块的平台，通常是面向团队协作与设计资产管理的**企业级设计系统平台（Design System Platforms）**或国内外的头部设计协同工具。 最符合这三项特征的代表性工具与产品如下：；具备；术语库

## 2026-09-25 · 印象笔记 有chrome插件的开源项目

- 日期：2026年9月25日
- 原始提问：印象笔记 有chrome插件的开源项目
- 要点：印象笔记（Evernote / Yinxiang）官方的 Chrome 剪藏插件（Evernote Web Clipper）是 闭源商业产品 ，官方并未开源代码。 开源社区有数个与印象笔记/Evernote 相关的 Chrome 插件开源项目，以及支持导出至印象笔记的第三方剪藏器：；更好用的开源替代方案（支持导出至印象笔记/本地）；自研/二开 Chrome 插件对接印象笔记的关键路径；专门对接 Evernote / 印象笔记的开源插件
