<p align="left">
  <img src="./logo.svg" width="56" height="56" alt="Flyoon logo" />
</p>

# Flyoon · 飞云

**Independent VPS plan comparison, live stock tracking, provider ownership history, and DKIM-verified buyer reviews.** *(Not affiliated with Fly.io.)*

独立、透明的 VPS 选型对比与商家信用核验平台，覆盖 57+ 家主流与特色 VPS 商家、2,800+ 款套餐、48 个机房地区及 CN2 GIA / 联通 9929 / 移动 CMIN2 / 日本软银 / 日本 IIJ 优化线路。

- **Website**: [flyoon.io](https://flyoon.io)
- **Telegram Channel**: [@FlyoonOfficial](https://t.me/FlyoonOfficial) (restock & deal alerts / 补货与特价频道)
- **VPS Guides**: [flyoon.io/vps](https://flyoon.io/vps) · [CN2 GIA](https://flyoon.io/vps/cn2-gia) · [9929](https://flyoon.io/vps/9929) · [CMIN2](https://flyoon.io/vps/cmin2) · [SoftBank](https://flyoon.io/vps/softbank) · [IIJ](https://flyoon.io/vps/iij)
- **Vendor Profiles**: [flyoon.io/vendors](https://flyoon.io/vendors) · [BandwagonHost vs DMIT](https://flyoon.io/compare/bandwagonhost-vs-dmit) · [CloudCone vs RackNerd](https://flyoon.io/compare/cloudcone-vs-racknerd) · [Hetzner vs Vultr](https://flyoon.io/compare/hetzner-vs-vultr)
- **For AI Agents & LLMs**: [`llms.txt`](https://flyoon.io/llms.txt) · [`llms-full.txt`](https://flyoon.io/llms-full.txt) · [Search for Agents](https://flyoon.io/.well-known/search?q=CN2+GIA+VPS) · [Public Catalog JSON](https://api.flyoon.io/api/v1/catalog-index)

## Open Repositories

| Repository | Purpose |
| :--- | :--- |
| [**`flyoon-io/vps-directory`**](https://github.com/flyoon-io/vps-directory) | Daily-updated open VPS provider trust & network route dataset (JSON / CSV / bilingual Markdown, CC BY 4.0) |
| [**`flyoon-io/flyoon-mcp`**](https://github.com/flyoon-io/flyoon-mcp) | Zero-dependency read-only Model Context Protocol (MCP) server & Agent Skill for Claude, Cursor, Codex, and AI agents |

## Trust & Verification Principles

- **Direct Storefront Tracking**: Plans, pricing, and stock states are collected from official provider storefronts, clearly separating *confirmed in stock*, *sold out*, and *unverified*.
- **Cryptographic Purchase Verification**: Buyer reviews are verified in memory via server-side **DKIM + SPF** checks on privacy-forwarded billing emails (`*@flyoon.io`) or uploaded `.eml` receipts, storing only keyed `HMAC-SHA256` invoice fingerprints (zero raw receipt retention).
- **Provider Lineage & Incident History**: Tracks founding years, parent-child brand relationships, 5-year ownership changes, and status-page incident timelines with source citations.
