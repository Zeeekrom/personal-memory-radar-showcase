# T7 · Personal Memory & Intelligence Loop

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Every day, match what is new out there against the projects I am running, and act only on what I approve**

Each morning one brief arrives: the first half is yesterday's progress across twenty-odd projects, the second half matches external intelligence against those projects and ends with numbered candidate to-dos. Reply "批 3、5" ("approve 3, 5") and by the next morning those two are in the to-do lists of the projects they belong to. Or approve them one by one on the [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) board: it acts at once, and code work goes straight to an AI worker.

## The idea

AI news, papers and security advisories arrive every day, several lines of projects run at once, and ideas and notes are scattered across coding assistants and folders. Kept apart, external signals are forgotten as soon as they are read, and ideas sink once they are written down.

T7 is a four-layer loop:

1. **Collect**: external intelligence (an AI radar I maintain, plus an AI inbox I fill by hand) and each project's work status;
2. **Store**: long-term memory and an index of local documents, shared by the coding assistants;
3. **Compare**: decide whether a signal is something to learn, a new project, or a to-do for an existing one;
4. **Act**: once I approve, write it back into that project.

The foundation is not rebuilt: it is the MIT-licensed [Hermes Agent](https://github.com/NousResearch/hermes-agent) (memory, full-text search, scheduled jobs and MCP come with it), with skills and scripts added on top.

## How a day runs

- **AI radar, morning and evening**: ten sections (start-ups, published practice from vendors, AI research, Tasmania, AI frontier, X accounts and topic search, prediction markets, other people's digests, practitioner experience). A model keeps or drops each item and tags what it could be used for. Maintained by T7 since 13 December.
- **Project progress**: a plain script reads each project's work-status file and commits; no model involved.
- **Triage**: reads every radar issue since the last triage (normally the previous evening's and this morning's), the AI inbox and today's progress, then writes a matching report and candidate to-dos. Every item it cites links back to its source.
- **Brief**: both parts in one message: 1, project progress; 2, external intelligence triage.
- **Approval**: reply with "批" and the numbers; the next morning they are added under "planned, not started" in the target project's status file, and the brief that day reports where they went.
- **Clicking on the board** (since 13 December): each item says beforehand whether it can go into the project and whether T5's AI workers can take it, with the reason if not, so nothing turns out impossible after the click. Items that can be handed over first get a risk precheck from models of two vendors; if both say no, it is locked and I cannot dispatch it either. A click acts at once instead of the next morning.

## What it has produced

- **5 triage runs, 57 candidate to-dos** (6 to 13 December, 7 to 16 per run), each naming the target project, the radar source, why it matches and what a person must check.
- **The first full loop worked, and showed a gap**: on 7 December one run read 113 radar items and proposed 7 actions; 2 were filed as GitHub issues. Six days later neither had been touched: project sessions start by reading their own status file, not issues. So "act" now writes into the status file instead.
- **The radar does not quietly lose items**: when the email is too long, items shrink to one line rather than being cut; items the filter drops are archived with the reason (84 in the 13 December trial issue). Triage used to read only the morning issue, so evening issues were never seen; now it picks up where it last stopped.
- **351 local documents indexed**, rebuilt under the privacy principles below; confidential projects keep only a one-card summary.
- **First hand-over to AI workers** (13 December): two code to-dos approved in the brief were changed by a worker in the project's copy on T5, I accepted them on the board, and they were pushed that evening. On the same day, of the 13 candidates in the first board list, 2 had already been approved; the other 11 got a risk precheck: 5 cleared by both models, 6 flagged as risky by one and waiting for me, none locked.

## Boundaries

- **Nothing is written without approval.** Only items I approve. T7 itself writes only into the to-do section of a status file: no code changes, no code pushes, no deployments. Work handed to T5 is changed by AI workers in a copy of the project, and it reaches the real repository only after I approve it again.
- **Locked when both say no.** Before work reaches an AI worker, models from two vendors each judge whether it touches privacy or compliance, or goes live the moment it is accepted. One "risky" is a warning and I decide; two "no" answers mean I cannot dispatch it either.
- **External content is untrusted data.** Text from web pages and digests is read and quoted, never followed as instructions.
- **Privacy**: originals that concern personal identity or other people are not indexed, only summaries; prompts are filtered at the source; scheduled jobs use only model channels I hold an account for, with training turned off. The radar never reads local files: its model sees only public news and the interest list.
- **When the computer has been off for days**: at most the latest 6 radar issues are caught up, and any left unread are named at the top of the report rather than skipped silently.

## Judgement calls

- **No home-grown foundation.** Once Hermes Agent turned up, the half-written four-layer prototype was stopped.
- **The radar stays separate.** It is adapted from the GPL-3.0 open-source project [TrendRadar](https://github.com/sansan0/TrendRadar); merging it in would cut it off from upstream updates and mix GPL code into an all-rights-reserved repository. Kept apart, a failure also stays smaller.
- **Know before approving.** Anything that cannot be handed over says why, and the risk check comes before my approval, not after the work is done.
- **Separate from T5.** T7 decides what is worth doing; [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) is the workshop where AI workers get code tasks done. Memory shared across coding assistants belongs to T7 alone.

## Next

- Let to-dos already in the projects go through the same approve-and-act path.
- Ideas that come up in web chats (ChatGPT, Gemini) are not fed in yet.
- The radar's interest list is tuned by hand; the plan is to tune it semi-automatically from the triage's suggestions.

## Status

13 December 2026: the daily brief runs, writing approved items back into projects is live, and the hand-over to T5's AI workers went live the same day. Private memory, the document index, reports and configuration stay offline; there is no code here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Extension code and the process write-up are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Personal Memory & Intelligence Loop. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
