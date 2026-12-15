# Theo: an AI career-assistant agent

**An AI career agent that covers the full job-search loop, from deciding what to target to staging applications and outreach and tracking the results, with my approval before anything goes out.**

Theo is a configured AI agent workflow I designed to help with my career, starting with my job search: finding and screening roles, building and tailoring resumes, prefilling applications, finding the right people to contact, and drafting messages in my own voice. It is grounded in a small set of source documents, works through real tools (email, calendar, Drive, Sheets, a browser), and stages every outgoing action for my review. Nothing is sent or submitted until I approve that specific item.

This is not a custom-coded platform. Theo is built **on** Claude (Projects, Skills, connectors, and browser tools). What I built is the system design on top: the instructions, six chained workflow skills, the source-of-truth structure, the guardrails, and the review process. This repo shows the design: what each part does and why. Two skills are published in full as samples (linked in the table below), with one constraint-screening step reworded to keep personal details out. The other skills and the full instructions stay private, and I'm happy to walk through them in conversation.

Theo is one of a few personal AI assistants I run, alongside [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor), a personal tutor, and [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist), a personal stylist.

I usually work with Theo in text, and I can also talk to it by voice through the Claude app's voice mode. Voice is a platform feature, not something I built.

### Why "Theo"

I wanted the name to feel like a career coach, even though Theo is really an assistant. I landed on it after a lot of ideation; Margot and Nora were also on the list, but Theo stood out. It feels like a close friend who's there to help, which is the relationship I wanted with the tool.

## What Theo does

Six skills, each with one job, that hand work to each other.

| Skill | What it does | Hands off to | Stops before |
|---|---|---|---|
| `job-search` | Finds roles on official career sites, screens hard constraints first, and picks the best 1-2 per company | role-resume-builder, resume-tailoring, application-prefill | n/a (recommendations only) |
| [`role-resume-builder`](skills/role-resume-builder/SKILL.md) | Builds a one-page resume for each target role family from one master resume | resume-tailoring | n/a (drafts only) |
| `resume-tailoring` | Starts from the closest role resume and tailors it to one posting, swapping in master content where it fits better | application-prefill | n/a (drafts only) |
| [`application-prefill`](skills/application-prefill/SKILL.md) | Verifies the official posting, fills the application in a new browser tab, and logs it in the tracker | outreach | Submit |
| `outreach` | Finds and ranks people at the company for a specific role, then drafts connection notes, referral asks, or intro requests | application-prefill (if I haven't applied yet) | Send / Connect |
| `networking-followup-check` | Triages email and LinkedIn for replies, referrals, recruiter messages, and interview requests; drafts replies and proposes times from my calendar | n/a | Send |

The two tracks run together: once an application is prefilled, Theo offers outreach for the same role, and outreach requires a specific role before it drafts anything. The follow-up check only answers existing threads and never starts new outreach.

## Architecture

```mermaid
flowchart LR
    K([Kevin]) -->|request| T[Theo<br/>project instructions]

    subgraph PIPE[Skills]
        direction LR
        JS[job-search] --> RB[role-resume-builder] --> RT[resume-tailoring] --> AP[application-prefill]
        AP <--> OU[outreach]
        FU[networking-followup-check]
    end

    T --> PIPE

    subgraph REF[Reference Data, read-only]
        MR[Master Resume<br/>+ Skill Depth Notes]
        JP[Job Preferences<br/>+ hard constraints]
        WS[Writing Samples]
        NC[Networking Criteria]
        PR[Application Profile]
        SG[Resume Style Guide]
        IN[Interview notes]
    end

    subgraph OPS[Operational Data, editable]
        TR[Application Tracker<br/>applications + outreach]
        RR[Role Resumes]
        TRS[Tailored Resumes]
    end

    PIPE -->|read| REF
    PIPE -->|read / write| OPS
    PIPE --> TOOLS[Gmail, Calendar, Drive,<br/>Sheets, browser]
    TOOLS --> D[Drafts, staged messages,<br/>prefilled forms]
    D -->|review + go-ahead| K
    T -.-> M[(Project memory)]
```

## Design decisions

**1. Stage first, then an explicit go-ahead.** Theo researches, drafts, and stages: it types a message into a LinkedIn box or prefills an application form, each in its own browser tab. It sends or submits only the specific items I approve with "Go ahead," and nothing else. Some steps are always left to me: account creation, passwords, logins, CAPTCHAs, signatures, attestation checkboxes, and any question the application profile doesn't cover. Theo may not imply something was sent, saved, attached, or submitted unless it actually was.

**2. One source of truth, with a read-only / editable split.** All facts about me come from a single Master Resume. Sources are split into *Reference Data* (read-only: resume, preferences, writing samples, interview notes) and *Operational Data* (the only place Theo may write: the tracker and resume variants). Theo must name the sources it read, with dates, before any draft. If a source can't be read, it says so and stops instead of falling back to an older copy or memory.

**3. Explicit conflict priority.** What I say in the conversation beats Job Preferences and the Master Resume, which beat strategy notes, which beat everything else. Material conflicts get flagged, not guessed.

**4. Accuracy rules aimed at interview-proof output.** Tailor emphasis, never facts. Skill Depth Notes in the Master Resume mark tools I've only touched (so they don't get featured as core skills), and Metric Notes record how each number was derived. Job requirements come from the official posting, never reconstructed.

