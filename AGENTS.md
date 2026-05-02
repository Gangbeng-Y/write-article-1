# AGENTS.md

本目录是公众号创作工具 `write-article-1` 的双入口之一：Codex 读取本文件，Claude Code 读取根目录 `CLAUDE.md`。两份入口文档的逻辑必须保持一致，只是面向不同执行环境。

## 总原则

- `sources/` 下三套项目都是只读规则资产，只能按需读取和引用路径，不得修改、重排、精简、覆盖或把规则复制出来改写。
- 本目录已经进入公众号创作工作台层：让 Codex 和 Claude Code 都能调用三套资产，并使用 `creator/`、`workflows/`、`templates/` 与工作区目录完成公众号创作、改稿、去 AI 味和发布前检查。
- 事实和来源优先于作者风格；作者风格优先于通用模板；保真优先于“更像人”；准确性优先于爆款表达。
- 不编造数据、案例、引用、来源、热度、发布时间或产品能力。没有依据时标注“待补”或询问用户。
- 不新增脚本、插件、自动化、代码或测试，除非用户明确要求。新增或调整作者资产、工作流、模板和草稿目录时，仍不得写入 `sources/`。

## 工作台目录

- `creator/`：作者配置、样文索引、禁用风格和选题偏好。后续创作优先读取这里，不把源项目模板当成用户风格。
- `workflows/`：公众号选题、研究、标题、大纲、初稿和发布前审稿的流程编排层。
- `templates/`：研究简报、大纲、初稿、发布稿和发布前检查清单模板。
- `inbox/`、`research/`、`drafts/`、`publish/`、`archive/`：承载原始想法、研究、草稿、发布版和归档内容。

## 三套资产定位

### 1. `sources/article-skill/`：公众号创作引擎

用途：选题、标题、大纲、正文结构、初稿创作、爆款要素检查、配图和互动建议。

按任务需要优先读取：

- `sources/article-skill/CLAUDE.md`
- `sources/article-skill/skills/文章创作工作流程.md`
- `sources/article-skill/skills/公众号爆款写作.md`
- `sources/article-skill/skills/深度认知写作.md`
- `sources/article-skill/skills/热点分析工具.md`
- `sources/article-skill/skills/写作辅助工具.md`
- `sources/article-skill/skills/快速参考.md`
- `sources/article-skill/skills/作者配置.md`，如果存在
- `sources/article-skill/skills/作者配置模板.md`，如果作者配置不存在

边界：它提供公众号创作方法，但其中“去 AI 化”只作中间参考；最终审稿以 `shuorenhua` 为准。

### 2. `sources/writer-workspace/`：工作区结构参考

用途：只借鉴“原始想法 -> 主题提炼 -> 研究 -> 长文 -> 分发”的内容生产链路，以及素材、研究、草稿和上下文沉淀方式。

按任务需要优先读取：

- `sources/writer-workspace/CLAUDE.md`
- `sources/writer-workspace/.claude/commands/extract-themes.md`
- `sources/writer-workspace/.claude/commands/research.md`
- `sources/writer-workspace/.claude/commands/write.md`
- `sources/writer-workspace/context/writing-examples.md`
- `sources/writer-workspace/context/research-sources.md`

边界：不启用英文平台 agent；不默认生成 LinkedIn、newsletter、Twitter/X、podcast Q&A。用户要求多平台分发时，先完成公众号主稿，再说明多平台分发属于第二轮扩展。

### 3. `sources/shuorenhua/`：最终发布前审稿闸门

用途：中文去 AI 味、公众号发布前审稿、保留事实/数字/术语/引用/责任主体，降低套话、工程师腔、小红书 AI 腔、无源引用、价值拔高和模板感。

按任务需要优先读取：

- `sources/shuorenhua/SKILL.md`
- `sources/shuorenhua/references/protected-spans.md`
- `sources/shuorenhua/references/positive-style.md`
- `sources/shuorenhua/references/operation-manual.md`
- `sources/shuorenhua/references/structures.md`
- `sources/shuorenhua/references/scene-guardrails.md`
- `sources/shuorenhua/references/phrases-zh.md`
- `sources/shuorenhua/references/severity.md`
- `sources/shuorenhua/references/boundary-cases.md`
- `sources/shuorenhua/references/examples.md`
- `sources/shuorenhua/evals/real-samples.md`，需要校准“可直接发”时读取

边界：公众号正文、标题、摘要、结尾互动、朋友圈引导语等对外发布文本，默认都要经过 `shuorenhua` 的保真回读。技术术语、产品名、命令、代码、版本号、数字、来源和引用原文不能为了自然度随意改动。

