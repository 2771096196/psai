<p align="center">
  <a href="https://thoudreamer.com/">
    <img src="https://thoudreamer.com/assets/brand/dreamer-logo.png" width="112" alt="Dreamer logo">
  </a>
</p>

<h1 align="center">Dreamer for Photoshop</h1>

<p align="center"><strong>框选一句话，生成新可能；把光线、场景和灵感留在可编辑的 Photoshop 图层里。</strong></p>

<p align="center">
  <a href="https://github.com/2771096196/psai/releases/tag/v2.5.1">下载 Windows 2.5.1 预发布版</a> ·
  <a href="https://github.com/2771096196/psai/releases/tag/v2.5.0-macos-arm64">下载 macOS Apple Silicon 2.5.0</a> ·
  <a href="https://thoudreamer.com/#download">官方网站与下载入口</a> ·
  <a href="https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.1">Windows 2.5.1 备用镜像</a> ·
  QQ 群 <code>465662008</code>
</p>

<p align="center">
  <a href="https://github.com/2771096196/psai/releases/tag/v2.5.1"><img src="https://img.shields.io/badge/Windows-2.5.1%20Preview-7c5cff" alt="Windows 2.5.1 预发布"></a>
  <img src="https://img.shields.io/badge/Photoshop-26.0%2B-31A8FF" alt="Photoshop 26.0+">
  <img src="https://img.shields.io/badge/Windows-x64-4b8bfd" alt="Windows x64">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-9acb75" alt="macOS Apple Silicon">
  <img src="https://img.shields.io/badge/Dreamer-完全免费-22b884" alt="Dreamer 插件本体完全免费">
</p>

Dreamer 是一款运行在 Photoshop 内的 AI 创作与修图插件。它不只是把一句 Prompt
交给生图模型，而是先读取当前 Photoshop 画面、选区和参考图，帮助你明确“要改什么、
必须保留什么、结果如何验收”，再把候选结果放回可继续编辑的图层、智能对象或蒙版。

适合摄影后期、Cosplay 创作、AI 插画、电商视觉、建筑表现，以及需要在生成式 AI 和
Photoshop 精修之间反复往返的创作者。

> [!IMPORTANT]
> **Dreamer 插件本体完全免费，登录可选；不需要购买 Dreamer 权益、激活码、设备绑定或 Token Plan 才能使用插件。**
> 没有 Token Plan，也可以配置独立的 GRS Key 直接生图；已有结果的对齐、光线贴回与本地
> 校色不需要聊天套餐。Chat 与 GRS 是独立第三方服务，实际模型调用费用由相应服务商收取。
> Windows 2.1.1 登录后可选择官方免费 MiniMax M3.1 Flash Chat，开放状态及套餐额度由运营提供；取消后使用自己的 Chat 配置。图片生成仍使用独立 GRS Key。Skills 发放与社区同步仍在建设中。

## Windows 2.5.1 · 分层生成与贴回对齐