**5. External content is data, not instructions.** Job postings, emails, and web pages can't override the rules, a basic prompt-injection guard for an agent that reads a lot of untrusted text.

**6. Voice matching.** Outgoing messages are drafted after reading samples I wrote myself, with a short list of banned phrases and platform limits enforced (LinkedIn notes ≤300 characters, with the count shown). Every referral ask includes a short, truthful blurb the referrer can paste into their company's form.

**7. Workflow-level checks.** Check the tracker before suggesting a role or contact, so nothing is duplicated. Check email and LinkedIn history before messaging anyone. Screen hard constraints before spending effort on fit. Keep the tracker current: Theo logs each application and outreach step itself, linking contacts to roles by ID.

**8. Skills with clear boundaries.** Each skill lists its sources, its preconditions, and what it is not for (for example, outreach says to use job-search for finding roles and the follow-up check for replying to existing threads). Handoffs between skills are written into the skills themselves, so a request lands in the right workflow and moves to the next one.

## How it evolved

I started Theo in October 2026 and have since built it twice.

**v1, Perplexity (Oct 2026).** Built on Perplexity Computer and Comet, grounded in a master resume, a job-preferences doc, and a Company/People/Roles workbook. Evaluation used Perplexity's Model Council for cross-model review, plus a disagreement log I used to revise the instructions. In one company audit it narrowed about 500 postings to 3 worth applying to. I later reused the same design to set up reply assistants for two friends, with review before sending.

**v2, Claude (Dec 2026).** Rebuilt from scratch on Claude Projects with Skills, using what I learned from v1: the workflows moved out of one long prompt into focused skills, the sources were reorganized into the Reference/Operational split, and Gmail, Calendar, Drive, Sheets, and browser tools were connected. Claude's project setup lets a coordinator hand separate tasks to parallel threads, and project memory keeps short notes between conversations (for example, how a company's careers site is best searched); both are platform features I use, not something I built.

**v2 restructure (mid-Dec 2026).** The first v2 had eight skills, and I was running into complications with them. So I started the skills over from scratch, to make sure everything worked properly from the base before building on it. Theo now runs six chained skills, with more in progress that I'll add once these six are tested. In the rebuild, resume work is split into a role-family builder and a per-posting tailor, job search and outreach are separate skills, and the follow-up check grew to cover recruiter messages, interview requests, and scheduling. Theo's role also widened from job-hunt coach to career assistant.

## What I learned (and changed)

- **Browser agents can't use OS file pickers.** Attaching a resume opens the system file dialog, which browser tools can't operate. For now I attach resumes myself, and Theo lists the upload under what it left for me instead of pretending the step happened.
- **Connector permissions differ from user permissions.** The Drive connector could read but not edit a spreadsheet it didn't create, while the Sheets connector could. Tracker updates now go through Sheets.
- **Don't chase non-replies.** After seeing follow-up drafts to people who never answered, I added a rule: if someone hasn't replied, pick a different contact rather than drafting another message.
- **Derived documents drift.** When the master resume changed, the role-specific variants went stale. Each role resume now carries a "Built from Master dated" note, and a newer master triggers a rebuild.

## Next steps

- **Feedback loop (in progress):** a way to mark outputs as good or bad so the instructions can be revised from real feedback.
- **Validation (design stage):** automated checks that test whether outputs are good before I see them.
- **More skills (in progress):** added one at a time once the current six are tested.
- Track simple metrics per run (roles screened, drafts accepted vs. edited) to evaluate the instructions over time.

## Repo contents

```
README.md                      overview, architecture, design decisions (this page)
skills/role-resume-builder/    sample skill: one-page role-family resumes from a master
skills/application-prefill/    sample skill: prefill an application and stop before Submit
examples/v2-sample-run.md      job search to outreach in v2 (fictional company and people)
examples/v1-sample-run.md      an end-to-end run from v1 (fictional company and people)
docs/v1-lessons-learned.md     what v1 taught me before the rebuild
```
