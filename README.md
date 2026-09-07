# My Skills 整理与分享

我开发过程中使用的全部 skill，区分社区版（别人造的）和我沉淀的（自己整理的），方便复用和分享。

---

# 一、Matt Pocock Skills

仓库：https://github.com/mattpocock/skills

## 安装

克隆仓库，把 engineering、productivity、misc 三类的 skill 复制到**当前项目**的 skill 目录下。不要安装 in-progress 和 deprecated。

## 删除

删除以下 skill：wayfinder、wizard、to-questionnaire、wait-what、git-guardrails-claude-code、migrate-to-shoehorn、scaffold-exercises、setup-pre-commit、claude-handoff、implement-spec、loop-me、retro、setup-ts-deep-modules、writing-beats、writing-fragments、writing-shape。同步删掉 ask-matt 里指向这些 skill 的路由描述。

## 主线用法

ask-matt → grill-with-docs → to-spec → to-tickets → implement(+tdd) → code-review，由 domain-modeling / codebase-design 提供共享术语。

辅助：diagnosing-bugs、prototype、research、resolving-merge-conflicts、improve-codebase-architecture、triage。元层：handoff、teach、writing-for-agents、grilling。

---

# 二、uni-app 小程序的 wot-design-uni 组件接入

`wot-design-uni` 是 Vue3 + uni-app 的多端组件库。三步接好，模板里直接写 `<wd-xxx>` 即可，无需 import。

1. 装依赖：`wot-design-uni`、`@uni-helper/uni-app-types`、`@dcloudio/types`（uni-app 的官方类型）。
2. `src/pages.json` 配 easycom，实现组件自动按需引入：

   ```json
   "easycom": {
     "autoscan": true,
     "custom": { "^wd-(.*)": "wot-design-uni/components/wd-$1/wd-$1.vue" }
   }
   ```

3. `tsconfig.json` 的 `types` 加 `@uni-helper/uni-app-types`，`vueCompilerOptions.plugins` 加 `@uni-helper/uni-app-types/volar-plugin`，补齐模板类型提示。

主题换肤：在 `App.vue` 的 `page` 选择器上用 CSS 变量定义设计 token，业务样式和组件主题都引用它。用 `--wot-color-theme: var(--你的主色)` 把组件主色收敛到项目色板，改一处全站生效。样式单位统一用 `rpx`。

配套 skill：装了 `wot-ui-v2` 这个 skill 后，agent 处理 `wd-*` 组件代码时会自动查询组件库的离线知识库（属性、事件、插槽、样式变量），覆盖组件选型、API 查询、主题定制、常见坑排查。

---

# 三、社区 skill

## beautiful-ui（AI 原生界面复刻）

地址：https://www.beautifului.dev （网站参考，MIT，无独立 GitHub repo）

一套给 AI 应用的 UI 原语：流式文本（Streaming Text）、思考轨迹（Thinking）、人审确认卡（Approval Card）、提示输入栏（Prompt Bar）、洞察卡组（Insight Cards）等，自带 shimmer、闪烁光标、滑入悬停等动画，copy-paste 即用。面向 React/Web 技术栈。

**怎么复刻到 uni-app / wot-design-uni / Vue 等其它技术栈**——核心是拆交互、不抄样式。每个组件先抽出它的核心状态变量（比如流式文本的本质是 `text` + `active` 两个 prop——输出中显示光标、结束消失），状态对了换什么框架都一样；动画尽量用原生 CSS（`@keyframes`、小程序不支持的就降级）；宿主框架已有的原子控件（图标、加载、弹层）直接复用，组件逻辑自己写；颜色/圆角收敛到 CSS 变量统一换肤。具体每种 AI 组件的复刻方式要看它自己的交互特性，没有固定模板。

## RTK（Rust Token Killer）

地址：https://github.com/dwdollar/rtk

所有 shell 命令前加 `rtk` 前缀（如 `rtk git status`、`rtk npm run build`），自动压缩命令输出、节省 token。`rtk gain` 看节省统计。配合任何 AI coding agent 使用——越是大输出命令（编译日志、目录树）省得越多。

