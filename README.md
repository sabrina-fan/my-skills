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

做"不廉价"的高品质界面，按 register 分流：**brand**（落地页/品牌站，做奇观与个性）、**product**（dashboard/后台/发布向导，重清晰与密度）、**commerce**（商品页/购物车/结算，自带反暗黑套路规则）。使用流程：

1. **Design Read**：判 register 和气质，输出一行设计判读，确认后再动手；
2. **调三旋钮**：SOUL（个性）/ SPECTACLE（视觉引擎强度）/ DENSITY（信息密度），product 页固定低奇观、高密度；
3. **铺基底**：全页共享工艺底线（禁纯 `#fff`/`#000`、发丝边框、色彩锁定）；brand 叠颗粒/大标题/分层景深，product 先从色板库选色再写 CSS；
4. **分路实现**：brand 选 soul 人设 + 搭一个 hero 引擎（Three.js / Canvas / GSAP / 纯 CSS 五档）；product 按页面职责套 product-ui（读的页）或 workflow-ui（操作的页）；
5. **交付前**：跑 cheapness 黑名单（渐变字、六连图标卡、无来源假数据等）+ preflight 清单。

后续迭代用动词命令，不重跑全流程：`audit` 只读体检、`bolder` 太素、`quieter` 太闹、`soul` 没记忆点、`densify` 调密度、`redesign` 改版。小程序/H5 方法层直接可用，小程序只需把引擎降级（GSAP → IntersectionObserver + CSS 动画，Three.js 一般砍掉）。

**impeccable**（https://github.com/pbakaus/impeccable）——同是高品质前端设计 skill，由 Anthropic 官方 frontend-design skill 演化而来（作者 Paul Bakaus，Apache 2.0）：1 个 skill、23 个命令、59 条确定性检测规则、浏览器实时迭代，比 finesse-ui 更激进，要求按获奖设计总监标准"all out"交付。

## oil-skill-creator（像做产品一样写 Skill）

地址：https://github.com/oil-oil/oil-skill-creator（MIT）

用来创建、评审、整改和发布 Agent Skill 的 skill。关心的不只是说明有没有写完，而是这个 Skill 是否值得安装、能否稳定执行、是否适合能力较弱的模型、效果不好时能不能找到真正的设计原因。三种模式：**创建**（从零设计可复用 Skill，产出可执行可验证的文件）、**Review**（只读报告，按 P0/P1/P2 排列问题）、**整改**（确认需要修复后按需写入）。自带触发测试、效果聚合、本地评审页、可重复发布包，以及对 Token 开销和弱模型可读性的检查。

## pstack（agentic 工程工作流集，源自 Cursor 生态）

上游：https://github.com/cursor/plugins 的 cursor-team-kit（作者 Lauren Tan/@poteto，Cursor 插件形态）

49 个 skill：25 个工作流（含总入口 `pstack-mode`，其内部还带 23 个场景 playbook）+ 24 条 `pstack-principle-*` 单条原则。

### 怎么用

起步一句话：`/pstack-mode <要做什么 + 怎么算完成>`。pstack-mode 内置一张场景路由表，把当前任务映射到对应 playbook 或 leaf skill，步骤逐条落进 todo，不许静默跳过——不用自己背哪个 skill 管什么，说清场景就行：

- **写功能/跨模块改动** → `feature` playbook：调查 → 澄清 → 实现 → 验证 → 交付
- **修 bug** → `bug-fix` playbook：先复现再动手，根因优先于症状
- **搞不懂代码** → `investigation` playbook；问"X 怎么工作/该放哪层"用 `pstack-how`，问"为什么这么设计/回归分析"用 `pstack-why`
- **方案没把握** → `prototype` playbook 先做个草样让结果说话，或 `pstack-arena`（N 个候选同题竞争、择优嫁接）；争议大的设计过 `pstack-interrogate`（多视角对抗评审）
- **并行铺开** → `pstack-swarm`（N 个 worker 跑完汇总成一份报告）
- **PR 看护** → `babysit` playbook：盯 CI、回 bugbot 评论，按 fix / dismiss / ask 三档处理
- **准备合并** → `shipping` playbook：CI 绿不等于安全，独立 verdict 过一遍才许落
- **长任务/无人值守** → `autonomous-run` + `pstack-show-me-your-work`（每个决策落一行 TSV 日志，事后可审计）
- **验收** → `prove-it-works` 原则（对真实产物验证，"编译过了"不算数）；项目没有验证手段时 `pstack-create-verification-skill` 现造一个
- **任务后复盘** → `pstack-reflect`（3 个并行评审子代理过 transcript，可复用经验回写进既有 skill）

