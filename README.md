# T7 · Personal Memory & Intelligence Loop

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Cross-session memory, full-text history search and scheduled read-only triage with human-gated writes**

## The idea

When projects span multiple AI coding tools and daily intelligence feeds, context fractures: decisions sit in one tool's log, signals arrive in another, and project backlogs fall behind. Rather than building a custom memory stack from scratch, T7 adopts an existing MIT-licensed agent runtime and focuses on **controlled integration**:

- **Persistent cross-session memory & FTS search:** index past sessions and curated project summaries locally without uploading private data.
- **Scheduled read-only triage:** scan intelligence digests and project status files on a timer to draft candidate links and follow-ups.
- **Strict write boundary:** triage outputs are surfaced as proposals only — **no agent may edit or push a project repository without explicit human approval**.

## Early prototype verification

On 4 December 2026, an isolated local prototype loop passed smoke checks across cross-session memory writes, SQLite full-text session search, scheduled cron execution, MCP stdio tool handshakes (15 tools), a local web console and a desktop control panel. Custom extensions for project-level read-only triage are queued next.

## Status

Early prototype verified on isolated sandbox data; cross-project read-only triage integration is next, and internal configs/memory stores stay private. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Personal Memory & Intelligence Loop. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
