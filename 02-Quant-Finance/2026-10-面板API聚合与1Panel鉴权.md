# 2026年10月：面板 API 聚合与 1Panel 鉴权

分类：02-Quant-Finance（股票、财经、彩票推演、币安、挖矿等）
来源：Gemini 历史对话归档整理。本文件为要点总结，不是全文照抄。
说明：本分类内容为历史对话归档，不构成投资建议。本条实际内容为服务器面板 API 对接，原分类中归入本类，已按原文保留。

## 2026年10月20日

### 原始提问（简写）
ward、wger、Dashy、Glance 等聚合拉取 Go、TS、Python 轻量化数据模型与面板 API 适配，内置对各类面板（如 1Panel、aaPanel、Portainer 等）开放 API 的鉴权对接规范。哪个是调用 1Panel 面板 API 进行对接的？

### 要点总结
先做技术澄清：ward、wger、Dashy、Glance 这四个项目主要用于提供通用 API 聚合框架与 Portainer 等组件的对接规范，它们本身并没有原生内置 1Panel 专属的动态签名插件，原因是 1Panel 的 API 每次请求都需要用当前时间戳计算一次动态签名，而 Glance 与 Dashy 的配置文件只支持静态 Header。四个项目的实际定位：Dashy（Lissy93/dashy，TS/Vue）与 Glance（glanceapp/glance，Go）原生内置 Portainer、Proxmox、Glances、cAdvisor 等 API 对接组件，并提供 custom-api 动态渲染框架；Ward（B-Software/Ward）为轻量化服务器状态看板，提供极简的系统指标数据模型参考；此前顺带写出的 wger 是笔误，本意是指面板聚合网关如 Homepage（gethomepage/homepage）。真正原生实现 1Panel API 鉴权与调用的开源项目：GitHub 上最成熟、可直接复用鉴权、主机监控、Docker 容器与 SSH 或 Fail2ban 审计代码的项目有三个，详见原文。1Panel 的鉴权方式为动态签名，密钥值已略去。
