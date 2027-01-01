# T7 · Personal Memory & Intelligence Loop

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Every day, match what is new out there against the projects I am running, and act only on what I approve**. **I use it daily**: one user, me.

One brief arrives every day: progress across the projects, external intelligence matched against them, and a list of candidate to-dos. Only what I approve goes into the project it belongs to; code work goes to an AI worker in [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase).

<p align="center">
  <a href="https://zeeekrom.github.io/personal-memory-radar-showcase/walkthrough/"><img src="walkthrough/preview.jpg" width="720" alt="Walkthrough cover: how it works, line by line"></a><br>
  <b><a href="https://zeeekrom.github.io/personal-memory-radar-showcase/walkthrough/">▶ Watch the technical walkthrough</a></b> · 2:53 · narrated, captions available<br>
  Without the technical detail: <a href="https://zeeekrom.github.io/personal-memory-radar-showcase/film/">a 1:27 film</a>
</p>

| | |
|---|---|
| **Problem** | News, papers and security advisories arrive every day while several projects run at once. Read separately, outside signals are forgotten as soon as they are read, and ideas sink once they are written down. |
| **What I built** | A daily brief: it compares what is new with each project and lists numbered candidate to-dos, and the ones I approve are written into that project's to-do list. |
| **Key choice** | Nothing goes into a project without my approval, and then only into its to-do list, never into code. The news radar is kept separate from the brief, so a failure in one stays small. Text from web pages is read as data, never followed as instructions. |
| **Results** | First 5 triage runs (6–13 Dec 2026): 57 candidate to-dos, each naming a project, a source and what to check. On 13 Dec two approved code to-dos went the whole way: changed by AI workers, accepted by me, pushed. The same day, 11 candidates got a risk check from two models: 5 cleared by both, 6 flagged by one, none locked. |
| **My part, AI's part** | AI coding agents (mostly Claude Code) wrote the skills and scripts. I set the rules and the privacy boundaries, and every item is approved or rejected by me. The matching is a model's judgement, so it only suggests: where I have already chosen a home for an idea, the model gives its own view and both answers sit side by side. |
| **What went wrong, and limits** | The first full loop showed a gap on 7 Dec: two actions it filed as GitHub issues sat untouched for six days, because project sessions read their status file, not issues. Limits: one user, me; whether its suggestions for where an idea belongs are right will only be known after a two-week comparison. |
| **Tools** | Notion · Claude Code · Claude Haiku |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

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

## What it has produced

- **5 triage runs, 57 candidate to-dos** (6 to 13 December, 7 to 16 per run), each naming the target project, the radar source, why it matches and what a person must check.
- **The first full loop worked, and showed a gap**: on 7 December one run read 113 radar items and proposed 7 actions; 2 were filed as GitHub issues. Six days later neither had been touched: project sessions start by reading their own status file, not issues. So "act" now writes into the status file instead.
- **The radar does not quietly lose items**: when the email is too long, items shrink to one line rather than being cut; items the filter drops are archived with the reason (84 in the 13 December trial issue).
- **Local documents are indexed**, rebuilt under the privacy principles below.
- **First hand-over to AI workers** (13 December): two code to-dos approved in the brief were changed by a worker in the project's copy on T5, I accepted them on the board, and they were pushed that evening. On the same day, of the 13 candidates in the first board list, 2 had already been approved; the other 11 got a risk precheck: 5 cleared by both models, 6 flagged as risky by one and waiting for me, none locked.
- **One inbox for ideas** (15 December): ideas from four sources land in one place, duplicates are merged, and the triage reads it every day. It only suggests; I decide each one.
- **My own ideas and picked news kept apart** (16 December): AI helps me think my own ideas further; picked news is only listed.
- **The radar picks 20 a day** (16 December): it used to lay out a hundred-plus items a day. Now it puts 20 at the top, each with a one-line reason; the rest are folded away, not dropped.
- **The radar no longer looks at AI only** (19 December): nearly all the sources and feedback were about AI, so the better it worked, the narrower it got. Places are now set aside for topics outside AI.
- **One story, read once** (19 December): when several outlets cover the same story, the items are now linked; reading one ticks the others, and nothing is dropped. Against labelled answers (labelled by AI), 57 of the 59 pairs that should be linked were linked, with no wrong links.
- **The triage compares news with "project cards"** (19 December): each project has a card saying what it is for and how far it has got, rewritten when its sources change. On that day's 216 news items a trial run matched 14 projects, against 7 in the brief that actually went out; that is one day only, so it needs more watching.
- **New projects join the lists by themselves** (19 December): project codes used to be written out in eight places, so new projects were missed. There is now one register, the lists fill themselves from it every day, and anything that does not match is reported.
- **Ideas go to the right chat once I say yes** (20 December): an idea I jot down is first listed in the brief, and is sent only when I agree. No reply, nothing sent; confidential ones never are. The first three all arrived, word for word. One of them carried the AI's wrong guess of what I meant, sent before I had seen it, which is why the step where I say yes was added the same day.
- **Select a phrase, ask about it** (15 December): on the radar's tick page, select any phrase and Claude Haiku explains it in two to four sentences in the context of that news item. Only I can use it.

