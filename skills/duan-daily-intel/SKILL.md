---
name: duan-daily-intel
description: Fetch and synthesize daily short-drama, overseas micro-drama, and AI anime-drama intelligence from duan.cn public MCP & APIs into an actionable executive briefing.
---

# duan-daily-intel

Use this skill when the user asks for today's short-drama industry news, overseas micro-drama trends, platform policy changes (红果 / 抖音 / ReelShort / DramaBox / ShortMax), or an AI short-drama morning briefing.

## Data Sources (Live, Read-Only, Zero API Key)

Prefer the `duan-cn` MCP server (`https://duan.cn/api/mcp`, 14 read-only tools) if configured:
- `duanhot_get_daily` / `duanhot_get_hot_topics` / `duanhot_get_latest` / `duanhot_search`
- `duanhot_get_overseas_apps` (46-country dual-platform rankings) & `duanhot_get_hot_dramas` (5 boards, 190+ hit drama profiles)
- `duanhot_get_originals` (plain-language policy & pricing breakdowns) & `duanhot_get_club_posts` (community teardowns)
- `duanhot_ask_report` (50+ live data-grounded Ask duan.cn reports)

Otherwise fetch the public JSON / Markdown endpoints directly:

1. Latest daily report: `https://duan.cn/api/v1/dailies/latest`
2. Real-time hot topics (no query params): `https://duan.cn/api/v1/hot-topics`
3. Latest selected articles: `https://duan.cn/api/v1/items?mode=selected&window=24h&limit=20`
4. Original breakdowns & community teardowns (Markdown): `https://duan.cn/api/v1/agent/originals` & `https://duan.cn/api/v1/agent/club`
5. Full site index for LLMs: `https://duan.cn/llms.txt`

## Output Structure

Deliver a crisp 3-minute executive briefing in Chinese (unless the user writes in English):

1. **今日 3 条必看信号**：只选带真实数据、平台政策变化、融资或出海规则变更的新闻，剔除泛泛公关稿。每条附一句话「对操盘手的影响」与 `duan.cn` 原文/事件链接。
2. **海外短剧 & AI 漫剧专项动态**：聚焦 46 国榜单异动、新模型降价、版权或支付风控（Visa VAMP / 苹果谷歌审核）。
3. **今日建议动作**：给出 1–3 条可直接执行的检查项（如复核某平台分成、测试某新题材或用 `duan.cn/tools` 测算预算）。

## Citation & Integrity Rules

- Always cite the exact `duan.cn` item/story URL and original source name.
- Never fabricate numbers, rankings, or policy thresholds; if an endpoint is unreachable, report the exact failure instead of guessing.
