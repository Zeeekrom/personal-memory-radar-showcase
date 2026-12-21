# T7 · Personal Memory & Intelligence Loop

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Every day, match what is new out there against the projects I am running, and act only on what I approve**. **I use it daily**: one user, me.

Each morning one brief arrives: the first half is yesterday's progress across twenty-odd projects, the second half matches external intelligence against those projects and ends with numbered candidate to-dos. Reply "批 3、5" ("approve 3, 5") and by the next morning those two are in the to-do lists of the projects they belong to. Or approve them one by one on the [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) board: it acts at once, and code work goes straight to an AI worker.

| | |
|---|---|
| **Problem** | News, papers and security advisories arrive every day while several projects run at once. Read separately, outside signals are forgotten as soon as they are read, and ideas sink once they are written down. |
| **What I built** | A daily brief, written as my own skills and scripts on top of an existing open-source agent: it compares what is new with each project and lists numbered candidate to-dos, and the ones I approve are written into that project's to-do list. |
| **Key choice** | Nothing goes into a project without my approval, and then only into its to-do list, never into code. I used an existing agent as the foundation instead of writing my own, and kept the news radar separate so a failure stays smaller. Text from web pages is read as data, never followed as instructions. |
| **Results** | First 5 triage runs (6–13 Dec 2026): 57 candidate to-dos, each naming a project, a source and what to check. On 13 Dec two approved code to-dos went the whole way: changed by AI workers, accepted by me, pushed. The same day, 11 candidates got a risk check from two models: 5 cleared by both, 6 flagged by one, none locked. |
| **My part, AI's part** | AI coding agents (mostly Claude Code) wrote the skills and scripts. I set the rules and the privacy boundaries, and every item is approved or rejected by me. The matching is a model's judgement, so it only suggests: where I have already chosen a home for an idea, the model gives its own view and both answers sit side by side. |
| **What went wrong, and limits** | The first full loop showed a gap on 7 Dec: two actions it filed as GitHub issues sat untouched for six days, because project sessions read their status file, not issues. Limits: one user, me; whether its suggestions for where an idea belongs are right will only be known after a two-week comparison. |
| **Tools** | Hermes Agent (MIT) · TrendRadar (GPL-3.0) · Notion · Claude Code · Claude Haiku |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster of the project"></a>

**One-page poster**

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t7/)

## The idea

AI news, papers and security advisories arrive every day, several lines of projects run at once, and ideas and notes are scattered across coding assistants and folders. Kept apart, external signals are forgotten as soon as they are read, and ideas sink once they are written down.

T7 is a four-layer loop:

1. **Collect**: external intelligence (an AI radar I maintain, plus an AI inbox I fill by hand) and each project's work status;
2. **Store**: long-term memory and an index of local documents, shared by the coding assistants;
3. **Compare**: decide whether a signal is something to learn, a new project, or a to-do for an existing one;
4. **Act**: once I approve, write it back into that project.