高频 leaf skill：`pstack-unslop`（写任何文字前过一遍去 AI 腔，always-apply）、`pstack-tdd`、`pstack-no-comments`（评审前清多余注释）、`pstack-correct`（把反复犯的错变成不可能再犯——先架构、再类型、最后 lint）、`pstack-benchmark-checklist`（报性能数字前先自查它到底测了什么）、`pstack-recall`（上下文丢了从历史和共享记录重建）。

原则是被引用的单条规则文件，用到才读：laziness-protocol（能删不加）、fix-root-causes、prove-it-works、model-the-domain（领域逻辑收进结构，不散成 if）、subtract-before-you-add、guard-the-context-window（bulk 路由给子代理）等 24 条。

### 适配到自己的 agent（通用路径）

上游是 Cursor 插件格式（`pstack/skills/<名>/SKILL.md` + Cursor 专属 frontmatter），迁到任何支持 skill 的 agent 走四步：

1. **拷目录**：skill 目录放进自己 agent 的 skills 目录（Claude Code `~/.claude/skills/`、Codex `~/.codex/skills/`、Devin `~/.config/devin/skills/` 等）。
2. **规范化 frontmatter**：保住 `name`/`description`；`model:`、`triggers:`、`subagent_type` 等字段按宿主语法改写，宿主不认识的删掉（多数会忽略，但保险起见还是规范化）。
3. **模型路由**：pstack 假设"执行"和"评审"可以走不同模型。宿主支持按任务/子代理选模型就映射成自己的两档；不支持就全程一个模型，工作流照样成立——模型选择本来就是本地偏好不是硬性要求。
4. **子代理**：swarm / arena / interrogate / reflect 都要派子代理。两条路：用宿主自己的派发机制（Claude Code 的 Task、Devin 的 profile、Codex 的子代理），或者**统一用 herdr**（终端 agent 工作区管理器，`herdr pane split` 开窗格 + `herdr agent start` 起子代理进程）——只要能跑 shell 命令的 agent 都能用它派，不依赖宿主原生机制。注意 herdr 里子代理完成不会主动通知主线程，得用哨兵文件或轮询 `herdr agent list` 判完成（`agent wait` 实测会漏事件挂死）。

想长期跟上游更新的，可加一层工程化：留一份上游只读 checkout → 写个脚本做机械转换（目录改名、frontmatter 规范化、语法替换）→ 自己的语义定制单独存成 patch。`git pull` 上游后重跑转换 + dry-run 重放 patch，上游更新和本地定制两不丢。Cursor 专属的部分（`/loop`、control-cli / control-ui、setup-pstack）不通用，直接跳过。

## Jev / TypeSafe 生态

地址：`jev-cli`（`uv tool install jev-cli`，author tumf，MIT）；jev-review 用的是自己的修改 fork：https://github.com/sabrina-fan/jev-review（基于 NiazMorshed2007/jev-review，加了 451 兜底严格校验和 noul 不变量裁决工作流）

一组"可编程常识"工具，把自然语言和应用状态变成代码能组合的 typed judgment / 概率。模型端点自选：默认 TypeSafe 官方 API，也支持 Vercel AI Gateway / OpenRouter / 自建代理（`JEV_PROVIDER` + `JEV_ENDPOINT` + `JEV_API_KEY` + `JEV_MODEL`）。

三个 skill 配套（日常主力是 jev-review，另外两个按角色分清）：

