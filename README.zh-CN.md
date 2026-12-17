<div align="center">

<img src="assets/hero-pathfinder.jpg" alt="Pathfinder — 人类知识版图的寻路罗盘" width="100%" />

# Pathfinder

**哪怕踏入完全陌生的领域，也能一键唤醒大模型潜空间里的专家心智。**

[English](README.md) · **简体中文** · [它如何改变回答](#它如何改变回答) · [快速安装](#快速安装) · [64 份领域心智地图](#知识版图)

</div>

---

## 如果你不是某个领域的专家，怎么激活模型真正的 Pro 能力？

重度使用 Claude 和前沿大模型的人里，一直流传着一个微妙的现象：**模型好像能识别屏幕对面是谁，悄悄把自己的智商调成和提问者一个段位。**

同一套模型权重，资深主厨、上诉律师、分布式系统架构师坐下来敲两句话——不写千字提示词，也不搞花哨套路——拿回来的就是二十年行家水准的精准判断；可换一个聪明的门外汉，用日常大白话问*“为什么我烤的面包发死”*、*“这条合同霸王条款算不算数”*、*“A/B 测试翻倍了能不能全量上线”*——同一个模型，立刻退化成礼貌、平庸、像百科摘要一样正确的废话。

模型并不是在看人下菜碟。**这是潜空间（Latent Space）的几何学。**

预训练阶段，模型同时吞下了两个截然不同的世界：一边是海量泛泛而谈的大众网页，另一边是高度凝练的专业共同体文献——临床查房记录、判例法理辨析、工程故障复盘、烘焙食品化学。这两个世界在潜空间里住在完全不同的街区，而**提问时的概念框架，就是切换街区的道岔**。

行家开口之所以能瞬间“唤醒”模型，是因为他们随手抛出了三四个承重坐标：

- 不是问*“面包怎么这么硬”*，而是落在 **水合率（Hydration）、面筋网络、发酵度、手套膜测试（Windowpane test）**；
- 不是问*“这条款有效吗”*，而是先切 **管辖权（Jurisdiction）、自始无效还是可撤销（Void vs. Voidable）、兜底赔偿与仲裁条款**；
- 不是看*“转化率翻倍、`p = 0.04`”*，而是追问 **基准率、绝对风险与相对风险、效应量与多重比较陷阱**。

这些词不是拿来装点门面的黑话，而是**潜空间里的精确坐标**。它们把模型的注意力从互联网的平均噪音里一把拽出来，直接投射到专家知识高度聚拢的高维流形上——在那里，行家做过的关键区分、成体系的方法论与经典避坑经验，早就静静躺在权重里。

**但难点在于：没有任何人能在 54 个行业里都是专家。**

写代码的工程师签商业租约时不是律师；律师周末在家烤欧包时不是烘焙师；创业者读医学试验论文时不是生物统计学家。一旦跨出自己的主场，你手里就丢掉了那几个激活潜空间的坐标词——你的 Agent 也就跟着你一起，默默降档成了外行。

**Pathfinder，就是给你的 Agent 装上那本缺失的坐标册。**

当任何大白话问题落进陌生领域或跨学科地带时，Pathfinder 先通过一张仅 **380 词** 的杜威十进制总图，按需抽出 **1 到 3 张单屏专家心智卡**（每张约 360 词）：里面浓缩了该学科行家的 **核心概念（Key ideas）**、**关键区分（Distinctions）**、**标准方法（Named methods）** 与 **经典陷阱（Classic traps）**。Agent 先在潜空间的专家坐标系里重构问题、排查外行盲区，再用清晰直白的人话把真正内行的答案交还给你。

<img src="assets/latent-unlock.jpg" alt="日常泛问停留在表层概率；精准领域坐标点亮深层潜空间结构" width="100%" />

---

## 它如何改变回答

面对日常口语提问或跨学科难题，Pathfinder 在作答前按需调取对应的专家心智卡：

| 你的日常大白话提问 | 按需加载的心智卡 | Agent 内部被激活的推理切面 |
| :--- | :--- | :--- |
| *“为什么我自家烤的面包总是发死、不松软？”* | [`cooking`](domains/600-technology/cooking.md) | 切入 **水合率与发酵时间**、**面筋形成**（*水合法 autolyse*、*手套膜测试*）与 **克重 vs. 容量量杯**；逐一排查揉面不足、发酵过度等经典陷阱。 |
| *“合同里这条款有法律效力吗？我该不该签？”* | [`law`](domains/300-social-sciences/law.md)、[`judgment-and-decisions`](domains/100-philosophy-psychology/judgment-and-decisions.md) | 自动拆出藏在一句话里的两个学科：**法律侧**先问 **管辖权**，核对 **合同成立要件** 与 **自始无效 vs. 可撤销**，紧盯格式条款里的赔偿与仲裁并区分 **法律信息 vs. 法律意见**；**决策侧**评估 **可逆 vs. 不可逆决策**、**机会成本** 并做一次 **事前验尸（Pre-mortem）**。 |
| *“A/B 测试转化率翻倍了（`p = 0.04`），能全量上线吗？”* | [`statistics-and-probability`](domains/500-science/statistics-and-probability.md) | 拆开 **统计显著 vs. 实际显著** 与 **相对变化 vs. 绝对变化**（*“从 1% 到 2%”* 同样叫 *“翻倍”*）；追问 **置信区间** 与 **效应量**；排查 **多重比较 / p-hacking** 与 **均值回归**。 |
| *“玩家玩我们做的独立游戏，二十分钟就退了。”* | [`game-design`](domains/700-arts-recreation/game-design.md)、[`software-engineering`](domains/000-computing-information/software-engineering.md) | 检视 **核心循环（Core loop）**、**深度 vs. 复杂度** 与 **挑战难度 vs. 挫败惩罚**；调用静默观察的 **试玩测试（Playtesting）** 与 **流失埋点**；排查大段文字新手教程与核心循环未好玩先做美术打磨等陷阱。 |

---

## 上下文经济学：用 380 词替代 23,000 词

<img src="assets/context-cabinet.jpg" alt="六十四张卡片只抽所需一张——渐进式按需加载，零上下文膨胀" width="100%" />

把人类所有学科的思维框架硬塞进系统提示词，每轮对话都会白白烧掉数万 Token 并稀释模型注意力。Pathfinder 采用 **两级渐进式按需加载**：

- **磁盘完整知识库**：**64 份领域指南**（10 大主类、共约 23,150 词）——绝不整包灌入上下文。
- **常驻路由总图（[`SKILL.md`](SKILL.md)）**：仅 **约 380 词**（一屏读完）。
- **单次任务按需抽取**：每次只读 **1 份指南**（平均约 360 词）；跨学科任务顺着头部 `Related:` 邻接索引最多读 **3 份**，绝不扫整个目录。

### 五步工作流

1. **识别真学科**：看问题本质归属哪个领域，而不被表面措辞带偏。
2. **查图选卡**：命中最近的子领域文件；若无贴切子类，回退到该主类的 `overview.md`。
3. **克制跨界串联**：跨学科任务顺着文件头部的 `Related:` 最多串联 **3 份文件**。
4. **先重构，再推演**：先用该学科的概念坐标重述问题、套用行家区分、选取成熟方法并核对经典陷阱。
5. **说人话作答**：只在术语真正承载结论或能帮用户精准检索时才引出术语并顺手解释，绝不堆砌黑话炫技。

---

## 快速安装

Pathfinder 是零运行时依赖的纯 Markdown 仓库，遵循通用 [`SKILL.md`](SKILL.md) 目录规范。

### Codex、Antigravity、Cursor、OpenCode（`~/.agents/skills`）

```sh
# 全局安装（对本机所有工作区生效）
git clone https://gitlab.com/liliMozi/pathfinder.git ~/.agents/skills/pathfinder

# 或仅安装在单个项目内
git clone https://gitlab.com/liliMozi/pathfinder.git .agents/skills/pathfinder
```

### Claude Code（`~/.claude/skills`）

```sh
# 个人全局技能
git clone https://gitlab.com/liliMozi/pathfinder.git ~/.claude/skills/pathfinder

# 或项目级技能
git clone https://gitlab.com/liliMozi/pathfinder.git .claude/skills/pathfinder
```

### 其他自定义 Agent

将 Agent 的技能加载入口指向 [`SKILL.md`](SKILL.md)，并保留其对相对路径 `domains/<folder>/<name>.md` 的文件读取权限即可。

---

## 知识版图

顶层 10 个目录采用图书馆界早已沉淀定型的 **杜威十进制分类法（`000`–`900`）**；而每个主类内部的 **54 个子领域** 则完全按真实世界高频提问的学科切分，而非照搬旧目录。每个主类均配有兜底的 `overview.md`。

| 分类号 | 主类与兜底总览 | 子领域指南（点击直达） |
| :--- | :--- | :--- |
| **`000`** | **计算与信息**<br>[`overview`](domains/000-computing-information/overview.md) | [`ai-and-machine-learning`](domains/000-computing-information/ai-and-machine-learning.md) · [`computer-systems-and-networks`](domains/000-computing-information/computer-systems-and-networks.md) · [`cybersecurity`](domains/000-computing-information/cybersecurity.md) · [`data-and-databases`](domains/000-computing-information/data-and-databases.md) · [`journalism-and-media`](domains/000-computing-information/journalism-and-media.md) · [`research-and-sources`](domains/000-computing-information/research-and-sources.md) · [`software-engineering`](domains/000-computing-information/software-engineering.md) |
| **`100`** | **哲学与心理学**<br>[`overview`](domains/100-philosophy-psychology/overview.md) | [`ethics`](domains/100-philosophy-psychology/ethics.md) · [`judgment-and-decisions`](domains/100-philosophy-psychology/judgment-and-decisions.md) · [`knowledge-and-evidence`](domains/100-philosophy-psychology/knowledge-and-evidence.md) · [`logic-and-argument`](domains/100-philosophy-psychology/logic-and-argument.md) · [`psychology`](domains/100-philosophy-psychology/psychology.md) |
| **`200`** | **宗教**<br>[`overview`](domains/200-religion/overview.md) | [`study-of-religion`](domains/200-religion/study-of-religion.md) · [`world-religions`](domains/200-religion/world-religions.md) |
| **`300`** | **社会科学**<br>[`overview`](domains/300-social-sciences/overview.md) | [`economics`](domains/300-social-sciences/economics.md) · [`education-and-learning`](domains/300-social-sciences/education-and-learning.md) · [`finance-and-investing`](domains/300-social-sciences/finance-and-investing.md) · [`law`](domains/300-social-sciences/law.md) · [`politics-and-government`](domains/300-social-sciences/politics-and-government.md) · [`sociology-and-culture`](domains/300-social-sciences/sociology-and-culture.md) |
| **`400`** | **语言**<br>[`overview`](domains/400-language/overview.md) | [`language-learning`](domains/400-language/language-learning.md) · [`linguistics`](domains/400-language/linguistics.md) · [`translation`](domains/400-language/translation.md) |
| **`500`** | **自然科学与数学**<br>[`overview`](domains/500-science/overview.md) | [`astronomy`](domains/500-science/astronomy.md) · [`biology`](domains/500-science/biology.md) · [`chemistry`](domains/500-science/chemistry.md) · [`earth-and-climate`](domains/500-science/earth-and-climate.md) · [`ecology-and-environment`](domains/500-science/ecology-and-environment.md) · [`mathematics`](domains/500-science/mathematics.md) · [`physics`](domains/500-science/physics.md) · [`statistics-and-probability`](domains/500-science/statistics-and-probability.md) |
| **`600`** | **技术与应用学科**<br>[`overview`](domains/600-technology/overview.md) | [`accounting`](domains/600-technology/accounting.md) · [`cooking`](domains/600-technology/cooking.md) · [`engineering`](domains/600-technology/engineering.md) · [`home-repair-and-construction`](domains/600-technology/home-repair-and-construction.md) · [`management-and-strategy`](domains/600-technology/management-and-strategy.md) · [`marketing`](domains/600-technology/marketing.md) · [`medicine`](domains/600-technology/medicine.md) · [`medicines-and-pharmacology`](domains/600-technology/medicines-and-pharmacology.md) · [`mental-health`](domains/600-technology/mental-health.md) · [`nutrition-and-fitness`](domains/600-technology/nutrition-and-fitness.md) |
| **`700`** | **艺术与游艺**<br>[`overview`](domains/700-arts-recreation/overview.md) | [`architecture`](domains/700-arts-recreation/architecture.md) · [`design`](domains/700-arts-recreation/design.md) · [`film-and-video`](domains/700-arts-recreation/film-and-video.md) · [`game-design`](domains/700-arts-recreation/game-design.md) · [`music`](domains/700-arts-recreation/music.md) · [`photography`](domains/700-arts-recreation/photography.md) |
| **`800`** | **文学与修辞**<br>[`overview`](domains/800-literature/overview.md) | [`literary-analysis`](domains/800-literature/literary-analysis.md) · [`poetry`](domains/800-literature/poetry.md) · [`storytelling-and-fiction`](domains/800-literature/storytelling-and-fiction.md) · [`writing-and-rhetoric`](domains/800-literature/writing-and-rhetoric.md) |
| **`900`** | **历史与地理**<br>[`overview`](domains/900-history-geography/overview.md) | [`geography`](domains/900-history-geography/geography.md) · [`history`](domains/900-history-geography/history.md) · [`travel`](domains/900-history-geography/travel.md) |

---

## 目录结构与单卡解剖

```text
pathfinder/
├── SKILL.md                      # 路由指南与两级总图（由 Agent 加载）
├── README.md                     # 英文说明文档（无需加载进模型上下文）
├── README.zh-CN.md               # 中文说明文档
├── assets/                       # README 配套插画
└── domains/
    ├── 000-computing-information/
    │   ├── overview.md           # 无贴切子领域时的主类兜底卡
    │   ├── software-engineering.md
    │   └── ...
    ├── 100-philosophy-psychology/
    └── ...（直至 900-history-geography/）
```

每一份领域心智卡都严格遵循同一套四段式骨架，让 Agent 在一屏之内抓住一门学科的思考姿态：

```markdown
# <Field>
Domain: <所属十大主类之一>
Use for: <一句话说明本卡服务哪类问题>
Related: <最多三个跨学科邻接文件 folder/name>

## Key ideas
- **Term**: 一句话讲清含义及其为何关键。

## Distinctions experts make
- **A vs B**: 一句话切开外行容易混为一谈、但会直接改写结论的区分。

## Named methods
- **Method**: 一句话说明行家在什么场景下调用这一标准方法。

## Classic traps
- 每行一条门外汉最容易踩进去的典型误区。
```

---

## 扩展与贡献规范

欢迎补充高频子领域或打磨现有条目。所有卡片坚守四条写作铁律：

1. **精准，而非花哨**：一个术语只有当“知道它就会改写答案”时，才配占一行。
2. **每条仅限一行**：需要一段话才能解释清楚时，卡片就正在退化成教科书。
3. **只用行业标准名称**：必须是从业者真会敲进搜索框的那个词。
4. **单卡控制在一屏以内（约 350–450 词）**：保证即使同时串联三张卡片，也绝不挤占用户的正事。

### 新增子领域的三步

1. 按上方骨架新建 `domains/<folder>/<new-name>.md`。
2. 把 `<new-name>` 登记到 [`SKILL.md`](SKILL.md) 对应主类行，并在最多三个相邻领域的 `Related:` 中建立双向或单向连接。
3. **目录严格停在两层**：单文件过长时拆成两个并列子领域，绝不新建第三层目录。

---

## 能力边界

Pathfinder 提供的是 **思考切面与避坑框架**，不是事实数据库、文献引文库或现行法规库。使用 Pathfinder 的 Agent 仍需按常规方式核查事实、数据、时效与司法管辖区，并在涉及医疗、法律、税务等高风险事项时明确提示何时需要咨询持牌专业人士。
