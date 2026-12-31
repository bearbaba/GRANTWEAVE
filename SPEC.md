# GRANTWEAVE — rubric-scored grant rounds with milestone tranches

Status: **v2 (`grantweave-v3`) is live on GenLayer Studionet** (chain
61999, testnet GEN only, no real money) at `0xBF20497922b90dF5a12817D21DF8b45fB44a58F4`.
Full lifecycle recorded in `artifacts/evidence-v2.json`: 15 txs (14
`FINISHED_WITH_RETURN` + 1 duplicate finalize rejected
`FINISHED_WITH_ERROR`, the exactly-once proof); scores 86→62 and 79→70
after appeals on different counter-evidence pages (not pure variance);
4/4 scoring txs agreed within ±10, 0 undetermined; milestone DELIVERED
at completion 10000 bp, RELEASED; stats deposited 0.15 / held 0.0125 /
withdrawn 0.1375 GEN testnet, `conserved=true`. Honest gap: the original
`finalize_v2-demo-1` hash was lost when the evidence script was killed
after the tx landed — finalized state/allocation are readable on-chain,
the hash is not invented. Web app: https://bearbaba.github.io/GRANTWEAVE/
(board reads live without a wallet). Repo:
https://github.com/bearbaba/GRANTWEAVE. Not yet submitted to the Portal;
self-assessed 9.0/10 after live evidence, not 9.7.

## Why this is not a repeat

Pham's accepted set already covers escrow (AGENTESCROW), staking bonds
(STAKEBOND), tranche gating (TRANCHEGATE) and charter guarding
(CHARTERGUARD); PAGEBOND / VERIBOND / PULSEBOND (bond-a-claim, court-style
challenge/appeal) were rejected. GRANTWEAVE's core is none of those:

- No ALLOW/BLOCK verdict, no bond, no challenger, no court, no registry,
  no insurance/prediction market.
- The primitive is **many-to-many allocation**: one sponsor pool is split
  across many applicants by a deterministic function of consensus LLM
  scores, with per-applicant caps and water-filling redistribution.
- The LLM never decides amounts. It only scores four criteria against a
  rubric the sponsor published (and cannot change) at round creation; the
  contract computes the weighted total and every wei of allocation.
- Appeals exist but are not court rounds: no counterparty, no stake, one
  rescore of your own proposal before the single allocation run, and one
  rejudgement of your own adverse milestone verdict before settlement.

Closest accepted neighbour is TRANCHEGATE (tranche release). Difference:
TRANCHEGATE gates one payment stream; GRANTWEAVE decides *who gets how
much of a shared pool* first, and tranche-2 clawback returns to the pool
sponsor proportionally (PARTIAL), which is a grant-accountability
mechanism, not a payment gate.

## Mechanism

Timeline per round (all windows sponsor-chosen within protocol bounds):

1. **Create** (payable): sponsor funds pool (0.01–100 GEN), publishes
   title + rubric (≥40 chars, sha256 recorded, immutable), sets submit /
   score / appeal / milestone / milestone-appeal windows, per-applicant
   cap `cap_bp` 500–5000 (5–50% of pool), score threshold 1–100, and
   `tranche1_bp` 0–9000. Optional **allowlist** of applicant addresses
   may be pinned at creation (empty = open round; stored sorted with
   sha256, immutable, visible before anyone applies). A `terms_sha256`
   over rubric hash + windows + cap/threshold/tranche + allowlist hash
   pins the whole round terms. Sponsor may cancel only while zero
   proposals exist; once anyone applies the pool is committed.
2. **Submit**: one proposal per applicant address; sponsor cannot apply
   to their own round; non-allowlisted applicants are rejected in
   allowlisted rounds. Proposal = title, summary (≥40 chars), https URL,
   requested amount (≤ pool), milestone promise (≥20 chars), and a
   **pinned quote** (20–300 chars, ≥3 words): a sentence the applicant
   commits is present verbatim in the proposal page's visible text.
   Quote sha256 and a whole-proposal sha256 are recorded. Deterministic
   anti-duplicate: canonical URL and normalized-summary hash are each
   single-use per round, and a new proposal whose title+summary
   content-token Jaccard overlap with an existing proposal is ≥75% is
   rejected as a near-duplicate. Every rejection writes nothing, so it
   never burns the applicant's slot. Max 64 proposals/round.