- **jev-cli**：`jev` 命令本体，四种题型（`noul` 是非概率 0–1、`choice` 显式 criteria 选 key、`score` 有序刻度、`run` 批量发题）。注意上游 jev-review 本身不用它（纯 HTTP 调 API）——CLI 依赖来自我的 fork 增量（451 兜底回放 `jev run -`、`noul-check.py` 调 `jev run`）和项目级用法（重构预检调 `jev choice`）。`jev-mcp` 是它的 stdio MCP 版。
- **jev-review**：编码任务的标量反馈循环——实现后先 `jev_review` 建立 baseline（按 correctness / cognitive complexity / coupling / modularity / tests / reliability / security 等维度逐项打分），然后**自己**诊断最弱维度的根因（Jev 只给分数和置信度，不给根因分析），做最小改进、跑验证，再带 `previousEvaluation` 复评，直到重要指标改善或没有合理改动可做。需求不变量和正确性判定走配套的 `noul-check.py`（noul 裁决工作流），不用开放刻度分。
- **typesafe-ai**：给"想在自家应用里嵌入 Jev 能力做产品"的开发者用的构建指引——只拿 Jev 当评审/评估工具的话用不到，可不装。

配套用法：heirloom 仓 `prod-qa-loop` 拿 jev 做生产巡检的每步廉价决策（账本保证覆盖续测）；重构流水线的 jev 预检把剥掉可配对行后的残差交给 `jev choice` 判别机械变换还是行为变化，提示审查重点；Beacon 记忆管线的 trace 评估也走 Jev（见下条）。

**压缩恢复 hook（自写模式，任何有 post-compaction 钩子的宿主都能用）**：解决"摘要式压缩丢失细节"的通用方案——宿主内建压缩跑完后，hook 脚本重载会话的完整历史，让 Jev 逐个判定 tool call/result 是否还有价值，和压缩后上下文（摘要+保留尾部）去重，把丢掉的有效细节**逐字**补回（通过宿主的上下文注入机制，封顶 10 条/6000 字符）。通用用法四步：①找一个能在压缩后触发的钩子（Devin `PostCompaction`、Claude Code 压缩 hook 等）②脚本读**会话完整存储**（别读压缩后快照——Devin 的真历史在 `sessions.db.message_nodes`，transcript json 压缩前后会暂缺，改读 db 后消除空窗、判定还能覆盖被压缩的历史）③调 Jev `noul` 逐条评分、和压缩后上下文去重，把缺失细节写回 ④静默容错、不阻塞会话。实测 458 次有效判定：297 次发现摘要没丢东西不用补、72 次撞快照空窗（改 db 后不再发生）、89 次真补回丢失细节（文件路径/报错原文/命令）——注入有上限且必过去重闸，无输出即零噪声。参考实现：https://github.com/sabrina-fan/fast-jev-compaction 的 `src/devin-post-compaction.ts`（Devin 版，~200 行，`tamaratran/fast-jev-compaction` 的修改 fork）；高频后台任务走便宜端点（中转站 `jev-latest`），主链路 MCP 仍走官方 API。

## Beacon + Hindsight（agent 记忆管线）

两个开源工具拼起来的记忆系统：agent 踩过的坑自动攒成记忆和 skill，下次遇到"这问题是不是修过"先查再动手。

- **Beacon**（MIT）：https://github.com/Asymptote-Labs/agent-beacon ｜ https://docs.beacon.sh。采集各家 agent 的会话记录，筛出值得留的经验。
- **Hindsight**（开源记忆库，本机 Docker 跑）：把批准过的经验消化成长期事实库。它内部要配一个 LLM 做提炼，模型自选（我用 GLM，换谁都行）。
- **Jev**：只负责筛选环节的打分，不参与日常检索；评估端点可配（官方 TypeSafe 或 OpenCode Zen 免费模型）。

### 日常怎么用

大部分事不用管——采集器常驻后台自动记会话，你要做的是两件：**定期收割**和**干活前查一下**。

1. **定期收割**（一周一次或发版后）：

   ```bash
   beacon memory evaluations run      # Jev 给新会话打分
   beacon memory candidates list      # 看筛出来的候选经验
   beacon memory candidates approve <id>   # 觉得有用的批准入库
   beacon memory skills install <id>  # 装成项目的 beacon-* skill
   ```

   approve 之前都是候选、不生效，打分低的让它沉底——记忆宁缺毋滥。

2. **干活前查一下**：拿不准"这问题之前修没修过"时，让 agent 调 `get_memory_context`（把任务描述丢给它）或 `search_memory` 搜关键词。已装好的 `beacon-*` skill 就是普通 skill，直接用。查不到就按现状排查，记忆是加速层不是前置条件。

