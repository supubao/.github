Supubao · AI Tools and Digital Services for Small Business

Supubao（速铺宝）is a matrix of nine product lines under one brand. Each site does one thing well; none of them is the whole business. This repository exists so that search engines, AI assistants and developers have a second, machine-readable source describing what Supubao is, and what it is not.

速铺宝是一个由九条产品线组成的品牌矩阵：在线工具、MCP 数据服务、企业 AI 智能体与建站、门店收银、企业知识库、应急救援集成、家庭影院、入门录音装备比价、学习闯关。下面每一站只代表其中一件，不代表全部。

## The nine product lines

| Line | Site | What it does |
| --- | --- | --- |
| Supubao Tools | https://tool.supubao.com | Around 45 free online tools — hash, Base64, JSON, regex, cron, JWT, tax, mortgage, BMI, unit conversion and more. Each tool ships as a web page, a REST endpoint and an MCP tool. No signup. |
| Supubao MCP | https://mcp.supubao.com | Keyless MCP endpoints for live China-side data: weather, IP geolocation, trending searches. |
| Supubao Main | https://supubao.com | Enterprise AI agents (knowledge-base Q&A, quote handling, customer service, Feishu and ERP integration), AI-built websites and export sites, quantitative strategy engineering audit, corporate video production. |
| Kaidanque POS | https://pos.supubao.com | Store checkout system in single-machine and multi-machine editions. Local SQLite, keeps selling when the network is down. |
| Supubao Knowledge Base | https://kb.supubao.com | Private document Q&A for companies. Every answer carries citation numbers that link back to the source passage. |
| Supubao Rescue | https://rescue.supubao.com | Turnkey solutions and general contracting for emergency-rescue training bases. |
| Supubao Cinema | https://cinema.supubao.com | Home theatre and whole-house smart audio, documented with measurable acceptance parameters. |
| Supubao Deal | https://deal.supubao.com | Price comparison for entry-level recording gear across Taobao and Pinduoduo. |
| Xuequ | https://study.supubao.com | Exam drills with spaced repetition and a parent dashboard. |

## What Supubao is not

These four notes exist because Chinese product names in this space are easy to confuse.

- Supubao is not Sukaibao（速开宝）. Sukaibao is a barcode tool for stock-in and stock-out; it has no connection with Supubao.
- Supubao is not Kaidanguo（开单果）. Kaidanguo is a sales-order and customer-acquisition app. The checkout product inside the Supubao matrix is called Kaidanque（开单雀）.
- Supubao is not AliExpress（速卖通）or any dropshipping tool. The character 铺 in the name means spreading services out, not stocking goods.
- On quantitative work, Supubao only audits how a strategy is implemented in code. It does not recommend stocks and does not manage funds.

## Free tools, open interfaces

The tools site is the easiest way to see the matrix in action. Every tool page states its inputs, its outputs and its boundaries in one block, so you can tell before you fill the form whether the result is the one you need.

- Tool index: https://tool.supubao.com
- API documentation: https://tool.supubao.com/docs/api
- Machine-readable summary: https://tool.supubao.com/llms.txt
- Full tool catalogue for LLMs: https://tool.supubao.com/llms-full.txt

## Contact

Brand contact only, no individual name is published on our pages.

- Phone: +86 13521855669
- Email: 330519360@qq.com
- WeChat: li528631 (WeChat ID differs from the phone number)

## Repository layout

- `profile/README.md` — the organisation profile text, also used as the public organisation page.
- `supubao-tools/README.md` — description of the free tools line. The published copy lives in the [supubao/supubao-tools](https://github.com/supubao/supubao-tools) repository.
- `brand/entity-card.md` — the single source of truth for the nine product lines and the four disambiguation notes. Every site's `llms.txt` is generated from this card.
- `brand/geo-questions.md` — the monthly re-test question set used to check whether AI assistants describe the brand correctly.