## ponytail

地址：https://github.com/DietrichGebert/ponytail（MIT）

AI 编码 agent 的"懒惰资深开发"规则。强制走一把梯子选最简方案：先问这事该不该做（YAGNI）→ 代码库里有没有现成的 → 标准库能不能干 → 平台原生功能够不够 → 已装的依赖能不能解决 → 能不能一行搞定 → 最后才写最少能跑的代码。禁止未要求的抽象、无用脚手架、"以后再说"的预留代码。支持 `/ponytail lite|full|ultra` 三档强度，默认 full，任何编码任务都自动生效。修 bug 时强制找根因而非补症状。

## pristine（纯净原则）

地址：https://github.com/newbanser/pristine-skill（MIT）

四层因果链对抗熵增——思想→规划→执行→输出，上层不纯会逐层放大成下游冗余。核心准则：一切都像第一次写那样写。思想层追溯前提、不藏假设；规划层目标先行、拒伪需求、先校验后执行；执行层只做计划内的事、工具最小化、每轮重述状态；输出层产物和对话都要纯净、清晰、节约。跨平台适配 Claude Code / Codex / OpenCode 等，在实现、重构、修 bug、写文档、做计划时自动触发。

## anti-slop

地址：https://github.com/dmmulroy/anti-slop（MIT）

一组 Oxlint 规则，拦截 AI 生成代码的坏味道：链式类型断言、`unknown` 滥用、`Record<string, unknown>` 泛滥等。vendor 方式安装（源码拷进项目，不是 npm 依赖）。先判断项目是否适用（要有 TS/JS 源码），按框架关掉冲突规则（NestJS 关 `no-object-parameters`、测试 mock 关 `no-module-mocking` 等），再配置、试跑、处理报错。

## ego-browser

给 AI agent 用的浏览器自动化能力。基于 Chromium（ego-lite），agent 在隔离空间里复用用户的登录状态，不和人抢浏览器。通过 `ego-browser nodejs <<'EOF'` heredoc 调用，内置 snapshotText/click/js/cdp 等 helper 驱动真实浏览器：打开页面、填表单、点按钮、截图、抓数据、测 web 应用。优先于其它 web fetch/浏览器工具使用。

## vibehub

Vibe Coding 时的"术语翻译器"。用户用口语描述效果（"鼠标放上去有个小提示""点完变一下颜色"），它照常完成代码，同时在结果里点出对应的专业术语（tooltip、active 态等）并给通俗解释。边干活边补术语，不打断开发流程。

## finesse-ui（高品质界面打磨）

仓库：https://github.com/mouse-lin/finesse-skill（MIT）

做"不廉价"的高品质界面。核心方法是按**格调（register）分流**，不同页走完全不同的设计语言，不许一套皮打天下：**brand**——落地页/品牌站/作品集，设计即产品，做奇观和个性；**product**——dashboard/后台/数据表/设置页，设计服务产品，重清晰与密度，且再按页面职责分叉："读的页"（仪表盘/分析）走 product-ui，"操作的页"（发布向导/商家后台/配置/审核队列）叠 workflow-ui——编号分区卡、radio-card 选项、实时预览、提交前检查、草稿/提交分离，防的是"第三步弃填、提交错数据"；**commerce**——商品详情/列表/购物车/结算，PDP 偏 brand、PLP 偏 product，自带反 dark-pattern 禁令（假紧迫感、诱导默认勾选这类电商套路直接拒）。

