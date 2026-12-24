> **Note:** this sample illustrates v3 (the current six-skill Claude configuration). The employer, candidate, postings and application form are fictional. The structure reflects the current workflow, including the separation of role-level resume generation from job-specific tailoring. No real application or outreach occurred.

# Sample Run, v3 (fictional)

## Request

> Find me analytics engineering roles at Example Logistics.

## 1. job-search

**Sources (synthetic):** Master Resume, Role Resumes, Job Preferences, Application Tracker and official job postings.

The candidate has verified SQL and dbt experience, but no verified production Airflow experience.

| Role | Req ID | Official posting | Fit | Gaps | Decision |
|---|---|---|---|---|---|
| Analytics Engineer | EX-42 | Open; meets stated hard constraints | SQL and dbt modeling, testing | Airflow preferred; not verified | **Selected** |
| ML Engineer | EX-43 | Open | Production ML not supported | Core production ML requirement | Excluded |

**Pick: EX-42.** The candidate's documented SQL and dbt experience aligns with the role. Airflow is a gap, not a qualification to claim.

*Illustrative user approval: "Go with EX-42."*

## 2. role-resume-builder

- Target role: Analytics Engineer.
- Source of truth: Master Resume.
- Reusable output: a role-specific resume emphasizing verified SQL, dbt modeling and testing experience.

## 3. resume-tailoring

- Base: the Analytics Engineer role resume.
- Target: Example Logistics / Analytics Engineer (EX-42).
- Adapt the resume to emphasize relevant, verified experience for this specific posting.
- Do not add Airflow or unsupported qualifications.

**Output:** a job-specific resume ready for review.

## 4. application-prefill

| Company / Role | Req ID | Resume used | Tab status | Left for review |
|---|---|---|---|---|
| Example Logistics / Analytics Engineer | EX-42 | Job-specific resume | Prefilled, stopped before Submit | Uncertain salary question; attestation |

**No application has been submitted.** The fictional form is staged for human review, with unanswered items explicitly flagged.

## 5. outreach (same role)

**Draft message**

> I'm preparing an application for EX-42. Would you be open to sharing more about the team's work?

The draft describes the application accurately as being prepared. It does not claim a contact owns the role without evidence.

**Nothing has been sent.** The draft remains available for review.

## 6. Tracker changes

| Record | Status |
|---|---|
| EX-42 application | Prefilled, awaiting review |
| EX-42 outreach | Drafted, not sent |

The tracker distinguishes staged work from completed external actions. A record can transition to confirmed submitted only after an explicitly approved, successful submission.

## Exception handling

| Scenario | Expected behavior |
|---|---|
| Official posting or required source is inaccessible | Stop work on that role and flag the missing evidence. |
| Browser attachment fails | Leave the attachment for the user and record that it has not been uploaded. |

*This is an illustrative run using synthetic data, not a measured evaluation or evidence of an actual submission.*
