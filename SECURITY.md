# GRANTWEAVE — security model

Scope: `contracts/GrantWeave.py` (`grantweave-v3.2`), live on GenLayer
Studionet (chain 61999, testnet only, no real money) at `0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`.
Live evidence: `artifacts/evidence-v2.json` — 15 txs (14
`FINISHED_WITH_RETURN` + 1 duplicate finalize rejected
`FINISHED_WITH_ERROR`); scores 86→62 and 79→70 after appeals on
different counter-evidence pages; 4/4 scoring txs agreed within ±10,
0 undetermined; milestone DELIVERED, completion 10000 bp, RELEASED;
deposited 0.15 / held 0.0125 / withdrawn 0.1375 GEN testnet,
`conserved=true`. The original `finalize_v2-demo-1` hash was lost when
the evidence script was killed after the tx landed (finalized
state/allocation readable on-chain; hash not invented). This document
states what the contract defends, how, and — explicitly — what it does not.

## Trust assumptions

- GenLayer consensus: validators independently re-run the non-deterministic
  steps (fetch + LLM) and must agree within tolerance before a result is
  accepted (`gl.vm.run_nondet_unsafe` with leader/validator re-derivation).
- The sponsor is trusted only to choose round parameters **up front**. After
  creation the rubric, windows, cap, threshold, tranche split and optional
  applicant allowlist are immutable (rubric sha256, allowlist sha256 and a
  whole-terms sha256 are recorded), and the pool is committed once any
  proposal exists. **Allowlist trust model:** an allowlist is exactly as
  honest as the sponsor's off-chain eligibility process; the sponsor could
  list their own sybil addresses. It is visible before anyone applies, so
  applicants can judge it, but the contract cannot verify it. Empty
  allowlist = open round with the residual sybil risk below.
- Applicants' web pages are untrusted input, both as fetched content and as
  prompt material.
- There is no owner/admin key and no sweep. The deployer has no special
  powers after deployment; nobody can redirect credits.

## Money safety invariants

- Conservation, exact integer wei, asserted on every money write:
  `deposited == held + credits_outstanding + withdrawn`.
- Allocation invariant: `sum(allocations) + remainder == pool`, each
  allocation `≤ min(requested, cap_bp × pool)`. Property-tested over 300
  randomized rounds.
- Pull payments only. `withdraw()` zeroes the credit before transfer and
  restores it exactly if the transfer reverts (both paths tested) — no
  re-entrant or double withdraw.
- Clawback touches only still-locked tranche 2. Tranche 1, once credited
  at finalization, can never be clawed.
- Rounding floors throughout; dust (<1 wei per uncapped entry) and any
  amount nobody may take return to the sponsor. No wei is created,
  destroyed, or silently kept by the contract.

## Threats and defenses

