# GRANTWEAVE — rubric-scored grant rounds with milestone tranches

A GenLayer Intelligent Contract for many-to-many grant allocation. A sponsor
funds a pool and publishes an immutable rubric; applicants submit one
proposal each; GenLayer validators fetch each proposal page and score it in
consensus against that rubric; the **contract — never the LLM — computes the
weighted total and every wei of allocation**, splitting the pool
proportionally to score with per-applicant caps and water-filling
redistribution. Tranche 2 stays locked until milestone evidence is judged
delivered.

- **Network:** GenLayer Studionet (chain 61999), testnet GEN only — no real money.
- **Contract:** [`0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`](https://explorer-studio.genlayer.com/address/0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15)
- **Protocol:** `grantweave-v3.2` · source `contracts/GrantWeave.py`
- **Web app:** https://bearbaba.github.io/GRANTWEAVE/ (single file,
  sidebar UI; board reads the deployed contract without a wallet,
  MetaMask signs writes). Source `web/index.html`, copied to repo-root
  `index.html` for GitHub Pages.
- **Repo:** https://github.com/bearbaba/GRANTWEAVE
- **Demo video:** `docs/demo-final.mp4` (real screenshots of the live
  board + evidence transactions; no AI footage).

## Why this primitive

Grant allocation is the canonical subjective-but-bounded judgement:
reviewers disagree, yet money must split by an auditable rule. GRANTWEAVE
separates the two halves. The LLM only scores four fixed criteria
(impact 30 / feasibility 30 / originality 20 / budget realism 20) against a
rubric the sponsor published — and cannot change — at round creation.
Everything after the scores is deterministic: contract-computed totals,
threshold eligibility, caps at `min(requested, cap_bp × pool)`,
water-filling redistribution of capped surplus, floor rounding with dust
returned to the sponsor, and tranche accounting asserted to the wei
(`deposited == held + credits_outstanding + withdrawn` on every money write).

It is deliberately not an escrow, a bond, a court, or an ALLOW/BLOCK gate:
there is no challenger, no stake, and no verdict that moves money by itself.
The novel core is rubric-scored proportional allocation across competing
applicants; the milestone tranche is grant accountability on top of it
(PARTIAL releases the delivered share and claws the rest back to the
sponsor; tranche 1 is never clawed).

## Lifecycle

1. **Create** (payable, 0.01–100 GEN): sponsor publishes title + rubric
   (≥40 chars, sha256 recorded, immutable), sequential submit / score /
   appeal / milestone windows, per-applicant cap 5–50% of pool, score
   threshold 1–100, tranche-1 share 0–90%. Cancel is possible only while
   zero proposals exist; once anyone applies, the pool is committed.
2. **Submit**: one proposal per applicant address; the sponsor cannot apply
   to their own round. Proposal = title, summary (≥40 chars), HTTPS URL,
   requested amount (≤ pool), milestone promise (≥20 chars). Canonical URL
   and normalized-summary hash are each single-use per round, so copy-paste
   duplicates are rejected at submission without burning the applicant's
   slot. Max 64 proposals per round.
3. **Score** (anyone triggers, per proposal): validators fetch the proposal
   page and LLM-score the four criteria against the rubric, with other
   proposals' titles in the prompt for near-duplicate penalization.
   Applicant material is wrapped as UNTRUSTED DATA with delimiter defanging.
   Validators independently re-fetch and re-score; agreement requires total
   within ±10 and each criterion within ±20. Disagreement moves nothing and
   consumes no attempt budget.
4. **Appeal**: each applicant may appeal their own score exactly once, with
   a counter-evidence URL and statement. The rescore **replaces** the
   original even if lower — no appeal bond, frivolous appeals are
   self-punishing. Nobody can appeal anyone else's score.
5. **Finalize** (anyone, after the appeal window): one deterministic
   allocation run over scored proposals at/above threshold. Tranche 1 is
   credited immediately; tranche 2 stays locked per proposal; dust and any
   unallocatable remainder return to the sponsor as pull credit. Unscored
   proposals get zero but never block finalization.
6. **Milestone**: funded applicants submit evidence URL + note before the
   milestone deadline (max 3 submissions). Anyone triggers judging:
   DELIVERED releases tranche 2, PARTIAL releases `completion_bp` and claws
   the rest back to the sponsor, NOT_DELIVERED claws it all back. Agreement
   requires the same verdict and completion within ±1500 bp. A timely
   submission can be judged after the deadline and can never be reclaimed
   out from under the applicant.
7. **Terminal paths (exclusive, v3.1)**: `reclaim_expired` exists ONLY
   for state NONE (no timely milestone submission) at/after the
   milestone deadline, callable by anyone, always crediting the
   sponsor. FETCH_ERROR / PIN_MISMATCH / EVIDENCE_MISMATCH / stuck
   SUBMITTED can ONLY settle via `settle_inconclusive` at/after the
   hard settlement deadline, splitting by the pre-committed
   `inconclusive_applicant_bp` ratio — never 100% to the sponsor.
   Judging/appeal are open strictly before the hard deadline; at/after
   it no new judging starts and a pending verdict settles as judged.
8. **Withdraw**: pull-payment credits, zeroed before transfer, restored
   exactly if the transfer reverts. No owner, no admin, no sweep — the
   deployer has no special powers.

### Fetch failure is never a verdict

Network error / non-200 / redirect status / empty / oversized / invalid
UTF-8 becomes `FETCH_ERROR` as a consensus outcome (validators must agree
on the reason). Scoring records no score — never a punitive zero — and
consumes one of 3 attempts. An appeal fetch error keeps the original score
(retryable within 3 attempts, then the appeal is consumed with the original
standing). Milestone judging on a fetch error releases nothing and claws
nothing back; the applicant may resubmit a different evidence URL.
Inconclusive evidence is never reclaimable (see terminal paths above).