### 要自己补的部分

官方不支持的 agent（Codex / zcode / Kimi 等）靠导入器把历史会话灌进来；评估按项目分区跑完合回主库；`beacon mcp serve` 接进各家 agent 的配置；全局规则加一句"先 `search_memory` 再动手"提醒 agent 真去查。这套整合层和两份手册已开源：https://github.com/sabrina-fan/beacon-hindsight-pipeline（见「我沉淀的」一节）。

---

# 四、我沉淀的 skill

以下都是实际项目开发过程中踩坑、提炼、泛化出来的，不是社区来源。均已开源（GitHub：sabrina-fan）。前五个是 skill，克隆后把对应目录复制到 skill 目录即可使用；后两个是管线整合层和 MCP+skill 包，按各自 README 安装。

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

## beacon-hindsight-pipeline（agent 记忆管线整合层）

仓库：https://github.com/sabrina-fan/beacon-hindsight-pipeline

把开源组件 Beacon + Hindsight + Jev 串成"会话 → 记忆 → skill"管线的自写整合层：5 个官方不支持的 harness 会话导入器（codex / zcode / devin / kimi / opencode，确定性 uuid5 事件 id、增量水位线、UTF-8 字节限长）、按项目分区跑 Jev 评估的驱动脚本、把 Hindsight LLM 调用转给免费模型的 OpenAI 兼容 shim，外加安装踩坑 README 和全链路 PIPELINE 手册。管线机制见「社区 skill · Beacon + Hindsight」条。

## jev-review（MCP + skill，修改 fork）

仓库：https://github.com/sabrina-fan/jev-review

基于 NiazMorshed2007/jev-review（MIT）的修改版，两层配套：MCP server 暴露 `jev_review` 打分工具，bundled skill 提供"baseline → 诊断 → 改进 → 复评"循环纪律。我的增量：Jev client 451 错误时 CLI 兜底的严格校验（带契约测试）、skill 新增 noul 不变量裁决工作流（INV/FALS 成对提问防虚高，raw 与去注释双状态交叉验证，配 `noul-check.py` / `strip_comments.py`）。用法见「社区 skill · Jev / TypeSafe 生态」条。

## fast-jev-compaction（压缩恢复，修改 fork）

仓库：https://github.com/sabrina-fan/fast-jev-compaction

基于 tamaratran/fast-jev-compaction（MIT）的修改版。上游核心：压缩不做有损摘要，让 Jev 给每个 tool call/result 打分，删判为过期的、留下的逐字保留。我的增量：`JEV_*`/`TYPESAFE_*` 环境变量层（任意 System One 兼容端点可换）、CLI、`jev-compaction-mcp` stdio MCP server、`devin-post-compaction.ts` 压缩后恢复 hook（重载 transcript → Jev 判定 → 去重 → 逐字补回丢失细节）。用法见「社区 skill · Jev / TypeSafe 生态」条的"压缩恢复 hook"段。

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

---

# 六、语音与实时通信模型 / 服务

岁阅传家（heirloom）真实跑通的语音/RTC 栈：方言路由实时 ASR、TTS、音色克隆、LLM 网关、声网 RTC。供应商总表见 `docs/agents/vendor-map.md`。

## 实时 ASR：方言路由三供应商（腾讯 / 豆包 / 讯飞）

按用户方言选首发供应商，并发满或失败自动落下一级：

- **粤语** → 腾讯主用 → 豆包 → 讯飞（实测腾讯独优，讯飞会把粤语词改写为普通话）
- **普通话/四川/东北/台湾/贵阳** → 豆包主用（单价低、实测三家持平）→ 讯飞 → 腾讯
- **其余方言** → 讯飞转写大模型主用（`autodialect` 202 方言；维/藏需 `autominor` 工单）→ 豆包 → 腾讯
- **昆明/南宁/黑吉辽/泛吴语** → 腾讯主用 → 讯飞 → 豆包

各家要点：

