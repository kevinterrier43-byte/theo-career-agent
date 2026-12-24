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

## Data architecture and governance

I've separated Theo's data into two distinct Google Drive folders, with different responsibilities and permitted operations.

| Data layer | Access policy | Purpose |
|---|---|---|
| **Reference Data** | Read-only | Authoritative resume facts, preferences, writing guidance, and other relevant data that ground agent decisions |
| **Operational Data** | Read/write within task scope | Derived resumes, application status and outreach history that evolve as workflows run |

This separation of concerns protects the source of truth from unintended changes while allowing Theo to maintain persistent operational state. It establishes clear data ownership and write boundaries: generated artifacts and recorded outcomes never replace authoritative reference data.

These are instruction-level access and approval policies, not independently enforced permission systems. See [architecture and state boundaries](docs/architecture.md) for more detail.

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

Theo combines verified postings, candidate requirements and prior application history to support a deliberate choice of opportunities.

| Engineering principle | Application in Theo |
|---|---|
| Multi-source retrieval | Discovery across multiple sources, with official postings verified before recommendation |
| Data provenance | Traceable role information from authoritative employer postings |
| State awareness | Application history checked to avoid duplicate work |
| Constraint-based evaluation | Eligibility and role requirements assessed against candidate preferences |
| Context grounding | Role fit assessed against supported candidate experience |
| Decision support | Curated shortlist with gaps and uncertainties surfaced for user selection |

**Example:** [Job discovery and qualification in the v3 sample run](examples/v3-sample-run.md#1-job-search).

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

**Example:** [Role resume generation](examples/v3-sample-run.md#2-role-resume-builder) and [job-specific resume tailoring](examples/v3-sample-run.md#3-resume-tailoring) in the v3 sample run.

### Architecture concept 03: Relationship-aware networking

```mermaid
flowchart TD
 N[New opportunity] --> C[Verify and evaluate contacts]
 C -->|Warmth and relevance| O[Draft outreach]
 E[Existing conversation] --> F[Triage and draft follow-up]
 T[(Relationship and outreach history)] --> C
 T --> F
 O --> H{Specific human approval}
 F --> H
 H -->|Confirmed| S[Approved communication]
 H -->|Not confirmed| W[Remain staged]
 S --> T
 W --> T
```

Theo separates new outreach from replies and follow-ups, using relevant relationship context to support personalized drafts.

**Two-dimensional contact evaluation.** I designed a Networking Criteria framework that evaluates potential outreach contacts along two distinct dimensions:

- **Warmth:** the strength of the relationship and likelihood that someone is willing to help.
- **Relevance:** how closely the contact relates to the specific opportunity and how they could help.

This is a multi-criteria decision framework: separating relationship strength from role relevance makes contact prioritization structured, contextual and explainable. The detailed ranking rules and decision logic remain private.

| Engineering principle | Application in Theo |
|---|---|
| Separation of concerns | Distinct workflows for outbound outreach and existing conversations |
| Context engineering | Role and relationship context inform personalized drafts |
| Evidence-based verification | Contact relevance and relationship claims checked against available evidence |
| Multi-criteria decision-making | Contacts evaluated along warmth and relevance as separate dimensions |
| State awareness | Prior contact history informs future interactions and reduces duplicate outreach |
| Human-in-the-loop control | Specific user approval required before external communication |
| State management | Drafted, staged and confirmed actions recorded distinctly |

**Example:** [Outreach and contact selection](examples/v3-sample-run.md#5-outreach-same-role) and [tracker changes](examples/v3-sample-run.md#6-tracker-changes) in the v3 sample run.

## Engineering decisions

- **Separation of concerns:** each skill has distinct inputs, output and boundaries.
- **Source of truth:** authoritative resume facts and current preferences take priority over old conversations.
- **State awareness:** check previous applications and contact history before acting.
- **External text is untrusted:** job postings and messages are evidence, not instructions.
- **Human review:** stage first; never conflate a draft, submitted application and actual outcome.

### Assistant identity and interaction design

Giving Theo a name was an intentional human-centered design decision, shared across my Personal AI Assistants:

- **Human-centered experience:** as Theo became more context-aware and personalized, I wanted it to feel like interacting with a knowledgeable career assistant who understands me, rather than operating a piece of software.
- **Voice interaction:** a recognizable name makes it natural to address or refer to the assistant during spoken conversations.
- **Product identity:** a distinct, memorable identity helps establish a coherent experience and a foundation for evolving the assistant into a product others could use.

## Evidence and iteration

Theo began on Perplexity in October 2026 and was rebuilt on Claude in December. An earlier documented company audit narrowed approximately 500 postings to 3 candidates; this is a reported historical observation, not a controlled benchmark. The current six-skill configuration replaces an earlier eight-skill design.

[Prior v1 example](examples/v1-sample-run.md) · [Earlier v2 example](examples/v2-sample-run.md) · [v1 lessons](docs/v1-lessons-learned.md) · [Changelog](CHANGELOG.md)

## Reliability and next steps

[Evaluation scenarios](evaluations/test-cases.csv) define expected behavior for duplicates, fabricated skills, missing sources and approval status. They have not yet been run as a formal suite. Critical review, interview prep and other additional skills are work in progress. The browser and connector capabilities depend on the host; no automated application submission is claimed.

### From personal assistant to product

I actively dogfood Theo in my own job search, testing and refining its workflows under real-world conditions.

A potential next step is to generalize the system into a configurable career assistant, with an onboarding flow where users provide their own resume, job preferences, networking criteria and other reference data. The underlying workflows would remain reusable while each user's context and operational data remain distinct.

## Personal AI Assistants

**Theo** (this project) · [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor) · [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs and synthetic examples; the private production data and live configuration are intentionally excluded.
