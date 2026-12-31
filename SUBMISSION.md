# GRANTWEAVE — submission package

Status: v2 (`grantweave-v2`) live on GenLayer Studionet (chain 61999,
testnet GEN only, no real money), full demo lifecycle recorded below.
Not yet submitted to the Portal — parent submits if the independent
re-grade clears the gate. Self-assessed **9.0/10** after live evidence
(deductions below); this package does **not** claim 9.7.

## Portal description (<950 characters)

> GRANTWEAVE is rubric-scored grant allocation as a GenLayer Intelligent Contract. A sponsor funds a pool and publishes an immutable rubric; applicants submit one proposal each, pinning a verbatim quote from their page. Validators fetch each page, check the pin deterministically, then score impact, feasibility, originality and budget realism (30/30/20/20) in consensus — the contract, never the LLM, computes totals and splits the pool proportionally to score with per-applicant caps and water-filling. One own-score appeal (rescore replaces, even if lower), tranche 2 held for milestone judging, fetch failure is never a verdict, pull payments, wei-exact conservation, no admin. Live Studionet v2: scores 86→62 and 79→70 after appeals on different counter-evidence, milestone DELIVERED at 100%, duplicate finalize rejected. Honest limits: residual sybil bounded by caps, LLM variance, a pin binds one sentence, not the whole page.

Character count: 931 (counted programmatically; recount if edited).

## Links

- Repo: https://github.com/bearbaba/GRANTWEAVE
- Web app: https://bearbaba.github.io/GRANTWEAVE/ (board reads the live
  contract without a wallet; MetaMask signs writes)
- Contract: `0xFEDf0bCa1a0F959ECd497CD7391B75Aa073241d6`
  — https://explorer-studio.genlayer.com/address/0xFEDf0bCa1a0F959ECd497CD7391B75Aa073241d6
- Demo video: `docs/demo-final.mp4` in the repo (real screenshots of the
  live web board + evidence transactions, text overlay, no AI footage)
- Screenshot: `docs/web-screenshot.png`
- Raw evidence: `artifacts/evidence-v2.json`

## On-chain evidence (v2, Studionet)

15 transactions recorded: 14 `FINISHED_WITH_RETURN` + 1 duplicate
finalize rejected with `FINISHED_WITH_ERROR`, which is the exactly-once
proof (a second allocation run cannot execute).

- `deploy_v2` — `0xe66af21493aa16f7b6105650f5053035ece288794170af32bde50bbeffa6e5cf` — FINISHED_WITH_RETURN
- `create_v2-demo-1` — `0x24572903f8f587d1600f4d64328cc2bef159fa293ef76b4b85c2b87726e82ef9` — FINISHED_WITH_RETURN
- `submit_v2-demo-1` — `0xc0458f91a79d675c80d43926c3327e05df6cea738e3718ae9f0d5fc3fb9d5deb` — FINISHED_WITH_RETURN
- `create_v2-demo-2` — `0x04df73fa7929a0f536856d6eafedea474ff3f954c6dd6255edbbdd8a9544c958` — FINISHED_WITH_RETURN
- `submit_v2-demo-2` — `0x9830e62016b9d88eecc5a61fb1d5974fb93c483e9dce73bfb63d857b286c6952` — FINISHED_WITH_RETURN
- `score_v2-demo-1` — `0x1abc2e03e1c2affb9727e0166ab0534c7bcb26f80b7e90625e5c26db33d06553` — FINISHED_WITH_RETURN
- `score_v2-demo-2` — `0x998f49c3c4ae5385ec038b16429fc3956d3ff20818f70deaf118de4a3c3a4bec` — FINISHED_WITH_RETURN
- `appeal_v2-demo-1` — `0x07653c515cc2427331d8fa94ce69ae1ead745fcb16b784ca0f2a71b1cb6d8016` — FINISHED_WITH_RETURN
- `appeal_v2-demo-2` — `0xfd06981d19e540918df174aabfdf58500f4af151396ece2bb8937a98961d7d33` — FINISHED_WITH_RETURN
- `finalize_v2-demo-1_duplicate_rejected` — `0xc446784b993bb803fa9f97266413fa666a131296d5ce3dd7ed7a955965dbbdf5` — FINISHED_WITH_ERROR
- `finalize_v2-demo-2` — `0x92109ccf4b758eff9415557e667c8837eaa4a2646d37496d7e3262fb0f52f5ba` — FINISHED_WITH_RETURN
- `submit_milestone` — `0xb75131e60b8dc97a556d8243de335ce52b164493dde477215ad51e09f8b52d2c` — FINISHED_WITH_RETURN
- `judge_milestone` — `0x907542685d90547cfb10c99a62ad3bebef2bcba127dd485ce4568ef286519fc0` — FINISHED_WITH_RETURN
- `withdraw_applicant` — `0x3dd8228e7a9b3f06c6156c6d0f86921614312f770b138f5cda2ebc8a22dfaee7` — FINISHED_WITH_RETURN
- `withdraw_sponsor` — `0xb9f1b82076f51f447a51fcee45e7409600b4c7929e93e2bec5d9100ec58fe532` — FINISHED_WITH_RETURN

