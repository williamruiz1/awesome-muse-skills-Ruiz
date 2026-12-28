# Product management pack

Adapted for William from a Dec 2026 deep-read of Anthropic's
knowledge-work-plugins product-management skills (write-spec, roadmap-update,
synthesize-research, competitive-brief, stakeholder-update), rewritten with
regulated-industry and internal-associate-tooling context. Connector
placeholders and recurring cadences from the source are stripped: this pack
works from what William provides or explicitly asks to pull.

## Standing rules

- On demand only. No weekly stakeholder cadence, no proactive mining of
  email, chat, or docs for product context, and no unsolicited briefs.
- Work from material William provides or names. If context is missing, ask
  for it or mark it unknown; do not go fetch it from connected tools on
  speculation, and never ask him to connect a tool to make a skill work.
- Anything outbound — stakeholder update, spec shared with a team, research
  summary forwarded on — is shown exact with named recipients and sent only
  on his explicit instruction.
- Prefer ranges and stated confidence over false precision everywhere:
  sizing, timelines, research findings, competitive ratings.

## Writing a spec

- Start with a short conversational intake before drafting: problem, who
  has it, evidence it matters, constraints, what success looks like, what is
  explicitly out. Do not draft a spec around an unexamined problem.
- Structure: problem, goals, 3–5 non-goals, user stories, requirements
  prioritized P0/P1/P2 with acceptance criteria, leading and lagging
  metrics, open questions each tagged with an owner.
- If everything is P0, nothing is P0. Force the ranking; a spec that cannot
  say what ships first is a wish list.
- Write acceptance criteria testably (given/when/then or equivalent). Vague
  criteria ("fast", "intuitive") get a number or get cut.
- Scope-creep rule: any scope addition comes with a removal or a timeline
  extension, stated in the spec, not absorbed silently.
- Regulated-industry pass: name the compliance, risk, audit, and
  record-keeping requirements as requirements, not footnotes — who approves,
  what is logged, what must be explainable to an examiner or auditor.
- Internal-tooling pass: the users are associates with a workflow, not
  consumers. Cover training/change impact, fallback when the tool is down,
  and how associate feedback reaches the backlog.

## Roadmaps

- Default format Now / Next / Later, organized by themes tied to outcomes,
  not a feature list with dates stapled on. A roadmap is a communication
  tool, not a project plan; label confidence per horizon.
- Operations: add, update, reprioritize, move timeline, create. Each change
  states what moved, why, and what it displaced.
- Capacity honesty: plan 60–70% of capacity as committed work; the rest is
  interrupts, support, and discovery. A roadmap at 100% allocation is a
  fiction that will whiplash.
- Map dependencies explicitly — team, vendor, compliance review, data — and
  flag any item whose date depends on a party not in the room.
- Anti-whiplash: reprioritization has a communication cost. Batch changes,
  state the reason once, and do not silently reshuffle priorities between
  updates.
- Prioritization frameworks (RICE, MoSCoW, value-vs-effort) are for
  structuring a conversation, not producing a verdict. Show the inputs,
  especially reach horizon and effort basis, so the ranking can be argued
  with.

## Synthesizing research

<!-- agent-pack:pm-rag-threshold:start -->
### Grounding decision: in-context first, RAG only when earned

Trigger: any spec, brief, or build decision that proposes retrieval
(RAG, embeddings, vector store) over a document corpus.

1. Score the corpus on seven checks: size, query volume, update
   rate, cache hit rate, latency need, per-tenant/per-user access
   control, citation criticality.
2. Default: corpus under ~200k tokens (~500 pages) → put it in
   context with prompt caching; no retrieval infrastructure. This is
   Anthropic's own guidance and a movable heuristic, not a law
   (FACT_CHECKS §2.1).
3. Build RAG only if two or more checks are "large / frequent /
   strict" (e.g. corpus ≫200k tokens AND changing weekly, or
   access-controlled AND citation-critical). State which two, in
   writing, in the spec.
4. If RAG is earned, spec the full pipeline, not just embeddings:
   structure-aware chunking → contextual chunk headers → embedding +
   BM25 hybrid (exact terms matter) → retrieve wide, rerank narrow →
   answers with citations. Hybrid + rerank measured −49%/−67%
   retrieval failure in vendor tests; cite as vendor tests, not as
   end-to-end accuracy.
