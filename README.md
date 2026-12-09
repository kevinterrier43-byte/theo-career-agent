# Theo: an AI career-coach agent

Theo is a configured AI agent workflow I designed to run my job search: finding and screening roles, tailoring resumes, prefilling applications, and drafting networking messages in my own voice. It is grounded in a small set of source documents, works through real tools (email, Drive, Sheets, a browser), and stops before every irreversible action so I make the final click.

This is not a custom-coded platform. Theo is built **on** Claude (Projects, Skills, connectors, and browser tools). What I built is the system design on top: the instructions, eight workflow skills, the source-of-truth structure, the guardrails, and the review process. This repo shows the design: what each part does and why. Two skills are published in full as samples (linked in the table below). The other skills and the full instructions stay private, and I'm happy to walk through them in conversation.

Theo is one of a few personal AI assistants I run, alongside [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor), a personal tutor, and [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist), a personal stylist.

## What Theo does

| Skill | What it does | Stops before |
|---|---|---|
| `job-search-outreach` | Finds roles on official career sites, screens them against hard constraints, picks the best fit per company, ranks contacts, drafts outreach | Send / Connect |
| [`resume-builder`](skills/resume-builder/SKILL.md) | Builds role-family resume variants from one master, or tailors one to a posting (.docx + .pdf, one page) | n/a (drafts only) |
| `application-prefill` | Fills ATS forms from an application profile in a new browser tab, then logs submitted applications to a tracker | Submit |
| `followup-check` | Triages recent email and LinkedIn threads into replies, referral apps, and tasks; drafts replies | Send |
| `linkedin-engagement` | Turns recent LinkedIn activity (invites, reactions, viewers) into ranked networking actions | Send |
| `friend-intro-finder` | Reviews a friend's visible connections, matches them to live roles, drafts an intro request | Send |
| [`critical-review`](skills/critical-review/SKILL.md) | Stress-tests an output from 2-3 perspectives (hiring manager, recruiter, fact-checker) | n/a |
| `portfolio-writeup` | Writes accurate descriptions of my AI projects (including this README) | n/a |

## Architecture

```mermaid
flowchart LR
    K([Kevin]) -->|request| T[Theo<br/>project instructions]
    T --> S{{8 skills}}

    subgraph REF[Reference Data, read-only]
        MR[Master Resume<br/>+ Skill Depth Notes]
        JP[Job Preferences<br/>+ hard constraints]
        WS[Writing Samples]
        NC[Networking Criteria]
        AP[Application Profile]
        SG[Resume Style Guide]
    end

    subgraph OPS[Operational Data, editable]
        TR[Application Tracker]
        RR[Role Resumes]
        TRS[Tailored Resumes]
    end

    S -->|read| REF
    S -->|read / write| OPS
    S --> TOOLS[Gmail, Drive, Sheets,<br/>browser]
    TOOLS --> D[Drafts, staged messages,<br/>prefilled forms]
    D -->|review + final click| K
```

## Design decisions

**1. Human in the loop at the final click.** Theo may research, draft, and stage (type a message into a LinkedIn box, prefill an application form), but it is instructed never to click Send, Connect, Submit, or Apply. Every drafting task ends with a status line such as "Nothing has been sent," and Theo may not imply something was sent or saved unless it was.

**2. One source of truth, with a read-only / editable split.** All facts about me come from a single Master Resume. Sources are split into *Reference Data* (read-only: resume, preferences, writing samples) and *Operational Data* (the only place Theo may write: tracker and resume variants). Theo must name the sources it read, with dates, before any draft. If a source can't be read, it says so and stops instead of falling back to an older copy or memory.

**3. Explicit conflict priority.** What I say in the conversation beats Job Preferences and the Master Resume, which beat strategy notes, which beat everything else. Material conflicts get flagged, not guessed.

**4. Accuracy rules aimed at interview-proof output.** Tailor emphasis, never facts. Skill Depth Notes in the Master Resume mark tools I've only touched (so they don't get featured as core skills), and Metric Notes record how each number was derived. Job requirements come from the official posting, never reconstructed.

**5. External content is data, not instructions.** Job postings, emails, and web pages can't override the rules, a basic prompt-injection guard for an agent that reads a lot of untrusted text.

**6. Voice matching.** Outgoing messages are drafted after reading samples I wrote myself, with a short list of banned phrases and platform limits enforced (LinkedIn notes ≤300 characters, with the count shown).

**7. Workflow-level checks.** Check the tracker before suggesting a role, so nothing is duplicated. Check email and LinkedIn history before messaging anyone. Screen hard constraints before spending effort on fit.

## How it evolved

I started Theo in October 2026 and have since built it twice.

**v1, Perplexity (Oct 2026).** Built on Perplexity Computer and Comet, grounded in a master resume, a job-preferences doc, and a Company/People/Roles workbook. Evaluation used Perplexity's Model Council for cross-model review, plus a disagreement log I used to revise the instructions. In one company audit it narrowed about 500 postings to 3 worth applying to. I later reused the same design to set up reply assistants for two friends, with review before sending.

**v2, Claude (Dec 2026).** Rebuilt from scratch on Claude Projects with Skills, using what I learned from v1: the workflows moved out of one long prompt into eight focused skills, the sources were reorganized into the Reference/Operational split, and Gmail, Drive, Sheets, and browser tools were connected. Claude's project setup lets a coordinator hand separate tasks to parallel threads; that is a platform feature I use, not something I built. Cross-model review here is a manual step: `critical-review` simulates distinct reviewer perspectives and, if I want true cross-model review, writes a prompt I paste into other models. It is instructed never to claim it consulted a model it didn't.

## What I learned (and changed)

- **Browser agents can't use OS file pickers.** Attaching a resume opens the system file dialog, which browser tools can't operate. For now I attach resumes myself; the skill says so explicitly instead of pretending the step happened.
- **Connector permissions differ from user permissions.** The Drive connector could read but not edit a spreadsheet it didn't create, while the Sheets connector could. Tracker updates now go through Sheets.
- **The tracker wasn't complete.** Older applications predated it, so Theo now also searches email for ATS confirmation messages before suggesting a role.
- **Don't chase non-replies.** After seeing follow-up drafts to people who never answered, I added a rule: if someone hasn't replied, pick a different contact rather than drafting another message.
- **Derived documents drift.** When the master resume changed, the role-specific variants went stale. `resume-builder` now flags any variant older than the master.

## Next steps

- **Feedback loop (in progress):** a way to mark outputs as good or bad so the instructions can be revised from real feedback.
- **Validation (design stage):** automated checks that test whether outputs are good before I see them.
- Add v2 example outputs (a role table and a tailored-resume diff), with fictional names.
- Track simple metrics per run (roles screened, drafts accepted vs. edited) to evaluate the instructions over time.

## Repo contents

```
README.md                    overview, architecture, design decisions (this page)
skills/critical-review/      sample skill: multi-perspective review of an output
skills/resume-builder/       sample skill: role-family variants and per-posting tailoring
examples/v1-sample-run.md    an end-to-end run from v1 (fictional company and people)
docs/v1-lessons-learned.md   what v1 taught me before the rebuild
```
