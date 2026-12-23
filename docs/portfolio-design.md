# Design decisions and trade-offs
- **Modular workflow design:** search, resume creation, tailoring, application prefill, outreach and follow-up are separate skills. Chaining enables reuse but introduces handoff consistency risks.
- **Reference/operational split:** prevents intended edits to canonical facts; connector grants and model behavior still need verification.
- **Data provenance:** current authoritative files outrank remembered copies. Report what was actually read; missing source blocks dependent work.
- **Approval policy:** staged actions are inspectable; approval is per item. Not a hard-coded security boundary.
- **Known failure:** browser file-picker limitations can prevent attachment; leave upload for user rather than claim it succeeded.
- **Known failure:** role resumes can drift when the master resume changes; use source-version metadata and refresh.
- **Known failure:** stale or ambiguous application status leads to false claims; track staged and submitted distinctly.