The foundation is not rebuilt: memory, full-text search, scheduled jobs and MCP come ready-made from an open-source agent, and what I add are the skills and scripts on top. Names and licences are under [Built with](#built-with).

## What it has produced

- **5 triage runs, 57 candidate to-dos** (6 to 13 December, 7 to 16 per run), each naming the target project, the radar source, why it matches and what a person must check.
- **The first full loop worked, and showed a gap**: on 7 December one run read 113 radar items and proposed 7 actions; 2 were filed as GitHub issues. Six days later neither had been touched: project sessions start by reading their own status file, not issues. So "act" now writes into the status file instead.
- **The radar does not quietly lose items**: when the email is too long, items shrink to one line rather than being cut; items the filter drops are archived with the reason (84 in the 13 December trial issue). Triage used to read only the morning issue, so evening issues were never seen; now it picks up where it last stopped.
- **351 local documents indexed**, rebuilt under the privacy principles below; confidential projects keep only a one-card summary.
- **First hand-over to AI workers** (13 December): two code to-dos approved in the brief were changed by a worker in the project's copy on T5, I accepted them on the board, and they were pushed that evening. On the same day, of the 13 candidates in the first board list, 2 had already been approved; the other 11 got a risk precheck: 5 cleared by both models, 6 flagged as risky by one and waiting for me, none locked.
- **One inbox for ideas** (15 December): ideas from four sources (my own notes, AI chats, the radar's 💡 button and the daily triage) now land in one Notion database, and the triage reads it every day. On the first day 20 triage items went in and 48 older ideas moved over from GitHub issues; 9 were merged as duplicates of the same link, and each of the other 39 got a suggested home, a reason and a confidence level. For the first two weeks it only suggests; I decide each one. That evening every earlier idea went in too, 202 in all. The home and note I set on a news item on the radar's tick page are answered one by one in the next triage. From 16 December the triage also checks each day's news against the ideas in the inbox, and writes only the few that really relate.
- **My own ideas and picked news kept apart** (16 December): the inbox now holds two kinds of entry. Ideas I write myself are thought through by T7 every day: what I probably mean, a few directions, a few questions; when I answer, it carries on the next day. News I pick from the radar, and an older list of candidate experiments, only sit on an overview board, with my suggestion and the triage's side by side, and are not thought through further. Triage items no longer go into the inbox; the 137 that had gone in and that I never approved were archived, not deleted.
- **The radar picks 20 a day** (16 December): it used to lay out a hundred-plus items a day. Now it scores them against my long-term interests, items I picked lately and the "topics I care about lately" that T7 boils down from my ideas each day, and puts 20 at the top, each with a one-line reason; the rest are folded away, not dropped. Tasmania has its own page and is not counted.
- **The radar no longer looks at AI only** (19 December): adjusting to my feedback worked, but nearly all the sources and feedback were about AI, so the better it worked, the narrower it got. Now 4 of the 20 daily places are kept for topics outside AI (business, economy and society, psychology, management, science, and small businesses that have nothing to do with IT) and picked separately. In the trial issue, 3 of the 14 picks were outside AI; real use starts with the morning issue of 20 December.
- **One story, read once** (19 December): several outlets cover the same story under different headlines, and 6 to 13 stories a day showed up in more than one section. They are now linked: reading one ticks the others, and nothing is dropped. Against labelled answers (labelled by AI), 57 of the 59 pairs that should be linked were linked, with no wrong links.
- **The triage compares news with "project cards"** (19 December): I asked what the triage can actually see. A check of its real input showed that a quiet project was reduced to one line, "idle for N days"; of 156 matches between 14 and 19 December, four projects took more than half and five had none. Each project now has a card saying what it is for and how far it has got, rewritten when its sources change. On that day's 216 news items a trial run matched 14 projects, against 7 in the brief that actually went out; that is one day only, so it needs more watching. The brief also states what the triage saw and what was missing.
- **New projects join the lists by themselves** (19 December): three new projects were missing from the brief because project codes were written out in eight places. There is now one register; every morning new projects are added to the brief, the radar and the idea inbox, and anything that does not match is listed in the brief.
- **Ideas go to the right chat once I say yes** (20 December): I note an idea in Notion in one line. The next morning's brief lists it in my own words with a suggested project, and I reply with one line: send it, send it somewhere else, or don't. No reply, nothing sent. The chat that gets it reads my words back first and starts only when I say so. At most three a day, each sent once, nothing confidential. Three trials the evening before did not arrive; in one, the two sides had different permission settings and the receiving chat held the message back. With the setting fixed, the first three all arrived, word for word. One of them carried T7's wrong guess of what I meant, sent before I had seen it. That is why the step where I say yes was added the same day, and why the guess is no longer passed on.
- **Select a phrase, ask about it** (15 December): on the radar's tick page, select any phrase and Claude Haiku explains it in two to four sentences in the context of that news item, for under a tenth of a cent each. It checks that the asker is me first, so the address alone is useless to anyone else.

## Boundaries

- **Nothing is written without approval.** Only items I approve. T7 itself writes only into the to-do section of a status file: no code changes, no code pushes, no deployments. Work handed to T5 is changed by AI workers in a copy of the project, and it reaches the real repository only after I approve it again.
- **Locked when both say no.** Before work reaches an AI worker, models from two vendors each judge whether it touches privacy or compliance, or goes live the moment it is accepted. One "risky" is a warning and I decide; two "no" answers mean I cannot dispatch it either.
- **External content is untrusted data.** Text from web pages and digests is read and quoted, never followed as instructions.
- **Privacy**: originals that concern personal identity or other people are not indexed, only summaries; prompts are filtered at the source; scheduled jobs use only model channels I hold an account for, with training turned off. The radar never reads local files: its model sees only public news and the interest list.
- **The idea inbox sees one page.** The Notion connection can open only that page, not the rest of the workspace. Scripts hold the key and do the reading and writing; the model sees only the text of each entry, and confidential entries never reach it.
- **The radar gets only general topics.** T7 boils my interests down to 5–15 topics a day for the radar, with no project codes or names and none of my own words copied; confidential entries are never read, and each topic is checked again before it is written.
- **Try one or two before a bulk write.** On 16 December one re-thinking run blanked the earlier suggestions on 30 ideas: the model answered only "duplicate of another" and the script still wrote the empty answers. Eight minutes later it was fixed and rerun. Since then an answer with nothing in it writes nothing, and any bulk write driven by a model is first run on one or two entries, with the raw answer read, before the rest.
- **When the computer has been off for days**: at most the latest 6 radar issues are caught up, and any left unread are named at the top of the report rather than skipped silently.

## Judgement calls

- **No home-grown foundation.** Once a mature open-source agent turned up, the half-written four-layer prototype was stopped.
- **The radar stays separate.** Its open-source base is under a different licence (GPL-3.0, see [Built with](#built-with)); merging it in would cut it off from upstream updates and mix GPL code into an all-rights-reserved repository. Kept apart, a failure also stays smaller.
- **Know before approving.** Anything that cannot be handed over says why, and the risk check comes before my approval, not after the work is done.
- **Suggest, don't copy.** When I have already said where an idea belongs, the model still gives its own view: if we agree, its confidence goes up; if not, it writes "you chose X, I suggest Y, because…" and both answers stay side by side. Over the first two weeks I count how often each of us was right before letting anything route itself.
- **The radar does not guess projects.** It filters news by my interests only and does not judge which project an item fits; matching news to projects happens only in the triage, which reads what each project is actually working on. The radar's model used to tag items "fits these projects" from a fixed category table. That looked like analysis, but it had never seen a single project: drawing the target after the arrow lands. Now the radar's prompt says not to guess projects, and the tag is stripped from what the triage receives.
- **Spend the thinking on my own ideas.** Much of what I write is brainstorming that fits no particular project; what AI can add there is helping me think it further. Matching news to projects is what the triage already does every day. So only ideas I write myself are thought through, and picked news needs nothing more than a board that shows the result.
- **Set the places aside first.** Widening the interest list alone does not help: scored together, items outside AI always lose. So 4 places are kept and picked separately; on a day when too few qualify, fewer are shown rather than padded.
- **Fold, don't drop, and name the blind spots.** The radar puts only 20 items at the top and keeps the rest folded away, so nothing is lost where I can't see it. Every section states why it exists, where its news comes from and how it is filtered, so I know what I am not seeing and my own interests don't shut me in a bubble.
- **Separate from T5.** T7 decides what is worth doing; [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) is the workshop where AI workers get code tasks done. Memory shared across coding assistants belongs to T7 alone.

## Status

20 December 2026: the daily brief runs, writing approved items back into projects is live, the hand-over to T5's AI workers went live on 13 December, and the idea inbox joined the daily triage on 15 December; from 16 December T7 thinks through the ideas I write myself every day, picked news only sits on the overview board, and the radar picks 20 items a day; since 19 December the triage compares news with project cards and the radar no longer looks at AI only; since 20 December the ideas I jot down are listed in the brief and go to the matching project's AI chat once I say yes. Private memory, the document index, reports and configuration stay offline; there is no code here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

How it is built, how it runs day to day and what comes next are not on this page; they are shared on request, as a short write-up or a live walk-through on a call. Tell me who you are and what you would like to see: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). If you have run into the same problem, I would also like to hear where you got stuck.

## Built with

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) (MIT): the agent T7 runs on. Memory, full-text search, scheduled jobs and MCP are its work; the skills and scripts for the brief, the triage and the write-back are mine.
- [TrendRadar](https://github.com/sansan0/TrendRadar) (GPL-3.0): the project the news radar is adapted from. Its code is kept in a separate repository and is not part of this one.

Last updated 20 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Personal Memory & Intelligence Loop. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
