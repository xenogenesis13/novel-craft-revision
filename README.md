# novel-craft-revision

**全题材小说与剧本创作、双向改编及去 AI 味改稿总控引擎（Universal Novel & Scriptwriting Craft Engine · Agent Skill v3.5）**

面向支持开放 `SKILL.md` 规范的 AI Agent 工具（Claude Code、Cursor、Codex CLI、GitHub Copilot、Antigravity 等），提供一套开箱即用、结构严密的**小说 + 全品类剧本**策划、正文/分场剧本撰写、双向无损改编、去 AI 味精修与长线防崩体系。

> **English Summary**: An industrial-grade fiction writing, screenwriting (Film/TV, Vertical Short Dramas, Audio Dramas, Game Scripts), bidirectional adaptation, and anti-AI-slop revision skill built on the open `SKILL.md` standard. Enforces style sovereignty, Swain MRU scene dynamics, strict POV/camera boundaries, villain-IQ guardrails, and a continuity state machine.

---

## 一、 双载体自适应支持（小说模式 + 剧本模式）

安装后，Agent 会根据你的创作需求自动路由至对应载体规范，彻底解决“拿写小说的心理旁白去写废剧本”或“拿干巴大纲去凑小说”的通病：

| 创作载体 | 覆盖品类 | 核心执行标准 |
| :--- | :--- | :--- |
| **小说模式 (Novel Mode)** | 长篇连载网文、中短篇类型小说、严肃/出版文学 | 单镜头限知 POV、零阅读压力清澈语流、自然段落与短对白呼吸气口、具象事理自明 |
| **剧本模式 (Script Mode)** | **影视长剧/电影**、**竖屏短剧/动态漫剧**、**广播剧/有声剧**、**游戏互动叙事 (AVG/RPG)** | **“镜头拍不出来、麦克风录不到的心理总结一字不写”**：标准场头 + `△` 现在时可拍动作行 + 上口潜台词对白 + 分品类节奏钩子（页均 1 分钟 / 短剧前 3 秒入戏与 30–45 秒翻转 / 广播剧 `SFX` 音效锚点） |
| **双向无损改编** | 小说 ⇄ 各品类剧本互转 | 小说转剧本“五步剥壳外化法”（剥除旁白转动作道具） · 剧本扩小说“四维感官补完法” |

---

## 二、 核心设计理念

1. **作品原生声线最高（拒绝模板夺舍）**：先锚定作品自身的题材基因与样章/样片声线，八大题材模块按需调取，绝不用单一固定套路覆盖原作灵魂。
2. **零阻力沉浸表达**：通过“源头控词密度 + 事理/画面自明”消除理解门槛；严禁生造黑话轰炸与导游式硬科普。
3. **悲喜全面软性化**：取消机械搞笑 KPI、催泪配额与人设标签复读，让幽默与悲悯顺应人物处境自然流露。
4. **严格信息边界与对手智商在线**：严守三方信息差（读者或观众 / 主角 / 对手）与公平线索原则（Fair Play），内置【反派不降智九条检查清单】。
5. **彻底清零 AI 烂俗套话与说书人腔**：内置一级 AI 套话黑名单（如“瞳孔骤缩 / 嘴角玩味 / 看似…实则…”）、公文路标清理、禁止居高临下概括群众与非面板题材中括号报菜名。

---

## 三、 内置 11 项自然语言工作流指令

直接向你的 Agent 输入对应口令或自然语言意图即可调用：

| 指令 / 意图 | 核心产出 |
| :--- | :--- |
| `【新项立项 / 剧本策划】` | 锁定载体（小说/长剧/短剧漫剧/广播剧/游戏）、题材调性、Logline、硬规则与声线锚点 |
| `【大纲 / 分集规划】` | 构建分卷脉络或分集梗概，排布主暗线交汇、人物弧光与阶段钩子 |
| `【人物建档 / 角色小传】` | 四维驱动内核立体角色卡（过往心结 / 立身准则 / 眼前目标 / 内在课题）与台词声线 |
| `【章节蓝图 / 分场细纲】` | 轻量化小说章节规划卡或剧本分场节拍表（Beat Sheet） |
| `【小说正文撰写】` | 清澈顺畅、贴合样章语感、呼吸自然、无 AI 套话的小说章节正文 |
| `【标准剧本撰写】` | 标准场头、`△` 纯视听动作行、上口潜台词对白与集末卡点钩子 |
| `【小说 ⇄ 剧本改编】` | 小说章节与标准分场剧本之间的双向无损改编 |
| `【改稿诊断 / 重修】` | 排查阅读阻力或不可拍废戏、逻辑穿帮与标签复读，执行最小改动或同声调重塑 |
| `【悬念与智商审查】` | 核查三方信息差、线索公平性与反派智商逻辑 |
| `【去 AI 味精修】` | 清洗 AI 黑名单套话、公文翻案腔与感知滤镜，保护对白留白气口 |
| `【状态归档】` | 提取客观时空、伤势妆造、关键道具流转与知情增量，更新《动态状态追踪卡》 |

---

## 四、 目录结构（`SKILL.md` + 模块化参考手册）

```text
novel-craft-revision/
├── SKILL.md                                        # 双载体总控路由、七大创作底线与指令集（v3.5）
├── README.md
├── LICENSE
└── references/
    ├── 01_project-templates.md                     # 小说与剧本通用六大标准文档模版
    ├── 02_scene-sequencing-mru.md                  # 场景动力学（Scene & Sequel）、MRU 与晚进早出
    ├── 03_character-four-layers.md                 # 角色四维驱动内核、弧光与去标签化群像
    ├── 04_dialogue-and-subtext.md                  # 自然对白、潜台词留白与剧本上口台词守则
    ├── 05_authenticity-and-de-ai.md                # 真实感重塑与去 AI 味一级黑名单
    ├── 06_prose-smells-and-anti-patterns.md        # 常见文字/台词异味、九大反模式与自检五条
    ├── 07_continuity-and-state-machine.md          # 长篇小说与多集剧本连贯性动态状态机
    ├── 08_genre-modules.md                         # 八大主流题材适配规则
    ├── 09_human-writing-voice.md                   # 中文活人感、口语呼吸节奏与生活肌理指南
    ├── 10_cliche-transcendence.md                  # 陈词滥调超越与四维正交反套路重构法
    ├── 11_suspense-and-villain-iq.md               # 悬念控制、三方信息差与反派不降智九条清单
    ├── 12_revision-protocol.md                     # 小说与剧本诊断及最小改动改稿协议
    ├── 15_scriptwriting-and-adaptation.md          # 全品类剧本格式规范（影视/短剧漫剧/广播剧/游戏）与双向改编
    ├── 00_style-pacing-and-tragicomedy.md          # [选修] 强节奏视听与交叉剪辑技法库
    ├── 13_folk-mystery-benchmarks.md               # [选修] 古风公案、民俗志怪与规则博弈参考库
    └── 14_22-module-pipeline-configs.md            # [选修] 22 模块外部创作流水线映射配置
```

---

## 五、 快速安装 (Quick Install)

将本仓库克隆或下载到你的 Agent 工具 `skills/` 目录即可自动识别加载：

```bash
# Claude Code / Codex / Cursor 等兼容 SKILL.md 规范的工具
git clone https://github.com/xenogenesis13/novel-craft-revision.git ~/.claude/skills/novel-craft-revision

# Antigravity / Gemini 风格目录
git clone https://github.com/xenogenesis13/novel-craft-revision.git ~/.gemini/config/skills/novel-craft-revision
```

---

## License

MIT License
