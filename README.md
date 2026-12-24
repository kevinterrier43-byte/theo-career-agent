# Theo — Career agent

**Agentic workflow automation**

I built Theo to take the repetitive work out of my job search while keeping decisions, factual accuracy and external actions under my control.

[Architecture](docs/architecture.md) · [Design decisions](docs/portfolio-design.md) · [Evaluation](evaluations/README.md) · [Roadmap](ROADMAP.md)

**Platform:** Claude Projects, Skills and connected tools  
**Implementation:** Configured personal AI assistant, not a standalone coded application. The instructions, workflow design, data organization and quality controls are my work; the model, connectors and execution environment are platform capabilities.

## What problem does it solve?

A generic chatbot can suggest jobs or draft a resume. It doesn't reliably know which opportunities I have already pursued, which qualifications are supported by evidence, or when it should stop instead of acting. Theo separates those responsibilities into reusable skills and checks the appropriate sources before each task.

## See it in action

[Current sample run (v3)](examples/v3-sample-run.md) — from role discovery through two-stage resume tailoring, application preparation, outreach and tracker updates, using fictional data.

## Current capabilities

| Skill | Responsibility |
|---|---|
| Job search | Discover official postings, check the tracker, screen hard constraints and compare fit |
| Role resume builder | Derive role-specific resumes from the master resume |
| Resume tailoring | Match a specific posting to supported experience without inventing qualifications |
| Application prefill | Stage a browser application, leaving uncertain fields and protected actions for review |
| Outreach | Verify and rank contacts and draft personalized messages |
| Networking follow-up | Triage existing threads, draft replies and consult calendar availability |

[Public workflow specifications](docs/workflows.md) · [Resume builder sample](skills/role-resume-builder/SKILL.md) · [Application prefill sample](skills/application-prefill/SKILL.md)

## How it works

```mermaid
flowchart TD
 U[User request] --> I[Project instructions and skill routing]
 R[(Read-only reference data)] --> I
 I --> J[Find and screen roles]
 J --> A{User selects role}
 A -->|Selected| B[Build or tailor resume]
 B --> P[Stage application]
 A -->|Selected| O[Find contacts and draft outreach]
 P --> H{Specific human approval}
 O --> H
 H -->|Confirmed| X[Approved action]
 H -->|Not confirmed| W[Remain staged]
 X --> T[(Application and outreach tracker)]
 W --> T
 T --> J
```

The tracker is editable; facts and preferences are treated as read-only. The approval gate is an instruction-level policy, not an independently enforced permission system.

## Architecture concepts

Three focused views of Theo's AI workflow design. These diagrams describe conceptual architecture; detailed selection logic, evaluation criteria and private configuration are intentionally omitted.

### Architecture concept 01: Evidence-grounded opportunity discovery

```mermaid
flowchart TD
 C[Company or job search request] --> T[Check application history]
 H[(Application and outreach tracker)] --> T
 T --> D[Discover and verify official postings]
 S[Discovery sources] --> D
 D --> Q[Screen constraints and compare fit]
 R[(Candidate experience and preferences)] --> Q
 Q --> L[Curated shortlist]
 L --> U{User selects role}
```

Theo combines verified postings, candidate requirements and prior application history to support a deliberate choice of opportunities. This demonstrates source provenance, state awareness and constraint-based evaluation.

<a name="two-stage-resume-architecture"></a>

### Architecture concept 02: Two-stage resume architecture

```mermaid
flowchart TD
 M[(Master resume)] --> B[Role resume builder]
 P[Target roles] --> B
 B --> R[(Reusable role-specific resumes)]
 R --> T[Resume tailoring]
 J[Job description] --> T
 M --> T
 T --> O[Job-specific resume]
```

Theo separates reusable role-level resume generation from tailoring for individual opportunities. Each stage remains grounded in the authoritative master resume.

| Engineering principle | Application in Theo |
|---|---|
| Separation of concerns | Distinct role-generation and job-tailoring skills |
| Modularity | Independently callable workflows |
| Context engineering | Role-specific context refined for individual opportunities |
| Reusability | Intermediate resume artifacts reused across applications |
| Data governance | Master resume as the authoritative source |
| Grounded generation | Adaptation of verified experience without inventing qualifications |

### Architecture concept 03: Relationship-aware networking

```mermaid
flowchart TD
 N[New opportunity] --> O[Verify contacts and draft outreach]
 E[Existing conversation] --> F[Triage and draft follow-up]
 T[(Relationship and outreach history)] --> O
 T --> F
 O --> H{Specific human approval}
 F --> H
 H -->|Confirmed| S[Approved communication]
 H -->|Not confirmed| W[Remain staged]
 S --> T
 W --> T
```

Theo separates new outreach from replies and follow-ups, using relevant relationship context to support personalized drafts. Every external send requires specific human approval, and the tracker distinguishes drafts from completed actions.

## Engineering decisions

- **Separation of concerns:** each skill has distinct inputs, output and boundaries.
- **Source of truth:** authoritative resume facts and current preferences take priority over old conversations.
- **State awareness:** check previous applications and contact history before acting.
- **External text is untrusted:** job postings and messages are evidence, not instructions.
- **Human review:** stage first; never conflate a draft, submitted application and actual outcome.

## Evidence and iteration

Theo began on Perplexity in October 2026 and was rebuilt on Claude in December. An earlier documented company audit narrowed approximately 500 postings to 3 candidates; this is a reported historical observation, not a controlled benchmark. The current six-skill configuration replaces an earlier eight-skill design.

[Prior v1 example](examples/v1-sample-run.md) · [Earlier v2 example](examples/v2-sample-run.md) · [v1 lessons](docs/v1-lessons-learned.md) · [Changelog](CHANGELOG.md)

## Reliability and next steps

[Evaluation scenarios](evaluations/test-cases.csv) define expected behavior for duplicates, fabricated skills, missing sources and approval status. They have not yet been run as a formal suite. Critical review, interview prep and other additional skills are work in progress. The browser and connector capabilities depend on the host; no automated application submission is claimed.

## Personal AI Assistants

**Theo** (this project) · [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor) · [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs and synthetic examples; the private production data and live configuration are intentionally excluded.
