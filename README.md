<p align="center">
  <strong>Agent Infrastructure · Heterogeneous AI Systems · Developer Tools</strong>
</p>

<p align="center">
  <img width="800" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&pause=1200&center=true&vCenter=true&width=800&lines=Agent+Sandboxes+%C2%B7+Local-First+Runtimes+%C2%B7+GPU%2FNPU+Kernels;Build+verifiable+systems+where+humans+keep+control" alt="Typing Intro" />
</p>

<h1 align="center">小云</h1>

<p align="center">
  <strong>FDE (Forward Deployed Engineer)</strong> · <strong>Agent Runtime &amp; AI Infra Builder</strong> · <strong>Open-Source Contributor</strong><br />
  专注构建<strong>边界清晰、默认安全、人始终保有最终控制权</strong>的 Agent 执行环境与高性能推理底座。
</p>

<p align="center">
  <a href="https://xy200303.github.io/"><img src="https://img.shields.io/badge/Homepage-xy200303.github.io-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Homepage" /></a>
  <a href="https://blog.csdn.net/m0_73370855?type=blog"><img src="https://img.shields.io/badge/CSDN-11.7k%2B%20Followers%20%C2%B7%20219k%2B%20Views-FC5531?style=for-the-badge" alt="CSDN" /></a>
  <a href="https://space.bilibili.com/319065773"><img src="https://img.shields.io/badge/Bilibili-_极客小云_-FB7299?style=for-the-badge&logo=bilibili&logoColor=white" alt="Bilibili" /></a>
  <a href="https://orcid.org/0009-0008-4777-304X"><img src="https://img.shields.io/badge/ORCID-0009--0008--4777--304X-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
</p>

<p align="center">
  <a href="https://hub.docker.com/u/xy200303"><img src="https://img.shields.io/badge/Docker%20Hub-xy200303-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Hub" /></a>
  <a href="https://www.npmjs.com/~dev_xiaoyun"><img src="https://img.shields.io/badge/npm-@dev__xiaoyun-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm" /></a>
  <a href="https://pypi.org/user/xiaoyun2003/"><img src="https://img.shields.io/badge/PyPI-xiaoyun2003-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <img src="https://komarev.com/ghpvc/?username=xy200303&label=Profile+Views&color=0e75b6&style=flat-square" alt="Profile Views" />
</p>

---

## 关于我 | About Me

日常主要使用 `Go`、`Python`、`TypeScript` 与 `C++ / CUDA / Triton`。工作重心在两条线：

- **企业现场落地（FDE）**：把大模型与智能体接进真实业务系统，明确读写权限与人机确认边界，交付可核验的行业系统。
- **基础设施自研与上游开源**：围绕代码沙箱、隔离浏览器、远程终端/桌面、多协议流式网关以及国产 GPU/NPU 推理内核持续造轮子并向上游回馈补丁——从最小复现和边界条件切入，补齐实现、回归测试与可复现文档。

**近期里程碑（截至 2026.12.23）**：
- 🏆 **腾讯犀牛鸟开源人才培养计划 2026（TDesign 方向）第一名** ｜ **FlagOS 开放计算全球挑战赛（赛季二 · 赛道二）三等奖**
- 🔀 向 `tilelang`、`unsloth`、`flash-linear-attention`、`Tencent/tdesign-common`、`Step-Code`、`WeMD`、昇腾 `cann-recipes-embodied-ai` 等上游合入 **15 个 PR/MR**（GitHub 公开提交 117 个 PR，公开仓库 114 个 / 累计 322 Stars，其中非 Fork 仓库 59 个 / 257 Stars）
- 📄 发表 **5 篇 IEEE 学术论文**（含 CCF-A `IEEE TMC`、SCI 一区 `IEEE IoT-J` 及 3 篇一作国际会议论文），获 **9 项已授权发明专利**（含 2 项美国授权专利 `US 12,249,114 B1`、`US 12,200,835 B1`，第一发明人授权 3 项）

---

## Agent 基础设施与创作者工具矩阵 | Flagship Suite (2026)

