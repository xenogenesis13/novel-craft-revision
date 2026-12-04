# novel-craft-revision

**全题材通用长篇小说创作、零压力流畅阅读与改稿总控引擎（Agent Skill · v3.0）**

面向支持 `SKILL.md` 规范的 AI Agent 工具（Claude Code、Codex、Antigravity、Cursor 等），提供一套开箱即用、结构完整的中文长篇小说策划、写作、去 AI 味精修与跨章防崩体系。

---

## 核心设计理念

1. **本书语感主权最高（拒绝模板夺舍）**：先锚定作品自身的题材气质与样章语感，所有赛道技法均按需选修，不用固定爆款套路覆盖原作声线。
2. **零阅读压力的清澈语流**：坚持干净、平实、顺畅的现代白话叙事，通过“源头控词密度 + 具象事理自明”降低阅读门槛；段落与对白呼吸自然，不设僵化字数/句数配额。
3. **悲喜软性自然生发**：取消强行搞笑 KPI、催泪比例配额与人设标签复读，让幽默与悲悯顺应人物性格与当下处境自然流出。
4. **单镜头限知 POV 与对手智商在线**：严守视角信息边界，反派按自身利益与认知逻辑行动，杜绝天降奇兵与降智自爆。
5. **彻底去 AI 味与说书人腔**：内置一级 AI 烂俗套话黑名单、公文翻案腔清理、禁止“上帝视角概括底层百姓”与网游中括号报菜名。

---

## 内置 10 项自然语言指令工作流

安装后，直接向你的 Agent 发送对应口令或自然语言需求即可触发对应模块：

| 指令 / 意图 | 核心产出 |
| :--- | :--- |
| `【新书立项】` | 题材气质、高概念、世界规则与代价边界、群像底色与文风锚点 |
| `【大纲规划】` | 分卷/分章脉络、主暗线交汇与长线伏笔排布 |
| `【人物建档】` | 四维内核立体人物卡（外在目标 / 内在课题 / 过往心结 / 行事准则） |
| `【章节规划】` | 轻量化章节控制卡（场景氛围、视角边界、关键推进与章末收束） |
| `【正文撰写】` | 清澈顺畅、贴合本书语感、无 AI 套话的章节正文 |
| `【改稿诊断 / 重写】` | 定位阅读阻力、逻辑穿帮与标签复读，执行最小改动或顺畅重写 |
| `【悬念审查】` | 核查三方信息差（读者 / 主角 / 对手）、线索公平性与反派逻辑 |
| `【去AI味精修】` | 清洗 AI 烂词、公文翻案腔与感知滤镜，保护对白留白与节奏 |
| `【状态归档】` | 提取客观物理事实、物品伤势流转与设定交代账本，更新动态状态卡 |
| `【选修赛道参考】` | 按需调用热血视听（`00`）或古风公案与民俗志怪（`13`）技法库 |

---

## 目录结构（`SKILL.md` + 15 份模块化参考手册）

```text
novel-craft-revision/
├── SKILL.md                                       # 总控规范与工作流入口
├── README.md
├── LICENSE
└── references/
    ├── 01_project-templates.md                    # 全题材项目大纲、人物卡、章节卡与状态卡模板
    ├── 02_scene-sequencing-mru.md                 # 场景因果节拍（MRU）与舒展进出原则
    ├── 03_character-four-layers.md                # 角色四层驱动内核与立体配角塑造
    ├── 04_dialogue-and-subtext.md                 # 自然对白、潜台词留白与动作拍子
    ├── 05_authenticity-and-de-ai.md               # 去 AI 味清洗清单与活人语流重塑
    ├── 06_prose-smells-and-anti-patterns.md       # 散文异味排雷与零压力防卡壳指南
    ├── 07_continuity-and-state-machine.md         # 长篇防崩工程与动态状态机闭环
    ├── 08_genre-modules.md                        # 主流题材语境与看点参考
    ├── 09_human-writing-voice.md                  # 地道中文语感、长短句呼吸与消肿自检
    ├── 10_cliche-transcendence.md                 # 打破陈词滥调与套路变奏思路
    ├── 11_suspense-and-villain-iq.md              # 悬念控制、限知 POV 与对手智商清单
    ├── 12_revision-protocol.md                    # 旧稿诊断与最小改动改稿协议
    ├── 00_style-pacing-and-tragicomedy.md         # 【选修】强节奏都市奇幻视听与交叉剪辑技法
    ├── 13_folk-mystery-benchmarks.md              # 【选修】古风公案、民俗志怪与规则博弈技法
    └── 14_22-module-pipeline-configs.md           # 22 模块外部创作流水线映射配置（v3.0）
```

---

## 快速安装

将本仓库克隆或下载到你的 Agent 工具 `skills/` 目录即可自动加载：

```bash
# 适用于 Antigravity / Gemini 风格目录
git clone https://github.com/xenogenesis13/novel-craft-revision.git ~/.gemini/config/skills/novel-craft-revision

# 适用于 Claude Code / Codex 等兼容 SKILL.md 规范的工具
git clone https://github.com/xenogenesis13/novel-craft-revision.git ~/.claude/skills/novel-craft-revision
```

---

## License

MIT License
