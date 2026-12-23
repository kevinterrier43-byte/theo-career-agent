# Architecture
## Runtime
Claude Project instructions route requests to six reusable Markdown skills. Connectors and browser tools provide access; the project is not an independently deployed server.

| Layer | Reads | Writes |
|---|---|---|
| Reference | Master resume, preferences, writing samples, contact ranking, application profile, interview notes | No |
| Operations | Tracker, derived resumes | Yes, within scope |
| External tools | Official postings, email, calendar, browser | Stage actions; commit only with explicit approval |

## State and boundaries
A role should retain a stable company + requisition ID. Distinguish discovered, screened, selected, prefilled, confirmed submitted and closed. Outreach has a separate draft/staged/sent/replied state linked to the role. See the proposed [state schema](../schemas/sample-state.json).
A prefilled form is not an application. Confirm external action before recording submitted or sent. Missing information should remain unknown.
## Public reproduction
Use the synthetic fixture and public workflow descriptions with a sandbox or mock documents. Do not connect live email, a real tracker or forms for evaluation.