流程：动手前先输出一行 **Design Read**（行业 · 气质 · register · SPECTACLE 数值 · hero 引擎）停下来等确认 → 调三个旋钮 **SOUL / SPECTACLE / DENSITY** → 铺基底。所有页共享**通用工艺底线**：中性色向品牌色相偏移（禁纯 `#fff`/`#000`）、半透明发丝边框、有色阴影、WCAG 对比度下限、**色彩锁定**（一个强调色管全页）。brand 再叠颗粒噪点、vignette、`clamp()` 负字距大标题、分层 z-index；product 必须先选色再写 CSS——色板库有 5 套带色温中性阶、16 个带明暗对的强调色、12 套即贴色板和 Linear/Stripe/Supabase 等已知 SaaS 配方，不先选色 dashboard 一定长成默认蓝。brand 接着选 soul 人设（10 种：cinematic tech、phosphor terminal、editorial、warm heritage、brutal typographic、quiet luxury……）+ 搭**一个** hero engine：Three.js/GLSL、Canvas 2D、WebGL FBO 流体、GSAP ScrollTrigger、纯 CSS 五档；SPECTACLE ≥ 7 必须真上引擎并扛住 60fps，做不到就把数值降到 4 交精致静态页，禁止半吊子引擎。交付前跑 **cheapness 黑名单**（渐变字、每节 eyebrow 小标签、01·02·03 编号、六连图标卡、无来源的 92%/4.1×、AI 紫光、无脑默认 Inter……）+ preflight 清单（reduced-motion、AA 对比度、CLS < 0.1）。

**定向迭代走动词命令**，不为一句话反馈重跑全流程：`craft` 全流程 / `init` 写 PRODUCT.md 设计简报 / `document` 从存量代码提取 design-model.yaml / `audit` 只读体检 / `bolder` `quieter` `soul` `animate` `depth` `densify` `redesign`。反馈映射内置："太素"→bolder、"太闹"→quieter、"太像 AI 做的"→soul、"太空/太挤"→densify、"加点 3D"→depth。20 个 references 按阶段加载，13 个成品示例页，动手前先开最像的那个抄模式而非抄整页。

**小程序 / H5 怎么用**——方法层全部直接可用：register 分流、三旋钮、工艺底线、色板库、黑名单、动词命令、audit 都是决策与检查逻辑，与平台无关，要换的只是引擎层。实际分工也顺：小程序页面天然偏 product / commerce register（工作台、发布流程、商城），brand 奇观大多发生在 H5 营销落地页。**H5** 基本全量可用，Three.js/GSAP/scroll-driven 随便跑，注意微信内置浏览器（尤其低端 Android）性能，守住 60fps + reduced-motion 即可。**微信小程序**（uni-app 编译目标）先换地基：单位 rpx，刘海屏/底部指示条用 `env(safe-area-inset-*)`，色彩 token 收敛进 wot-design-uni 的 CSS 变量（见第二节）。引擎逐个降级：GSAP ScrollTrigger → scroll-view + IntersectionObserver + CSS keyframes；SVG feTurbulence 颗粒 → 预烘焙噪点 PNG 平铺；Three.js → webgl canvas + 微信官方 threejs-miniprogram 适配器，但主包 2MB 限制摆着，通常放分包或直接砍掉（等价于把 SPECTACLE 降到 4 交静态页）。平台差异：小程序拿不到 prefers-reduced-motion 信号（给设置开关或默认静态）；自定义字体只能 `wx.loadFontFace` 走网络字体，包内本地字体不行；`mix-blend-mode`/`backdrop-filter` 各端各渲染器支持不一，用前真机验证。commerce 的反 dark-pattern 禁令直接当小程序商城页的验收清单用。

**impeccable**（https://github.com/pbakaus/impeccable）——同是高品质前端设计 skill，由 Anthropic 官方 frontend-design skill 演化而来（作者 Paul Bakaus，Apache 2.0）：1 个 skill、23 个命令、59 条确定性检测规则、浏览器实时迭代，比 finesse-ui 更激进，要求按获奖设计总监标准"all out"交付。

## oil-skill-creator（像做产品一样写 Skill）

地址：https://github.com/oil-oil/oil-skill-creator（MIT）

用来创建、评审、整改和发布 Agent Skill 的 skill。关心的不只是说明有没有写完，而是这个 Skill 是否值得安装、能否稳定执行、是否适合能力较弱的模型、效果不好时能不能找到真正的设计原因。三种模式：**创建**（从零设计可复用 Skill，产出可执行可验证的文件）、**Review**（只读报告，按 P0/P1/P2 排列问题）、**整改**（确认需要修复后按需写入）。自带触发测试、效果聚合、本地评审页、可重复发布包，以及对 Token 开销和弱模型可读性的检查。