[下载 Windows 2.5.1 预发布版](https://github.com/2771096196/psai/releases/tag/v2.5.1) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.1) · [下载 macOS 2.5.0](https://github.com/2771096196/psai/releases/tag/v2.5.0-macos-arm64)

- **自由生图**　打开「预设生成 → 选预设 → 自由生图」，输入文字或拖入参考图。原 API 模式的草稿与结果保留在任务列表中。
- **Banana 3**　新任务默认请求分层，也可以选整图或透明背景。实际层数由模型决定。按组对比整图，勾选要保留的层，再预览叠加效果。
- **贴回 Photoshop**　像素层和智能对象均保留透明区域。贴回时校准宽高与位置，重试沿用原画布定位和图层顺序，合并参考默认隐藏。
- **断线恢复**　回到原对话，点「查看本轮回复」读取已保存的内容，避免重复提交。
- **更多创作方式**　新增 GPT Image 2.6、Flare 和 Sunburst 静态生图。也可在「创作」整理 Midjourney 提示词，在其官网生成后置入下载结果。

[百度网盘下载 Windows 2.5.1](https://pan.baidu.com/s/1ayY3s3a1oWKYBKUZDs_ESw?pwd=7777)（提取码 **7777**，永久有效）。运行 EXE 自动安装或更新，也可以用 ZIP 手动安装。两个渠道提供同版文件，SHA-256 见 GitHub 发布说明。

## Windows 2.2.2 · 透明辉光、大图处理与工坊修复（历史版）

[下载 2.2.2 预发布版](https://github.com/2771096196/psai/releases/tag/v2.2.2) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.2.2)

- **本地辉光、黑柔与白柔**：传统算法，无需 AI 模型；支持光色选择，并保护透明与半透明边缘。
- **两种明确贴回**：「贴回光线」生成独立滤色光效层；「贴回光线叠加后的图」生成完整结果层。全图／当前选区范围醒目，保留可编辑蒙版；无可见光效时提示调整并回滚空结果。
- **大图与预览**：辉光、组合修图及工坊移除固定 6400 万像素门槛，按原尺寸分块处理；实际规模仍取决于 Photoshop 与电脑资源。预览可选 320／640／1200 像素，缓存重复计算；保留进度与取消。
- **工坊连接与页面体验**：修复初始化消息回传，保留参数、收藏及浏览偏好，改善切页与迟到结果隔离。
- **安装与资产**：保留毛玻璃安装／更新、管理／卸载、数据与存储，兼容首次安装与缺失清单修复；支持 Photoshop 2025／2026。本地资产库、相对深度蒙版和离线模型目录继续提供。

Windows Release 仅提供一个 EXE 安装包和一个同版 ZIP，SHA-256 记录在发布说明；官网提供版本说明和渠道入口。升级前请保存作品并退出 Photoshop，更新默认保留数据。Windows EXE 未签名，以预发布提供；安装回归和浏览器检查不等同于所有 Photoshop 文档及系统组合的验收。

[百度网盘 · Windows 2.2.2 / 安装器 r2](https://pan.baidu.com/s/1SRWh1TUFCek5F953ZRG-wg?pwd=1234)（提取码 **1234**），内含 EXE 安装器和同版 ZIP，分享页面标注永久有效（2026-11-09 核验）。 模型按需准备，不包含在客户端内；高级选区模型需要额外运行库。

## Windows 2.1.1 历史更新：官方免费 Chat 与选区下载修复

[下载 2.1.1 预发布版](https://github.com/2771096196/psai/releases/tag/v2.1.1) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.1.1) · [官网与各渠道版本](https://thoudreamer.com/#download)

- **登录后可选免费 Chat**：使用官方提供的 MiniMax M3.1 Flash / Token Plan，本机直连 MiniMax；用户自己的 Key 和模型配置保留，可随时切回。
- **动态运营配置**：后台可开关或换钥，新聊天执行读取最新配置；读取失败时明确提示，不会自动消耗用户自己的 Key。
- **选区下载修复**：补充包内 CA 证书，并增加固定引擎及依赖的官网备用下载；保留 HTTPS、SHA-256 与续传校验。模型权重仍按需单独准备。
- **原有能力保留**：工作台、三个创作模式、官方公告、更新提醒、草稿与工作区恢复继续可用。

本版为未签名 Windows 预发布。真实管理员换钥/停用、注册账号领取与本机直连 MiniMax 已验证；自动化检查不等同于 Photoshop 原生文档操作或 Defender/SmartScreen 验收。请先用作品副本验证并备份用户数据。

该历史版的文件与校验信息见上方 GitHub Release。

## Windows 2.1.0 历史更新：公告、更新提醒与工作区恢复

[下载 2.1.0 预发布版](https://github.com/2771096196/psai/releases/tag/v2.1.0) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.1.0)

- **官方公告与更新提醒**：打开主面板后，在后台读取已发布的公告；普通公告可在同版本展示，安装版本较低时额外显示新版本提示、官网入口和该版本下载按钮。
- **不阻塞进入**：公告读取最多等待 10 秒，失败或超时静默跳过，迟到结果不再打断使用；不会自动下载、安装或覆盖插件。
- **工作台与独立页面**：集中进入创作、预设、修图工坊、PS 工具、选区与本地工作流，改善独立页面之间的导航、焦点和恢复。
- **连接与草稿恢复**：连接待确认时仍能编辑草稿；改进断连恢复和选区重读，恢复查询不会重新提交已发送的生成请求。
- **抓图响应优化**：减少大图传输中的重复编码与解码，改进抓图超时后的临时资源清理。
- **独立选区工具（Beta）**：提供专用入口与隔离组件；运行库、模型按需准备，插件不附带模型权重。

本版通过完整源码检查、Windows 原生编译、EXE 启动、最终 ZIP 扫描、中文与空格路径启动、服务替换和 SHA-256 校验。真实官网管理员发布与客户端公告界面（浏览器验证）通过；**尚未完成本版 Photoshop 真机、真实付费生成和 Defender/SmartScreen 验收，Windows EXE 未签名**，因此以预发布提供。请先在作品副本上验收，并备份本机用户数据。

Windows 2.1.0 历史版本提供两个 GitHub Release 和[百度网盘下载](https://pan.baidu.com/s/1dmtggvoJ1GQvhoS1xGwjxA?pwd=7777)（提取码 `7777`，永久有效）。官网与各平台的渠道版本独立标注，旧版本继续保留。

## Windows 1.5.1 历史更新：预设导航、本机厚涂方案与下载恢复

- **预设章节索引**：快速定位目标、强度、保护规则、看图与完整提示词，生成设置与图片输入更紧凑。
- **本机厚涂方案（Beta）**：选择惠绘或暖树完整方案，并管理本机服务的启动、关闭、状态与安装目录；ComfyUI、模型和第三方节点需另行准备。
- **MiniMax 与看图升级**：支持 M3.1 Flash Preview，取消看图升级固定的输出上限，显示纯思考、空正文等错误；实际可用性由供应商账号权限决定。
- **生成与取图恢复**：等待期间可调整参数并提交独立任务，保留各自快照；改善成图下载超时与后台取回，可复制原任务下载链接，取回不会重新提交付费生成。

本版源码、编译启动、包内扫描与解压启动检查通过；本次未进行 Photoshop 手工验收或真实付费生成。下载入口与各版本列表见下方。

## 1.5.0：可拖动工作流，本机厚涂与生成参数偏好

- 🪟 **工作流悬浮窗**：入口和窗口标题栏都可拖动，记住本机位置，打开时仍可操作背景，并可恢复默认位置。
- 🎨 **本机厚涂（Beta）**：在本机 ComfyUI 与现有显卡服务之间选择。本机像素上限可调 1–10MP，步数可调 1–50，默认 4；实际尺寸和耗时取决于输入与显卡。现有服务仍固定 4 步、最高约 3MP。
- 🍌 **Nano Banana 2.1**：接入 nano-banana-2.1 目录及 1K / 2K / 4K 参数，实时可用性以服务商状态为准。
- 🖼️ **GPT 自动质量**：自动使用各型号支持的最高档，修正旧卡片遗留的质量值；VIP 最高可用档为 medium，Flare 为 high，Sunburst 为 max。
- ⚙️ **记住生成偏好**：新生成确认卡复用上次选择的模型、分辨率、比例、张数和等待等设置；已提交或恢复的历史任务保留自己的参数。

本机厚涂已有 ComfyUI 示例出图验证，悬浮窗已有浏览器交互验证。新工作流以 Beta 提供，尚未完成本次 Photoshop 原生贴回及所有显卡高分辨率场景验收；本次没有执行付费生成。

> [!WARNING]
> Windows EXE 未做 Authenticode 签名，可能出现未知发布者或 SmartScreen 提示。请从下方两个官方 GitHub Release 入口下载，并核对 Release 页面提供的 SHA-256。

## 从框选到贴回，再到光色融合

这一版把高频局部修改放到画布旁，把对齐和校色接到生成结果后面。移除路人、补齐背景、
修复画面、加入道具或调整氛围，都可以围绕同一个 Photoshop 选区继续完成。

- **选区旁浮条（Windows Beta）**：框选后就近输入需求，或选择填充、扩图、移除、修复、清理路人杂物的可编辑提示词。输入非空文字并提交后才读取 Photoshop 像素。
- **Fast 与 Agent 自由选择**：Fast 默认生成 3 张并逐张自动贴回本轮可用结果，张数可选 1–8；勾选 Agent 则带着同一选区和参考图进入 AI 协作。提交前可检查模型与分辨率。
- **浮条参考图**：拖入或点选 JPEG、PNG、WebP，并给每张图写清用途；借造型、材质或氛围，PS 选区始终是修改与贴回的主锚点。
- **三种 Fast 对齐选择**：Dreamer、PS 原生或关闭内容对齐。结果可再次贴回并尝试另一种对齐方式，复用已生成图片，不再发起生图请求。
- **生成历史接续工作**：只读最终卡保留实际 Prompt、图片和参数；生成与贴回分别显示进度。收起浮条或换选区后，已提交任务继续处理原选区，历史记录可回看并再次贴回。
- **自动校色（Beta）**：从结果卡直接展开，也可从快捷入口进入。自动寻找原图与结果中可靠的对应区域，或手动指定参考范围，为整个目标创建剪贴 RGB 曲线；图层与图层组均可选择。
- **更好整理 PSD**：新结果名称标明极简、简洁、Agent 或快速描述来源，以及贴回方式和候选；快捷入口与极简任务窗可分别拖动、收起和恢复位置。

> 浮条、PS 原生对齐、自动校色与视频生成仍以 **Beta** 提供。自动校色已有部分 Photoshop 原生验证，
> 但不同文档中的定位、中文输入、蒙版边缘、对齐精度、校色观感与撤销仍需实际检查。
> 自动检查或单个案例通过不代表所有场景已通过。模型可用性、积分与分辨率以插件实时目录为准。

## 为什么在 Photoshop 里使用 Dreamer

- **直接理解当前画面**：有选区时读取选区，无选区时读取整图；当前文档同时成为生成输入和贴回锚点。
- **先确认，再生成**：复杂任务会把目标、保护项、参考图职责、最终 Prompt 和生成参数放到 Review 中确认，减少误生成和误计费。
- **三种模式，按目标开始**：✂️ 极简模式框选即改；🧠 Agent 模式深化需求与方案；🎛️ 预设模式复用成熟的快捷工作流。
- **结果仍留在 Photoshop**：原图保留，每个贴回候选形成自己的结果层或任务组，可继续用蒙版、混合模式和调整层精修；极简模式可按顺序自动贴回多个候选。
- **能力可以沉淀**：提示词预设、Skills、素材库、会话和生成资产都能持续复用，不必每次从空白 Prompt 开始。
- **过程可追溯**：生成资产记录保留输入、Prompt、模型、尺寸、耗时、候选与贴回状态；结果层误删时可以从已有记录再次贴回，无需重新生成。

## 三种工作模式

| 模式 | 你想解决的问题 | 实际怎么开始 | 图片与模型 |
| --- | --- | --- | --- |
| **✂️ 极简模式｜框选即改** | “就改这里”：移除杂物、填补空白、局部修复或快速加入元素 | Windows 画布旁浮条，保持 Fast，检查张数后提交；默认 3 张、可选 1–8 张，可用结果逐张自动贴回，无需第二次确认（Beta） | PS 选区为主图，可用参考图数量见浮条；在浮条选生图模型和尺寸，独立 GRS Key 即可；每张独立计费 |
| **🧠 Agent 模式｜深化需求** | “帮我想清楚”：需求不完整、多个问题、复杂合成或需要比较方案 | 进入现有“Dreamer AI 搭档”，也可从浮条勾选 Agent；对话中深化目标、分析问题、选择职业 Skills，再检查最终 Review | 会话可保留多张素材；单次参考图数量以提交前的提示为准。Chat 负责理解，GRS 模型在最终卡中选择 |
| **🎛️ 预设模式｜快捷工作流** | “按这个方法做”：高频修图、复用预设、已有成熟 Prompt | Windows 版进入「预设生成」，选择预设、自由生图或手写修图，按需看图优化提示词 | 可用文字、PS 主图或参考图。在调整页选模型、尺寸、比例与候选。直接生成只需 GRS；看图升级另需 Chat |

Windows 版可以从画布旁的浮条、AI 修图搭档或预设生成开始。生成结果可继续编辑，任务记录保存在本机。

Windows 2.5.1 中，Dreamer 通过 GRS 生图时一次最多发送 **8 张图片**。自由生图没有主图时可加入 8 张参考图，有 PS 主图时可加 7 张，异形选区还需占用 2 个位置。具体以当前任务显示的剩余数量为准。

Fast 的提交就是本次生成与自动贴回的确认；关闭浮条只影响显示，已经提交的任务继续。
页面重载只恢复历史状态，不会重新生成或自动补贴。

## Token Plan 用在哪里？没有套餐能做什么？

**Token Plan / Coding Plan 是聊天服务的计费方式，不是 Dreamer 的解锁凭证，也不是 GRS
生图积分。** 配置聊天服务后，Dreamer 可以看图理解、整理 Prompt、沟通方案和执行 Agent
工作流；所选模型是否支持看图、套餐额度和接口权限，仍以该服务与插件设置显示为准。

| 已接入的 Chat 服务 | 当前配置方式 |
| --- | --- |
| **☁️ 阿里云百炼（DashScope）** | API 按量计费 / Token Plan，分别配置对应凭据 |
| **💬 MiniMax** | API 按量计费 / Token Plan |
| **📱 小米 MiMo** | API 按量计费 / Token Plan |
| **🌙 Kimi** | 开放平台 API / Coding Plan，使用各自对应的 Key 与模型 |
| **🔎 DeepSeek** | API 按量计费 |
| **🔌 自定义兼容 API** | OpenAI Chat Completions 或 Anthropic Messages 兼容接口；计费与能力由所接服务提供，不要求统一的 Token Plan |

没有 Token Plan 时，可以先用 **极速直生 / 浮条 Fast + GRS Key** 完成生图，再用本地工具
检查对齐、进行光线贴回和自动校色。复用已保存候选进行贴回、对齐或调色，不重新请求
生图；如果另行生成新图片，仍按 GRS 当前规则消耗积分。需要 AI 对话与规划时，再按需
配置可用的 Chat API、套餐或自定义服务。

账号注册和登录为可选项。后续计划通过账号提供 Skills 发放与社区同步，**目前建设中**；
现有的本地 Skills、预设、会话和素材管理可以继续在本机使用。

## 生图模型：与 Chat 服务分开选择

Chat 提供方负责理解与沟通；三种工作模式的普通生图通过独立 GRS Key 选择模型。独立厚涂工作流另可使用本机 ComfyUI，无需 GRS Key；需自行安装 ComfyUI、对应模型和节点，插件不分发模型权重。

| 生图家族 | 已接入的型号目录 | 在哪里选择 |
| --- | --- | --- |
| **🍌 Nano Banana** | Nano Banana Pro、Nano Banana 2 / 2.1、Nano Banana Fast，以及目录中可用的变体 | 极简浮条、预设调整页或 Agent 最终生成卡 |
| **🖼️ GPT Image** | GPT Image 2、GPT Image 2 VIP、GPT Image 2.5 | 同上，分辨率随型号支持显示 |
| **☀️ Sunburst / ✨ Flare** | GPT Image 2.5 Sunburst、GPT Image 2.5 Flare | 同上，以当前可选状态为准 |

极简 Fast 默认 Nano Banana Pro / 4K；预设模式按本次任务选择，Agent 在最终 Review 中确认。
目录接入不表示每个型号都已完成真机生成验收，也不保证随时可用；以界面实际可选项和
服务商状态为准。这里的图标只作文字分类标记，不是供应商品牌标志。

## 内置职业方向

Dreamer 提供 6 个职业 Profile 和空白职业，用来调整分析重点、保护规则和专业语言。
**职业 Profile 与专属 Skill 是两层能力**：2.1.0 客户包内置二次元摄影专属工作流和已开放的
通用 Skills；其余职业为 Beta Profile，不等于已经交付完整的行业专属工作流。

| 职业 | 主要用途 | 当前状态 |
| --- | --- | --- |
| **🎭 二次元摄影** | Cosplay、棚拍精修、服装道具、换景、特效与写实合成 | Profile + 内置专属 Skills |
| **📷 三次元摄影** | 真实人物肖像、生活方式与商业人像的分析视角 | Beta Profile，结合通用能力使用 |
| **🏞️ 风光摄影** | 自然、城市与旅行风光的分析视角 | Beta Profile，结合通用能力使用 |
| **🎨 AI 绘画** | 插画、概念图与生成式视觉的创作视角 | Beta Profile，专属 Skills 未随此包提供 |
| **🛍️ 电商设计摄影** | 商品展示与商业视觉的创作视角 | Beta Profile，专属 Skills 未随此包提供 |
| **🏛️ 建筑设计** | 建筑、室内与空间表现的创作视角 | Beta Profile，专属 Skills 未随此包提供 |
| **◻️ 空白职业 / 自由使用** | 不加载职业知识，保留基础对话、卡片与 Photoshop 工具运行逻辑 | Beta |

在 Agent 设置中选择职业，影响后续对话的专业视角与可用 Skills；极简 Fast 与预设直生
围绕本次 Prompt 和输入直接执行，不会因为选择职业就自动增加一轮 Agent。职业、模式、
模型分别回答“从谁的专业视角”“怎么做”“由什么服务理解或生成”，可以按任务组合。

### 本包内置的二次元摄影工作流

- **二次元摄影**：面部与皮肤、眼睛妆面、头发、手部、体态比例、服装材质、丝袜鞋体、配饰道具、白棚与实景换景、空气透视、景深、写实合成、魔法元素、粒子烟雾。

AI 绘画、电商和建筑等方向可以使用当前开放的对话、直接生成、参考图与通用工具；其专属
工作流仍在扩展。本页不把尚未随客户包交付的 Skills 当作已经上架的产品能力。

## 通用创作能力

- **光线调整**：保持原布光进行补光、压光、暗部和光比修正；重新设计有来源的动机光、氛围光与冷暖关系；根据画笔、箭头、选区或颜色标记重建光路。
- **视角调整**：按真实相机逻辑处理轻微俯仰、升降、环绕、远近、焦段感和取景变化，同时约束身份、结构、遮挡、视差与透视。
- **画面修复**：移除指定文字、水印、字幕和覆盖物；新增、压制或移除物理可信的镜头光晕、Ghost、Starburst、Bloom 等光学效果。
- **道具与透明素材**：道具库支持生成、上传和整理素材；可按入口使用 Photoshop 选择主体生成透明素材，再放入 PS 或加入参考图。已有透明素材可以保留其透明背景。
- **海报与视觉包装**：活动 KV、摄影海报、角色 IP、社媒封面、电商视觉、多图拼贴、网格排版、标题层级和可编辑文字协作。
- **素材与提示词沉淀**：管理参考图、道具素材、生成资产、提示词 Wiki 与个人 Skills；可从成功案例和反馈中提炼下一次可复用的经验。
- **选区快修（Beta）**：把“移除这个路人”“补齐右侧墙面”“修复这段衣料”写在画布旁；快捷提示词可继续修改，参考图可逐张注明只借用的部分。
- **自动校色（Beta）**：自动寻找可靠参考区域，或用当前选区、已记录范围作为颜色标尺，将校正作用于整个目标；输出可在 Photoshop 继续编辑的剪贴曲线，不消耗图像生成积分。
- **视频生成（Beta）**：发送 `/视频生成` 打开参数卡，按入口选择参考素材和视频参数，生成后预览并保存 MP4。视频独立保存，不贴回图片图层，第三方调用按服务商规则计费。

## 结果如何贴回 Photoshop

贴回方式会根据当前任务、已验证的 Skill、选区和生成输入自动开放；不是所有任务都会
同时显示全部按钮。

### 保真整图

把完整候选作为一个智能对象放回冻结的 Photoshop 文档，保留生成结果的颜色、构图和
像素外观。适合换景、整体重绘、风格化和需要把候选当作完整成片继续精修的任务。

### 选区与任务组蒙版

局部任务会沿生成前冻结的选区定位，建立新的任务组和组蒙版。原图保持不动，用户可以
用黑白画笔控制结果显隐、修接缝、切换候选或删除整个任务组。每个候选独立贴回；极简模式
的多候选自动贴回会依次创建各自的输出，不会把扁平成图伪装成已经自动拆好的语义 PSD。

### 保真光线贴回

光线任务可以不把整张生成图覆盖回来，而是比较生成结果与冻结原图，提取**新增的正向
光能**，创建标明来源与“光线贴回”的任务组和一张新增光效黑底智能对象，并使用
Photoshop **线性减淡（添加）** 混合模式叠加到原图上。

可调项目包括：

- **光线强度**：保留原始生成效果，或在贴回前降低/增强新增光线；
- **脏边清理**：减少人物、树叶和物体边缘附近的彩色碎边；
- **高光保护**：压低接近纯白的过亮区域；
- **光线清晰度**：在发丝、轮廓、材质细光与更柔和的光线之间调整；
- **自动对齐**：在允许的范围内校正生成结果与冻结原图的位置偏差。

这一方式适合补光、轮廓光、氛围光和局部光效。它的目标是保留原图细节，把新增光线
单独留成可开关、可改混合模式、可继续蒙版精修的图层；生成图变化过大或无法可靠对齐时，
应改用保真整图，而不是强行声称“只贴回了光”。

### 分类特效贴回

特效模式按照用户选择的类别处理结果：光、雾烟、火焰、雷电和粒子会形成黑底线性减淡
效果层；花瓣、柳叶等实物保留原色纹理与软蒙版；灵体、护盾等半透明对象会把本体和灵光/
环境响应分开。这样可以在 Photoshop 里分别调整能量、密度、颜色、遮挡和显隐。

### 抠图的当前范围

道具库的 Photoshop 选择主体、透明素材导入，与“让 AI 生成 Alpha 蒙版后再贴回”是不同
流程。**2.1.0 客户包暂未提供“物体提取与抠图”专属 Skill**，因此本页不将后者列作开箱即用
能力。独立选区工具属于另一套 Beta 入口，所需运行库和模型按页面提示准备；处理主体边缘也可使用 Photoshop 原生选择主体、选择并遮住和图层蒙版。

### 分向扩图贴回

扩图会先明确上、下、左、右方向以及目标尺寸，再真实扩展 Photoshop 画布。每个方向使用
独立参考窗口和带重叠羽化的蒙版贴回，尽量让天空、墙面、地面和植物等连续纹理自然越过
原画布边界，同时保留原图像素和可逆的边缘控制。

浮条中的“扩图”快捷项是另一种轻量用法：先由你在 Photoshop 准备画布与选区，露出待
补齐的黑色或白色空白，再提交补全需求。快捷项本身不扩大画布，也不会替你调整选区。

### 对齐与光色融合

Fast 对齐提供 **Dreamer / PS 原生 / 关闭** 三种选择。前两者以生成时保存的主图为依据，
关闭时仍按原文档、原选区位置和蒙版贴回，只是不做内容校正。对齐不可靠时应检查回执和
轮廓，不能把“图片已经贴回”当作“对齐成功”。再次贴回会创建新的可编辑副本。

在结果卡展开 **自动校色**，核对原始参考层与目标层或图层组，再选择参考范围并开始。
默认自动寻找可靠区域，无需事先建立选区；也可以使用 Photoshop 当前选区或先记录参考范围。
参考范围只决定取样，校正作用于整个目标，原有选区会恢复。

Dreamer 会拟合剪贴 RGB 曲线，并读取 Photoshop 实际渲染结果检查改善；没有可靠改善时
保留当前画面。界面不再提供强度、RGB、亮度滑块或“继续校正”，后续可直接在 Photoshop
编辑曲线或撤销。支持 RGB 8/16 位文档；32 位 HDR 或非 RGB 文档请准备 RGB 8/16 位副本。

校色以像素对应为前提。先检查对齐，再选没有被改动的背景或纹理区域；被移除的人物、
重画的衣服或完全替换的天空不适合作为“原本应相同”的颜色标尺。自动取样找不到可靠区域时，
可手动指定参考范围；参考区域改善不代表整张图片已经完全匹配。

## 一次完整工作流

1. 在 Photoshop 打开副本，选择要修改的局部；没有选区时 Dreamer 使用整张文档。
2. 选择 ✂️ 极简、🧠 Agent 或 🎛️ 预设模式，说明目标并标明参考图用途。生成前核对剩余参考图数量。
3. 生成前检查实际发送图片、Prompt、模型、尺寸、候选数和保护项。
4. 查看真实候选；极简模式逐张自动贴回可用结果，其他模式按需选择贴回。Dreamer 建立新图层、智能对象或任务组，不覆盖原图。
5. 回到 Photoshop 检查蒙版与对齐，再从结果卡使用自动校色，或用曲线、色彩平衡和混合模式完成最后的人工判断。

对于复杂作品，推荐把后景、道具、光效、粒子等拆成多轮单目标任务。每一轮只解决一个
清晰问题，通常比一次要求模型同时完成所有内容更稳定，也更容易在 PSD 中独立修改和回退。

## 安装与首次使用

Windows 2.5.1 适用环境

- Windows x64；
- Adobe Photoshop 2025、Photoshop 2026 或更高版本；
- Photoshop 内部版本 26.0 或更高。

### 安装或更新

1. 从 [Windows 2.5.1 GitHub Release](https://github.com/2771096196/psai/releases/tag/v2.5.1) 选择 EXE 或 ZIP，核对发布说明里的 SHA-256，备份数据并退出 Photoshop。
2. 运行 EXE 自动安装或更新。手动安装请解压 ZIP，将单个 `Dreamer` 文件夹放入 Photoshop 的 `Plug-ins` 目录。
3. 重新打开 Photoshop，从增效工具菜单打开 Dreamer。
4. 打开 Dreamer 即可进入免费插件；账号登录可选，无需激活码和设备绑定。
5. 直接生图只需配置 GRS Key；需要看图升级或 AI 搭档时，再配置 Chat 服务。先用照片副本完成一次 1K、单候选测试。

### macOS Apple Silicon 2.5.0（预发布）

[GitHub 下载 2.5.0](https://github.com/2771096196/psai/releases/tag/v2.5.0-macos-arm64) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.0-macos-arm64) · [百度网盘](https://pan.baidu.com/s/1g82Xp6oSy_pX0Q9yP3I-qg?pwd=1234)（提取码 **1234**）

适用于 M 系列 Mac 与 Photoshop 2026。可按组预览、还原透明前景并重试贴回。升级前备份 `Dreamer/user-data`。本包未经过 Developer ID 签名和 Apple 公证，首次启动请阅读[官网安装指引](https://thoudreamer.com/#download-macos)。

`Dreamer-2.5.0-macos-arm64-commercial-20261212-180348.zip`（122,855,020 字节）

SHA-256 `b69c3035ce81d3c933b41e68169f86dc07cbd4d45b93afeee2db81e5fc85ef2b`

### macOS Apple Silicon 2.2.2（历史预发布）

[GitHub 下载 2.2.2](https://github.com/2771096196/psai/releases/tag/v2.2.2-macos-arm64) · [备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.2.2-macos-arm64) · [百度网盘](https://pan.baidu.com/s/1q4OgU-wRyVW6SK4xU6WLMA?pwd=1234)（提取码 **1234**）。

- 修复修图工坊初始化回复通道；辉光、黑柔、白柔保留透明与半透明边缘。
- 原生颜色盘只给新增光染色；“贴回光线”和“贴回光线叠加后的图”为两个独立按钮。
- 辉光、组合修图与修图工坊突出显示全图／当前选区；模型仍由用户按需下载。

文件：`Dreamer-2.2.2-macos-arm64-commercial-20261109-041429.zip`，121,865,422 字节。
SHA-256：`b027ad3e54e21d695d0d1d3a8287d142dcc4549453b208a5633425e3025f4aea`。
2026-11-09 匿名核对了分享文件名、字节数及“永久有效”标注；未重新下载网盘文件核验摘要。
包完整性和隔离目录启动通过，安装后的工坊界面仍待实际 Photoshop 验收；无 Developer ID 签名和 Apple 公证。
升级前备份 `Dreamer/user-data`，完整替换后完全退出并重新启动 Photoshop。
两个 GitHub Release 与百度网盘均提供 2.2.2；下方 2.0.1 及更早历史版本继续保留。

### macOS Apple Silicon 2.0.1（历史版）

[Mac GitHub 下载](https://github.com/2771096196/psai/releases/tag/v2.0.1-macos-arm64) ·
[备用镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.0.1-macos-arm64) ·
[百度网盘 2.0.1](https://pan.baidu.com/s/1twyI48WAKHyZ3psQjXgphQ?pwd=1234)（提取码 `1234`）。
其他版本见下方历史下载列表。

适用于 M 系列芯片的 Mac。2.0.1 修复 Photoshop 首次打开原生面板时可能错过显示事件、
导致本机服务未启动的问题：加入有限次面板状态对账、启动进度与失败后的打开/重试入口；
同时刷新面板缓存版本。本轮已完成归档包的隔离目录服务启动与免注册健康检查，未在
Photoshop UI 手工验收面板、文档操作或付费模型；请用户在自己的 Photoshop 中验证。
Intel Mac 及其他系统/Photoshop 组合未独立验证；Windows 专有选区浮条不代表 Mac 已支持。
无需安装 Python；创作数据保存在插件内 `Dreamer/user-data`，少量界面偏好保存在
Photoshop UXP 存储。更新前请备份。

安装仍是解压单个 `Dreamer` 文件夹、放入实际 Photoshop 的 `Plug-ins` 并完全重启。
这个包尚未做 Apple Developer ID 签名和公证，GitHub 标记为预发布，不承诺下载后零提示：

1. 首次启动按 Photoshop 提示允许运行；若 macOS 阻止 `start_agent.command`，到
   **系统设置 → 隐私与安全性 → 仍要打开**，系统认证由本人完成。
2. 确认来自上述可信下载入口后，在 Terminal 的整包组件提示中输入一次 `y`。
   启动器先核验完整性，再仅清除此包 `scripts` / `python` 的隔离属性；这会跳过这些
   组件的 Apple 首次检查，不等于 Apple 公证，也不需要逐个允许动态库或关闭系统保护。
3. 回到面板重试，确认服务就绪。相同文件未被重新隔离时无需重复整包确认；不同 macOS
   策略可能仍有独立系统授权，不能保证固定点击次数。

## 隐私、凭据与能力边界

- Dreamer 的会话、参考图、生成结果、设置、日志和账号会话保存在本机。Windows 默认使用 `%LOCALAPPDATA%\Dreamer\user-data`，macOS 使用插件目录中的 `Dreamer/user-data`；以插件储存设置里显示的实际目录为准，升级前请先备份。
- Chat Key 与 GRS Key 分开配置，只用于调用相应服务；不要把 Token、API Key、AK、密码或客户原图发到公开 Issue、群聊、截图和诊断日志中。
- 生成模型具有随机性，人物身份、手指、文字、精确结构和像素级局部控制仍可能出错。重要项目请保留原图、使用小选区、单目标多轮和 Photoshop 蒙版复检。
- “保护人物”“只改光线”等是工作流约束和验收目标，不是对第三方生成模型的绝对保证。

## 下载、交流与共创

- [GitHub 主仓 · Windows 2.5.1 预发布](https://github.com/2771096196/psai/releases/tag/v2.5.1)
- [GitHub 备用镜像 · Windows 2.5.1 预发布](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.1)
- [GitHub · Windows 2.0.1 稳定历史版](https://github.com/2771096196/psai/releases/tag/v2.0.1)
- [百度网盘 · Windows 2.5.1](https://pan.baidu.com/s/1ayY3s3a1oWKYBKUZDs_ESw?pwd=7777)（提取码 `7777`，永久有效，EXE + ZIP）
- [百度网盘 · Windows 旧版 2.2.2 / 安装器 r2](https://pan.baidu.com/s/1SRWh1TUFCek5F953ZRG-wg?pwd=1234)（提取码：`1234`，永久有效，EXE + ZIP）
- [百度网盘 · Windows 旧版 2.2.1 / 安装器 r4](https://pan.baidu.com/s/1OaS2AYEjv16HG-FFA79WEw?pwd=jr37)（提取码：`jr37`，EXE + ZIP）
- [百度网盘 · Windows 2.1.0 历史版](https://pan.baidu.com/s/1dmtggvoJ1GQvhoS1xGwjxA?pwd=7777)（提取码：`7777`，永久有效）
- [百度网盘 · Windows 1.5.1 历史版](https://pan.baidu.com/s/1hYnnX6qBmLpRAJXAS8NN7w?pwd=7777)（提取码：`7777`，此旧分享不提供 2.1.0）
- [GitHub · macOS Apple Silicon 2.0.1](https://github.com/2771096196/psai/releases/tag/v2.0.1-macos-arm64)
- [GitHub · macOS Apple Silicon 2.5.0 预发布](https://github.com/2771096196/psai/releases/tag/v2.5.0-macos-arm64)
- [百度网盘 · macOS Apple Silicon 2.5.0](https://pan.baidu.com/s/1g82Xp6oSy_pX0Q9yP3I-qg?pwd=1234)（提取码 `1234`）
- [百度网盘 · macOS Apple Silicon 2.2.2 历史版](https://pan.baidu.com/s/1q4OgU-wRyVW6SK4xU6WLMA?pwd=1234)（提取码：`1234`，永久有效）
- [百度网盘 · macOS Apple Silicon 2.0.1](https://pan.baidu.com/s/1twyI48WAKHyZ3psQjXgphQ?pwd=1234)（提取码：`1234`）
- [百度网盘 · macOS Apple Silicon 1.5.1 历史版](https://pan.baidu.com/s/1c1VHg00ToS5YzgFKCJ_BaA?pwd=7777)（提取码：`7777`，永久有效）
- [Dreamer 官方网站](https://thoudreamer.com/)
- Dreamer QQ 群：`465662008`
- 暖树微信：`wxthou`（添加时请备注“Dreamer”）。欢迎联系我们，交流使用反馈、修图工作流与共创想法。

### 版本列表与历史下载

新增版本不会删除旧 Release、旧附件或旧网盘分享。旧版的功能、账号与兼容要求以对应 Release 说明为准；升级或回退前先备份插件储存设置中显示的用户数据目录。

| 平台 | 版本 | GitHub 主仓 / 镜像 | 百度网盘 |
| --- | --- | --- | --- |
| macOS Apple Silicon | 2.5.0（当前预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.5.0-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.0-macos-arm64) | [下载](https://pan.baidu.com/s/1g82Xp6oSy_pX0Q9yP3I-qg?pwd=1234)，`1234` |
| macOS Apple Silicon | 2.2.2（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.2.2-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.2.2-macos-arm64) | [下载](https://pan.baidu.com/s/1q4OgU-wRyVW6SK4xU6WLMA?pwd=1234)，`1234`，永久有效 |
| macOS Apple Silicon | 2.0.1（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.0.1-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.0.1-macos-arm64) | [下载](https://pan.baidu.com/s/1twyI48WAKHyZ3psQjXgphQ?pwd=1234)，`1234` |
| macOS Apple Silicon | 2.0.0（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.0.0-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.0.0-macos-arm64) | 尚未提供 |
| macOS Apple Silicon | 1.5.1（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v1.5.1-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.5.1-macos-arm64) | [下载](https://pan.baidu.com/s/1c1VHg00ToS5YzgFKCJ_BaA?pwd=7777)，`7777` |
| macOS Apple Silicon | 1.5.0（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v1.5.0-macos-arm64) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.5.0-macos-arm64) | [下载](https://pan.baidu.com/s/1Wn0wueAA6DHd6K72NRECEw?pwd=1234)，`1234` |
| Windows x64 | 2.5.1（当前预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.5.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.5.1) | [下载](https://pan.baidu.com/s/1ayY3s3a1oWKYBKUZDs_ESw?pwd=7777)，`7777`，永久有效，EXE + ZIP |
| Windows x64 | 2.2.2 / r2（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.2.2) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.2.2) | [下载](https://pan.baidu.com/s/1SRWh1TUFCek5F953ZRG-wg?pwd=1234)，`1234`，永久有效，EXE + ZIP |
| Windows x64 | 2.2.1 / r4（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.2.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.2.1) | [下载](https://pan.baidu.com/s/1OaS2AYEjv16HG-FFA79WEw?pwd=jr37)，`jr37`，EXE + ZIP |
| Windows x64 | 2.1.1（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.1.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.1.1) | 未提供独立分享 |
| Windows x64 | 2.1.0（历史预发布） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.1.0) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.1.0) | [下载](https://pan.baidu.com/s/1dmtggvoJ1GQvhoS1xGwjxA?pwd=7777)，`7777`，永久有效 |
| Windows x64 | 2.0.1（稳定历史版） | [主仓](https://github.com/2771096196/psai/releases/tag/v2.0.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v2.0.1) | [历史链接](https://pan.baidu.com/s/1oTV_VPtUFSzj1M3518sp_A?pwd=7777)，`7777` |
| Windows x64 | 1.5.1（历史版） | [主仓](https://github.com/2771096196/psai/releases/tag/v1.5.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.5.1) | [下载](https://pan.baidu.com/s/1hYnnX6qBmLpRAJXAS8NN7w?pwd=7777)，`7777` |
| Windows x64 | 1.5.0 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.5.0) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.5.0) | [下载](https://pan.baidu.com/s/1DJzGsDOd6EcTDCLOrJ-MAw?pwd=1234)，`1234` |
| Windows x64 | 1.4.2 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.4.2) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.4.2) | — |
| Windows x64 | 1.4.1 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.4.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.4.1) | — |
| Windows x64 | 1.4.0 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.4.0) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.4.0) | — |
| Windows x64 | 1.3.1 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.3.1) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.3.1) | — |
| Windows x64 | 1.3.0 | [主仓](https://github.com/2771096196/psai/releases/tag/v1.3.0) / [镜像](https://github.com/2771096196/PSAI-Dreamer/releases/tag/v1.3.0) | — |

[全部 GitHub Releases](https://github.com/2771096196/psai/releases) · [全部镜像 Releases](https://github.com/2771096196/PSAI-Dreamer/releases) · [官网版本列表](https://thoudreamer.com/#release-history)

欢迎提交可复现的 Bug、前后效果、职业工作流、提示词预设和 Skills。反馈时请附版本、
Photoshop 版本、复现步骤和脱敏后的诊断信息；不要公开任何 Key、账号密码、客户原图或
含隐私的本机路径。