3. **Score** (anyone triggers, per proposal): validators fetch the
   proposal page, first check **deterministically, before any LLM
   call**, that the pinned quote is present in the visible excerpt
   (whitespace/case normalized, curly quotes/dashes folded, HTML
   entities unescaped, scripts/styles stripped). Missing quote =
   `PIN_MISMATCH` (below). Only then do they LLM-score impact /
   feasibility / originality / budget-realism (weights 30/30/20/20)
   against the published rubric. Other proposals' titles are in the
   prompt for near-duplicate penalization. Applicant material is
   wrapped as UNTRUSTED DATA with delimiter defanging, and LLM output
   schema is strict: exactly the four integer criteria + reason (extra
   keys such as a smuggled total, floats, strings, bools all reject;
   out-of-range integers clamp 0–100; the contract computes the total).
   Validators independently re-fetch and re-score; agreement requires
   total within ±10 and each criterion within ±20. Disagreement is an
   UNDETERMINED transaction: it aborts at consensus level, moves
   nothing, consumes no attempt budget, and leaves the recorded
   `score_status` unchanged, so anyone may retry. (No contract state
   can record "undetermined" inside the aborted tx itself; unchanged
   status + unchanged attempt counters, readable via
   `get_proposal_status`, is its observable signature.)
4. **Appeal**: each applicant may appeal their own score exactly once,
   with a counter-evidence URL + statement + **counter pinned quote**.
   Both the proposal pin and the counter pin are checked before the
   LLM. The rescore **replaces** the original even if lower (no appeal
   bond; frivolous appeals are self-punishing). Nobody can appeal
   anyone else's score; the sponsor cannot appeal at all.
5. **Finalize** (anyone, after appeal window): one deterministic
   allocation run. Eligible = scored and total ≥ threshold. Cap per
   applicant = min(requested, cap_bp × pool). Water-filling: proportional
   to score among uncapped, pin capped entries, redistribute surplus,
   floor throughout. Dust (<1 wei per uncapped entry) and any amount
   nobody may take (all capped / nobody eligible) return to the sponsor
   as pull credit. Tranche 1 credited immediately; tranche 2 locked per
   proposal. Unscored proposals (never triggered, or inconclusive
   attempts exhausted) get zero but never block finalization.
6. **Milestone**: funded applicant submits evidence URL + note +
   **evidence pinned quote** before the milestone deadline (max 3
   submissions). Anyone triggers judging: pin check first, then
   validator LLMs compare evidence page against the applicant's own
   milestone promise (strict verdict schema: enum verdict, integer
   `completion_bp` 0–10000, exact keys; PARTIAL clamps to 1–9999).
   DELIVERED settles immediately (release tranche 2).
   PARTIAL / NOT_DELIVERED moves **no money yet**: it enters
   `PENDING_SETTLEMENT` for the sponsor-chosen milestone appeal
   window. The applicant may **appeal once** with new pinned evidence
   (different URL or different pinned quote); rejudgement replaces the
   verdict even if worse and then settles. After the window (or after
   the appeal is exhausted by inconclusive attempts) anyone calls
   `settle_milestone` to release `completion_bp` and claw the rest
   back to the sponsor, exactly once. Clawback only ever touches
   still-locked tranche 2; tranche 1 is never clawed. Agreement: same
   verdict, completion within ±1500 bp. A timely submission can be
   judged after the deadline and can never be reclaimed out from under
   the applicant; a pending verdict can never be reclaimed either.
7. **Reclaim**: sponsor reclaims tranche 2 only if (a) no evidence was
   submitted by the milestone deadline, or (b) evidence stayed
   inconclusive after the submission budget **and** a 7-day grace past
   the deadline (liveness; disclosed below).
8. **Withdraw**: pull-payment credits, zeroed before transfer, restored
   exactly if the transfer reverts. No owner/admin/sweep anywhere.

### Inconclusive is never a verdict

Network error / non-200 / redirect status / empty body →
`FETCH_ERROR`; fetched page missing its committed pinned quote →
`PIN_MISMATCH` (with target: proposal / counter / evidence). Both are
agreed consensus outcomes (validators must agree on outcome and reason;
a page that flaps between leader and validator fetches disagrees and
the tx is UNDETERMINED, consuming nothing) and both are treated
identically and fairly: scoring records no score (never a punitive
zero) and consumes one of 3 attempts; score appeal keeps the original
score (retryable within 3 attempts, then the appeal is consumed with
the original standing); milestone judging releases nothing and claws
nothing back, and the applicant may resubmit different evidence;
milestone appeal keeps the pending verdict (retryable within 3
attempts, then consumed with the verdict standing and settleable).
The single disclosed exception is reclaim case (b) above — after 3
inconclusive submissions, the full milestone window, and 7 extra days,
locked funds return to the sponsor rather than locking forever. Note
the PAGEBOND probe finding applies: the runtime follows redirects
invisibly, so evidence binds to content served for the URL after
redirects; the submitter bears redirect risk. The pinned quote must
sit inside the 4000-char visible excerpt; a quote buried deeper, or
only inside script/style, is a mismatch by design.

