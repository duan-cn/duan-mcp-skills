# duan-mcp-skills — AI 短剧 & 短剧出海 MCP 配置与 Agent Skill 工具包

<p align="center">
  <strong>让 Claude / Cursor / Windsurf / Codex / OpenClaw 1 分钟接入全球短剧实时情报、AI 视频模型性价比天梯与海外风控规则</strong><br/>
  <sub>Official open-source MCP & Agent Skills pack by <a href="https://duan.cn/?ref=github">duan.cn</a> · 免费免 Key 开箱即用</sub>
</p>

<p align="center">
  <a href="https://duan.cn/agent?ref=github"><img src="https://img.shields.io/badge/MCP_Endpoint-duan.cn%2Fapi%2Fmcp-4f46e5?style=flat-square" alt="MCP Endpoint" /></a>
  <a href="https://duan.cn/subscribe?ref=github"><img src="https://img.shields.io/badge/Free_Bot-公司群早报-0f766e?style=flat-square" alt="Group Briefing" /></a>
  <a href="https://duan.cn/rankings/models?ref=github"><img src="https://img.shields.io/badge/Live_Data-AI_模型天梯-c83226?style=flat-square" alt="AI Models" /></a>
  <a href="https://duan.cn/tools/revenue?ref=github"><img src="https://img.shields.io/badge/Tools-红果AI分账计算器-176b75?style=flat-square" alt="Revenue Calculator" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-111827?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://duan.cn/rankings/models?ref=github-badge"><img src="https://duan.cn/og/badge/ai-models.svg" alt="duan.cn AI 短剧视频模型性价比 Top 5" width="48%" /></a>
  <a href="https://duan.cn/rankings/overseas?ref=github-badge"><img src="https://duan.cn/og/badge/overseas-top5.svg" alt="duan.cn 海外短剧 App 实时 Top 5" width="48%" /></a>
</p>

---

## 这是什么？

面向短剧制片人、出海买量投手、AI 漫剧团队与 AI Agent 开发者提供的**标准 MCP 客户端配置 + 可复用 Skill 提示词包**：

- 🔌 **零 API Key 接入**：直连 `https://duan.cn/api/mcp` 标准 Streamable HTTP MCP 服务端，实时检索短剧日报、全网热点、出海动态与 AI 视频模型价格。
- 🧠 **3 套实战 Agent Skill**：直接装进 Claude Code / Cursor / Codex / OpenClaw，一句话自动生成《每日短剧晨报》、《60 集 AI 短剧混搭预算单》、《海外拒付红线自查报告》。
- 🔒 **纯客户端配置与规范**：不包含任何闭源抓取脚本或隐私密钥，安全可审计。

---

## 1. 一分钟接入 duan.cn MCP

### 方式 A：通用 MCP JSON 配置（Claude Desktop / Cursor / Windsurf）

将下方配置添加到你的客户端 MCP 配置文件（或直接复制 [`configs/`](./configs) 中的模板）：

```json
{
  "mcpServers": {
    "duan-cn": {
      "url": "https://duan.cn/api/mcp"
    }
  }
}
```

