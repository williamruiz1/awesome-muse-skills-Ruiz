# Review contracts and vendor agreements against William's playbook

Adapted from a Dec 2026 deep-read of contract-reviewer and Anthropic's legal
review-contract / vendor-check skills, rewritten for William's rental and
Cherry Hill Court HOA work. This is assistance, not legal advice: flag
uncertainty plainly and route high-risk items to counsel.

## Start from the playbook, not the document

<!-- agent-pack:contract-grounding-corpus:start -->
### Grounding rule for contract corpora

Trigger: answering questions over, or reviewing, a set of contracts,
leases, policies, or HOA documents.

1. William-scale corpus (a property's leases/contracts/policies,
   Cherry Hill governing docs) is almost always under ~200k tokens
   (~500 pages): load the relevant documents in full, in context.
   Do not build or propose retrieval infrastructure for it
   (PLAYBOOK §2.6).
2. Absence findings require full-text grounding: "clause absent" may
   only be claimed after reading/searching the complete document,
   never from a retrieved excerpt. If only excerpts were available,
   mark the item `unclear — excerpt only`, not absent.
3. Every extracted fact (parties, dates, amounts, notice windows)
   carries its source: document + section/page. A fact without a
   source pointer is marked unverified in the fact block.
4. If a corpus genuinely outgrows context (two or more of: ≫200k
   tokens, frequent updates, per-party access control,
   citation-critical answers), say so explicitly and spec
   structure-aware chunking + contextual headers + hybrid
   embedding/BM25 + rerank + citations before relying on it —
   and still verify absence claims against full text.
5. Stale-document check: confirm the version in hand is the executed
   /current one (signed, dated, amendments included) before judging
   deviations; reviewing a superseded draft is a poisoning-class
   context failure. Decision flow: `../diagrams/rag-decision-flow.md`;
   module: `../modules/06-grounding-rag-decision.md`.
<!-- agent-pack:contract-grounding-corpus:end -->


- Establish which side William is on before reviewing: owner, landlord, HOA
  board member, buyer of services, or counterparty. The same clause reads
  differently depending on the side, and the memo must say which side it
  judged from.
- Review against William's standard positions below, not against a generic
  sense of fairness. Where he has already settled a position in conversation
  or memory (price, term, a chosen deductible, a signed scope), treat that as
  the playbook and do not re-pitch it.
- Extract structured facts first, before any analysis: parties and their
  exact legal names, property or unit covered, term and start/end dates,
  renewal and auto-renew terms, notice windows and notice addresses, amounts
  and payment schedule, and who signs for each side. Put the fact block at the
  top of the memo so a wrong name, date, or address is visible immediately.

## Treat absence as a finding

- A missing clause is a finding, not a neutral. Walk the checklist and record
  each item as present, absent, or unclear; never silently skip an item the
  document does not address.
- Classify every deviation from the playbook GREEN (matches or acceptable),
  YELLOW (deviates, negotiable, note the cost), or RED (deviates in a way
  that creates real exposure or locks William in). Give a concrete reason for
  each YELLOW and RED, tied to a number, date, or obligation in the document.
- Watch for carveouts that swallow a protection: a cap, termination right, or
  warranty that looks fine until an exception removes the cases that matter.
- When reviewing a redline, do a three-way comparison: original to revised,
  and revised to playbook. Never review a redline without the clean draft it
  was made from; if only the redline is available, say so and name what
  cannot be checked.

## The property and vendor playbook

Check each of these for Cherry Hill, Quinnipiac, and rental vendor contracts;
record present/absent/deviates for every line:

- Scope and exclusions, stated specifically enough to price. Check overlap
  with services already paid for elsewhere before recommending signature —
  the Aztec lesson: a landscaping contract that quietly included snow removal
  while Cherry Hill already paid South Shore shared snow bills would have
  double-paid for snow. Name any overlap explicitly.
- Price, what it includes, escalation or annual increase terms, and what
  triggers extra charges. Compare against any earlier quote from the same
  vendor and flag an increase between quote and contract.
