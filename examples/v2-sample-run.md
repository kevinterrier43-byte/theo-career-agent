> **Note:** this sample is from v2 (the Claude version). The company, people, postings, and numbers are fictional, and some columns are simplified. The structure follows a real run: `job-search` picks a role, `resume-tailoring` and `application-prefill` prepare the application, then `outreach` runs on the same role.

# Sample Run, v2 (fictional)

## Request

> Find me roles at Northwind Logistics.

## 1. job-search

**Sources:** Master Resume (Dec 10), Job Preferences (Dec 7), Job Hunt Strategies (Dec 9), Role Resumes (Dec 10), Application Tracker (today)

Tracker check: no past applications or outreach at Northwind Logistics.

Northwind has 38 open postings; 5 were plausible on title. After the hard-constraint screen and fit review:

| Role | Req ID | Location | Pay | Constraint screen | Fit | Gaps |
|---|---|---|---|---|---|---|
| Analytics Engineer, Supply Chain | NW-1042 | Chicago, hybrid | $125–145K (posted) | Pass (company has a recent history of similar hires) | Strong: dbt models and tests, SQL pipelines, data-quality checks, stakeholder dashboards | Prefers Airflow (not on resume; don't claim it) |
| Senior Data Analyst, Network Planning | NW-1077 | Remote, US | Not posted | Unclear (no statement, little history) | Good: KPI work, SQL, Tableau | Pay unknown; flagged before investing effort |

Dropped: one role that excludes candidates who don't meet a stated requirement, one internship (seniority), one role with a core requirement I don't meet (production ML).

**Pick: NW-1042.** It matches my top target role and my strongest resume bullets, and the location is near the top of my preference scores.

*Approved by Kevin: "go with NW-1042."*

## 2. resume-tailoring

- Base: Role Resume "Analytics Engineer" (built from Master dated Dec 10). Chosen because the posting is mostly modeling, testing, and pipeline work.
- Swapped in a Master bullet on reconciling migrated reports, because the posting stresses data quality.
- Reordered skills to lead with dbt and SQL. Airflow is not added.
- One page, saved to Tailored Resumes as "Kevin Terrier - Resume - Northwind Logistics - Analytics Engineer".

## 3. application-prefill

| Company / Role | Req ID | Resume used | Tab status | Left for you |
|---|---|---|---|---|
| Northwind Logistics / Analytics Engineer, Supply Chain | NW-1042 | Tailored (above) | Filled, stopped before Submit | Account creation, resume upload (file picker), attestation checkbox |

- Calculated answer to double-check: desired salary $135K (midpoint of the posted range).
- One open-ended question ("Why Northwind?") drafted in my voice from Writing Samples, shown for review.

**No application has been submitted.** On "Go ahead," Theo submits this one application and logs it in the tracker.

## 4. outreach (same role)

Prior contact checked in the tracker's Outreach tab, Gmail, and LinkedIn messages: none.

| Rank | Name | Title | Warmth | Relevance | Why | Now / Backup | Draft | Chars | Staged |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Dana Example | Senior Analytics Engineer | Former coworker (verified on profile) | Peer on the team | Strongest opener plus same team | Now | Referral ask | n/a | Yes |
| 2 | Lee Placeholder | Analytics Manager | Same field, no other link | Hiring manager (**inferred**) | Close to the role | Now | Connection note | 262 / 300 | Yes |
| 3 | Sam Sample | Technical Recruiter | No link | Recruiter for data roles (doesn't necessarily own this role) | Process questions | Backup | n/a | n/a | No |

**Referral ask → Dana Example** (attach the tailored PDF)

```
Hi Dana, it's been a while since we worked together. I'm preparing an application for the Analytics Engineer, Supply Chain role at Northwind (NW-1042): [link]

The role is mostly dbt modeling, testing, and data-quality work, which is what I spent the last few years doing. Would you be open to referring me? I can share my resume, and I've added a short blurb below for the referral form.

Thank you,
Kevin

Referral blurb: Kevin is an analytics engineer and product analyst who built dbt models, tests, and reconciliation checks for client-facing data products, and owned 60+ dashboards and data models used across six teams. His mix of pipeline work and stakeholder-facing analytics fits this role's focus on supply chain data quality.
```

**Connection note → Lee Placeholder** (262 / 300 characters)

```
Hi Lee, I'm preparing an application for the Analytics Engineer, Supply Chain role (NW-1042). I've spent the last few years building dbt models, tests, and data-quality checks for client-facing reporting. I'd like to connect and learn more about the team's work.
```

**Nothing has been sent.** On "Go ahead" for a specific draft, Theo sends only that draft.

## 5. Tracker changes

- Applications tab: added NW-1042 (status "Prefilled, awaiting submit").
- Outreach tab: added Dana Example and Lee Placeholder (status "Drafted, staged"), linked by Role ID.
