# GRANTWEAVE — submission package

Status: v3.2 (`grantweave-v3.2`) live on GenLayer Studionet (chain 61999,
testnet GEN only), contract `0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15`.
Not yet submitted to Portal — awaiting independent re-grade vs 9.7 gate.
Self-assessed **9.5/10** (deductions below); does not claim 9.7.

## Portal description (<950 characters)

> GRANTWEAVE is rubric-scored grant allocation as a GenLayer Intelligent Contract. A sponsor funds a pool and publishes an immutable rubric; applicants pin a verbatim quote and commit SHA-256 of the full normalized evidence excerpt. Validators verify pin and hash before scoring impact, feasibility, originality and budget (30/30/20/20) in threshold-aware consensus — split across the funding threshold never agrees. The contract, never the LLM, computes totals and splits the pool proportionally with caps and water-filling. One own-score appeal, milestone tranche PARTIAL/appeal/settle, exclusive terminal paths: reclaim only with no milestone evidence, inconclusive settles only by pre-committed ratio after a hard deadline, fetch failure is never a verdict, pull payments, wei-exact conservation. Live v3.2 threshold 60: scores 66/57/51, only alpha funded; variance n=7 mean 81.4, injection 51/55/36. Limit: sybil bounded by caps/allowlist.

Character count: 942.

## Links
- Repo: https://github.com/bearbaba/GRANTWEAVE
- Web: https://bearbaba.github.io/GRANTWEAVE/
- Contract: https://explorer-studio.genlayer.com/address/0xC3cCF549C604deBff793e4c2d24E86A9b8aC0B15
- Video: `docs/demo-final.mp4` (real board screenshots + evidence, no AI footage)
- Evidence: `artifacts/evidence-v32.json` (50 txs, receipts reconciled); tests 78/78

## Live evidence v3.1
Round v32-demo pool 0.3 GEN, scores 64/51/51, allocations
0.06/0.12/0.12 residual 0. Alpha milestone wrong hash judged
EVIDENCE_MISMATCH; beta NONE reclaim by third party to sponsor;
alpha reclaim and judge after hard deadline rejected;
settle_inconclusive split locked 0.03 GEN exactly 0.015/0.015
(credits alpha 0.03→0.045, sponsor 0.06→0.075); double settle
rejected. Stats deposited 0.75 / held 0.51 / credits 0 / withdrawn
0.24, conserved=true, contract balance read 0.75 GEN.
Variance: 12 same-evidence attempts + 3 injection attempts expired
unscored under Studionet congestion (score txs rejected after window);
same-evidence sample remains v3 85→85 (n=2), injection scored sample
v3 gamma 27 (n=1). Alpha v3 score hash recovered:
`0x232f31add4daf9605debd782238b95732592711862a6fcea0436fd955b9ef679`.

- `deploy_v31` — `0x517c37f86b9ecda52d4d7b8b54c3142289e447c47bf72e0cec3844bdd7b47d2c` — FINISHED_WITH_RETURN
- `create_v32-demo` — `0xe98e83c414e34d6d670f6d19e436f03e9230305149d9278c29770ebdbfe2ddcf` — FINISHED_WITH_RETURN
- `score_prop-alpha_v312` — `0xf5fa73a53d0eda27ef32d7b2435bc3f865c91e26e5813040a7d750f67702d1f0` — FINISHED_WITH_RETURN
- `score_prop-beta_v312` — `0x881f7c67f36fc17194fa30815133e8de0f187ca2fd2e078bf78d8a8049e3386a` — FINISHED_WITH_RETURN
- `score_prop-gamma_v312` — `0xa322a873852aa7a839dd99ba2b36d37cb0b3adb048e0507067fd6628d27ca2f4` — FINISHED_WITH_RETURN
- `finalize_v32-demo` — `0x35ec2540569e28bb22b3f5b232041812c82c37fdac90b942abd72be8adf16326` — FINISHED_WITH_RETURN
- `submit_milestone_alpha_v312` — `0x18e2ccf742620983877a9c5914c12424704cc9dc03c30c2367963ca7f3928768` — FINISHED_WITH_RETURN
- `judge_milestone_alpha_v312` — `0x924e82bcd15d4d1d744f64cdabc950378e2f9a0677fac5ff4258ea731650e7db` — FINISHED_WITH_RETURN
- `reclaim_beta_by_third_party` — `0xee9a138628d9c7438e34fee66165c5bc6c01af8d02346b86dfbd3881c3f2babc` — FINISHED_WITH_RETURN
- `reclaim_alpha_inconclusive_blocked` — `0x0e49bd2c1c16640ebb9ce655354c7e5ffe86aeecbdd9d00bc4f7dbb093edb023` — FINISHED_WITH_ERROR
- `judge_alpha_after_hard_blocked` — `0xf6259e339bd0007204baa1975ea076fd2a48b65a9f976502ed7fb189e8b95bce` — FINISHED_WITH_ERROR
- `settle_inconclusive_alpha` — `0x4edc10247598346860691fb17ee73f2f3306d8203af0060a891d00676335e824` — FINISHED_WITH_RETURN
- `settle_inconclusive_alpha_double_blocked` — `0x2ff1ecebf13d79da551fb73aa1e7d7a9287a8e80d3007201800c5ae2940fdbd0` — FINISHED_WITH_ERROR
- `withdraw_prop-alpha_v312` — `0x7dfaa952a8fdd5c25aab150a5c15fe9d5618824462027e4c18b73d6d43682b00` — FINISHED_WITH_RETURN
- `withdraw_sponsor_v312` — `0xe2c9707226e7bbca708e64da018e66bb850c957628661923a611b8d17eb63dc9` — FINISHED_WITH_RETURN
- `rescore_prop-alpha_v312` — `0xa745c5374340a805e92ce78e263e1b649ce38e31be39714c5fe93f0a29a9b86d` — FINISHED_WITH_RETURN

## Deductions
-0.3 residual sybil open round; -0.2 LLM variance sample small;
-0.1 excerpt bound 4000 chars / MetaMask signing not verified e2e.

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
