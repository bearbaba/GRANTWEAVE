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
- **Contract:** [`0xBF20497922b90dF5a12817D21DF8b45fB44a58F4`](https://explorer-studio.genlayer.com/address/0xBF20497922b90dF5a12817D21DF8b45fB44a58F4)
- **Protocol:** `grantweave-v3.1` · source `contracts/GrantWeave.py`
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

## On-chain evidence (Studionet, v2)

Full list with hashes: `artifacts/evidence-v2.json` (15 txs: 14
`FINISHED_WITH_RETURN` + 1 duplicate finalize rejected
`FINISHED_WITH_ERROR` — the exactly-once proof).

| Step | Result |
|---|---|
| Deploy v2 | Contract `0xBF20497922b90dF5a12817D21DF8b45fB44a58F4` live |
| Score `v2-demo-1` / `v2-demo-2` | **86** and **79** by validator consensus |
| Appeal rescores (different counter-evidence pages) | **62** and **70** — rescore replaces even when lower; drops are not pure variance |
| Scoring agreement | 4/4 scoring txs agreed within ±10 total tolerance, 0 undetermined (small sample, not a distribution) |
| Finalize both rounds | Allocations 0.05 + 0.025 GEN testnet, tranche 1 credited, tranche 2 locked; duplicate finalize of `v2-demo-1` rejected |
| Milestone (`v2-demo-1`) | **DELIVERED**, completion 10000 bp, state **RELEASED** |
| Withdraws + stats | deposited 0.15 / held 0.0125 / withdrawn 0.1375 GEN testnet, `conserved=true` |

Honest gap: the original `finalize_v2-demo-1` tx hash was lost when the
evidence script was killed after the tx landed. The round's finalized
state/allocation are readable on-chain and the duplicate finalize was
rejected, but that one hash is not recorded here and is not invented.

Self-assessed **9.0/10** after this evidence (sybil −0.4, LLM variance
−0.3, pin-binds-one-sentence −0.2, sequential windows −0.1; see
SUBMISSION.md / SPEC.md). Not 9.7.

## Repository layout

```
contracts/GrantWeave.py   Intelligent Contract (grantweave-v3.1)
web/index.html            Single-file app: sidebar, live board, signing forms
tests/test_grantweave.py  77 tests (allocation property test over 300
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
python3 tests/test_grantweave.py        # Ran 77 tests — OK
# or, with pytest available:
python -m pytest tests -q               # 77 passed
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
- **Content not pinned:** scoring and appeal fetch whatever the proposal
  URL serves at that moment, after any redirects. A page can improve — or
  be swapped — between submission and scoring. The on-chain summary and
  milestone promise are the fixed reference, and contradictions count
  against feasibility.
- **Sequential windows** make rounds slow; early completion does not
  advance the clock.
- **Cost shape:** scoring is one nondeterministic transaction per proposal
  (≤64), plus appeals and milestone judging. Proven for a demo round;
  unproven at the 64-proposal cap.

## V3 changes + live evidence (Studionet)

V3 (`grantweave-v3.1`, contract `0xBF20497922b90dF5a12817D21DF8b45fB44a58F4`)
closes the three P0s from independent review:
- **Full evidence hash binding:** applicants commit SHA-256 of the entire
  normalized visible excerpt fed to the LLM (proposal, score appeal,
  milestone, milestone appeal); validators re-fetch and compare before
  any LLM call. Swapping 90% of the page while keeping the pinned quote
  is `EVIDENCE_MISMATCH` (unit-tested, LLM never called).
- **Hard settlement deadline:** committed at round creation with a
  pre-published inconclusive split (`inconclusive_applicant_bp`);
  `settle_inconclusive` lets anyone terminally settle a milestone stuck
  in persistent UNDETERMINED/inconclusive after the deadline. Sponsor
  cannot change the policy after dispute; exactly-once.
- **Competitive allocation live:** round `v3-demo`, pool 0.3 GEN
  testnet, 3 applicants scored 85 / 58 / 27 (gamma page contained a
  prompt-injection instruction; scored 27, not 100). Appeal rescore of
  alpha on identical evidence: 85 → 85 (variance 0 in this sample).
  Allocations 0.06 (requested cap) / 0.15 (50% pool cap) / 0.09 GEN,
  residual 0. Milestone alpha PARTIAL 5000bp → appeal with full
  evidence → DELIVERED 10000bp settled. Beta/gamma timeout reclaim.
  Full tx list: `artifacts/evidence-v3.json`. Tests 72/72.
  Honest gap: `score_prop-alpha` tx hash was lost to an RPC 504 while
  waiting for its receipt; score 85 is readable on-chain, hash not invented.