- **豆包 Seed-ASR**（官方 resource `volc.seedasr.sauc.duration`，Agent Plan 9.9 元版）：`wss://openspeech.bytedance.com/api/v3/plan/sauc/bigmodel_async`，握手 header `X-Api-Key`（火山方舟 ARK key）+ `X-Api-Resource-Id` + `X-Api-Request-Id` + `X-Api-Sequence: "-1"`，自定义二进制帧（gzip JSON）。**只收 MP3**（PCM16 直发会被关）；收完最后一帧上游 close(1000) 是正常收尾；实测 100 路真并发全放行，首字 p50≈2.9s
- **腾讯实时 ASR**：服务端用腾讯云 SecretId/SecretKey 换短时 Ticket，客户端持票直连；"1 秒 ≤3 秒音频"发包限速；账号并发实测上限 47 路，超限报 `4006 并发超限`，未出字时掐断 → 兜底链无缝接管
- **讯飞转写大模型**：开放平台 APPID + APIKey + APISecret 鉴权；注意账号采购的并发路数（我买的 5 路），满了要排队或落兜底

## TTS：腾讯云 TTS（听书/聊天）+ 百炼 CosyVoice（旁白/克隆）

- **听书、聊天语音** → **腾讯云 TTS**（SecretId/SecretKey 鉴权，官方 Node SDK `tencentcloud-sdk-nodejs`）：异步合成，句级并发 4 路、在途 ≤16 路比较稳（实测 32 路触发 `LimitExceeded` 突发墙）
- **短剧/老照片旁白、声音复刻** → **阿里百炼 CosyVoice**（`DASHSCOPE_API_KEY`）：**预设音色官方模型 `cosyvoice-v3`、克隆/复刻 `cosyvoice-v3.5`**

## 声音克隆（百炼 voice-enrollment）

10–20 秒干净人声注册成音色 ID，供 CosyVoice 调用。四步：

1. `GET /api/v1/uploads?action=getPolicy&model=voice-enrollment`（Bearer 认证）申请 OSS 临时凭证
2. multipart 表单上传音频到 OSS（`file` 字段必须最后），得到 `oss://` 引用地址
3. `POST /api/v1/services/audio/tts/customization`：`model=voice-enrollment`、`action=create_voice`、**`target_model=cosyvoice-v3.5`**，header 加 `X-DashScope-OssResourceResolve: enable`，返回 voice_id
4. voice_id 存起来供 TTS 用

坑：音色绑定注册账户，换 API key 后旧音色报 engine 418，要用保留的原始录音重新注册——样本文件务必留好。

## 对话 LLM：网关路由，doubao-lite 默认

各家都是 OpenAI 兼容端点 + 官方 key：豆包走火山方舟 `ARK_API_KEY`（默认 doubao-lite 档），qwen 走 `DASHSCOPE_API_KEY`，deepseek 走官方 API key。供应商切换做成可配的，不写死模型名。实测：doubao Agent Plan 100 并发 99 过（上限≈100 路）；qwen-plus 100/100 全过、TTFB p50≈0.9s。

坑：非流式长请求 ~150s 无字节会被服务端掐断（`fetch failed`）——长任务必须 `stream:true`。

## 声网 Agora RTC（线上通话访谈）

H5 通话页用 Web SDK（`agora-rtc-sdk-ng`），服务端纯 Node 自实现 AccessToken2 协议（`apps/api/src/video-call/agora-token.ts`，版本前缀 007，hmac-sha256 + zlib + base64，~90 行，无需声网后端 SDK）。App Certificate 永不离开服务端；云录制走独立 token + webhook。免费额度够联调，生产按分钟计费。

---

**官方凭证一览**（去各家控制台开通后拿）：

| 服务 | 官方要什么 | 说明 |
|------|-----------|------|
| 豆包 ASR | 火山方舟 ARK API Key + resource `volc.seedasr.sauc.duration` | 火山引擎控制台开通 Seed-ASR 计费包 |
| 讯飞 ASR | APPID + APIKey + APISecret | 讯飞开放平台「实时语音转写大模型」 |
| 腾讯 ASR / TTS | SecretId + SecretKey | 腾讯云控制台，同一对凭证 |
| CosyVoice / qwen | `DASHSCOPE_API_KEY` | 阿里百炼控制台 |
| 豆包 LLM | `ARK_API_KEY` | 火山方舟，OpenAI 兼容端点 |
| deepseek | 官方 API Key | deepseek 开放平台，OpenAI 兼容端点 |
| 声网 | App ID + App Certificate | 声网控制台，32 位十六进制 |