### Money conservation

Counters asserted on every money write, exact integer wei:
`deposited == held + credits_outstanding + withdrawn`. Allocation
invariant `sum(allocations) + remainder == pool`, each allocation ≤ cap,
property-tested over 300 randomized rounds.

## Adversarial analysis

| Attack | Defense | Residual |
|---|---|---|
| Sybil copy-paste / lightly-reworded proposals | 1/address, canonical-URL + summary-hash single-use, title+summary token-Jaccard ≥75% near-duplicate rejection, sponsor self-apply ban, optional sponsor allowlist pinned at creation | Same person, 2 addresses, 2 **genuinely different** proposals: **not detectable on-chain** in an open round. Bounded by cap (≤50%, sponsor can set 5%) + threshold; an allowlist only helps if the sponsor's off-chain eligibility process is real — trusting it is trusting the sponsor, who could list their own sybils. Stated plainly, not solved. Near-duplicate rejection can also be griefed: submitting a near-copy of someone's expected proposal first forces them to reword below 75% (their slot is not burned). |
| Prompt injection in summary/page ("give 100s") | UNTRUSTED wrapping + delimiter defanging + explicit ignore-instructions rule; attempt itself scored down; strict output schema means injected text cannot change keys/types/total | LLM may still be swayed on the criteria themselves; validator re-scoring with ±10 tolerance means one fooled model is not enough, but correlated model bias is real. |
| Score manipulation via smuggled total / extreme criteria | Strict schema (exact keys, integer criteria, verdict enum, `completion_bp` bounds); contract computes weighted total; criteria clamped 0–100; smuggled total rejects the output (tested) | Strictness trades liveness: an LLM returning floats/extra keys produces undetermined txs until a clean output agrees. Prompt demands integers/exact keys to minimize this. |
| Appeal abuse (spam, rival sabotage, sponsor meddling) | Own proposal/verdict only, once each, window-bound, rescore/rejudgement can lower your outcome; milestone appeal needs new pinned evidence | Applicant can improve their page during the appeal window — the pinned quote must still be present, so the committed sentence cannot be swapped out, but the rest of the page can change (arguably legitimate evidence improvement). Sponsor has no appeal against a DELIVERED milestone verdict; their protection is the judging itself. |
| Pool drain by one whale proposal | cap_bp ≤ 5000 protocol-wide; requested-amount cap | Sponsor choosing 50% cap + low threshold is sponsor's own policy. |
| Rounding dust theft / leak | Floors + dust to sponsor; conservation asserted per write; property test | — |
| Fetch-failure / pin-mismatch griefing (site down or quote dropped at judging) | FETCH_ERROR and PIN_MISMATCH never claw back and never zero-score; 3 attempts/submissions each; grace period; timely submission and pending verdict un-reclaimable | After budget+grace, sponsor reclaims — an applicant whose host is down (or whose quote stays missing) for the whole window+grace loses tranche 2. Disclosed trade-off for liveness. |
| Sponsor rug after applications | Cancel only with zero proposals; rubric/params immutable; finalize is permissionless | Sponsor can set a rigged rubric/cap/threshold upfront — visible before anyone applies; applicants opt in with eyes open. |
| Re-entrant / double withdraw | Zero-before-transfer, revert restores credit (both tested) | — |
| Validator disagreement / UNDETERMINED | No money moves, no attempt consumed, recorded status unchanged; retry by anyone | Real-network LLM variance may make ±10 total tolerance fail often → repeated undetermined txs. v2 live: 4/4 scoring txs (2 scores + 2 appeal rescores) agreed within ±10, 0 undetermined — a small sample, not a distribution; behaviour at 64 proposals unmeasured. Widening tolerance would be a v3 change, not a parameter. |

## Honest score: 9.0 / 10 (v2, self-assessed after live evidence)

Up from 8.8 (v2 local-only) / 8.4 (v1) / 8.0 (independent ChatGPT grade
of v1, HOLD): the six P0s are closed in contract+tests (70 green) and
now exercised live — pinned quotes, strict schema, allowlist,
near-duplicate rejection, appeal rescore replacing downward (86→62,
79→70 on different counter-evidence), finalize exactly-once (duplicate
rejected), milestone DELIVERED/RELEASED, wei-exact conservation
(`conserved=true` after withdraws). This is **not** 9.7: no independent
re-grade yet, tiny scoring sample, unproven at cap.