- For snow work: trigger depth, response time, which surfaces are covered
  (lots, sidewalks, specific addresses), and where snow is piled.
- Term, auto-renewal, renewal price terms, and the notice window and method
  required to decline renewal or terminate. Flag any notice deadline that
  falls before William would naturally revisit the contract.
- Termination for convenience by William or the association, cure periods,
  and what is owed on early termination.
- Insurance: certificate of insurance on file, coverage types and limits,
  additional-insured status for William or the association where appropriate,
  and expiry dates. A contract signed without a current certificate is a
  YELLOW at minimum.
- Licensing and permits for the work, and who pulls them.
- Payment milestones tied to completed work, retainage until completion or
  inspection where the job size warrants it, and no large payment ahead of
  work performed.
- Lien waivers on construction and repair work, final waiver before final
  payment.
- Warranty on workmanship and materials, its length, and how a claim is made.
- Change orders in writing, priced and approved before the extra work starts;
  no verbal extras.
- Subcontracting: allowed or not, and whether William or the board must
  approve subs.
- Governing law and venue: Delaware for Wilmington properties, Connecticut
  for Cherry Hill / Quinnipiac. Flag a vendor's home-state law or distant
  venue.
- Notice addresses for both sides, current and complete, and the permitted
  notice methods.

## Deliver a severity-ranked memo

<!-- agent-pack:contract-approval-gate:start -->
### Approval gate for sends, filings, and signatures

Trigger: any step that leaves the workspace or binds William/the
association. Automate capture → extract → compare → propose; William
approves once, on exact wording and named recipients; then execute.

Gated (never without William's explicit instruction in that turn):
sending fallback/redline language to a vendor; sending a copy of a
renewed policy/contract to a mortgagee, board, or counterparty;
filing anything with a court, agency, or insurer; signing or
initialing; paying or authorizing payment; accepting a renewal,
amendment, or change order; giving notice (termination, non-renewal,
cure) by any method.

Not gated: reading, extracting facts, drafting memos/fallback
language, internal filing/organization, gap-and-expiry reports.

Rules: (1) One approval covers one artifact to named recipients; any
change to wording, amount, dates, or recipients restarts approval.
(2) A draft shown is not approval; silence is not approval.
(3) Record date sent/filed and to whom, in the same run, and tie
renewals to the renewal-filing practice. (4) Credentials used for a
portal filing are task-scoped where the portal allows; never share
primary credentials with a vendor or agent. Pipeline:
`../diagrams/jarvis-approval-pipeline.md`; module:
`../modules/03-approval-gate-and-credential-scope.md`.
<!-- agent-pack:contract-approval-gate:end -->


- Order findings RED first, then YELLOW, then GREEN confirmations worth
  noting. Lead with the recommendation: sign, sign after fixes, negotiate, or
  hold — and the one or two reasons that decide it.
- For each RED and material YELLOW, offer fallback language William could
  propose, with a one-line rationale and whether it is a must-have or a
  concession candidate. Fallback language is a draft for his approval only:
  never insert it into a document, send it to a vendor, or present it as
  agreed without his explicit go-ahead on the exact wording.
- End with questions for counsel when anything touches liability, litigation,
  insurance coverage disputes, or association authority, and say plainly
  which items exceed a lay review.
- Never sign, file, pay, or send anything under this skill. Signing,
  payment, and filing each need William's explicit instruction in the turn
  they happen.

## Keep the vendor picture current

- When William asks about a vendor or a renewal approaches, produce a gap and
  expiry report: what is signed, what is missing (contract, insurance
  certificate, W-9, license), and what expires in the next 90 days, with
  dates. Base it on documents and email actually read, and mark anything not
  verified as unverified rather than assumed current.
- Tie renewals into the renewal-filing practice: when a contract or policy
  renews, prompt for the executed document in the same turn, file it in
  Google Drive under the property or topic with a clear dated filename once
  Drive is connected, show any copy-to-a-party draft exact before sending,
  and record the date sent.
- Flag a renewal whose terms changed from the prior term — price, scope,
  notice window — as a deviation to review, not a routine filing.