## Boundaries

- **Nothing is written without approval.** Only items I approve. T7 itself writes only into the to-do section of a status file: no code changes, no code pushes, no deployments. Work handed to T5 is changed by AI workers in a copy of the project, and it reaches the real repository only after I approve it again.
- **Locked when both say no.** Before work reaches an AI worker, models from two vendors each judge whether it touches privacy or compliance, or goes live the moment it is accepted. One "risky" is a warning and I decide; two "no" answers mean I cannot dispatch it either.
- **External content is untrusted data.** Text from web pages and digests is read and quoted, never followed as instructions.
- **Privacy**: originals that concern personal identity or other people are not indexed, only summaries; prompts are filtered at the source; scheduled jobs use only model channels I hold an account for, with training turned off. The radar never reads local files: its model sees only public news and the interest list.
- **The idea inbox sees one page.** The Notion connection can open only that page, not the rest of the workspace. The model sees only the text of each entry, and confidential entries never reach it.
- **The radar gets only general topics**, with no project codes or names and none of my own words copied; confidential entries are never read.
- **Try one or two before a bulk write.** On 16 December one re-thinking run blanked the earlier suggestions on 30 ideas: the model answered only "duplicate of another" and the script still wrote the empty answers. Eight minutes later it was fixed and rerun. Since then an answer with nothing in it writes nothing, and any bulk write driven by a model is first run on one or two entries, with the raw answer read, before the rest.
- **When the computer has been off for days**: whatever is left unread is named at the top of the report rather than skipped silently.

## Judgement calls

- **The radar stays separate.** Kept apart from the brief, a failure in one stays small.
- **Know before approving.** Anything that cannot be handed over says why, and the risk check comes before my approval, not after the work is done.
- **Suggest, don't copy.** When I have already said where an idea belongs, the model still gives its own view; when we differ, both answers stay side by side and I decide.
- **The radar does not guess projects.** It filters news by my interests only and does not judge which project an item fits; matching news to projects happens only in the triage, which reads what each project is actually working on. The radar's model used to tag items "fits these projects". That looked like analysis, but it had never seen a single project: drawing the target after the arrow lands.
- **Spend the thinking on my own ideas.** Much of what I write is brainstorming that fits no particular project; what AI can add there is helping me think it further. Matching news to projects is what the triage already does every day. So only ideas I write myself are thought through, and picked news needs nothing more than a board that shows the result.
- **Set the places aside first.** Widening the interest list alone does not help: scored together, items outside AI always lose. So places are kept and picked separately; when too few qualify, fewer are shown rather than padded.
- **Fold, don't drop, and name the blind spots.** The radar puts only 20 items at the top and keeps the rest folded away, so nothing is lost where I can't see it. Every section states why it exists, where its news comes from and how it is filtered, so I know what I am not seeing and my own interests don't shut me in a bubble.
- **Separate from T5.** T7 decides what is worth doing; [T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) is the workshop where AI workers get code tasks done. Memory shared across coding assistants belongs to T7 alone.

## Status

As of 20 December 2026: the daily brief runs, and writing approved items back into projects, the hand-over to T5's AI workers and the idea inbox are all in use. Private memory, the document index, reports and configuration stay offline; there is no code here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

The walkthrough follows a single record. The finer detail of how it is built, how it runs day to day and what comes next are not on this page; they are shared on request, as a short write-up or a live walk-through on a call. Tell me who you are and what you would like to see: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). If you have run into the same problem, I would also like to hear where you got stuck.

Last updated 31 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Personal Memory & Intelligence Loop. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
