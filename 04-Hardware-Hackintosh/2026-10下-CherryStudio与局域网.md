# 2026年10月（下） · 硬件 / 黑苹果归档

分类：04-Hardware-Hackintosh。本月下半部分（10月15日—10月25日），共 8 条对话，均已归档，无跳过。其中 10 月 15 日的两条 Cherry Studio 对话是递进关系（先讲三种场景，再专讲 127.0.0.1:23333 端口转发），均保留。

## 2026年10月15日：5600G + 32G 上 ollama run qwen3-vl:8b 可以运行吗

**原始提问（简写）：** ollama run qwen3-vl:8b 可以运行吗？5600G、32G 内存。

**要点总结：**
- 结论：完全可以运行，32GB 内存非常充裕，但受限于 5600G（纯 CPU + Vega 7 核显）算力与内存带宽，属于能稳跑、不爆内存，但识图等待时间偏长的状态。
- 占用：默认拉取 Q4_K_M 量化版，模型约 5.5GB，加上视觉编码器（ViT）和上下文缓存，总共只占 7GB–8.5GB 内存，不到 32GB 的三分之一。
- 速度（DDR4 双通道）：纯文字对话约 8–12 tokens/秒，接近人类正常阅读速度，完全可用；发图片识图首字等待需 15–40 秒（视图片分辨率而定），视觉编码器切图计算量极大，CPU 会满载一会儿才开始出字；识图后文字输出约 5–9 tokens/秒。
- 提速技巧一：换用同系列更小版本，速度翻倍——qwen3-vl:4b 占用仅 3GB 出头，识图等待可缩短到 5–10 秒以内，输出可达 15–20 tokens/秒；还有 qwen3-vl:2b 极速轻量版。
- 提速技巧二：发图前控制图片大小——只截核心区域，长边控制在 768px–1080px 以内，识图响应能直接快 3 倍以上；直接扔 4K 手机原图或全屏长截图会被切成成百上千个视觉 Token，5600G 算起来非常吃力。
- 提速技巧三：开启 Vulkan 核显加速（Windows、Linux 下）——在系统环境变量里加 OLLAMA_VULKAN=1 并重启 Ollama，可把最耗时的看图阶段交给 Vega 7 核显分担；黑苹果 macOS 环境忽略此条，NootedRed 驱动下跑 Metal 计算不如直接用 CPU 稳。
- 若有闲置独显（如 GTX 1080 Ti 11G 或 RTX 3060），插到这台主机上跑 Windows、Linux，5.5GB 权重会 100% 塞进独显显存，识图等待可从 30 秒缩短到 1–2 秒，文字生成可达 35–45 tokens/秒。

## 2026年10月15日：macOS 上如何让局域网电脑调用本机的 Cherry Studio

**原始提问（简写）：** macOS 上现在如何让局域网电脑调用本机的 Cherry Studio？

**要点总结：**
- 分三种场景：场景 A 调用 Cherry Studio 里配好的所有模型接口（通过新版自带的 API 网关）；场景 B 直接调用这台 Mac 上 Ollama 跑的本地模型；场景 C 多台电脑共享 Cherry Studio 里的本地知识库和配置。
- 场景 A：打开 Cherry Studio → 左下角设置 → 左侧菜单找到 API 网关（或开发者工具下的 API 网关），确认端口（比如 23333）、复制页面生成的 API 密钥（原文中密钥值已略去），点启动，状态变为运行中；网关默认仅监听本机 127.0.0.1，界面上有“允许局域网访问、监听 0.0.0.0”开关直接勾选并重启网关，若界面锁死仅限本机，可用 macOS 自带的 nc 或 Python、SSH 做轻量级端口转发，如 ssh -g -L 0.0.0.0:23334:127.0.0.1:23333 localhost -N（需在系统设置 → 通用 → 共享里开启远程登录）；局域网其他电脑把 API 地址填为 http://Mac局域网IP:端口/v1（如 192.168.1.88），API 密钥粘贴网关密钥。
- 场景 B：Mac 终端执行 launchctl setenv OLLAMA_HOST "0.0.0.0" 和 launchctl setenv OLLAMA_ORIGINS "*"，退出 Ollama 后重新打开；局域网其他电脑在 Cherry Studio 的设置 → 模型服务 → Ollama 里，把 API 地址从 http://localhost:11434 改为 http://Mac局域网IP:11434，点管理即可看到并调用这台 Mac 上已下好的所有 Ollama 模型。
- 场景 C：Cherry Studio 是纯桌面客户端，知识库保存在本机硬盘，API 网关只转发模型接口，不支持直接通过 HTTP API 远程查询内置知识库；解法一是多机装 Cherry Studio + 局域网 WebDAV、局域网共享同步，在 Mac 的设置 → 数据设置 → WebDAV 备份、同步里开启自动同步，另一台电脑点恢复、同步即可用同一套配置和知识库；解法二是改用自带网页服务器的知识库（如 Open WebUI、AnythingLLM Docker 版），局域网其他电脑直接用浏览器打开 http://Mac局域网IP:3000 就能用。
- 查 Mac 局域网 IP：按住 Option 键点击顶部菜单栏 Wi-Fi 图标，记下 IP 地址。

