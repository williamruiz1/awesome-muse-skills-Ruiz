# Background job integrity: approval gates, watermarks, and skill building

## Scope

- Use this for any scheduled or background work that can send, publish, pay, or ingest records: the hourly Marketplace buyer watch, scheduled sends or posts, payment jobs, and incremental syncs into a state file or store.
- The point is honesty about state: a job that is waiting, partially done, or holding a wrong record must be reported as exactly that, never rounded up to done.

## Label approval-gated slots

- When a scheduled job can park on a per-item approval prompt, label that slot approval-gated in the schedule notes and the job body, so a later run or rewrite does not inherit a false "auto-posting" or "auto-sending" label.
- Write the gate into the job body itself, because the worker running or rewriting the job sees neither this skill nor the conversation. State what needs approval, whose, and what the job does while waiting (nothing outbound).
- Keep the label through schedule rewrites and version updates. A rewrite that drops the approval-gated label is a defect to fix in the same turn, not a change to propose.

## Report parked runs as pending approval

- Report a run parked on approval as pending approval, naming the item, the scheduled time, and the blocker — never as published, scheduled, sent, or failed.
- Report sent, published, and failed counts from real results, never from the fact that a job was triggered or a send was attempted.
- A partial result is reported as partial, with which items succeeded and which did not. Silence about a parked or partial run is only acceptable when William has agreed that run stays quiet; an approval blocker he must act on is never silent.

## Check before refiring

- Before refiring anything, check whether attempt one already published, sent, or saved a draft. An unknown outcome is checked, not repeated.
- Offer at most one explicit refire of the exact same item, or cancellation — not a fresh run of the whole job.
- When part of a batch failed, resend only the failed chunk, with counts. Refiring a whole list to fix a partial failure double-sends to everyone who already received it.
- If the check cannot establish whether attempt one landed, say so plainly and let William decide; do not guess in either direction.

## Watermark discipline for incremental ingest

- Generate payloads and identifiers from query output instead of retyping them. Hand-copied IDs and timestamps are how wrong rows get stored; pass values through programmatically wherever the tool allows.
- Treat idempotency as insert-only: if a corrected resend inserts zero rows, that means the wrong row is still stored, not that the fix applied. Fix by removing the wrong record through the store's own action, re-ingesting, and confirming the insert; if no remove exists, report that plainly instead of resending and calling it done.
- Advance the watermark last, and only to the largest timestamp verified stored correctly. Overlapping the boundary again is safe; advancing past a bad row hides it forever.
- Handle equal timestamps at the boundary explicitly: records sharing the watermark timestamp are re-examined on the next run and reconciled by identity, so a same-timestamp record is neither skipped nor double-counted. Never move a watermark backwards.
- Reconcile counts per grouping (per thread, per listing, per account) before advancing: rows seen, rows stored, rows already handled. A count mismatch stops the advance until it is explained.
- Report each run as clean or wrong-row, naming any fields stored incorrectly, and state whether the watermark moved and to what. A run that stored a wrong record and advanced anyway is reported as a defect, not a success.
- This applies directly to the Marketplace watch state (`watermark_ms`, handled threads, pending escalations): advance only past buyer messages actually examined and classified, keep handled and pending-escalation records consistent with what was really replied to or escalated, and never let a quiet hour silently swallow an unexamined message.

## Building and testing a custom skill

Use this checklist when creating or revising a custom skill for William, adapted from skill-creator's methodology without its scripts, viewer, packaging, or CLI tooling.

- Capture intent from the conversation first: the workflow, the corrections William has already made, and the failure the skill exists to prevent. Extract these from history before interviewing him; ask only about edge cases the record does not settle.
- Keep progressive disclosure: a short trigger description, a body under roughly 500 lines, and reference material split out only when the body would otherwise bloat. If a rule fits in one bullet, it does not need a section.
- Follow the principle of lack of surprise: a skill does only what its description says, touches nothing outbound beyond its stated scope, and never smuggles in proactive behavior William did not ask for.
- Write trigger descriptions that err toward under-triggering for anything outbound. William's friction history is over-proactivity, so a skill that fires rarely and only on request beats one that fires often; do not make descriptions pushy to combat undertriggering.
- Draft two or three realistic test prompts, including at least one near-miss that should not trigger the skill (a close cousin of the real request, not an obviously unrelated one).
- Run each test prompt with the skill and as a baseline without it, in parallel where possible, and compare outputs rather than trusting the skill text on its face.
- Draft pass/fail assertions while the runs execute — what the output must contain, must not contain, and must not do — then grade both versions against them.
- Generalize from feedback instead of overfitting to one example: explain why a rule exists rather than stacking oppressive MUSTs, so the next situation is covered by the reasoning, not just the letter.
- Snapshot the current version before editing, so the baseline survives and a revision that tests worse can be rolled back.
- Record what was actually tested and what was not. A skill that passed two prompts is not proven; say which cases remain unexercised.
