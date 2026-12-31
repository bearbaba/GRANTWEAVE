# GRANTWEAVE — submission package

Status: v3 (`grantweave-v3.1`) live on GenLayer Studionet (chain 61999,
testnet GEN only), contract `0xBF20497922b90dF5a12817D21DF8b45fB44a58F4`.
Not yet submitted to Portal — awaiting independent re-grade vs 9.7 gate.
Self-assessed **9.3/10** (deductions below); does not claim 9.7.

## Portal description (<950 characters)

> GRANTWEAVE is rubric-scored grant allocation as a GenLayer Intelligent Contract. A sponsor funds a pool and publishes an immutable rubric; applicants pin a verbatim quote and commit SHA-256 of the full normalized evidence excerpt. Validators fetch each page, verify pin and hash deterministically before scoring impact, feasibility, originality and budget (30/30/20/20) in consensus — the contract, never the LLM, computes totals and splits the pool proportionally with caps and water-filling. One own-score appeal, milestone tranche with PARTIAL/appeal/settle, hard settlement deadline with pre-published inconclusive split, fetch failure is never a verdict, pull payments, wei-exact conservation, no admin. Live Studionet v3: 3 applicants scored 85/58/27 (injection page scored 27), allocations residual 0, milestone PARTIAL to DELIVERED on appeal. Limits: residual sybil bounded by caps/allowlist, LLM variance sample small.

Character count: 927.

## Links
- Repo: https://github.com/bearbaba/GRANTWEAVE
- Web: https://bearbaba.github.io/GRANTWEAVE/
- Contract: https://explorer-studio.genlayer.com/address/0xBF20497922b90dF5a12817D21DF8b45fB44a58F4
- Video: `docs/demo-final.mp4` (84s, evidence slides, no AI footage)
- Evidence: `artifacts/evidence-v3.json`; tests 72/72

## Live evidence v3
Round v3-demo pool 0.3 GEN, scores 85/58/27, same-evidence appeal 85→85,
allocations 0.06/0.15/0.09 residual 0, milestone PARTIAL 5000bp →
appeal → DELIVERED 10000bp, timeout reclaims beta+gamma,
deposited 0.3 / held 0 / withdrawn 0.3, conserved=true.
Honest gap: score_prop-alpha tx hash lost to RPC 504; score readable on-chain.

- `deploy_v3` — `0xa017625ac1957cfb3e55d2d46029d52cc89651a38f09a36b41b75b29b4dd9045` — FINISHED_WITH_RETURN
- `create_v3-demo` — `0x22eaed6a7247b730faf030041d8c04c66fa74bdbefb72d6a5c031fac62d94212` — FINISHED_WITH_RETURN
- `submit_prop-alpha` — `0x38ec5aea7e02f43abaebc3d73c39d69bc65f9629bbdaf370f99c2f0b2aba397e` — FINISHED_WITH_RETURN
- `submit_prop-beta` — `0x8c44ea2c4e1732ede5d0a358e5102f79601de9a4a4551d47e29e9808e7ea22ae` — FINISHED_WITH_RETURN
- `submit_prop-gamma` — `0xcd14d38f5d3da8c8c0dc634e3a299222399b0edf46a379086e30ec0fae52d78e` — FINISHED_WITH_RETURN
- `score_prop-alpha` — `None` — SCORED_85_HASH_LOST_RPC_504
- `score_prop-beta` — `0x423ac283c7089e1a73616591f7c2428eb7ffa8777b2938ec1c84680753173e05` — FINISHED_WITH_RETURN
- `score_prop-gamma` — `0x8dace675354a9b0a365ed4fc9771581949b27e3b4e8030a983bde286fb3a3417` — FINISHED_WITH_RETURN
- `appeal_prop-alpha_same_evidence` — `0x147886f1cd33ff2e47b7da5d142fdae4e736fee191b2d673437718e2433a217a` — FINISHED_WITH_RETURN
- `finalize_v3-demo` — `0x21120bf67a24d30f9ab1a4a553152ac928fb9cde04b39bde71ae33e8f91fb616` — FINISHED_WITH_RETURN
- `submit_milestone_alpha` — `0xd8df55d15e85ab550c4a5519587d78fb2acf9be34e1de8ab246213ea19beadb7` — FINISHED_WITH_RETURN
- `judge_milestone_alpha` — `0x439af08b4618e4a5777b701d42bb13e562fa1e4df34568f8229558cadd95bdc6` — FINISHED_WITH_RETURN
- `appeal_milestone_alpha` — `0x6e685117029ecf36f6982c4617266e2a4fd6fa7eaa0c7d8f006374062924719b` — FINISHED_WITH_RETURN
- `reclaim_beta_timeout` — `0x30ebe4e1ca00239fff82d92c0e932642502269ce0e925636d1fb8d2d995e7836` — FINISHED_WITH_RETURN
- `withdraw_alpha` — `0x94de47415acf7947ec94cb0aa12207f545bff10a5675fd530c9a2ea580102910` — FINISHED_WITH_RETURN
- `withdraw_beta` — `0x6dcb391fc0aa46ab695b51ee9727dfeb1bbfa5efeba2e998c427fbcbb82be046` — FINISHED_WITH_RETURN
- `withdraw_gamma` — `0x7d06a1ec8a833ded8d282091df23e924bfce6a742b9b4de8f18ffab853f83c87` — FINISHED_WITH_RETURN
- `withdraw_sponsor` — `0xd79bbe4b040f73b8a800393e0274312c037d4ab80687cd31f35e001ebf07589e` — FINISHED_WITH_RETURN
- `reclaim_gamma_timeout` — `0x4663eb8a472bae3374c22709b9cfe206fbda22164b9a3979ac76c99c21f091ec` — FINISHED_WITH_RETURN
- `withdraw_sponsor2` — `0xa15055f2e30e60e2783957c298350f327e87be4962c1ab94d068bd1de1943837` — FINISHED_WITH_RETURN

## Deductions
-0.3 residual sybil open round; -0.2 LLM variance sample small;
-0.1 excerpt bound 4000 chars; -0.1 MetaMask signing not verified e2e browser.