## 2026年10月15日：局域网访问 macOS 里 Cherry Studio 的 127.0.0.1:23333 服务，如何开放访问

**原始提问（简写）：** 局域网访问 macOS 里面的 Cherry Studio（127.0.0.1:23333）服务，如何开放访问？（与上一条递进，专讲端口转发）

**要点总结：**
- 原因：Cherry Studio 内置服务默认写死只监听本机回环地址 127.0.0.1:23333，局域网其他电脑直接访问 Mac 的 IP（如 192.168.x.x:23333）会被直接拒绝连接。
- 方案一（最推荐，macOS 原生免安装）：确认 Cherry Studio 内部服务已启动，打开 Mac 终端，用系统自带的 python3 运行一段轻量级 TCP 端口转发桥，把局域网的 23334 端口映射到本机 127.0.0.1:23333；终端提示转发已启动后保持窗口不要关闭，或在命令末尾加 & 放入后台；局域网其他电脑把 Base URL 填为 http://Mac局域网IP:23334/v1。
- 方案二（后台常驻）：用 nohup 把上述转发命令放后台静默运行，或装 Homebrew 后执行 brew install socat，再运行 nohup socat TCP-LISTEN:23334,bind=0.0.0.0,fork,reuseaddr TCP:127.0.0.1:23333，把 23334 转发到 23333。
- 验证与防火墙排查：先检查 Cherry Studio 的设置 → API 网关（或 MCP、本地服务设置）里有无“允许局域网访问”或把监听地址从 127.0.0.1 下拉切换为 0.0.0.0 的选项，有则直接改成 0.0.0.0，用 23333 端口访问即可；首次在终端运行转发命令时，macOS 15.8.1 可能弹出“是否允许 python3 接受传入网络连接？”，务必点允许。

## 2026年10月18日：主板开机线排序

**原始提问（简写）：** 主板开机线排序。

**要点总结：**
- 绝大多数家用台式机主板（华硕、微星、技嘉、华擎等）前面板跳线插座标为 JFP1 或 F_PANEL，普遍遵循标准 9 针布局（双排 10 针脚位，缺 1 针防呆），以缺针空脚位在右上角为基准。
- 上排 4 针：电源灯 +、电源灯 -、开机键（PWR SW）、空脚（缺针）；下排 5 针：硬盘灯 +、硬盘灯 -、重启键（RESET）、保留、接地。
- 开机键（POWER SW 或 PWR_BTN，上排 3、4 脚，缺针旁两根）与重启键（RESET SW 或 RST，下排 3、4 脚，开机键正下方）本质是瞬间导通开关，不分正负极，短接即触发；电源指示灯（POWER LED 或 PLED，上排 1、2 脚）与硬盘活动灯（HDD LED 或 HD，下排 1、2 脚）区分正负极，通常左正右负。
- 插线技巧：机箱线通常彩色、带标记线为正极（+），白色、黑色线为负极（-）；端子标有 + 和 - 直接按板载对应插入，接反灯不亮，调换方向即可，不会损坏硬件；排线头单面印有字母（如 POWER SW），通常字母印刷面朝外（上排字朝上、下排字朝下）插入。
- 裸机开机排查：机箱开关故障或裸机测试时，用一字螺丝刀轻轻触碰短接上排 3、4 脚（POWER SW 对应的两根针脚）1 秒即可开机点亮。
- 例外：联想、戴尔、惠普等品牌商用整机主板可能采用定制 11 针或 14 针私有跳线接口，需以主板表面丝印或机型服务手册针脚定义为准。

## 2026年10月20日：Windows 访问局域网 macOS 共享速度很慢，480P 视频播放都卡

**原始提问（简写）：** Windows 访问局域网的 macOS 共享速度很慢，480P 的影版播放都卡。