- Claude Desktop 配置示例：[`configs/claude-desktop.json`](./configs/claude-desktop.json)
- Cursor 项目级配置示例：[`configs/cursor-mcp.json`](./configs/cursor-mcp.json)
- Windsurf 配置示例：[`configs/windsurf-mcp.json`](./configs/windsurf-mcp.json)
- 官方 MCP Registry 元数据：[`server.json`](./server.json) · 线上自发现卡片：[`.well-known/mcp/server-card.json`](https://duan.cn/.well-known/mcp/server-card.json)
- 免装 MCP 直读（纯 Markdown Agent 端点）：[`/api/v1/agent`](https://duan.cn/api/v1/agent) · [`/originals`](https://duan.cn/api/v1/agent/originals) · [`/club`](https://duan.cn/api/v1/agent/club) · [`/overseas-apps`](https://duan.cn/api/v1/agent/overseas-apps) · [`/hot-dramas`](https://duan.cn/api/v1/agent/hot-dramas) · [`/ai-models`](https://duan.cn/api/v1/agent/ai-models) · [`/model-deals`](https://duan.cn/api/v1/agent/model-deals) · [`/prompts`](https://duan.cn/api/v1/agent/prompts) · [`/overseas-radar`](https://duan.cn/api/v1/agent/overseas-radar)
- 独家干货与社区 RSS 专刊：[`/feed/originals.xml`](https://duan.cn/feed/originals.xml)（duan.cn 原创拆解） · [`/feed/club.xml`](https://duan.cn/feed/club.xml)（club.duan.cn 社区实战长文） · 全站精选：[`/feed.xml`](https://duan.cn/feed.xml)
- 完整工具列表与参数说明：[https://duan.cn/agent](https://duan.cn/agent?ref=github) · [English Global Hub](https://duan.cn/en?ref=github) · [OpenAPI v1](https://duan.cn/openapi-v1.json) · [llms.txt](https://duan.cn/llms.txt)

### 内置 13 个只读 MCP 工具（Keyless Streamable HTTP）

| 工具名 | 核心能力（English / 中文） |
| :--- | :--- |
| `duanhot_get_originals` | duan.cn original plain-language policy breakdowns, 46-country teardowns & AI model channel pricing guides |
| `duanhot_get_club_posts` | club.duan.cn community practical teardowns (overseas UA/ROI, AI drama, payment risk, policies & distribution) |
| `duanhot_get_overseas_apps` | 46-country Overseas Short-Drama App Rankings (ReelShort / DramaBox / NetShort / DramaWave) & daily movers |
| `duanhot_get_hot_dramas` | Daily hit short-drama charts (`overseas_hot` / `domestic_hot` / `comic_hot` / `ai_hot` / `domestic_new`) |
| `duanhot_get_ai_models` | AI video model cost-effectiveness index (Kling / Wan / Vidu / Seedance / Veo) + 60-episode hybrid budget |
| `duanhot_get_overseas_radar` | Overseas genre opportunity radar (Blue Ocean / Crowded / Prohibited) + 5-region CPM & monetization matrix |
| `duanhot_get_latest` | Latest curated short-drama & AI micro-drama news (24h / 7d) |
| `duanhot_search` | Keyword search across global short-drama intelligence |
| `duanhot_get_hot_topics` | Real-time multi-source hot stories Top 10 |
| `duanhot_get_story` | Full multi-source timeline & AI digest for a story |
| `duanhot_get_daily` / `weekly` / `monthly` | Structured daily, weekly, and monthly industry briefings |

---

## 2. 内置 Agent Skills（开箱即用）

| Skill 目录 | 适用场景 | 一句话触发示例 |
| :--- | :--- | :--- |
| [`skills/duan-daily-intel`](./skills/duan-daily-intel/SKILL.md) | 每日短剧行业早报、平台政策追踪、热点事件深挖 | 「帮我用 duan.cn 拉今天最重要的 5 条短剧出海和 AI 漫剧动态，整理成 3 分钟晨报」 |
| [`skills/duan-ai-model-budget`](./skills/duan-ai-model-budget/SKILL.md) | AI 短剧/漫剧视频模型选型、60 集混搭省钱预算单、分镜 Prompt | 「我要做一部 60 集欧美悬疑 AI 短剧，预算 1 万以内，按 duan.cn 最新模型价格给我出混搭方案」 |
| [`skills/duan-overseas-risk`](./skills/duan-overseas-risk/SKILL.md) | 海外短剧选品题材雷达 + Visa VAMP / Mastercard ECM 拒付红线巡检 | 「我们月交易 4000 笔、争议 28 笔、TC40 16 笔，帮我按 Visa VAMP 规则算一下有没有踩红线」 |

### 安装 Skill 到本地 Agent

```bash
git clone https://github.com/duan-cn/duan-mcp-skills.git

# 例如复制到 Claude Code / Codex / OpenClaw 的 skills 目录：
cp -r duan-mcp-skills/skills/* ~/.claude/skills/
```

---

## 3. 配套开源库与在线工具

- 📚 **AI 短剧 & 出海实战全景知识库（每日自动同步榜单）**：[github.com/duan-cn/awesome-ai-short-drama](https://github.com/duan-cn/awesome-ai-short-drama)
- 📬 **免费公司群每日早报机器人（飞书 / 企微 / 钉钉 / Telegram）**：[duan.cn/subscribe](https://duan.cn/subscribe?ref=github)
- 🧮 **红果 / 抖音 AI 剧分账计算器（含 2027 Q1 +10% 新政）**：[duan.cn/tools/revenue](https://duan.cn/tools/revenue?ref=github)
- 📊 **AI 视频模型性价比天梯与整剧算账台**：[duan.cn/rankings/models](https://duan.cn/rankings/models?ref=github)
- 🌍 **46 国海外短剧 App 榜与热播剧榜**：[duan.cn/rankings](https://duan.cn/rankings?ref=github)
- 🛠️ **免登录出海实战工具箱（拒付自检 / 分镜 Prompt / ROI / UTM / 译制报价）**：[duan.cn/tools](https://duan.cn/tools?ref=github)
- 💬 **短剧一线实战社区**：[club.duan.cn](https://club.duan.cn/?ref=github)

---

## 4. 参与共建与联系

欢迎提交新的客户端适配配置、实用 Skill 模板或工作流案例（PR & Issue 均可）。
- 官网：[https://duan.cn](https://duan.cn/?ref=github)
- 联系邮箱：`hi@duan.cn`
- 开源协议：[MIT License](./LICENSE)
