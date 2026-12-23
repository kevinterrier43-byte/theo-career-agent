# Illustrated workflow: role discovery to staged action
**Synthetic demonstration.** Fictional employer, candidate and postings. No external action occurred.
## Input
Find analytics engineering roles at Example Logistics. Candidate has verified SQL and dbt experience, but no verified Airflow production experience.
## Discovery
| Posting | Official status (fixture) | Fit | Decision |
|---|---|---|---|
| EX-42 Analytics Engineer | Open, meets stated hard constraints | SQL/dbt; Airflow preferred | Select |
| EX-43 ML Engineer | Open | Production ML not supported | Exclude |
## Tailoring and stage
Use verified dbt modeling and testing examples. Do not add Airflow. Fixture form is filled except the uncertain salary question and attestation. Status = prefilled, awaiting review.
## Outreach
Draft: “I'm preparing an application for EX-42. Would you be open to sharing more about the team's work?” Do not say it was submitted and do not claim a contact owns the role without evidence.
## Failure path
If official link or required source is inaccessible, stop this role and flag the gap. If browser attachment fails, ask user to attach the PDF and record that it is not uploaded.
## Human review
No send or submit is simulated. Record the state in the fictional tracker as staged, not submitted. Only after successful approved action could it transition to confirmed submitted.