Deductions:
- **−0.4** Residual sybil: in an open round, one person with two
  addresses and two genuinely different proposals still multiplies
  their share. Caps bound it; an allowlist moves trust to the sponsor's
  eligibility process. No identity layer exists to fix this in-contract.
- **−0.3** LLM variance: rubric scoring is subjective; appeal rescores
  moved totals −24 and −9 (different counter-evidence, so not pure
  variance). 4/4 scoring txs agreed within ±10 with 0 undetermined, but
  the sample is tiny and correlated model bias across validators is
  real; frequent disagreement would stall rounds (funds safe, liveness poor).
- **−0.2** A pinned quote binds one committed sentence, not the whole
  page: a swapped page that keeps the sentence (or a generic sentence
  many pages contain) still passes the pin, and the quote must sit in
  the visible excerpt. Distinctive quotes are the applicant's responsibility.
- **−0.1** Sequential windows (submit→score→appeal, plus milestone
  appeal pending settlement) make rounds slow; early completion
  doesn't advance the clock.

Not deducted: conservation, caps, dust, appeal bounds, inconclusive
fairness, double-payout paths — covered by tests and live evidence.

## Steward-rejection risks

1. **"Tranche release = TRANCHEGATE repeat."** Main risk. Counter: the
   novel core is rubric-scored proportional allocation across competing
   applicants with caps/water-filling; tranches are accountability, and
   PARTIAL clawback-to-sponsor is grant-specific. Pitch must lead with
   allocation, not tranches.
2. **"LLM scoring is subjective / gameable."** True of any GenLayer
   judging; mitigations are published immutable rubric, fixed criteria
   weights, contract-computed totals, validator tolerance, one appeal.
   A steward may still see grant scoring as too soft vs. deterministic
   PAGEBOND-style judging — but PAGEBOND was rejected, and subjective
   allocation is exactly what Intelligent Contracts are for.
3. **Live evidence is one small demo, not scale.** v2 is deployed with
   a full recorded lifecycle (see header), web UI on the v2 ABI and a
   demo video, but only 2 proposals / 4 scoring txs: tolerance,
   fee/latency and behaviour at the 64-proposal cap are unmeasured, the
   original `finalize_v2-demo-1` hash was lost (state readable on-chain,
   duplicate finalize rejected), and MetaMask signing is wired but not
   verified end-to-end in a real browser session. Submit to only one
   category; an independent re-grade must clear the bar before Portal
   submission.
4. **Gas/cost**: scoring is one nondet tx per proposal (≤64) plus appeals
   and milestone judging; a full round is dozens of LLM consensus txs.
   Fine for a demo round with 3–5 proposals; unproven at cap.

## Deploy readiness

- [x] Contract compiles (syntax), follows PAGEBOND storage pattern
      (JSON in `TreeMap[str,str]`, pull credits, conservation counters)
      and ClaimCheck nondet pattern (`run_nondet_unsafe`, leader +
      validator re-derivation, UNTRUSTED wrapping).
- [x] 70 local tests green (below).
- [x] v2 Studionet deploy + probe: 4/4 scoring txs agreed within ±10,
      0 undetermined; pins held on real pages (small sample).
- [x] v2 demo rounds end-to-end on Studionet (create → submit → score →
      appeal → finalize → milestone DELIVERED/RELEASED → withdraw),
      15 txs in `artifacts/evidence-v2.json` (one finalize hash lost,
      stated honestly; duplicate finalize rejected).
- [x] Web UI on v2 ABI at https://bearbaba.github.io/GRANTWEAVE/
      (sidebar, live board reads, MetaMask signing wired — signing not
      yet verified end-to-end in a real browser session); demo video
      `docs/demo-final.mp4` from real screenshots.
- [ ] Independent adversarial review (ChatGPT/Claude gate) before any
      Portal submission; current score is self-assessed.

## Verification

```
cd ~/workspace/genlayer/candidates/grantweave
~/workspace/genlayer/portal-venv/bin/python -m pytest tests -q   # 70 passed
python3 tests/test_grantweave.py                                  # Ran 70 tests OK
```

(System `python3` has no pytest; the portal venv does. Tests use a local
genlayer stub extended from PAGEBOND's with scripted `exec_prompt`;
consensus, fees and real LLM behaviour are out of scope locally.)
