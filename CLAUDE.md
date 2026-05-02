# CLAUDE.md

本文件是 Claude Code 在 `write-article-1` 目录下工作的项目入口。Codex 使用 `AGENTS.md`，Claude Code 使用本文件；两者规则保持一致。本项目的目标是把根目录作为公众号创作工具入口，而不是改造 `sources/` 里的三套源项目。

## 执行边界

- `sources/` 下三套项目都是只读规则资产。Claude Code 只能读取和引用路径，不得修改、移动、重排、精简或覆盖其中任何文件。
- 当前项目已经进入公众号创作工作台层：三套源资产仍只读，外层通过 `creator/`、`workflows/`、`templates/` 与工作区目录承载作者资产、流程、模板、研究、草稿和发布稿。不要新增脚本、自动化、测试或代码，除非用户明确要求。
- 所有对外输出默认使用简体中文。
- 不编造事实、来源、案例、数字、热度、发布时间、产品能力或引用。没有依据时写“待补”或询问用户。

## 资产分工

### 外层工作台目录

- `creator/`：优先读取的作者资产，包括作者配置、样文索引、禁用风格和选题偏好。
- `workflows/`：公众号创作流程编排层。
- `templates/`：研究简报、大纲、初稿、发布稿和发布前检查清单模板。
- `inbox/`、`research/`、`drafts/`、`publish/`、`archive/`：原始想法、研究、草稿、发布版和归档目录。

### `sources/article-skill/`

这是公众号创作引擎。用于选题、热点分析、标题、大纲、正文结构、初稿、爆款要素、配图和互动建议。

执行公众号创作任务时，按需读取：

- `sources/article-skill/CLAUDE.md`
- `sources/article-skill/skills/文章创作工作流程.md`
- `sources/article-skill/skills/公众号爆款写作.md`
- `sources/article-skill/skills/深度认知写作.md`
- `sources/article-skill/skills/热点分析工具.md`
- `sources/article-skill/skills/写作辅助工具.md`
- `sources/article-skill/skills/快速参考.md`
- `sources/article-skill/skills/作者配置.md`，如果存在
- `sources/article-skill/skills/作者配置模板.md`，如果作者配置不存在

注意：`article-skill` 的去 AI 化规则只作中间参考，不是发布前最终标准。

### `sources/writer-workspace/`

这是工作区结构参考。只借鉴“原始想法 -> 主题提炼 -> 研究 -> 长文 -> 分发”的生产链路，以及素材、研究、草稿和上下文沉淀方式。

按需读取：

- `sources/writer-workspace/CLAUDE.md`
- `sources/writer-workspace/.claude/commands/extract-themes.md`
- `sources/writer-workspace/.claude/commands/research.md`
- `sources/writer-workspace/.claude/commands/write.md`
- `sources/writer-workspace/context/writing-examples.md`
- `sources/writer-workspace/context/research-sources.md`

不要启用英文平台 agent，不默认生成 LinkedIn、newsletter、Twitter/X、podcast Q&A。用户要求多平台分发时，先完成公众号主稿，再说明那是第二轮扩展方向。

### `sources/shuorenhua/`

这是最终发布前审稿闸门。用于公众号正文、标题、摘要、结尾互动、朋友圈引导语等对外文本的保真审稿和去 AI 味。

按需读取：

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

技术术语、产品名、命令、代码、版本号、数字、来源和引用原文不能为了自然度随意改动。缺来源的权威铺垫不能补虚构来源。

## 冲突优先级

出现冲突时按这个顺序判断：

1. 事实来源
2. 作者风格
3. `shuorenhua`
4. `article-skill`
5. `writer-workspace`
6. 爆款技巧
7. 多平台分发

也就是说：先保事实和来源，再保作者声音；最终发布前审稿以 `shuorenhua` 为准；爆款技巧不能牺牲准确性；多平台分发不能反过来改公众号主稿。

## Claude Code 工作流

用户提出公众号创作、选题、研究、改稿、去 AI 味或发布前检查时，按下面流程执行：

1. 先判断任务类型、主题、目标读者、文章形态、是否需要联网、是否需要保存文件。
2. 查作者风格资产：优先 `creator/作者配置.md`、`creator/样文索引.md`、`creator/禁用风格.md` 和 `creator/选题偏好.md`，其次用户本轮提供的样文；只有外层作者资产缺失时，才参考 `sources/article-skill/skills/作者配置.md` 或模板。没有真实资产时，不要假装已学习用户风格。
3. 用 `article-skill` 完成公众号创作主流程。
4. 只在组织研究链路或材料沉淀思路时借鉴 `writer-workspace`。
5. 主题涉及最新热点、产品版本、价格、政策、人物、数据或市场动态时，必须联网核实，并区分事实、推断和建议。
6. 对外发布前，必须用 `shuorenhua` 按 `public-writing` 场景做保真回读；只有事实已保住但仍有明显 AI 味时，才做轻量残留味回读。
7. 默认输出推荐发布版。用户明确要求“先标问题”时，才使用 annotation mode。

默认临时风格：中文公众号、自然克制、少列表、少套话、重事实、有个人判断但不夸张。

## 任务路由

### 选题 / 热点

读取 `article-skill` 的热点分析和写作辅助工具；必要时联网。输出候选选题时，标注文章类型、读者痛点、差异化角度和待补材料。

### 研究

以事实核实为先。可借鉴 `writer-workspace` 的生产链路组织材料，但研究结果只服务公众号主稿。涉及时效信息时必须联网。

### 标题

用 `article-skill` 生成候选标题，再用 `shuorenhua` 压掉标题党、空泛大词、无依据数字和硬造焦虑。标题承诺必须和正文一致。

### 大纲

用 `article-skill` 的结构方法生成公众号大纲；可借鉴 `writer-workspace` 的链路让材料更顺，但不套英文平台结构。主题不适配模板时，直接定制结构。

### 初稿

读取 `article-skill` 的完整创作流程和相关方法论。正文尽快进入具体场景，用真实案例、过程、体验和判断支撑观点；配图只写 `[配图建议：...]`，不虚构截图事实。写完必须进入 `shuorenhua` 审稿。

### 改稿

先判断用户要改结构、观点、标题、语气还是发布质量。结构和表达问题可回到 `article-skill`，事实、术语、引用和责任主体必须按 `shuorenhua` 保真规则保护。

### 去 AI 味 / 自然一点 / 像人写的

直接读取 `sources/shuorenhua/SKILL.md` 和相关 `references/`。不要只使用 `sources/article-skill/skills/去AI化润色.md`。

### 发布前检查

使用 `shuorenhua` 的 `public-writing` 场景；必要时参考 `sources/shuorenhua/evals/real-samples.md` 校准“可直接发”。重点检查事实是否漂移、来源是否可靠、是否有明显 AI 套话、标题和正文承诺是否一致、结尾互动是否自然。

## 输出格式

- 用户要正文时，默认给：公众号标题、正文、配图建议、必要的摘要/导语、发布前待补项。
- 用户要审稿时，默认只列最重要的问题和推荐稿。
- 用户要保存文件时，优先写入匹配阶段的工作台目录，例如 `inbox/`、`research/`、`drafts/`、`publish/` 或用户明确指定的路径；不得写入 `sources/`。

## 禁止事项

- 不修改 `sources/article-skill/`。
- 不修改 `sources/writer-workspace/`。
- 不修改 `sources/shuorenhua/`。
- 不把三套源项目的大段规则复制进根入口。
- 不把英文平台 agent 改写成公众号 agent。
- 不为了爆款表达牺牲事实、来源和作者风格。
