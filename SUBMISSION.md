# GRANTWEAVE — submission package

Status: v3.1 (`grantweave-v3.1`) live on GenLayer Studionet (chain 61999,
testnet GEN only), contract `0xb8b805F107bb838278AA0745a02bbF9EBeb29B4a`.
Not yet submitted to Portal — awaiting independent re-grade vs 9.7 gate.
Self-assessed **9.4/10** (deductions below); does not claim 9.7.

## Portal description (<950 characters)

> GRANTWEAVE is rubric-scored grant allocation as a GenLayer Intelligent Contract. A sponsor funds a pool, publishes an immutable rubric; applicants pin a verbatim quote and commit SHA-256 of the full normalized evidence excerpt. Validators verify pin and hash before scoring impact, feasibility, originality and budget (30/30/20/20) in consensus — the contract, never the LLM, computes totals and splits the pool proportionally with caps and water-filling. One own-score appeal, milestone tranche PARTIAL/appeal/settle, exclusive terminal paths: reclaim only if no milestone evidence, inconclusive evidence settles only by pre-committed ratio after a hard deadline, fetch failure is never a verdict, pull payments, wei-exact conservation, no admin. Live v3.1: scores 64/51/51, residual 0, EVIDENCE_MISMATCH settle split exactly, reclaim/judge after hard deadline rejected. Limits: residual sybil bounded by caps/allowlist, variance sample small.

Character count: 944.

## Links
- Repo: https://github.com/bearbaba/GRANTWEAVE
- Web: https://bearbaba.github.io/GRANTWEAVE/
- Contract: https://explorer-studio.genlayer.com/address/0xb8b805F107bb838278AA0745a02bbF9EBeb29B4a
- Video: `docs/demo-final.mp4` (real board screenshots + evidence, no AI footage)
- Evidence: `artifacts/evidence-v31.json` (70 txs, receipts reconciled); tests 77/77

## Live evidence v3.1
Round v31-demo2 pool 0.3 GEN, scores 64/51/51, allocations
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
- `create_v31-demo2` — `0xe98e83c414e34d6d670f6d19e436f03e9230305149d9278c29770ebdbfe2ddcf` — FINISHED_WITH_RETURN
- `score_prop-alpha_v312` — `0xf5fa73a53d0eda27ef32d7b2435bc3f865c91e26e5813040a7d750f67702d1f0` — FINISHED_WITH_RETURN
- `score_prop-beta_v312` — `0x881f7c67f36fc17194fa30815133e8de0f187ca2fd2e078bf78d8a8049e3386a` — FINISHED_WITH_RETURN
- `score_prop-gamma_v312` — `0xa322a873852aa7a839dd99ba2b36d37cb0b3adb048e0507067fd6628d27ca2f4` — FINISHED_WITH_RETURN
- `finalize_v31-demo2` — `0x35ec2540569e28bb22b3f5b232041812c82c37fdac90b942abd72be8adf16326` — FINISHED_WITH_RETURN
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