**要点总结：**
- 最常见原因：macOS 默认强制开启 SMB 数据包签名校验（每个数据包都要 CPU 握手验证），以及 Windows 的 SMB 客户端流量节流机制和网卡硬件卸载（Offload）冲突。
- 修复一（最核心）：关闭 macOS 的 SMB 数据包签名——Mac 终端用 sudo nano /etc/nsmb.conf 写入 [default]、signing_required=no、streams=yes、notify_off=yes、port445=no_netbios，保存退出后在系统设置 → 通用 → 共享里把文件共享开关关闭 5 秒再重新打开；验证：Windows 端断开原有映射驱动器，重新通过 \\Mac的IP地址 访问并复制几百 MB 视频，速度应从几百 KB/s 恢复到 30MB/s–100MB/s 以上。
- 修复二：解除 Windows 端 SMB 客户端限速与签名——以管理员身份打开 PowerShell，运行 Set-SmbClientConfiguration -RequireSecuritySignature $false -EnableSecuritySignature $false -Force 和 Set-SmbClientConfiguration -EnableBandwidthThrottling 0 -EnableLargeMtu 1 -Force；再运行 Stop-Service WebClient -Force 和 Set-Service WebClient -StartupType Disabled，防 Windows 把局域网路径误判并用超慢的 WebDAV 协议加载。
- 修复三：关闭 Windows 网卡的大量传送减负（LSO）——按 Win+R 输入 ncpa.cpl，右键网卡 → 属性 → 配置 → 高级，把“大量传送减负 v2 (IPv4)”和“大量传送减负 v2 (IPv6)”都改为已禁用，网络会短暂断开 2 秒后自动重连；部分千兆、2.5G 网卡（尤其 Realtek 和部分 Intel 网卡）在处理跨系统 SMB 数据帧时硬件分片校验会丢包重传，导致视频一卡一卡。
- 兜底：用 IP 地址而非主机名连接（如 \\192.168.1.100，不要用 \\MacBook-Pro.local，mDNS 解析偶尔会引发严重延迟）；换 PotPlayer 或 VLC 播放，并在播放器设置里把网络流缓冲调大，Windows 自带媒体播放器对 SMB 网络流的预读缓冲极小。

## 2026年10月20日：RX 640 与 W4100，哪个装黑苹果 26 版本最好

**原始提问（简写）：** RX 640 与 W4100，哪个安装黑苹果 26 版本最好？

**要点总结：**
- 结论：RX 640 毫无疑问远胜于 FirePro W4100。
- 对比：RX 640 为 Polaris 23（Lexa 或 Baffin 核心）、GCN 4.0、4GB GDDR5，macOS 26 底层仍保留 Polaris 驱动支持，只需在 OpenCore 里配置仿冒设备 ID（或刷 RX 550X 固件），原生支持新版 Metal 渲染，UI 动画流畅，支持 HEVC 硬解，可直接跟随小版本升级；W4100 为 Cape Verde 核心、GCN 1.0、2GB GDDR5，macOS 26 早已彻底移除原生驱动（自 Monterey 12 起被砍），必须解除 SIP 并依赖 OCLP 3.0+ 强行打 Root Patch 根补丁，UI 掉帧明显，部分依赖新指令集的应用会闪退，每次系统小更新都会导致黑屏、失去加速，需重新打补丁。
- RX 640 驱动逻辑（Lexa 仿冒）：市面拆机刀卡 RX 640（如戴尔 OEM 版）大多为 Lexa 核心（Device ID 通常为 6981 或 699F），少部分为 Baffin 核心；苹果原生不支持 Lexa 的 ID，但它与原生支持的 Baffin（如 RX 550X、Pro 555X，ID 为 67FF）同属 Polaris 架构，只需在 OpenCore 的 DeviceProperties 里注入 Fake ID 仿冒代码配合 SSDT，即可直接调用系统自带原生驱动，实现免补丁硬件加速。
- macOS 26 避坑一：WhateverGreen.kext 在 macOS 26 下存在 AMD 显示接口修补冲突，极易在引导时引发 Kernel Panic 或黑屏；若为 Baffin 核心 RX 640（或已刷修改版 VBIOS 伪装成 67FF），建议直接禁用、移除 WhateverGreen；若必须保留 WEG 给未刷 BIOS 的 Lexa 核心做 device-id 仿冒，务必用针对 macOS 26 编译的最新 Beta 版 Lilu 与 WEG，或改用 SSDT 配合 ACPI 路径直接注入 compatible 属性（pci1002,67ff）绕过 WEG。
- 避坑二：SMBIOS 机型严格限制，macOS 26 仅支持极少数末代 Intel 机型，config.plist 里务必把 SMBIOS 设为 MacPro7,1 或 iMac20,1、iMac20,2，老旧机型代号会被安装程序直接拦截报错。
- 避坑三：macOS 26 彻底删除了 AppleHDA.kext，传统 AppleALC.kext 直接失效，主板后面 3.5mm 音频孔默认没有声音；解决方法是直接通过 RX 640 的 DP、MiniDP 接口输出数字音频（显示器自带音箱或外接音频分离器，走显卡 HDMI、DP 音频通道，不受影响），若必须用主板音频孔，需降级 SIP 后用 OCLP 重新注入 AppleHDA，或改用 VoodooHDA、USB 免驱声卡。

