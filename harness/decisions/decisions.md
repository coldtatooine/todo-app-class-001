# Decision log — Todo App Class 001

**Single source of truth for user and client decisions** (plugin skill `nyx-engineering:nyx-decision-log`).
IDs are **global** and never reused (`D-001`, `D-002`, …); never a separate numbering per card.

**How to use**
- Before asking the user, search here. A spec that depends on a decision cites the ID (`Applicable decisions: D-0NN`).
- New decision: append one row at the end, **the same day**, with its source. Changed? Do not delete: mark the old one
  `revertida por D-0NN` (reverted by) and add the new one.
- **States:** `firme` (user decided) · `provisória` (working rule until the client/PO answers) · `aberta` (still to
  decide; has an owner and, when possible, a deadline) · `revertida`.
- Open and provisional decisions past their deadline are chased in the CoS summary.
- Without a recorded decision, the working rule written in the requirement or card holds; only minutes, a tracker
  comment or this log replace it.

| ID | Date | Card | Decision | State | Owner | Deadline | Source |
|---|---|---|---|---|---|---|---|
| D-001 | 22/12 | process | Agent team adopted from the NYX harness kit: 6 fixed agents (CoS, PM, Back-end, Front-end, Security, QA), names and models in nyx-project.md. | firme | user | — | kit install |
| D-002 | 22/12 | process | Agents PM, Back-end, Front-end, Security and QA run in permission mode `acceptEdits`; the CoS runs in default mode. | firme | user | — | kit install |
| D-003 | 22/12 | process | Standing OK `jira_comment_pending`: the trail posts automatically, on the Notion card page, one idempotent fixed-format comment per `pendente` row (no client text). Lane moves stay with the PM. | firme | user | — | kit install |