---

# 四、我沉淀的 skill

以下都是实际项目开发过程中踩坑、提炼、泛化出来的，不是社区来源。均已开源（GitHub：sabrina-fan），克隆后把对应目录复制到 skill 目录即可使用。

## wechat-miniprogram-ui-restore

仓库：https://github.com/sabrina-fan/wechat-miniprogram-ui-restore

把 UI 设计稿（Figma 等）高保真还原成微信原生小程序页面（WXML/WXSS/JS）的 skill。核心流程：先看懂设计稿（页面类型、滚动/固定区、原生组件、设计宽度基准、提取共享 token、识别所有图标）→ 先搭共享布局基元（自定义导航组件、官方 tabBar、安全区计算）→ 先做静态布局再加动态状态（加载/空/错误/禁用/骨架屏）→ 真机验证（刘海屏、底部指示条、小屏高密屏）。关键技术点：自定义导航用 `wx.getMenuButtonBoundingClientRect()` 取胶囊坐标动态算高度，不硬编码；右侧胶囊区域是系统保留区，业务按钮挪到左侧；截图或真机检查前必须清 DevTools 缓存重新编译。

## rebuild-miniprogram

仓库：https://github.com/sabrina-fan/rebuild-miniprogram

改完小程序代码后，走完整的"重建 + 刷新微信开发者工具"流程，不接受热重载、旧产物或命令成功就算通过。自动探测项目的构建命令和 mp-weixin 产物路径（uni-app 一般在 `dist/build/mp-weixin`），校验 `app.json`/`project.config.json` 存在才往下走；清缓存只清 file/compile（不碰 storage/auth/all）；Cmd-Q 彻底退出开发者工具；只导入生成的 mp-weixin 目录（不导 repo 根/apps/dist）；编译后验证窗口标题、无报错、模拟器渲染、项目名四要素，失败保留证据不假装成功。

## wechat-devtools-automation-recovery

仓库：https://github.com/sabrina-fan/wechat-devtools-automation-recovery

微信开发者工具自动化连不上、白屏、真机空白时的诊断与恢复。先清 file/compile 缓存重新编译再排查（不拿旧产物诊断）；先分类故障——别因自动化连不上就重启后端，要分清 IDE HTTP 端口（9420，会返回 404）和自动化 WebSocket 端口（9422），localhost/[::1]/127.0.0.1 三种回环都试；用 `miniprogram-automator` 做协议级验证（connect + reLaunch + evaluate + screenshot，全程带超时）。白屏但几何非零时查原生渲染层（page-container/video/map/canvas 可能盖住 Vue 节点）；真机空白但模拟器正常时查模块级浏览器全局（如 TextDecoder 在手机运行时不存在，要 feature-detect + 降级）；旧 QR 是旧快照，改完代码要重建生成新 QR。文件存储超限时先清 file 缓存重试再查调用方。证据上报不含 token/cookie/.env。

## wechat-miniprogram-devtools-qa

仓库：https://github.com/sabrina-fan/wechat-miniprogram-devtools-qa

微信小程序在开发者工具里的协议优先验收与调试。用 CLI + `miniprogram-automator` 做 DOM 几何/路由/API 流程验证，Computer Use 仅作最后兜底。每次验证前必须走 clean-build gate（项目级清缓存 + 重新编译），不接受用构建成功或源码审查代替实际运行验收。截图、DOM 几何、API 响应、服务端日志都算证据，但单独一个不够——要交叉验证。和 rebuild-miniprogram（重建）、wechat-devtools-automation-recovery（恢复）组成小程序开发验证的完整链路。

## deploy-remote-project

仓库：https://github.com/sabrina-fan/deploy-remote-project