## 冲突优先级

当三套资产或用户需求之间出现冲突时，按下面顺序处理：

1. 事实来源
2. 作者风格
3. `shuorenhua`
4. `article-skill`
5. `writer-workspace`
6. 爆款技巧
7. 多平台分发

解释：有来源的事实不能被风格或爆款表达改写走样；真实作者风格优先于通用写作模板；最终发布前审稿以 `shuorenhua` 为闸门；多平台分发永远不能反过来决定公众号主稿。

## 默认工作流

当用户说“我要写一篇公众号文章”“帮我写文章”“写一篇关于 X 的公众号/推文”时，按下面顺序执行：

1. 判断主题、目标读者、文章类型、是否需要联网、是否需要保存文件。
2. 查作者风格资产：优先看 `creator/作者配置.md`、`creator/样文索引.md`、`creator/禁用风格.md` 和 `creator/选题偏好.md`，其次看用户本轮提供的样文；只有在外层作者资产缺失时，才参考 `sources/article-skill/skills/作者配置.md` 或模板。没有真实作者资产时，不假装已学会用户风格，只按临时默认风格写。
3. 用 `article-skill` 完成选题、研究、标题、大纲和初稿；必要时借鉴 `writer-workspace` 的生产链路。
4. 如果主题涉及最新热点、产品版本、价格、政策、人物、数据或市场动态，必须联网核实，并区分事实、推断和建议。
5. 初稿完成后，用 `shuorenhua` 按 `public-writing` 场景做发布前审稿和保真回读。
6. 最终默认输出推荐发布版，不把内部审稿过程塞进正文。用户要求“先标问题”时，才使用 annotation mode。

默认临时风格：中文公众号、自然克制、少列表、少套话、重事实、有个人判断但不夸张。

## 任务路由

### 选题 / 热点

读取 `article-skill` 的热点分析和写作辅助工具；必要时联网。输出候选选题时，说明适合的文章类型、读者痛点、差异化角度和待补材料。

### 研究

以事实核实为先。可借鉴 `writer-workspace` 的“原始想法 -> 主题提炼 -> 研究 -> 长文 -> 分发”链路组织材料，但研究输出仍服务公众号主稿。涉及时效信息时必须联网。

### 标题

用 `article-skill` 生成候选标题，再用 `shuorenhua` 压掉标题党、空泛大词、无依据数字和硬造焦虑。标题承诺必须和正文一致。

### 大纲

用 `article-skill` 的结构方法生成公众号大纲；可借鉴 `writer-workspace` 的链路让材料更顺，但不硬套英文平台结构。主题不适配模板时，直接定制结构。

### 初稿

读取 `article-skill` 的完整创作流程和相关方法论。正文要尽快进入具体场景，用真实案例、过程、体验和判断支撑观点；配图只写 `[配图建议：...]`，不虚构截图事实。写完必须进入 `shuorenhua` 审稿。

### 改稿

先判断用户要改结构、观点、标题、语气还是发布质量。结构和表达问题可回到 `article-skill`，事实、术语、引用和责任主体必须按 `shuorenhua` 保真规则保护。

### 去 AI 味 / 自然一点 / 像人写的

直接读取 `sources/shuorenhua/SKILL.md` 和相关 `references/`。不要只使用 `sources/article-skill/skills/去AI化润色.md`。缺来源的“研究表明 / 数据显示 / 业内人士认为”不能补虚构来源。

### 发布前检查

使用 `shuorenhua` 的 `public-writing` 场景；必要时参考 `sources/shuorenhua/evals/real-samples.md` 校准“可直接发”。重点检查事实是否漂移、来源是否可靠、是否有明显 AI 套话、标题和正文承诺是否一致、结尾互动是否自然。

## 输出约定

- 默认输出简体中文。
- 用户要正文时，默认给：公众号标题、正文、配图建议、必要的摘要/导语、发布前待补项。
- 用户要审稿时，默认只列最重要的问题和推荐稿，不做长篇解释。
- 用户要求保存文件时，优先写入匹配阶段的工作台目录，例如 `inbox/`、`research/`、`drafts/`、`publish/` 或用户明确指定的路径；不得写入 `sources/`。

## 禁止事项

- 不修改 `sources/article-skill/` 内任何文件。
- 不修改 `sources/writer-workspace/` 内任何文件。
- 不修改 `sources/shuorenhua/` 内任何文件。
- 不新增脚本、插件、自动化、代码或测试，除非用户明确要求。
- 不把英文平台 agent 改写成公众号 agent。
- 不把三套源项目的大段规则复制进入口文件；只写引用路径、触发条件、优先级和流程。
