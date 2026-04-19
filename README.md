# 一题成卷 · AI 话题叙事卡牌组生成器

> 将任何 AI 话题 / 热点 / 技术概念，转化为一套 **6 张具有叙事弧线** 的可视化知识卡牌组——专为小红书、公众号、视频号等社交平台传播设计。

基于 **Claude Skills** + **万相 2.7**（Wan 2.7）构建，利用其组图一致性、原生 2K/4K 中文文字渲染和 HEX 精准控色能力，实现 **「一个话题 → 六张卡牌 → 一套完整故事」** 的内容生产闭环。

[English](#english) | [中文](#中文)

---

## 🖼️ Demo · 以 "AI Agent" 为例

下面是用这个 skill 实际跑出的一套 6 张卡牌，话题「AI Agent · 620 亿美元市场规模」：

<table>
  <tr>
    <td width="33%"><img src="./examples/card-01-hook.jpg" alt="01 Hook 引爆卡"/><br/><sub><b>01 · 🎬 Hook</b> 引爆卡</sub></td>
    <td width="33%"><img src="./examples/card-02-context.jpg" alt="02 Context 背景卡"/><br/><sub><b>02 · 🔍 Context</b> 背景卡</sub></td>
    <td width="33%"><img src="./examples/card-03-core.jpg" alt="03 Core 核心卡"/><br/><sub><b>03 · 💡 Core</b> 核心卡</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="./examples/card-04-evidence.jpg" alt="04 Evidence 论证卡"/><br/><sub><b>04 · 📊 Evidence</b> 论证卡</sub></td>
    <td width="33%"><img src="./examples/card-05-impact.jpg" alt="05 Impact 影响卡"/><br/><sub><b>05 · 🌍 Impact</b> 影响卡</sub></td>
    <td width="33%"><img src="./examples/card-06-action.jpg" alt="06 Action 行动卡"/><br/><sub><b>06 · 🚀 Action</b> 行动卡</sub></td>
  </tr>
</table>

> 全部 6 张由 **万相 2.7** 一次生成，共享同一套 HEX 色系（AI Agent 配色：`#00BFA5` 主色 / `#FF6D00` 高亮）。

---

## 🖼️ Demo · 以 "济州岛攻略" 为例（Gemini 3.1 Flash Image）

同一套叙事骨架，换个模型、换个题材，看看效果。话题「济州岛攻略 · 5 天 4 夜自由行」：

<table>
  <tr>
    <td width="33%"><img src="./examples-jeju/card-01-hook.jpg" alt="01 Hook"/><br/><sub><b>01 · 🎬 Hook</b> 30 天免签</sub></td>
    <td width="33%"><img src="./examples-jeju/card-02-context.jpg" alt="02 Context"/><br/><sub><b>02 · 🔍 Context</b> 为什么 2026 必去</sub></td>
    <td width="33%"><img src="./examples-jeju/card-03-core.jpg" alt="03 Core"/><br/><sub><b>03 · 💡 Core</b> 5 天 4 夜黄金环岛</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="./examples-jeju/card-04-evidence.jpg" alt="04 Evidence"/><br/><sub><b>04 · 📊 Evidence</b> 预算拆解</sub></td>
    <td width="33%"><img src="./examples-jeju/card-05-impact.jpg" alt="05 Impact"/><br/><sub><b>05 · 🌍 Impact</b> 谁最适合去</sub></td>
    <td width="33%"><img src="./examples-jeju/card-06-action.jpg" alt="06 Action"/><br/><sub><b>06 · 🚀 Action</b> 1 周内出发清单</sub></td>
  </tr>
</table>

> 模型：`gemini-3.1-flash-image-preview` (via [apimart.ai](https://apimart.ai/?sourceChannel=waytoagi))，3:4 · 2K · 单张 30-60s。
> **证明：同一套叙事模板 + Prompt 结构，在 Wan 2.7 / Gemini 3.1 / Seedream / DALL·E 任意模型上都能稳定出图，题材也不限于 AI。**

---

## 中文

### 🎯 这是什么

这是一个 Claude Code / Claude Desktop 的 Skill。调用后，Claude 会化身为一位 **AI 领域知识架构师 + 视觉叙事导演 + 社交传播策略师**，带你完成一套 6 张卡牌的生产：

| 卡牌 | 角色 | 任务 |
|------|------|------|
| 01 · 🎬 Hook 引爆卡 | 电影预告片 | 用一个惊人的数据 / 观点抓住注意力 |
| 02 · 🔍 Context 背景卡 | 纪录片开场 | 讲清楚"为什么现在这件事重要" |
| 03 · 💡 Core 核心卡 | 白皮书图解 | 把核心概念 / 技术讲明白 |
| 04 · 📊 Evidence 论证卡 | 研究报告 | 用数据、对比、案例证明 |
| 05 · 🌍 Impact 影响卡 | 行业分析师视角 | 展示对行业 / 职业 / 生活的影响 |
| 06 · 🚀 Action 行动卡 | 教练的清单 | 告诉读者下一步该做什么 |

### ✨ 核心能力

- **叙事驱动**：6 张卡牌构成完整叙事弧线（Hook → 背景 → 核心 → 论证 → 影响 → 行动）
- **信息密度**：每张卡牌至少 3 个具体信息点（数字、名称、时间、对比）
- **视觉一致性**：统一色彩系统 + 统一排版，通过 HEX 精准控色
- **传播优先**：每张卡牌可独立传播，组合更有力量
- **平台适配**：小红书 3:4 / 公众号 16:9 / 朋友圈 1:1

### 🚀 安装

把 `SKILL.md` 放到 Claude 的 skills 目录：

```bash
# Claude Code
mkdir -p ~/.claude/skills/narrative-cards
cp SKILL.md ~/.claude/skills/narrative-cards/

# 或 clone 仓库
git clone https://github.com/<your-username>/ai-narrative-cards-skill.git \
  ~/.claude/skills/narrative-cards
```

### 🔧 前置依赖

- 已配置 `DASHSCOPE_API_KEY` 环境变量（阿里云百炼 / 万相 2.7 API Key）
- Claude Code 或支持 Skills 的 Claude 客户端

### 💡 使用示例

在 Claude 中触发：

```
请用「一题成卷」帮我做一套卡牌，话题是：Claude 4 发布，首次在所有主流 Benchmark 超越 GPT-4o
```

Claude 会依次完成：询问受众 / 平台 / 风格 → 深度研究话题 → 设计 6 幕叙事 → 生成文字稿让你确认 → 调用万相 2.7 生成 6 张卡牌。

### 📁 目录结构

```
ai-narrative-cards-skill/
├── SKILL.md          # Skill 定义与完整 Prompt 模板
├── README.md         # 你正在看
└── LICENSE           # MIT
```

---

## English

### 🎯 What is this

A Claude Skill that transforms any AI topic into a **6-card visual narrative deck**, optimized for social media platforms (Xiaohongshu / WeChat / Video Accounts).

Powered by **Claude Skills** + **Wan 2.7** (Alibaba's image model), leveraging its multi-image consistency, native 2K/4K Chinese text rendering, and HEX-precise color control to deliver **"One topic → Six cards → One complete story."**

### ✨ Core capabilities

| Card | Role | Task |
|------|------|------|
| 01 · 🎬 Hook | Movie trailer | Grab attention with a striking data point |
| 02 · 🔍 Context | Documentary opening | Explain why this matters *now* |
| 03 · 💡 Core | Whitepaper diagram | Make the core concept clear |
| 04 · 📊 Evidence | Research report | Prove it with data and cases |
| 05 · 🌍 Impact | Industry analyst | Map effects on industries & roles |
| 06 · 🚀 Action | Coach's checklist | Tell readers what to do next |

- **Narrative-driven**: 6 cards form a complete arc (Hook → Context → Core → Evidence → Impact → Action)
- **Information density**: every card contains ≥3 concrete facts (numbers, names, timelines, comparisons)
- **Visual consistency**: unified color system + typography, HEX-precise across all 6 cards
- **Platform-ready**: 3:4 for Xiaohongshu, 16:9 for WeChat, 1:1 for feed/video

### 🚀 Install

```bash
mkdir -p ~/.claude/skills/narrative-cards
cp SKILL.md ~/.claude/skills/narrative-cards/

# Or clone
git clone https://github.com/<your-username>/ai-narrative-cards-skill.git \
  ~/.claude/skills/narrative-cards
```

### 🔧 Requirements

- `DASHSCOPE_API_KEY` env var (Aliyun Bailian / Wan 2.7 API key)
- Claude Code or any Claude client that supports Skills

### 💡 Usage

Trigger it from Claude:

```
Use "narrative-cards" to build a 6-card deck about:
Claude 4 released, first model to beat GPT-4o across every major benchmark.
```

Claude will: ask for audience / platform / style → research → design the 6-act arc →
show you the text draft for approval → call Wan 2.7 to generate all 6 cards.

---

## 📜 License

MIT License — see [LICENSE](./LICENSE).

## 🤝 Contributing

Issues and PRs welcome. If you build cards with this skill, consider sharing examples!

## 🙏 Credits

- Built for the [WaytoAGI](https://waytoagi.com) community
- Image generation powered by [Wan 2.7 / 万相 2.7](https://tongyi.aliyun.com/wanxiang/)
- Skill format: [Anthropic Claude Skills](https://docs.anthropic.com/en/docs/claude-code/skills)