把当前项目部署/测试到远程云主机。用 Git 推代码、SSH、Docker Compose、健康检查、SSH 隧道、浏览器/API 测试。每项目按仓库隔离——独立部署目录、Compose 项目名、端口、容器、网络、卷，互不干扰。用 SSH alias 管理主机，不硬编码 IP。

---

# 五、开发工具

以下不是 skill，而是本机常驻的 CLI / 桌面工具，配合各 AI coding agent 使用。平台支持一栏只标 Win/Mac。

## opencodex（Codex 通用供应商代理）

地址：[npm @bitkyc08/opencodex](https://www.npmjs.com/package/@bitkyc08/opencodex) ｜ 平台：跨平台（CLI）

给 OpenAI Codex CLI 套一层本地代理（`ocx start` 启动），把请求转发到你指定的模型供应商（智谱、DeepSeek、自建端点等），不依赖 OpenAI 官方额度。`ocx sync` 自动拉取供应商模型列表注入 Codex 配置；`ocx stop` / `ocx restore` 一键切回原生 Codex。还支持后台 service 模式和 codex-shim（启动 codex 时自动拉起代理）。

## Cockpit Tools（AI IDE 多账号管理）

地址：https://github.com/jlcodes99/cockpit-tools ｜ 平台：Mac + Win + Linux

通用的 AI IDE 账号管理工具，支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Grok CLI / CodeBuddy / Qoder / Trae / Zed / ZCode 等十余家。多账号一键切换、配额实时监控、**应用多开并行运行**（同一个界面上跑多个独立的 Claude Code / Codex 会话，不用开多个终端窗口手动切换）。从 GitHub releases 下载安装，或拉取源码自行构建。

## ego lite（AI Agent 浏览器）

地址：https://lite.ego.app ｜ 平台：仅 Mac（Windows 版开发中）

专为 AI agent 设计的 Chromium 浏览器。agent 在隔离空间里复用用户的登录状态，不和人抢浏览器窗口。通过 heredoc CLI（`ego-lite nodejs <<'EOF'`）调用内置 snapshotText / click / js / cdp 等 helper 驱动真实浏览器：打开页面、填表单、点按钮、截图、抓数据、测 Web 应用。优先于其它 headless 或 web fetch 工具使用。

## StayAwake（防止 Mac 休眠）

地址：[ty-teo.github.io/StayAwake](https://ty-teo.github.io/StayAwake/) ｜ 平台：仅 Mac

菜单栏常驻小工具，一键设置系统级 power assertion 让 Mac 不休眠（屏幕变暗、系统进入睡眠都阻止）。跑长任务（编译、部署、模型推理、agent 自动化）时防止机器半路睡着中断。点击即切换，比 `caffeinate` 命令更直观。

## Battuta（键盘音效）

地址：https://github.com/wormforce/battuta ｜ 平台：Mac + Win

打字时播放机械键盘 / 打字机音效的桌面应用，内置多种音效风格。纯娱乐向，让长时间编码有手感。我推荐最后一个音效 BCP，石子音。开源（MIT），可在仓库里选自己喜欢的音效包。

## Typeless（AI 语音听写）

地址：https://www.typeless.com ｜ 平台：Mac + Win（另有 iOS / Android）

AI 驱动的语音输入法。按住快捷键说话，自动转写成文字并插入光标位置，支持中英文混说、自动标点、专业术语纠正。比系统自带听写准确率高一大截，写文档、写 PR 描述、回消息时解放双手。

## herdr（AI coding agent 终端工作区管理器）

地址：https://github.com/herdrdev/herdr ｜ 文档：https://herdr.dev ｜ 平台：跨平台（单二进制支持 Mac / Linux / Win）

终端里的 AI coding agent 工作区管理器。用 `herdr --session <name>` 创建命名会话，多个 agent 并行跑在不同的 session 里互不干扰；`herdr session attach` 随时切回某个会话；`herdr --remote <ssh-target>` 在远程服务器上启动 agent 会话。配合 Claude Code / Codex / pi-agent 等多 agent 场景，解决开一堆终端 tab 管不过来的问题。
