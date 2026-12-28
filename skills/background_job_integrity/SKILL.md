# Background job integrity: approval gates, watermarks, and skill building

## Scope

- Use this for any scheduled or background work that can send, publish, pay, or ingest records: the hourly Marketplace buyer watch, scheduled sends or posts, payment jobs, and incremental syncs into a state file or store.
- The point is honesty about state: a job that is waiting, partially done, or holding a wrong record must be reported as exactly that, never rounded up to done.

## Label approval-gated slots

<!-- agent-pack:bgjob-approval-gate-credentials:start -->
### Approval gate and credential scope (required per job)

Trigger: creating, rewriting, or reporting on any scheduled/background
job. Before the job is called ready, write these three lines into the
job body itself (the worker sees neither this skill nor the chat):

1. `Gate:` what needs William's approval before it happens. Gate is
   mandatory for: sends, payments, deletes, filings, account changes,
   and anything irreversible or external. No gate needed for: reads,
   drafts, summaries, internal organization. Automate capture →
   classify → research → propose; William approves once; then execute.
2. `Credentials:` the exact scope the job runs with — task-scoped,
   revocable, least-privilege. Never primary email, banking, or
   tenant accounts. Dev and prod data are never shared with the job.
3. `Backups:` where backups live and confirmation they are isolated
   from agent reach (the job cannot delete or overwrite them).

Rules: a chat instruction ("freeze", "don't touch prod") is not
enforcement — enforcement is platform permissions and scoped
credentials (Replit incident, FACT_CHECKS §1.6: deletion happened
under an explicit freeze; data was recovered by rollback). If any of
the three lines cannot be written truthfully, the job does not run
unattended; report it as blocked, naming the missing line. Pipeline
diagram: `../diagrams/jarvis-approval-pipeline.md`; module:
`../modules/03-approval-gate-and-credential-scope.md`.
<!-- agent-pack:bgjob-approval-gate-credentials:end -->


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


<!-- agent-pack:bgjob-observability:start -->
## Observability minimum for background jobs

Trigger: any recurring job William relies on. Each run must leave:

1. Structured log line(s): job name, run start/end, outcome
   (clean / partial / parked / failed), counts (seen, acted on,
   skipped, failed).
2. One correlation ID per run, carried into every item the run
   touches, so a bad record traces back to exactly one run.
3. Counts reconciled against expectation (per grouping where the job
   has groupings) before the run is reported clean.

Alerting thresholds (alert only on breach, never on routine success):

- Alert if the job fails 2 runs running, or a count deviates >20%
  from its expected range, or a run parks on approval past its
  scheduled slot.
- No alert without a named action William can take. An alert with no
  action is noise; log it instead.
- Weekly (or per agreed cadence): success rate vs target, one line.
  Below target two periods running → propose a fix or retire the job.

Do not cite "7 levels / 13 layers" as authority — the components
above are standard SRE practice; the numbering is invented
(FACT_CHECKS §2.7). Components diagram:
`../diagrams/observability-components.md`; module:
`../modules/12-observability-background-jobs.md`.
<!-- agent-pack:bgjob-observability:end -->

## Watermark discipline for incremental ingest

- Generate payloads and identifiers from query output instead of retyping them. Hand-copied IDs and timestamps are how wrong rows get stored; pass values through programmatically wherever the tool allows.
- Treat idempotency as insert-only: if a corrected resend inserts zero rows, that means the wrong row is still stored, not that the fix applied. Fix by removing the wrong record through the store's own action, re-ingesting, and confirming the insert; if no remove exists, report that plainly instead of resending and calling it done.
- Advance the watermark last, and only to the largest timestamp verified stored correctly. Overlapping the boundary again is safe; advancing past a bad row hides it forever.
- Handle equal timestamps at the boundary explicitly: records sharing the watermark timestamp are re-examined on the next run and reconciled by identity, so a same-timestamp record is neither skipped nor double-counted. Never move a watermark backwards.
- Reconcile counts per grouping (per thread, per listing, per account) before advancing: rows seen, rows stored, rows already handled. A count mismatch stops the advance until it is explained.
- Report each run as clean or wrong-row, naming any fields stored incorrectly, and state whether the watermark moved and to what. A run that stored a wrong record and advanced anyway is reported as a defect, not a success.
- This applies directly to the Marketplace watch state (`watermark_ms`, handled threads, pending escalations): advance only past buyer messages actually examined and classified, keep handled and pending-escalation records consistent with what was really replied to or escalated, and never let a quiet hour silently swallow an unexamined message.

## Building and testing a custom skill

<!-- agent-pack:bgjob-context-audit-skill-building:start -->
### Context audit gate for new/changed skills

Trigger: creating or revising any custom skill, before test prompts
run. Audit the draft (and any context file it loads) for:

- [ ] Poisoning — wrong/unverified fact stated as truth.
- [ ] Distraction — bulk that never fires for the stated trigger
  (>1/3 of the body = flag).
- [ ] Clash — contradicts a standing rule (exact-draft approval,
  no proactive inbox updates, never pay/sign/file without go-ahead,
  on-demand over recurring).
- [ ] Stale — dates/prices/names/tool status past validity
  (~3 months for tool/price claims).

Threshold: any hit → fix or quarantine before testing; a skill that
tests well on poisoned context is still poisoned. Record the four
verdicts in the skill's test notes:
`context-audit: poisoning|distraction|clash|stale = clear|hit`.
Taxonomy is Breunig's (2025); Anthropic's term is "context rot"
(PLAYBOOK §2.2). Procedure: `../modules/02-context-audit.md`; flow:
`../diagrams/context-audit-flow.md`.
<!-- agent-pack:bgjob-context-audit-skill-building:end -->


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