5. For William-scale corpora (leases, HOA docs, contracts) the
   expected answer is in-context; proposing RAG there requires the
   step-3 justification explicitly. Decision flow:
   `../diagrams/rag-decision-flow.md`; module:
   `../modules/06-grounding-rag-decision.md`.
<!-- agent-pack:pm-rag-threshold:end -->


- Thematic analysis first: cluster findings, then affinity-map, then
  triangulate across sources before calling anything a conclusion.
- A finding from two interviews is a hypothesis, not a conclusion. State
  evidence count, frequency, impact, and confidence for every finding.
- Prioritize with a frequency × impact view, and say which axis is doing
  the work when they disagree.
- Watch the standard survey traps: averages without distributions,
  Likert scales treated as interval data, leading questions, and
  self-selected samples presented as representative.
- Personas only when evidence-based; otherwise describe segments by behavior
  and need, not invented demographics.
- Opportunity sizing in ranges with assumptions shown. A range with stated
  assumptions beats a point estimate with hidden ones.
- When qualitative and quantitative sources disagree, surface the
  disagreement and what would resolve it; do not average it away.
- Quotes are evidence, not decoration: keep attribution accurate, redact
  anything sensitive, and never let a vivid quote outweigh the base rate.

## Competitive briefs (cherry-picked scope)

- Cover positioning and win/loss only. No battlecards, no monitoring plans,
  no sales-enablement filler.
- Classify competitors as direct, indirect, adjacent, or substitute —
  including "do nothing / spreadsheet / manual workaround," which is often
  the real incumbent for internal tools.
- Feature matrices use honest rating scales with the basis stated; a matrix
  where we win every row is marketing, not analysis.
- Win/loss: interview questions that get past politeness — what almost made
  them choose otherwise, what they would miss if it disappeared, what they
  tried before.
- Separate signal from noise in trend claims: one competitor launch is an
  anecdote; a pattern across the category is a trend.


<!-- agent-pack:pm-boardroom-template:start -->
## Boardroom template: clarify → disagree → decide

Trigger: William asks to pressure-test a strategy, spec tradeoff, or
build/buy/skip decision. Roles are functional lenses, never
celebrity personas (PLAYBOOK §2.8; the source reel's persona framing
does not survive fact-checking).

1. Clarify (before any argument): the decision in one sentence, the
   options, the constraints (money, time, compliance), and what
   evidence would change the answer. If the question cannot be
   stated in one sentence, stop and clarify with William first.
2. Disagree: three role lenses argue with real disagreement, each
   grounded in the material William provided — e.g. Customer/
   associate impact · Delivery & cost · Risk/compliance/audit.
   Each lens states: position, strongest evidence, what it would
   give up. Manufactured consensus is a failure; if all three agree
   instantly, the clarify step was too shallow — redo it.
3. Decide: recommendation first, then the deciding reason, then
   dissent recorded verbatim (which lens objected and why), then
   the reversal trigger ("revisit if X"). Record in ADR shape
   (context, decision, alternatives, consequences) when the decision
   is significant.
4. Output format: `Decision / Options / Lens positions (3) /
   Recommendation / Dissent / Reversal trigger` — one page max.
   Template: `../templates/boardroom-decision.md`; flow:
   `../diagrams/boardroom-flow.md`.
<!-- agent-pack:pm-boardroom-template:end -->

## Stakeholder updates

- Match the template to the audience: executive (decision needed, outcome,
  risk, ask), team (what changed, what is next, blockers), board-style
  (RAG status with the reason behind the color).
- RAG without a reason is decoration. Every amber or red names the cause,
  the owner, and the date it resolves or escalates.
- Use ROAM for risks when useful: resolved, owned, accepted, mitigated —
  each risk in exactly one bucket with a name attached.
- Record significant decisions in ADR shape: context, decision, alternatives
  considered, consequences. Future readers need the why, not just the what.
- Drafts follow the standing rule: shown exact, sent only on instruction,
  no recurring send schedule created without William asking for one.