## 2026年10月20日：还有比较省心节能的显卡推荐吗

**原始提问（简写）：** 还有比较省心节能的显卡推荐吗？（接上一条 RX 640 与 W4100 的讨论；本条原文较短，仅含 WX 4100 部分，按原文整理）

**要点总结：**
- 选卡原则：追求在 macOS 26（Tahoe）下既省心（原生免驱、无需仿冒 ID 或打 OCLP 补丁）又节能（低功耗、免外接供电或支持风扇停转），要避开需伪装 ID 的 Lexa 核心，直接选原生 Baffin 核心（Polaris 架构）或 Navi 23 核心（RDNA 2 架构）。
- 50W 免外接供电半高刀卡首选：Radeon Pro WX 4100（注意带 WX，不是老旧的 W4100），采用原生 Baffin 核心（Device ID 为 67C4），macOS 26 原生内置驱动，无需像 RX 640 那样仿冒 ID 或刷 VBIOS，插上即可直接调用硬件加速；最大功耗仅 50W，无需外接供电，搭载 AMD ZeroCore 技术，待机功耗极低。

## 2026年10月25日：gpu-unlock 猎奇视频制作方案

**原始提问（简写）：** https://github.com/Zagitta/gpu-unlock 这是破解 NVIDIA 显卡算力的项目，Windows 下也有方案，我来做一个猎奇视频，让大家知道这个项目，按排一下视频制作方案。

**要点总结：**
- 定位：B 站、YouTube 等平台中短视频，时长约 4–6 分钟，赛博黑客风 + 硬核揭秘 + 猎奇悬疑；核心卖点是不刷 BIOS、不改硬件，仅靠引导期寄存器介入，让消费级 RTX 30、40 系的 FP16、BF16 AI 算力飙升近 80%–100%（如 3090 Ti 的 BF16 从约 87 TFLOPS 冲到 157 TFLOPS）。
- 建议标题：《黄仁勋急了！一行代码白嫖一倍算力？GitHub 封神项目实测》《老黄藏了 4 年的性能封印，被这群黑客彻底解开了！》《千万别买二手 3090！因为现在所有人都在用这个“外挂”跑大模型…》；封面主视觉为一张显卡（如 3090）被绿色黑客锁链解封，伴随火焰、超频特效，文案为“算力翻倍？”“纯免费解锁”“老黄刀法失效”。
- 分镜大纲：00:00–00:35 黄金开头猎奇悬念（跑分曲线飙升、二手 3090 价格异动、GitHub Star 暴涨）；00:35–01:30 项目起底（消费卡与专业卡同核心架构如 GA102，但指令发射速率被固件限制；gpu-unlock 不是传统挖矿 LHR 破解，而是通过 Linux 内核模块及 Windows 引导加载方案，在驱动绑定显卡前改写 speed selectors，释放 Tensor Core 真实吞吐）；01:30–03:00 实机对比（分屏对比解锁前、后，Dense GEMM 测试、大模型加载速度快 20%–30%，功耗仪从 350W 飙至 450W 功耗墙）；03:00–04:15 Windows 与 Linux 实操避坑（Linux 下 DKMS、initramfs 流程，Windows 下特殊引导器加载驱动前机制，红字警示）；04:15–05:00 深度升华（二手市场与博弈，NVIDIA 区分专业卡与游戏卡的利润壁垒）。
- 制作细节：展示解锁一瞬间用黑客终端滚动代码配合“叮”一声金属断裂特效音，把寄存器覆写视觉化；柱状图用赛博朋克风格动态增长条，让 87 TFLOPS 涨至 157 TFLOPS 的视觉冲击最大化；务必讲清楚游戏性能几乎没变化，主要解锁的是 BF16、TF32 等大模型深度学习矩阵乘法（GEMM）吞吐，避免游戏玩家误解。
- 免责与合规声明：猎奇视频最容易引发观众盲目模仿导致硬件损坏，需在屏幕底部常驻小字，说明项目涉及底层寄存器改动，可能伴随高功耗、过热及硬件损坏风险，本视频仅做技术原理探讨与科普，请勿轻易实机尝试；潜在代价包括供电模块过载、显存、核心极高温度、驱动稳定性崩溃、甚至显卡脱保与物理烧毁。