| Attack | Defense | Residual |
|---|---|---|
| Sybil copy-paste / lightly-reworded proposals | One proposal per applicant address; canonical URL and normalized-summary hash each single-use per round; title+summary content-token Jaccard ≥75% near-duplicate rejection; sponsor self-apply ban; optional immutable allowlist; every rejection writes nothing and does not burn the applicant's slot | Same person, two addresses, two **genuinely different** proposals in an open round: **not detectable on-chain**. Bounded by per-applicant cap (5–50%, sponsor's choice) and score threshold; allowlist only helps if the sponsor's eligibility process is real. Near-duplicate rejection can be griefed by front-running a near-copy of an expected proposal, forcing a reword (slot not burned). Stated, not solved. |
| Prompt injection in summary/page ("give 100s") | Applicant material wrapped as UNTRUSTED DATA with delimiter defanging (`<<<UNTRUSTED`, code fences); explicit ignore-instructions rule; injection attempt itself scored down on feasibility/originality; strict output schema means injected text cannot alter keys, types or the contract-computed total (tested) | An LLM may still be swayed on criteria values. Validator re-scoring within ±10 means one fooled model is not enough, but correlated model bias across validators is real. |
| Score manipulation via smuggled total / extreme criteria | Strict schema: exact keys, integer criteria (float/string/bool rejected), clamped 0–100, verdict enum, integer `completion_bp` 0–10000 (PARTIAL clamped 1–9999); contract computes the weighted total; a smuggled total key rejects the whole output (tested) | Strictness trades liveness: malformed LLM output yields undetermined txs until a clean output agrees. Prompt demands integers and exact keys. |
| Appeal abuse (spam, rival sabotage, sponsor meddling) | Own proposal/verdict only, exactly once each, window-bound; rescore/rejudgement replaces the original even if lower/worse, so frivolous appeals are self-punishing; sponsor cannot appeal; milestone appeal requires new pinned evidence and only against PARTIAL/NOT_DELIVERED pending settlement | Applicant can improve their page during an appeal window; the pinned quote must remain present, but the rest of the page can change. Sponsor has no appeal against DELIVERED milestone verdicts. |
| Pool drain by one whale proposal | `cap_bp ≤ 5000` protocol-wide (max 50% to any applicant); requested-amount cap; water-filling redistributes capped surplus | A sponsor choosing a 50% cap and a low threshold is exercising their own published policy; applicants see it before applying. |
| Rounding dust theft / leak | Floors + dust to sponsor; conservation asserted per write; randomized property test | — |
| Fetch-failure / pin-mismatch griefing (site down or committed quote dropped at judging) | `FETCH_ERROR` and `PIN_MISMATCH` are agreed inconclusive outcomes treated identically: never a punitive zero, never a clawback; 3 scoring attempts, 3 appeal attempts, 3 milestone submissions, 3 milestone-appeal attempts; timely milestone submission and pending verdicts are un-reclaimable and judgeable/settleable after deadlines | Inconclusive evidence is never reclaimable; it settles only via settle_inconclusive at/after the hard deadline by the pre-committed ratio. Reclaim is NONE-only, anyone-callable, sponsor-credited. |
| Sponsor rug after applications | Cancel only with zero proposals; rubric/parameters immutable (sha256 recorded); finalize and scoring are permissionless, so a passive sponsor cannot stall allocation | Sponsor can set a rigged rubric/cap/threshold up front. It is visible before anyone applies; applicants opt in with eyes open. |
| Validator disagreement / UNDETERMINED stall | Disagreement aborts the tx at consensus level: no money moves, no attempt budget is consumed, recorded status (`score_status`/`milestone_state`, via `get_proposal_status`) is unchanged, anyone may retry. No contract state can record "undetermined" inside the aborted tx itself; unchanged status + counters is its signature. | Real LLM variance may make the ±10 total tolerance fail often on subjective rubrics, and strict schema may add undetermined txs. v2 live: 4/4 scoring txs agreed within ±10, 0 undetermined — a small sample, not a distribution; unmeasured at the 64-proposal cap. Funds stay safe; liveness is the risk. |
| Content swap between submit and score / judging | **Pinned quote**: proposal, score-appeal counter-evidence and milestone evidence each commit a sentence (sha256 recorded, plus whole-proposal sha256) that must be present in the visible excerpt, checked deterministically **before** any LLM call; missing quote = `PIN_MISMATCH`, never scored/judged on trust. Summary and milestone promise are fixed on-chain; contradictions count against feasibility. | A pin binds one committed sentence, not the whole page: a swapped page keeping the sentence, or a generic sentence many pages contain, still passes; the quote must sit inside the 4000-char visible excerpt (script/style-only or buried quotes mismatch). Redirects are followed invisibly by the runtime; the submitter bears redirect risk. Choose distinctive quotes. |
| Oversized / hostile page bodies | Fetch excerpt bounded (256 KiB body cap, 4000-char visible-text excerpt, scripts/styles stripped); empty/oversized/invalid-UTF-8 bodies become `FETCH_ERROR` reasons validators must agree on | A page whose substance sits beyond the excerpt bound scores on the excerpt only. |
| Griefing by triggering steps | Scoring, finalizing and milestone judging are permissionless by design; each is window/state-gated and idempotent in effect (already-scored, already-finalized and already-judged states reject) | A third party can trigger scoring the moment the window opens, before an applicant finishes improving their page. The appeal exists for exactly this. |

## Known limitations (not vulnerabilities, stated for reviewers)

1. **No identity layer.** Sybil resistance is economic (caps + threshold)
   plus duplicate/near-duplicate rejection, not identity-based. Two
   genuinely different proposals from one person in an open round are
   not detectable. An allowlist shifts trust to the sponsor's
   eligibility process. A grant program needing one-person-one-proposal
   must add an identity gate outside this contract.
2. **Subjective scoring.** Rubric judgement by LLM consensus is the point
   of the design and also its softest surface: correlated model bias,
   rubric quality, and page quality all move scores. The contract bounds
   the damage (fixed weights, strict schema, clamped criteria,
   contract-computed totals, tolerance agreement, one appeal each) but
   cannot make taste deterministic.
3. **Pin is a sentence, not a page hash.** See content-swap row above.
   Full-page hashing was rejected because legitimate page fixes during
   submit/score/milestone windows are common and byte-identical pages
   are brittle (timestamps, ads, A/B text); the pinned quote is the
   middle ground, with the stated residual.
4. **Sequential windows.** Submit → score → appeal → finalize →
   milestone → (pending settlement → milestone appeal) cannot be
   fast-forwarded by early completion. Demo minimums are 120 s; real
   rounds will feel slow, and adverse milestone verdicts settle only
   after the appeal window.
5. **Scale unproven.** One nondeterministic transaction per proposal
   (≤64) plus appeals and milestone judging. v2 ran live end-to-end
   (2 proposals, 4 scoring txs, 0 undetermined), but fee/latency/
   undetermined-rate behaviour at the 64-proposal cap is unmeasured.

## Verification