> 统一设计原则：**本机优先、凭据不出本机、危险副作用强制确认、人可随时一键接管会话**。

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📦 <a href="https://github.com/xy200303/runbox">Runbox</a> · <a href="https://runbox.xyun.dev/">runbox.xyun.dev</a></h4>
      <p><b>轻量级多身份 Agent 代码执行沙箱</b>（Go 单二进制 · MIT）。单容器按独立 <code>UID (20000+n)</code> 隔离多租户工作区与配额，默认只读 rootfs、最小化 Linux Capabilities 与 <code>no-new-privileges</code>。<a href="https://github.com/xy200303/runbox/tree/main/docs/benchmarks">v0.4.0 实测</a>（2 CPU / 2 GiB）：短命令 p50 <b>3.09 ms</b>，工作区含 30 万个源文件时为 <b>3.78 ms</b>。</p>
    </td>
    <td width="50%" valign="top">
      <h4>🌐 <a href="https://github.com/xy200303/browserpilot">BrowserPilot</a> · <a href="https://browser.xyun.dev/">browser.xyun.dev</a></h4>
      <p><b>面向 Agent 的隔离浏览器运行时</b>（Electron + CDP + MCP）。每套环境独立绑定 <code>persist</code> 登录态分区，支持 <code>agent / handoff / shared</code> 三态控制权随时人工接管；内置 <b>99 个 MCP 工具</b>与 <b>22 种工作流节点</b>，配套 <a href="https://github.com/xy200303/browserpilot-market">工作流市场</a>。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🖥️ <a href="https://github.com/xy200303/termpilot">TermPilot</a> · <a href="https://term.xyun.dev/">term.xyun.dev</a></h4>
      <p><b>Agent 可持续接管的终端与远程桌面</b>（TypeScript + Go CLI · MIT）。统一承载 SSH / Telnet / 串口与 VNC / RDP 桌面，分离交互式 <code>PTY</code> 与并发无阻塞 <code>exec</code> 通道，内置 <b>36 个 MCP 工具</b>；系统钥匙串本机加密，高危操作前挂起确认，零遥测。</p>
    </td>
    <td width="50%" valign="top">
      <h4>🎙️ <a href="https://github.com/xy200303/yuncast">YunCast 小云播客坊</a> · <a href="https://yuncast.xyun.dev/">yuncast.xyun.dev</a></h4>
      <p><b>一体化 AI 直播与播客桌面工作台</b>（MIT）。面向中小商家与内容创作者，在一个窗口内串联分场次写稿、10–30 秒音色克隆、三种合成时机（预合成 / 边播边合 / 实时）、弹幕去重聚合回复及虚拟声卡 / RTMP 推流。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>✍️ <a href="https://github.com/xy200303/pubkit">PubKit</a> <img src="https://img.shields.io/badge/2026.12-NEW-2EA043?style=flat-square" alt="new" /></h4>
      <p><b>面向 Agent 的公众号 · CSDN · 知乎「一稿三投」自动生产流水线</b>（Python · MCP + CLI）。多账号环境与图床缓存物理隔离（联动 BrowserPilot 防串号），自动执行三端原生 AST / API 排版、草稿幂等更新与实况截图预检，人工确认后一键发布。</p>
    </td>
    <td width="50%" valign="top">
      <h4>🧭 <a href="https://devmesh.xyun.dev/">DevMesh</a> &amp; <a href="https://www.npmjs.com/package/@dev_xiaoyun/spec-kimi">Spec Kimi</a></h4>
      <p><b>AI Coding 持久记忆与规格化 Harness</b>。DevMesh（Automerge CRDT + 本地 MCP）为 Claude Code / Codex / OpenCode 提供跟随仓库的跨会话项目约定与决策记忆；Spec Kimi 强制先落验收契约 <code>spec.md</code>、完成后归档测试证据 <code>delivery.md</code>。</p>
    </td>
  </tr>
</table>

---

## 异构 AI 推理与内核优化 | AI Systems & GPU/NPU Kernels

