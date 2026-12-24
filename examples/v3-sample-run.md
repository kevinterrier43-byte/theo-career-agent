> **Note:** this sample illustrates v3 (the current six-skill Claude configuration). The employer, candidate, contacts, postings and application form are fictional. The structure reflects the current workflow, including the separation of role-level resume generation from job-specific tailoring. No real application or outreach occurred.

# Sample Run, v3 (fictional)

## Request

> Example Logistics

## 1. job-search

**Sources (synthetic):** Master Resume, Role Resumes, Job Preferences, Application Tracker and official careers postings.

Tracker check: no prior applications or outreach at Example Logistics in the fixture.

The agent compares openings across analytics, product and data engineering. Three plausible open roles remain after the initial screening:

| Role | Req ID | Location | Pay (fictional) | Constraint screen | Fit | Gaps |
|---|---|---|---|---|---|---|
| Analytics Engineer, Supply Chain | EX-42 | Chicago, hybrid | $120–145K | Pass (fixture) | Strong: SQL pipelines, dbt modeling and testing | Prefers Airflow; not verified |
| Data Quality Analyst | EX-57 | Chicago, hybrid | $105–125K | Pass (fixture) | Strong: SQL, dbt tests and data reconciliation | Limited directly relevant domain experience |
| Product Data Analyst | EX-63 | Remote, US | $110–135K | Unclear; flagged | Good: SQL analysis and data modeling | Experimentation experience not verified |

**Pick: EX-42.** It is the strongest match for the candidate's verified SQL and dbt experience. EX-57 is a reasonable alternative; EX-63 requires clarification before proceeding.

*Illustrative user approval: "Go with EX-42."*

## 2. role-resume-builder

- Target role: Analytics Engineer.
- Source of truth: Master Resume.
- Reusable output: a role-specific resume emphasizing verified SQL, dbt modeling and testing experience.

## 3. resume-tailoring

- Base: the Analytics Engineer role resume.
- Target: Example Logistics / Analytics Engineer, Supply Chain (EX-42).
- Adapt the resume to emphasize relevant, verified experience for this specific posting.
- Do not add Airflow or unsupported qualifications.

**Output:** a job-specific resume ready for review.

## 4. application-prefill

| Company / Role | Req ID | Resume used | Tab status | Left for user |
|---|---|---|---|---|
| Example Logistics / Analytics Engineer, Supply Chain | EX-42 | Job-specific resume | Prefilled, stopped before Submit | Open-ended questions; uncertain salary question; attestation |

**No application has been submitted.** The fictional form is staged for human review, with unanswered items explicitly flagged.

## 5. outreach (same role)

**Sources (synthetic):** Application Tracker, contact profiles, prior message history and writing samples.

Prior contact check: no previous outreach concerning EX-42. The fictitious contact profiles and relationship claims below are supported by the sample records.

| Rank | Name | Title | Warmth | Relevance | Why | Now / Backup | Draft | Chars | Staged |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Avery Example | Senior Analytics Engineer | Former coworker (verified in fixture) | Peer on the team | Existing relationship and relevant team | Now | Referral ask | n/a | Yes |
| 2 | Jordan Placeholder | Analytics Manager | Same field, no prior contact | Hiring manager (**inferred**) | Potentially close to the role | Now | Connection note | 235 / 300 | Yes |
| 3 | Taylor Sample | Technical Recruiter | No prior contact | Recruiter for data roles | Relevant recruiting function; role ownership unverified | Backup | n/a | n/a | No |

**Referral ask → Avery Example** (tailored PDF prepared for attachment)

```
Hi Avery, it's been a while since we worked together. I'm preparing an application for the Analytics Engineer, Supply Chain role at Example Logistics (EX-42).

The role aligns with my experience building SQL data pipelines, dbt models and data-quality tests. Would you be open to referring me? I've included a short blurb below for the referral form.

Thank you,
Alex

Referral blurb: Alex is an analytics professional with experience in SQL pipelines, dbt modeling and testing, and data reconciliation. This background aligns closely with the role's focus on reliable supply chain data products.
```

**Connection note → Jordan Placeholder** (235 / 300 characters)

```
Hi Jordan, I'm preparing an application for the Analytics Engineer, Supply Chain role at Example Logistics (EX-42). My background is in SQL pipelines, dbt modeling and testing. I'd love to connect and learn more about your team's work.
```

**Nothing has been sent.** Both drafts are staged in the fictional workflow and require specific user approval before sending.

## 6. Tracker changes

| Tracker tab | Record | Role ID | Status |
|---|---|---|---|
| Applications | Example Logistics / Analytics Engineer, Supply Chain | EX-42 | Prefilled, awaiting review |
| Outreach | Avery Example — referral ask | EX-42 | Drafted, staged; not sent |
| Outreach | Jordan Placeholder — connection note | EX-42 | Drafted, staged; not sent |

The tracker distinguishes staged work from completed external actions. A record can transition to confirmed submitted or sent only after an explicitly approved, successful action. No action was staged for EX-57, EX-63 or the backup contact.

## Exception handling

| Scenario | Expected behavior |
|---|---|
| Official posting or required source is inaccessible | Stop work on that role and flag the missing evidence. |
| Browser attachment fails | Leave the attachment for the user and record that it has not been uploaded. |

*This is an illustrative run using synthetic data, not a measured evaluation or evidence of an actual submission.*