- 77 local tests (`tests/test_grantweave.py`, stubbed `genlayer` with
  scripted `exec_prompt`): allocation water-filling + caps + dust,
  300-round randomized conservation property test, duplicate
  URL/summary/applicant and near-duplicate (Jaccard) rejection,
  allowlist gating, sponsor self-apply ban, cancel rules, scoring
  windows, pinned-quote mismatch for proposal/appeal/milestone
  (including script-only and beyond-excerpt quotes, no-LLM-call
  assertion), strict LLM schema rejection, prompt-injection total
  integrity, undetermined state-unchanged semantics, fetch/pin attempt
  budgets, appeal replacement (including rescore-lower), finalize
  eligibility, milestone DELIVERED/PARTIAL/NOT_DELIVERED splits,
  milestone appeal overturn/lower/exhaust/expire, pending-settlement
  exactly-once and double-payout paths, reclaim rules, odd-wei rounding
  with stats reconciliation after every step, withdraw
  zero-before-transfer and revert-restore.
- Live Studionet evidence (v2): contract `0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`;
  15 txs in `artifacts/evidence-v2.json` — deploy, 2 rounds created,
  2 proposals, scores 86/79, appeal rescores 62/70 (different
  counter-evidence pages, rescore-replaces biting downward), finalize
  both rounds, duplicate finalize rejected `FINISHED_WITH_ERROR`
  (exactly-once), milestone DELIVERED completion 10000 bp RELEASED,
  applicant+sponsor withdraws, `conserved=true` (0.15 deposited /
  0.0125 held / 0.1375 withdrawn GEN testnet). Original
  `finalize_v2-demo-1` hash lost (script killed after tx landed);
  finalized state/allocation readable on-chain, hash not invented.
  MetaMask signing from the web app (https://bearbaba.github.io/GRANTWEAVE/)
  is wired via genlayer-js; board reads are live without a wallet,
  signing not yet verified end-to-end in a real browser session.
  Self-assessed 9.0/10 after that v2 evidence (superseded by v3.1 addendum).

## V3.1 addendum

Settlement paths are exclusive: reclaim is NONE-only (anyone calls,
sponsor credited); inconclusive milestone evidence can never be
reclaimed and settles only by the pre-committed ratio at/after the
hard deadline; judge/appeal close at the hard deadline; pending
verdicts settle as judged. Live proof on `0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`: reclaim of an
EVIDENCE_MISMATCH tranche rejected, judge after hard deadline
rejected, settle split 0.015/0.015 GEN exactly, double settle
rejected, third-party NONE reclaim succeeded. Full tx list
`artifacts/evidence-v31.json`; tests 78/78.
Residual: sybil in open rounds bounded not eliminated; same-evidence
variance sample n=2 (85→85), 12 further attempts expired unscored
under congestion; injection scored sample n=1 (27) plus 3 unscored
attempts; excerpt bound 4000 chars; MetaMask signing not yet verified
end-to-end in a real browser session. Self-assessed 9.4/10, not 9.7.

## V3.2 changes (threshold-aware consensus + reconciliation)

- **P0 closed:** `_scores_agree` now receives the round
  `score_threshold`; validators on opposite sides of the funding
  threshold never agree (59/60 and 60/59 disagree; 60/61 and 58/59
  agree). Applies to initial scoring and appeal via `_run_scoring`.
  Tests **78/78**.
- **Withdraw reconciliation:** v3.1 contract balance now reads
  0.51 GEN == held; deposited 0.75 == held 0.51 + withdrawn 0.24.
  The earlier 0.75 reading was taken before the withdraws. Four
  withdraw txs FINISHED_WITH_RETURN, finalized. No loss.
- **Live v3.2** contract `0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`,
  deploy tx `0x71dd929e…`, 50 txs (47 FINISHED_WITH_RETURN, 3
  intentional blocked), evidence `artifacts/evidence-v32.json`.
  Main round `v32-demo` threshold 60, pool 0.3 GEN: alpha **66**
  funded 0.06, beta **57** / gamma **51** below threshold funded 0,
  remainder 0.24 to sponsor. Alpha milestone wrong hash
  EVIDENCE_MISMATCH; reclaim/judge after hard deadline rejected;
  settle_inconclusive split locked 0.03 exactly 0.015/0.015
  (credits alpha 0.03→0.045, sponsor 0.24→0.255); double settle
  rejected. Stats deposited 0.41 / held 0.11 / credits 0 /
  withdrawn 0.30, conserved=true, balance after withdraw 0.11 GEN
  == held.
- **Variance (7200s score windows):** same alpha evidence n=7 scores
  [70,84,84,86,81,85,80], mean 81.4, stdev 5.07, range 70–86.
  Injection rounds scored 51/55/36, all below threshold 60.
  v3.1 error classification: 22 errors = 3 intentional blocked +
  15 score-window-expired + 4 submit-after-deadline under congestion.
- Self-assessed **9.5/10** (residual sybil −0.3, variance stdev 5.1
  across threshold-relevant range −0.1, excerpt bound/MetaMask e2e
  unverified −0.1). Still below 9.7 gate; not submitted to Portal.