Honest gap: the original `finalize_v2-demo-1` transaction hash was lost
because the evidence script was killed after the transaction landed.
The round's finalized state and allocation are readable on-chain
(allocation 0.05 GEN, tranche 1 0.025 credited, tranche 2 0.025 locked
at finalize), and the duplicate finalize above was rejected — but the
original finalize hash itself is not in this package and is not invented.

Results, read back from the contract:

- `v2-demo-1` (PAGEBOND proposal): scored **86**, appeal rescore **62**.
- `v2-demo-2` (SpendProof proposal): scored **79**, appeal rescore **70**.
  Appeals scored different counter-evidence pages than the original
  proposals, so the drops are not pure LLM variance; they also show the
  rescore-replaces rule biting downward exactly as designed.
- All 4 scoring transactions (2 scores + 2 appeal rescores) reached
  validator agreement inside the ±10 total tolerance; 0 undetermined.
  That is a small sample, not a distribution.
- Milestone on `v2-demo-1`: verdict **DELIVERED**, completion 10000 bp
  (100%), state **RELEASED** — tranche 2 paid out.
- Stats after withdraws: deposited 0.15 / held 0.0125 / withdrawn
  0.1375 GEN testnet, credits outstanding 0, `conserved=true`
  (deposited == held + credits + withdrawn, asserted on every write).
- Tests: 70/70 green locally (`python3 tests/test_grantweave.py`),
  including a 300-round randomized allocation/conservation property test.

## Honest score: 9.0 / 10 (self-assessed after live v2 evidence)

- **−0.4 Residual sybil:** one proposal per address, single-use
  URL/summary and near-duplicate rejection stop copy-paste, but the same
  person with two addresses and two genuinely different proposals is not
  detectable on-chain in an open round. Caps (sponsor may set 5%) and
  the threshold bound extraction; an allowlist only moves trust to the
  sponsor's eligibility process. No identity layer.
- **−0.3 LLM variance:** rubric scoring is subjective; appeal rescores
  moved totals by −24 and −9 (on different counter-evidence, so not pure
  variance). 4/4 scoring txs agreed within ±10 with 0 undetermined, but
  that sample is tiny; correlated model bias across validators is real,
  and frequent disagreement would stall rounds (funds safe, liveness poor).
- **−0.2 Pin binds one sentence:** a swapped page keeping the pinned
  quote (or a generic quote many pages contain) still passes; the quote
  must sit inside the visible excerpt. Distinctive quotes are the
  applicant's responsibility.
- **−0.1 Sequential windows:** submit → score → appeal → finalize →
  milestone (plus milestone-appeal pending settlement) makes rounds
  slow; early completion does not advance the clock. Scoring is one
  nondeterministic tx per proposal (≤64), unproven at the cap.

Not claimed: real-money readiness, behaviour at the 64-proposal cap,
MetaMask signing verified end-to-end in a real browser session (board
reads are live; signing is wired via genlayer-js), or 9.7.

## Suggested Portal fields (verify live first)

- Title: GRANTWEAVE — rubric-scored grant rounds with milestone tranches
- Description: block above (931 chars, <950).
- Contract: `0xFEDf0bCa1a0F959ECd497CD7391B75Aa073241d6` (explorer link above).
- Repository: https://github.com/bearbaba/GRANTWEAVE
- Live demo: https://bearbaba.github.io/GRANTWEAVE/
- Demo video: `docs/demo-final.mp4` in the repo.