| 项目 / 仓库 | 核心工作与实测指标 |
| :--- | :--- |
| **[MiniCPM5-2B 双国产 GPU 推理优化](https://github.com/xy200303/minicpm-flagserve)**<br /><sub>FlagOS 全球挑战赛 S2 赛道二 · <b>三等奖</b>（单人完赛）<br />上游 PR：<a href="https://github.com/flagos-ai/FlagGems/pull/10441">FlagGems #10441</a> · <a href="https://github.com/flagos-ai/vllm-plugin-FL/pull/822">vllm-plugin-FL #822</a></sub> | 在不改服务命令与评测脚本约束下适配**沐曦 C500** 与**天数 BI-V150**：用 Triton 重写 bf16 采样链（B=64 耗时 `4.086 → 0.381 ms`，GPU busy `38.8% → 5.1%`），自研 CUDA-graph 安全的 paged decode attention 内核，消除 prefill 逐层 DtoH 隐式同步，将 SQLite 配置反射改为单表进程内缓存（`4212 → 26 ms`）。C500 4k 吞吐达官网基线 **2.45×**（12,451.84 tok/s），4k / 16k 平均 **1.94×**（11,774.57 tok/s）。BI-V150 16k 在父提交上达 **5.05×**（4,618.41 tok/s），交付版在官方复验环境下为 **4,401.06 tok/s**。C500 交付版 MATH-500 Level 3 准确率 96.19%。 |
| **[昇腾 CANN 具身模型静态图与预取加速](https://gitcode.com/cann/cann-recipes-embodied-ai/merge_requests/213)**<br /><sub>`cann/cann-recipes-embodied-ai!213` · <b>已合入 master</b></sub> | 为自动驾驶 VLA 模型 Alpamayo-R1-10B 实现扩散步 `aclgraph` 整段静态图捕获与异常回退、独立 Stream 层前向 hook 权重预取及视觉元数据缓存（单请求省 `0.85 s`）。Atlas A2 / A3 双平台稳态延迟降 **4.3% / 3.9%**，连续 20 次运行 `torch.equal` 逐位一致并通过官方验收。 |
| **[MoonshotAI/FlashKDA #28](https://github.com/MoonshotAI/FlashKDA/pull/28) &amp; [#27](https://github.com/MoonshotAI/FlashKDA/pull/27)**<br /><sub>CUDA / CuTe 训练内核 · `+8,931` 行 / 39 文件</sub> | 独立使用 CUDA / CuTe（SM80 MMA atoms + `cp.async` 流水）实现 KDA 前向与反向完整训练路径（覆盖 gate cumsum、intra attention、WY recompute 与 chunk state），数值对齐 Triton 参考实现；另在 `#27` 补充可微 CPU 参考与 C++/ATen 算子后端。 |

---

## 上游开源贡献 | Upstream Contributions

> 状态更新至 **2026-12-23**。累计向上游项目合入 **15 个 PR/MR**（GitHub 14 个 + GitCode 昇腾 CANN 1 个），并在多款主流 Agent 与视觉工具中获维护者采纳署名。

### 已合并的 Pull Requests (Merged)

| 上游仓库 | PR / MR | 修复与改进内容 |
| :--- | :--- | :--- |
| [tenngoxars/WeMD](https://github.com/tenngoxars/WeMD) | [#108](https://github.com/tenngoxars/WeMD/pull/108) | 为 Tauri 与 Electron 桌面端补充本地图片相对路径预览和一键批量上传。 |
| [tile-ai/tilelang](https://github.com/tile-ai/tilelang) | [#3205](https://github.com/tile-ai/tilelang/pull/3205) · [#3206](https://github.com/tile-ai/tilelang/pull/3206) · [#3207](https://github.com/tile-ai/tilelang/pull/3207) | **三项编译器/CUDA 修复合入**：将 `T.clamp` NaN 传播语义下沉至 device 模板（`+499` 行）；将 kernel 体内 host-only `assert` 降级为 device 合法检查；修正动态 shape 输出早于其 sizing 输入时的 JIT 分配顺序。 |
| [fla-org/flash-linear-attention](https://github.com/fla-org/flash-linear-attention) | [#1242](https://github.com/fla-org/flash-linear-attention/pull/1242) · [#1239](https://github.com/fla-org/flash-linear-attention/pull/1239) · [#1111](https://github.com/fla-org/flash-linear-attention/pull/1111) | **三项线性注意力内核修复合入**：解耦 KDA `safe_gate` 对角路径对未来 gate 的数值依赖（`+362/-131`）；将 chunk-state launch grid 折叠进 CUDA `65535` block 上限；恢复 `torch.compiler.disable` 下的 backend dispatch。 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | [#10790](https://github.com/unslothai/unsloth/pull/10790) · [#10797](https://github.com/unslothai/unsloth/pull/10797) | **两项推理与环境修复合入**：修复低于 `sm89` 架构 GPU 执行 FP8 block 反量化时误入不支持 Triton Kernel 的问题并恢复 PyTorch 回退（`+347` 行）；扫描安装记录前清理 `*.dist-info` 元数据目录缓存。 |
| [cann/cann-recipes-embodied-ai](https://gitcode.com/cann/cann-recipes-embodied-ai) | [!213](https://gitcode.com/cann/cann-recipes-embodied-ai/merge_requests/213) | **昇腾官方仓库合入**：Alpamayo-R1-10B `aclgraph` 静态图捕获、跨流权重预取与视觉缓存优化（commit `5cd59038`，`+1,162` 行）。 |
| [Tencent/tdesign-common](https://github.com/Tencent/tdesign-common) | [#2639](https://github.com/Tencent/tdesign-common/pull/2639) | 修复 Button 组件内自定义 SVG 图标与文字节点的间距样式。 |
| [stepfun-ai/Step-Code](https://github.com/stepfun-ai/Step-Code) | [#18](https://github.com/stepfun-ai/Step-Code/pull/18) | 修复长会话智能上下文压缩（Smart Compaction）过程中的中断信号传播与状态清理。 |
| [superdoc/docx-editor](https://github.com/superdoc/docx-editor) | [#3616](https://github.com/superdoc/docx-editor/pull/3616) · [#3641](https://github.com/superdoc/docx-editor/pull/3641) | 支持嵌套 Word Content Controls 解析与渲染并补齐 DOCX 回归测试（`+621` 行）；修复导出异常静默吞没问题。 |
| [insistence/RuoYi-FastAPI](https://github.com/insistence/RuoYi-FastAPI) | [#82](https://github.com/insistence/RuoYi-FastAPI/pull/82) | 优化后端服务冷启动加载路径与模块初始化耗时。 |

### 维护者采纳署名与版本收录 (Credited & Released)

- ![credit](https://img.shields.io/badge/-Class%201%20Credit-0969DA?style=flat-square) **[NousResearch/hermes-agent #56184](https://github.com/NousResearch/hermes-agent/pull/56184)**：在 [#40663](https://github.com/NousResearch/hermes-agent/pull/40663) 提出的 Shell 展开命令名去混淆检测方案（拦截 `$(echo rm)` 类审批绕过且不误伤普通参数）被维护者整合进综合修复，标注 Class 1 credit `@xy200303 (#40663)`。
- ![credit](https://img.shields.io/badge/-Salvaged%20Fix-0969DA?style=flat-square) **[NousResearch/hermes-agent #40566](https://github.com/NousResearch/hermes-agent/pull/40566)**：在 [#40521](https://github.com/NousResearch/hermes-agent/pull/40521) 报告并修复 `skill_view` `name` 参数路径穿越漏洞，维护者在 `#40566` 合并时署名 `"Salvaged from #40521 (@xy200303)"`。
- ![release](https://img.shields.io/badge/-v3.3.7%20Release-2EA043?style=flat-square) **[CVHub520/X-AnyLabeling v3.3.7](https://github.com/CVHub520/X-AnyLabeling/releases/tag/v3.3.7)**：多模态图像对比视图（Compare View，[#1269](https://github.com/CVHub520/X-AnyLabeling/pull/1269)）进入官方正式版并在 Release Notes 致谢。

### 近期活跃开源 PR (Selected Open PRs)

- **国产算力与推理框架**：[FlagGems #10441](https://github.com/flagos-ai/FlagGems/pull/10441)、[vllm-plugin-FL #822](https://github.com/flagos-ai/vllm-plugin-FL/pull/822)（MiniCPM5-2B 双国产卡算子与路由优化）、[Tencent/ncnn #6845](https://github.com/Tencent/ncnn/pull/6845)（light mode 外部 `Mat` 生命周期修复）、[ollama #16716](https://github.com/ollama/ollama/pull/16716) / [#16717](https://github.com/ollama/ollama/pull/16717)。
- **Agent 运行时与安全评测靶标**：[MoonshotAI/kimi-code #2498](https://github.com/MoonshotAI/kimi-code/pull/2498) / [#2499](https://github.com/MoonshotAI/kimi-code/pull/2499)（不可达阈值压缩死循环拦截、无进展目标退避）、[kimi-agent-sdk #219–#221](https://github.com/MoonshotAI/kimi-agent-sdk/pulls?q=author%3Axy200303)（后台会话运行、聊天虚拟化降 CPU、ACP 支持）、[Tencent/VulnGym #24–#27](https://github.com/Tencent/VulnGym/pulls?q=author%3Axy200303)（容器漏洞靶标 Dockerfile、调用链真值标注与执行 trace 清理）、[hermes-agent #40964](https://github.com/NousResearch/hermes-agent/pull/40964)（并发定时脚本工作目录隔离免污染全局 `chdir`）。

---

## 更多代表开源作品 | Selected Projects

| 仓库 | 领域 | 简介 |
| :--- | :--- | :--- |
| **[AiCodeAudit](https://github.com/xy200303/AiCodeAudit)** `★74` | 代码安全审计 | 静态提取 8 类语言跨文件显式依赖构建调用图，按语义局部子图做 LLM 安全审计，内置 Token 预算预检、并发限流与失败隔离。 |
| **[YOLO26](https://github.com/xy200303/YOLO26)** `★47` | 计算机视觉 | 模块化目标检测训练、推理与可视化框架，配套 [咖啡豆烘焙度 ONNX 检测系统](https://github.com/xy200303/Yolo26CoffeeDetectSystem) 与 [红外/可见光图像配准工具](https://github.com/xy200303/image_registration_tool)（`★11`）。 |
| **[OpenTrans](https://github.com/xy200303/OpenTrans)** `★14` &amp; **[tokencalc](https://github.com/xy200303/tokencalc)** | Go 网关基础设施 | 用 Go 统一 OpenAI Chat / Responses / Claude / Gemini 四协议中间表示，支持 Gin SSE 流式增量转换与多协议流式 Token 归一化统计（另含 [MoonBit 移植版](https://github.com/xy200303/tokencalc-mbt)）。 |
| **[拾色 · 东方](https://github.com/xy200303/shise-dongfang)** &amp; **[shise-engine](https://github.com/xy200303/shise-engine)** | 设计系统算法 | **腾讯犀牛鸟 2026 TDesign 方向第一名作品**（[shise.xyun.dev](https://shise.xyun.dev/)）：OKLCH 感知均匀 10/14 级色阶与 Design Token 生成引擎（WCAG + APCA 双轨校验，44 例单测）及 537 色手写 WebGL 星图主题馆。 |
| **[ArchAgent](https://github.com/xy200303/ArchAgent)** `★7` &amp; **[AnalyzerAgent](https://github.com/xy200303/AnalyzerAgent)** | 垂直多模态 Agent | 混元多模型驱动的可编辑 3D 空间设计工作台（导出 GLB/GLTF/OBJ/STL）；桌面端本地数据分析与 30+ 图表 MCP 智能体。 |
| **[Qwen3-ASR-ncnn](https://github.com/xy200303/Qwen3-ASR-ncnn)** &amp; **[ncnn-zh-tutorial](https://github.com/xy200303/ncnn-zh-tutorial)** | 端侧 C++ 推理 | 基于 C++ 与 ncnn 跑通 Qwen3-ASR-0.6B 纯端侧语音转写（双平台 CI 门禁），配套中文源码与部署教程。 |

---

## GitHub 活动总览 | GitHub Overview

<table>
  <tr>
    <td width="42%" valign="top">
      <img src="./profile/stats.svg" alt="Profile Stats" width="100%" />
      <br />
      <img src="./profile/top-langs.svg" alt="Top Languages" width="100%" />
    </td>
    <td width="58%" valign="top">
      <img src="./github-metrics.svg" alt="GitHub Metrics" width="100%" />
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/activity-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile/activity.svg" />
    <img src="./profile/activity.svg" alt="GitHub Activity Graph" width="100%" />
  </picture>
</p>

<details>
  <summary><strong>🛠️ 展开查看完整技术栈 | Tech Stack</strong></summary>
  <br />

  **Languages &amp; Systems**

  ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
  ![C](https://img.shields.io/badge/C-5C6BC0?style=flat-square&logo=c&logoColor=white)
  ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)

  **Agent Infra &amp; Heterogeneous AI**

  ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
  ![Triton](https://img.shields.io/badge/Triton-111111?style=flat-square)
  ![vLLM](https://img.shields.io/badge/vLLM-1E293B?style=flat-square)
  ![Ascend CANN](https://img.shields.io/badge/Ascend%20CANN-CF0A2C?style=flat-square&logo=huawei&logoColor=white)
  ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
  ![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-111827?style=flat-square)

  **Web, Desktop &amp; Cloud Native**

  ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  ![Vue.js](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
  ![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
  ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
  ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
  ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
</details>
