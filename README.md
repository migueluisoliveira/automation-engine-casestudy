# Case study: an automation engine one person can run

I run a personal content pipeline and a small studio's back office on one n8n system: more than 65 active workflows, operated from Telegram, where posts, emails and designs wait for my approval. This is how it's put together, what the language models are allowed to decide, and what broke.

The system itself is private. The parts worth reusing are rebuilt as ten standalone tools, each with its own tests and design records:

| Repo | The problem it solves | Tests |
|---|---|---|
| [llm-spend-guard](https://github.com/migueluisoliveira/llm-spend-guard) | A runaway loop can spend a week's AI budget overnight | 31 |
| [n8n-safe-patch](https://github.com/migueluisoliveira/n8n-safe-patch) | Changing a live workflow can overwrite someone's edit, or quietly not apply | 28 |
| [writer-evals](https://github.com/migueluisoliveira/writer-evals) | "The new prompt feels better" isn't a measurement | 57 |
| [alert-coalescer](https://github.com/migueluisoliveira/alert-coalescer) | One provider outage sends a dozen identical alerts | 34 |
| [llm-output-guardrails](https://github.com/migueluisoliveira/llm-output-guardrails) | A model invents a number and another model approves it | 53 |
| [notion-twenty-sync](https://github.com/migueluisoliveira/notion-twenty-sync) | Two systems edit the same record and one edit disappears | 39 |
| [n8n-qa-monitor](https://github.com/migueluisoliveira/n8n-qa-monitor) | A job that never started raises no error | 48 |
| [lead-scout-pipeline](https://github.com/migueluisoliveira/lead-scout-pipeline) | A lead search brings back someone who asked not to be called | 70 |
| [edit-learner](https://github.com/migueluisoliveira/edit-learner) | One odd edit becomes a permanent style rule | 53 |
| [html-design-render](https://github.com/migueluisoliveira/html-design-render) | A model designs a page it can't see, and a text is cut off | 92 |

An eleventh comes from another project, a legal research app I built to learn: [citation-checker](https://github.com/migueluisoliveira/citation-checker) (95 tests) checks every law and ruling an AI answer cites against the sources it was given.

A twelfth comes from a voice agent I built on the same system: [outbound-call-guard](https://github.com/migueluisoliveira/outbound-call-guard) (54 tests) decides whether an automated call may be made, makes sure it's made once, and doesn't lose a "don't call me again".

A thirteenth comes from the server all of this runs on: [pg-backup-encrypted](https://github.com/migueluisoliveira/pg-backup-encrypted) (39 tests) saves every database at night, only counts a backup that is whole, and restores the newest ones to see if they work.

A fourteenth is the Telegram part, where posts and emails wait for my tap: [telegram-approvals](https://github.com/migueluisoliveira/telegram-approvals) (69 tests) makes an approval count once, and only for the exact text that was on the card. So far it has only run against a fake Telegram.

A fifteenth is the part that reviews the websites of small businesses: [site-audit-cli](https://github.com/migueluisoliveira/site-audit-cli) (116 tests) opens a site in a real browser and answers ok, problem or not checked, so a page it couldn't read never turns into "you have no phone number".

A sixteenth is the part that searches my career stories: [story-bank-search](https://github.com/migueluisoliveira/story-bank-search) (68 tests) shows the sentence that makes a story fit, and measures on 60 questions with known answers what each search step adds.

A seventeenth turns such a review into a report for the owner: [audit-report-renderer](https://github.com/migueluisoliveira/audit-report-renderer) (80 tests) writes slides and a PDF that say the same, and prints "not checked" where nobody looked.

An eighteenth comes from the same legal research app as citation-checker: [resumable-indexer](https://github.com/migueluisoliveira/resumable-indexer) (43 tests) puts pages into a search index, can be killed at any point and started again, and reads the index back to name what's missing. The original said "Done!" for 28,597 court rulings and had stored the website's font code for every one of them.

A nineteenth comes from a compliance scan I built to learn: [eu-rules-scope](https://github.com/migueluisoliveira/eu-rules-scope) (63 tests) says whether two EU laws, NIS2 and the European Accessibility Act, apply to a company in Portugal, or why it can't say, and names the article for every reason. The original called a barber an "important entity, fine up to 7 million euros" and never asked how many people work there.

A twentieth comes from how I test changes before they go live: [n8n-offline-tests](https://github.com/migueluisoliveira/n8n-offline-tests) (117 tests) runs a workflow's code on made-up cases without n8n, the old and the new version side by side, then takes the rules out one at a time and names the ones no case notices. One of the scripts it replaces still said 16 of 16 ok for code that a real n8n would have stopped.

A twenty-first comes from the workflow that changes my website: [site-change-gate](https://github.com/migueluisoliveira/site-change-gate) (48 tests) lets a model propose changes from a short fixed list, never HTML, and compares every language before and after. In the original, "Use it" never looked at the checks, and the checks only read the English page. The original still has these gaps.

A twenty-second comes from a legal research app I built to learn: [deadline-calculator](https://github.com/migueluisoliveira/deadline-calculator) works out the last day of a Portuguese legal deadline in plain date code and names the article for every step. The original let a language model work out the dates, without holidays or court holidays. If a missing fact could make the deadline earlier, it asks instead of giving a date.

A twenty-third comes from my newsletter signup: [double-opt-in](https://github.com/migueluisoliveira/double-opt-in) (40 tests) handles signup, confirm and leave, and opening a link never changes anything, only pressing the button does. In the original, a mail filter that opens links could confirm for a person, the link never expired, and whoever left couldn't come back. The original still has these gaps.

If you only open one, open **writer-evals** for the AI side or **n8n-safe-patch** for the operations side.

## The system

```mermaid
flowchart TB
    P([Me, in Telegram]) <-->|commands, buttons,<br/>approval cards| R[Router]
    T[Timers and webhooks] --> F
    R --> F[Workflows<br/>content, inbox, leads,<br/>CRM, site, design]
    N[(Notion<br/>settings and records)] <--> F
    F --> W[LLM drafts]
    W --> G[Checks in code]
    W --> J[LLM judges]
    G --> A{Approval}
    J --> A
    A -->|yes| O[Publish or send]
    A -->|edited or refused| L[Lessons and golden set]
    L --> W
    F -.->|failures| E[Grouped alerts]
    S[Spend guard] -.->|switches the key off| W
    H[Off-server heartbeat] -.->|checks it's alive| F
```

- **Telegram is the only interface.** Results arrive as cards with buttons, so running the system never means opening n8n.
- **Notion holds settings and records.** It's slow and has no transactions, but I can read and fix any row by hand from a phone.
- **Posts, emails and designs wait for a tap.** There's an opt-in mode that lets my own short posts skip it when every check passes. It's off right now.

## What the model decides, and what code decides

Counted from a full export on 28 November 2026: 80 workflows, 65 of them active, 2,858 nodes. The unused ones have since been cleaned up, so today's totals differ.

| Node type | Count |
|---|---|
| Code | 769 |
| HTTP requests | 631 |
| ...of which call an LLM provider | 131 |
| IF and Switch | 452 |

There are almost six Code nodes for every LLM call, and 21 of the 80 workflows make no direct LLM call at all. The split follows one rule: if code can answer, code answers.

| The model | Code |
|---|---|
| Drafts text in a given voice | Checks length, banned claims and numbers that aren't in the source |
| Judges tone, risk and whether facts match the source | Decides what a judge's answer means, including no answer |
| Classifies an email or a news item | Applies the confidence threshold and does the routing |
| Suggests a style lesson from an edit | Requires the lesson to be seen at least twice, and caps how many are kept |
| | Retries, budgets, deduplication, scheduling, sync |

## Five decisions

### 1. For each action, ask which is worse: twice or never

"Retry on failure" is the wrong default when a timeout doesn't tell you whether the action happened.

| Action | Worse outcome | So |
|---|---|---|
| Send an error alert | Never | Retry, then use a second channel |
| Publish a document post | Twice | No retry. The row stays stuck until a person looks |
| Generate a video | Twice, because it's billed twice | No retry |
| Create a CRM record | Twice | Retry only when the server says it did nothing ([ADR](https://github.com/migueluisoliveira/notion-twenty-sync/blob/main/docs/adr/005-never-repeat-a-create-that-may-have-worked.md)) |

### 2. "Not checked" is never a pass

A missing status once defaulted to `PASS`, so a judge that said nothing approved everything. Now a check that couldn't run is a result of its own, and it sends the text to a person. The same idea applies to money: a guard that can't read the spend [says it's blind](https://github.com/migueluisoliveira/llm-spend-guard/blob/main/docs/adr/002-a-blind-guard-says-so-and-never-acts.md) instead of reporting zero.

### 3. A cut-off reply is a failure

A model that hits its token limit returns HTTP 200 and text that looks fine up to where it stops. In the first run of the rebuilt evals, all six drafts from the production model were cut off, and they were being judged as finished posts. Now [only a finished reply is read](https://github.com/migueluisoliveira/llm-output-guardrails/blob/main/docs/adr/002-only-a-finished-reply-is-read.md).

### 4. Live changes work like database migrations

There's no staging copy running, so changes land on the live system. Every scripted change shows a diff, takes a backup, refuses to run if the workflow changed in the meantime, and then reads the workflow back. [The read-back decides](https://github.com/migueluisoliveira/n8n-safe-patch/blob/main/docs/adr/003-the-read-back-decides-not-the-status-code.md) whether it worked, not the status code.

### 5. The judge gets tested too

An LLM judge that flags everything catches every mistake and is useless. The evals plant known mistakes and also include clean posts that must pass. On the first run the judge flagged both clean posts, and it was right: my own test posts had errors in them.

## Numbers

From the rebuilt [writer-evals](https://github.com/migueluisoliveira/writer-evals), run twice on 21 December 2026 on an invented persona:

| Writer | Score, run 1 and 2 | Cost per run |
|---|---|---|
| `google/gemini-3.8-flash` (in production) | 89, 91 | $0.075, $0.080 |
| `openai/gpt-5.6-luna` | 97, 96 | $0.027, $0.027 |

The judge caught 7 of 7 planted mistakes in both runs. With six stories per run, one bad draft moves the score by about 7 points, so this is a reason to try the cheaper model and not proof that it's better.

I haven't measured time saved or business results, so there are no claims about them here.

## What's still weak

- **The same code lives in many places.** n8n gives me no shared library here, so small helpers were pasted into each workflow, and one ended up in six versions. A bug fixed in one copy can survive in the others. In December 2026 I audited every workflow for this and fixed the most serious differences. Some smaller ones are still open, and so is the cause: the code that reads a model's reply exists 316 times. Only the design workflow updates its copies from one master file.
- **Notion is a poor state store.** Two writes at once can lose one of them, and a setting that ends up with two rows has no defined winner. It's still there because fixing a row by hand is so easy.
- **The version check isn't a lock.** n8n's API can't refuse a stale write, so there's a gap of milliseconds between checking and saving.
- **Some fixes exist only in the rebuilt tools.** Rebuilding them turned up bugs in the originals. Six are fixed in production: a [prompt fence](https://github.com/migueluisoliveira/llm-output-guardrails/blob/main/docs/adr/005-defuse-fence-tags-dont-delete-them.md) that outside text could break out of, an alert that was [marked as sent before it was delivered](https://github.com/migueluisoliveira/alert-coalescer/blob/main/docs/adr/001-state-is-saved-only-after-delivery.md), a CRM sync that sent whole rows and could wipe an edit made on the other side, a reliability check with [gaps](https://github.com/migueluisoliveira/n8n-qa-monitor#changes-from-the-production-version), such as never checking the timers that run most often, a design workflow that could make a carousel PDF with a page missing, which it now [refuses](https://github.com/migueluisoliveira/html-design-render/blob/main/docs/adr/004-the-pdf-is-made-of-the-checked-pictures.md) to do, and a style learner that could count [one edit as two sightings](https://github.com/migueluisoliveira/edit-learner/blob/main/docs/adr/001-one-edit-one-vote.md). Six aren't, or only in part. Most workflows refuse a reply that was cut off, but still accept one that ended for a reason they don't know. The voice workflow has none of outbound-call-guard's fixes yet. The Telegram workflows got four of telegram-approvals' eight fixes on 23 December 2026, two of them only in part, so an old card no longer approves a text that changed after it was sent, but two approvals at the same moment can still get the same time. The website check got three of site-audit-cli's twelve fixes on 22 December 2026, so a photo's name no longer counts as a tracker, but it still can't read a site that is drawn by JavaScript. The story search has none of story-bank-search's fixes yet, so a search for "car" still finds "career". And the server's backup script got the most serious fixes from pg-backup-encrypted on 22 December 2026, but it still saves a fixed list of databases, and nothing tests a restore.
- **The newest fixes have little real use behind them.** Most of the audit's changes and the reliability check fix went live on 22 December 2026. They passed offline tests that compare old and new code, but most haven't handled a real run yet. The reliability check has had one. The style learner met its first real edit on 29 December 2026: it counted it once and lost no stored lesson. The old code would have counted that edit the same way, though. The case the fix is for, the same edit coming back, has only been tested offline.

## How this was built

I designed the system and I run it every day. Claude Code was my pair programmer, for the workflows, the tools and this write-up. The tools are clean-room rewrites with invented data. The rules and failure cases in them come from production.

## License

MIT