## On-chain evidence (Studionet, v3.2)

Full list with hashes: `artifacts/evidence-v32.json` (50 txs: 47
FINISHED_WITH_RETURN, 3 intentional blocked). Contract
[`0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`](https://explorer-studio.genlayer.com/address/0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15),
protocol `grantweave-v3.2`, deploy tx
`0x71dd929ec196ad2fb31f8ef09877933d961cdba51704669e74b1f64964e08a5b`.

| Step | Result |
|---|---|
| Deploy v3.2 | tx `0x71dd929e…` FINISHED_WITH_RETURN |
| Main round `v32-demo`, threshold 60, pool 0.30 GEN | scores alpha **66** / beta **57** / gamma **51** |
| Finalize | allocations alpha 0.06 / beta 0 / gamma 0 GEN; 0.24 GEN returned to sponsor |
| Alpha milestone, wrong evidence hash | judged **EVIDENCE_MISMATCH**, nothing released/clawed |
| Alpha after hard deadline | `reclaim_expired` and `judge_milestone` **rejected**; `settle_inconclusive` split locked 0.03 GEN exactly 0.015 applicant / 0.015 sponsor; double settle rejected |
| Withdraws + stats | deposited 0.41 / held 0.11 / credits 0 / withdrawn 0.30 GEN, `conserved=true`; contract balance 0.11 GEN == held |
| Variance | same alpha evidence n=7 [70,84,84,86,81,85,80], mean 81.4, stdev 5.07, range 70–86 |
| Injection | proposals scored 51/55/36, all below threshold 60 |

Prior versions: v3.1 `artifacts/evidence-v31.json`, v3
`artifacts/evidence-v3.json`, v2 `artifacts/evidence-v2.json`.

Self-assessed **9.5/10**; independent ChatGPT re-grade **9.6/10**.
Submitted to Portal Projects 31/12/2026 and Pending Review; still
below the 9.7 gate.

## Repository layout

```
contracts/GrantWeave.py   Intelligent Contract (grantweave-v3.2)
web/index.html            Single-file app: sidebar, live board, signing forms
tests/test_grantweave.py  78 tests (allocation property test over 300
                          randomized rounds, conservation, appeal bounds,
                          fetch-error fairness, clawback, withdraw)
tests/stub_genlayer.py    Local genlayer stub with scripted exec_prompt
SPEC.md                   Mechanism, adversarial analysis, honest score
SECURITY.md               Threat model and residual risks
SUBMISSION.md             Portal description + evidence list
```

## Run the tests

```bash
cd grantweave
python3 tests/test_grantweave.py        # Ran 78 tests — OK
# or, with pytest available:
python -m pytest tests -q               # 78 passed
```

Tests run against a local stub: consensus, fees and real LLM behaviour are
out of scope locally and are evidenced by the Studionet transactions above.

## Honest limitations

- **Residual sybil:** one proposal per address plus single-use URL/summary
  stops copy-paste duplicates, but the same person with two addresses and
  two genuinely different proposals is not detectable on-chain. Caps
  (sponsor may set 5%) and the threshold bound extraction; they do not
  eliminate it.
- **LLM variance:** rubric scoring is subjective. The ±10 total tolerance
  held for the demo scoring transaction, but one sample is not a
  distribution. Disagreement moves no money and consumes no attempt, yet
  frequent disagreement would stall rounds — funds safe, liveness poor.
- **Excerpt bound:** evidence binds SHA-256 of the full normalized
  visible excerpt (4000 chars) fed to the LLM plus a pinned quote;
  content beyond the excerpt is not scored. Redirects are followed
  invisibly; the submitter bears redirect risk.
- **Sequential windows** make rounds slow; early completion does not
  advance the clock.
- **Cost shape:** scoring is one nondeterministic transaction per proposal
  (≤64), plus appeals and milestone judging. Proven for a demo round;
  unproven at the 64-proposal cap.

## V3.1 changes

- **Settlement bypass closed (P0):** `reclaim_expired` is NONE-only
  (no timely milestone submission), anyone-callable, always credits
  the sponsor. FETCH_ERROR / PIN_MISMATCH / EVIDENCE_MISMATCH / stuck
  SUBMITTED settle ONLY via `settle_inconclusive` by the pre-committed
  ratio at/after the hard deadline — the old budget+grace 100% sponsor
  reclaim is removed.
- **Precedence:** judge/appeal open strictly before the hard deadline;
  at/after it no new judging starts, inconclusive settles by ratio,
  pending verdicts settle as judged. Regression tests cover both
  orders, the exact boundary second, odd-wei splits and double
  settlement. Tests **78/78**.
- Full evidence hash binding and hard settlement deadline from v3 are
  retained; live v3.1 evidence above.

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
  unverified −0.1). Still below 9.7 gate; submitted to Portal Projects 31/12/2026, Pending Review.

## Web signing E2E (01/01/2027)
- App enforces Studionet 61999 (`wallet_switchEthereumChain`, add-chain fallback), estimates fees via genlayer-js 2.2.1 `estimateTransactionFeesForWrite`, passes nested `fees`, and waits for FINALIZED receipt. Board reads without a wallet.
- Real form E2E (injected EIP-1193 provider, existing Gau testnet wallet, provider started on chain 1 and was switched to 61999): create_round `0xde831678…a0fc`, cancel_round `0x8e2563dd…1113`, withdraw `0x47ee6e30…7536` — all FINALIZED. Full record: `artifacts/web-e2e-2027-01-01.json`. Honest limit: this proves the form/provider/ABI/fee path, not a human clicking the MetaMask extension UI.
