# CALIPER v8: Proof of Books for the Agent Economy

**Event:** ETHGlobal *Agentic Markets*, Hedera partner prizes.
- **Target:** win **Most Profitable Agent**.
- **Insurance:** qualify for Smartest DeFi Agent, which may share the same partner slot.

**Prepared:** 2026-12-03. v8 replaces v7.1 after a second round of three independent judge reviews. Earlier versions are in `archive/`.

**Evidence labels:**
- **VERIFIED:** I opened the primary source, or probed it live, on 2026-12-03.
- **PARTIAL:** secondary copy, or only partly confirmed.
- **UNVERIFIED:** not yet confirmed.
- **INFERRED:** my reasoning, not a sourced fact.

**Status: nothing is built.**

---

## 0. Executive answer

**Pitch.** *"Every agent in this track claims it's profitable. CALIPER is the agent that proves it, for a fee, and it audits itself first."*

**What CALIPER does:**
- **It sells audits.** An agent pays CALIPER over x402 to audit its Hedera account. CALIPER rebuilds the agent's revenue and costs from the mirror node and flags related-account, circular, burst and self-payment patterns. It then posts an **attested P&L to HCS** and issues a **Proof-of-Books badge** for the agent's README.
- **It indexes the whole x402 economy on Hedera.** It does this by scanning facilitator fee-payer accounts, and publishes only aggregate figures.
- **It pays its own way.** It earns from those audits, pays for its own inputs, and **audits itself in public with the same engine**.

**Why this can beat a field where everyone is smart:**
1. **The other teams in this track become our customers.** Every Most Profitable team has to prove to the same judges that its revenue isn't from related accounts. Each team also has to buy at least one input of its own. An audit solves both, so buying one is a rational, relevant purchase for them. Demand starts on **Friday**, from 20–40 seller teams. We don't have to wait for swap bots to appear on Saturday.
2. **It answers the judges' own stated question.** At the workshop, judges said they check "whether the money comes from the same or related accounts, the timing of transactions" (PARTIAL).
3. **It is memorable for three reasons.** Badges show up inside other teams' submissions while judges are reviewing them. There is a live map of the event's agent economy. And CALIPER passes its own audit on camera.
4. **The rivals have weaknesses.** Inference resellers, data APIs and trading bots will either have few outside payers or look unaudited. CALIPER does both things: it earns from many teams, and every number it shows can be checked.

**The market already exists (VERIFIED live, 2026-12-03, mirror node):**

| Facilitator (fee payer) | Settled x402 transfers sampled | Window | Distinct payees / payers | Note |
|---|---|---|---|---|
| Blocky402 testnet (0.0.7162784) | 600 | Dec 2 14:33 → Dec 3 17:17 UTC | 26 / 24 | **Before hacking started.** One payee received 483 of the 600, a pattern consistent with scripted self-testing. |
| x402.org testnet (0.0.9185802) | 600 | Nov 7 → Dec 3 UTC | 62 / 66 | — |
| Blocky402 mainnet (0.0.10571514) | 74 | Jun 11 → Nov 27 UTC | 10 / 20 | **Real mainnet x402 revenue is rare.** A team with real mainnet payers stands out. |

Each settlement is a `CRYPTOTRANSFER` whose transaction ID starts with the facilitator account. It includes payer → payee HBAR or USDC legs plus a fee leg to 0.0.802. That is enough to index the economy.

**Honest odds.** These are judges' estimates, not guarantees.

| Version | Top-3 | 1st |
|---|---|---|
| v7.1 as written | about 20–25% | about 5–7% |
| **v8 (this spec)** | about **40%** | about **15–20%** |

The v8 odds are **conditional on at least 5 outside teams paying, with at least 3 arm's-length mainnet payers**. That is the deciding variable, and §10 is built around it.

**Blockers you must clear (none of these are code):**

| # | Blocker | Action |
|---|---|---|
| B1 | **Pre-event designs.** The From Scratch rule forbids pre-existing project-specific designs (PARTIAL), and these planning docs predate the start of hacking. | Get an organizer's ruling in writing. Disclose all docs, unchanged, in `/docs/planning/`. |
| B2 | **Human contribution.** Fully AI-built projects may lose eligibility (PARTIAL). | You write the flag rules and their thresholds, the honeypot design, the pricing policy and the outreach. Keep commits small and human-authored. Record the video in your own voice. Keep `AI_USAGE.md` accurate. |
| B3 | **Track slot.** Several tracks from one partner count as one prize slot (PARTIAL). | Confirm in the dashboard. Enter **Most Profitable** as the primary track. |
| **B4 (new)** | **Auditing other teams at the same event** | Before launching the public lookup for third-party accounts, **message ETHGlobal and Hedera DevRel**. Describe the tool, and get a written OK, bundled with the B1 request. If they object, the lookup works only on accounts that opt in (§11). |

### 0.1 Second-round judge verdicts (independent; none saw the others)

| Judge | v7.1 verdict | Their recommended winning direction |
|---|---|---|
| **J1** Hedera, Most Profitable | "A well-built tool that earns too little." Top-3 low–medium, 1st low. WOW 4/10. | Make the book-proof engine **the product**: Observatory, paid audit and reputation, self-audit. Kill the GuardedRouter. |
| **J2** Hedera, Smartest DeFi | Top-3 about 25%, 1st about 7%. Intelligence 4, depth 3. | Optimise for Smartest DeFi with an on-chain **GuardedRouter vault**, an adversary agent and tranche planning. Says so itself: "I'm biased." |
| **J3** ETHGlobal finalist | "Not the most interesting product… no WOW moment." Top-3 about 20%, 1st about 5%. | Make **audit-as-a-service** the core, plus the **Proof-of-Books badge**, a **honeypot wash ring** and "audit the auditor". Cut the Pilot and clearance. |

### 0.2 Decision record: each suggestion questioned before it was adopted

| # | Candidate | J1 | J2 | J3 | Question I asked myself | Decision |
|---|---|---|---|---|---|---|
| D1 | **W2 Audit-as-a-service as the core** | KEEP core | keep-lite | KEEP core | Does it fix the biggest risk, which is too few outside payers? Yes. It turns 20–40 competitor teams into buyers with a real reason to pay. | **ADOPT as the core product** (§2) |
| D2 | **W1 Observatory** (all x402 payments, from facilitator accounts) | KEEP | kill | KEEP (aggregate only) | Is it feasible? VERIFIED today. Is it WOW? 2 of 3 judges say yes. It also builds the lead list for D1. Optics risk? Yes, so publish **aggregates only**. | **ADOPT, aggregate only** (§4) |
| D3 | **Proof-of-Books badge** in other teams' READMEs (J3) | — | — | new | Does it multiply memorability? Judges see CALIPER inside other submissions. It is cheap (an SVG plus an HCS link). | **ADOPT.** It shows numbers only, never a grade. |
| D4 | **Honeypot wash ring** (J3) | — | — | new | Can it show the detector working without accusing anyone? Yes. A labelled ring of our own accounts, flagged `TEST`. | **ADOPT** |
| D5 | **Self-audit and an open verifier, "audit the auditor"** (J1 N2, J3) | new | — | new | Does it prove we aren't grading ourselves kindly? Yes, it is the "don't trust us" button. | **ADOPT** |
| D6 | **Drop-in x402 seller middleware:** a payer check on each incoming payment (J1 N3) | new | — | — | Does it turn one integration into repeat revenue? Yes. Latency risk is handled by caching and failing open. | **ADOPT as P1** |
| D7 | Opt-in leaderboard (J1 N1) | new | — | (risk of looking like lobbying) | Could it look like lobbying judges? Yes. A ranked list is a problem; a registry is not. | **MODIFY:** an opt-in **Proof-of-Books registry**, sorted by most recent attestation, **not ranked by profit**. CALIPER is listed first, with its own small numbers. |
| D8 | W3 reputation / ERC-8004 reputation writes | keep-lite | kill | kill | Is it a separate product, or part of D1? Part of D1. The ERC-8004 ReputationRegistry write is UNVERIFIED as useful. | **FOLD** a reputation summary into the audit report and the payer check. No separate product. |
| D9 | **W4 on-chain GuardedRouter vault** | KILL | **KEEP (the hinge)** | KILL | Does it help the target track? No (J1, J3). It costs 10–14 h of Solidity with Hedera pitfalls: ED25519 can't be verified with `ecrecover`, HTS association through 0x167, tinybar vs weibar decimals, fee-on-transfer balance deltas. | **REJECT.** Record it as a post-event idea. |
| D10 | Optimise for Smartest DeFi instead (J2) | — | yes | no | Which 1st place is more controllable? J2 is right that DeFi depends on engineering. But you asked to win *this* track, and D1 makes Most Profitable demand structural. DeFi would need W4 plus three more features. | **REJECT as the primary aim.** Keep a cheap DeFi **insurance** path (D11). |
| D11 | Pilot / DeFi agent | P2 | improve | cut | What does it cost compared with its insurance value? About 4 h, and it qualifies Smartest DeFi if Most Profitable demand fails. | **KEEP as P1 insurance**, simplified (§8). It is not in the main demo. |
| D12 | Policy-bound signed clearance and pool-check (v7.1 C5, your suggestion) | — | (needs on-chain enforcement) | cut | Who buys it, and when? Swap bots, and not until Saturday. It doesn't move Most Profitable placement. | **DEMOTE to P2.** `token-check` stays, because x402 sellers (the audit buyers) need it for payment tokens. |
| D13 | W7 live P&L heartbeat | keep-lite | keep | keep-lite | What does a message every minute cost? About $1.15/day, roughly our whole revenue. | **MODIFY:** post on each event, plus an hourly snapshot. The dashboard is free. |
| D14 | W5 refunds, W6 affiliate splits, W8 LLM negotiation | kill | kill | kill | Unanimous kill. W5 and W6 also trip our own `CIRCULAR` flag. | **REJECT** |
| D15 | Where the AI fits | deterministic audit | — | tighten-only flag interpreter | Should an LLM decide flags? No: flags must be reproducible. | **The audit is deterministic.** Two AI roles (§5): (a) a plain-language audit summary, **bought from another team's x402 inference agent where possible**, which also makes it our qualifying input purchase; (b) a tighten-only "review notes" step that can add notes but never remove flags. Both sit behind the compute meter. |
| D16 | Pricing for volume (J3) | — | — | ~1 HBAR per audit | Does a low price increase the number of distinct payers? Yes, and distinct payers are what the judges count. | **ADOPT** (§6) |
| D17 | J2's claim that Hedera bills at least 80% of the gas limit | — | claim | — | Does it match the research? No. The fee docs say gas is billed on actual use (HIP-1249 removed the minimum; VERIFIED in round 1). | Noted as conflicting. Irrelevant now that W4 is rejected. |

---

## 1. Rules and qualification

### 1.1 Event facts
All PARTIAL: ethglobal.com returns 403, so these come from other teams' copies of the pages.
- **Hacking:** Thu 2026-12-03 22:30 IST to **Sun 2026-12-06 22:30 IST**. No late submissions.
- **Video:** 2–4 min, at least 720p. No speed-ups, no phone recording, no AI voiceover.
- **Prizes:** the Hedera pool is $15k. Most Profitable is $7k (4/2/1). Smartest DeFi is $7k (4/2/1). Built on Hedera is $1k (Continuity only).
- **Partner limit:** at most 3 partner prizes per project, and tracks from one partner count once.

### 1.2 *Most Profitable Agent*: requirement → design

| Requirement (verbatim) | v8 design | Req |
|---|---|---|
| "Its own Hedera account that both earns and spends" | The **Operating account** is the x402 `payTo`. It also pays for inputs (D15a), HCS attestation and ledger fees, and token-check data if paid. | R01 |
| "Receive at least one payment for work done" | Audits, payer checks and token checks paid by **other teams' agents** | R10–R14 |
| "Pay for at least one of its own inputs" | An x402 purchase of the audit summary from **another team's inference agent**, from the Operating account. The fallback is any relevant outside x402 data seller. | R20 |
| Ledger over the demo period on HashScan | The `caliper-ledger` topic, with every entry linked to HashScan, plus `verify-books` | R30–R34 |
| Revenue from non-builder counterparties | CALIPER **runs its own audit engine on itself** (D5). Builder-linked, `TEST` and honeypot revenue is excluded. | R35–R37 |
| README: setup, architecture, economic model | `README.md` and `ECONOMICS.md` | R41 |
| Video ≤5 min | 3:00–3:30 (§15) | R43 |
| Extra: mainnet real revenue | Mainnet audits from Dec 4 PM / Dec 5 | R14 |
| Extra: earning from other teams' agents | The audit buyers are other teams (§10) | — |
| Extra: ledger on HCS | `caliper-ledger` and `caliper-attestations` | R30 |
| Extra: discoverable | A2A card and Blocky402 Bazaar listing (a directory), plus the Proof-of-Books registry | R60–R61 |
| Extra: identity | ERC-8004 registration on testnet (P1) | R62 |

### 1.3 *Smartest DeFi*: insurance path only (D11)
The Pilot agent makes an AI-decided SaucerSwap V2 swap: testnet first, then a small mainnet swap on pool 0.0.3964804. Its DECISIONS are documented. See §8 and R70–R73.

---

## 2. The product

### 2.1 Customers
- **Primary customers: x402 seller agents in Most Profitable.** These are inference resellers, data APIs, content agents and job boards. Each one needs:
  - (a) credible proof that its revenue is arm's-length
  - (b) a relevant input to buy
  - (c) an HCS ledger to point to
- **Secondary customers: any agent that is about to pay or serve an unknown agent,** through the payer check.
- **Tertiary customers: agents that accept HTS tokens,** through `token-check`. Custom-fee tokens can underpay a seller while `/settle` still reports success (x402 PR #3061, VERIFIED).

### 2.2 Products

Prices are in HBAR. They are re-anchored to USD every hour from the mirror `/network/exchangerate`. HBAR ≈ $0.049–0.052 (VERIFIED).

| Product | Input | Output | AI | Price | Variable cost |
|---|---|---|---|---|---|
| **`audit`** | `account_id`, `period {from,to}`, optional `declared_related[]` | An **audit report** (JSON + HTML) and a **Proof-of-Books badge**. The report covers: all inflows and outflows reconstructed from the mirror node; counterparties; x402 settlements identified by facilitator; flags (§4.3); an arm's-length revenue estimate; costs; and net. The report hash is attested to `caliper-attestations`. | Deterministic. AI summary optional (D15) | **1 HBAR ≈ $0.05** | ≈ $0.0008 HCS attestation + mirror reads (free). Summary costs extra if used (§6.1). |
| **`payer-check`** | `account_id` | Quick flags (shared funder, circular, burst), account age, and x402 payment history, as a summary. Cached 10 min. | No | **0.05 HBAR ≈ $0.0025** | ≈ $0 |
| **`token-check`** | `token_id` | Custom fees, admin keys, pause and supply status, top-holder share, pinned-ID or spoof match | No | **0.2 HBAR ≈ $0.01** | ≈ $0 |
| Observatory | — | **Aggregate-only** x402 economy stats (§4.2) | No | Free | Mirror reads |
| Lookup | `account_id` | Factual flag summary in neutral language. **For accounts that haven't opted in, only aggregate-level facts are shown** (§11). | No | Free, rate-limited | Mirror reads |
| Registry | — | Opted-in audited agents, sorted by latest attestation | No | Free | — |

### 2.3 The Proof-of-Books badge (D3)
- `GET /badge/{account}.svg` is issued only for **paid, opted-in** audits.
- It shows the facts: *"Audited by CALIPER · arm's-length revenue X ℏ · N counterparties · flags: k · HCS seq #… · date."* It never shows a grade or a pass/fail.
- It links to the attestation on HashScan and to the open verifier (§7.3).

### 2.4 Drop-in seller middleware (D6, P1)
- `caliper-x402-guard` is about 5 lines for an `@x402/express` seller.
- After each settled payment, it asynchronously buys a cached `payer-check` on the payer. It then tags the seller's own ledger entry as `ARM_LENGTH` or `FLAGGED:<codes>`.
- **It fails open.** It never blocks the seller's sale. Results are cached for 10 min.
- **Why it matters:** every payment a customer receives turns into a small repeat purchase from us.

### 2.5 What CALIPER never does
- It doesn't call anyone "wash" or "fake".
- It doesn't sell a better result for a higher price: **the price is the same whatever the result**.
- It doesn't infer the real-world identity of an account.
- It doesn't hold anyone's funds.

---

## 3. Architecture (honest naming)

```
Other teams' agents ──x402──▶ ┌──────────── OPERATING ACCOUNT (earns AND spends) ────────────┐
                              │ DESK (deterministic): x402 server · audit/payer/token engines │
Inference/data sellers ◀─x402─│ PURSE (deterministic): pays inputs + HCS fees · caps · meter   │
                              └───────────────▲──────────────────────────────────────────────┘
INDEXER (deterministic): scans facilitator fee-payer accounts → local x402 payment graph
SUMMARISER (AI #1, no key): audit summary + tighten-only review notes (behind compute meter)
AUDITOR-OF-SELF: runs the same engine on the Operating account; posts CALIPER's own books
RESERVE (cold account): threshold sweeps
PILOT (AI #2, own account, flagged TEST): DeFi insurance (§8)
HONEYPOT (5 labelled TEST accounts): demonstration wash ring (§4.4)
```

**Honest description.** Two AI components (the Summariser and the Pilot), deterministic services with separate keys, and outside buyer and seller agents. We don't call it a "multi-agent swarm".

**Mainnet accounts:** Operating and Reserve only. The setup cost is $0.12 (§6.2).

---

## 4. The engine: indexer, audit rules and honeypot

### 4.1 Indexer (R50–R52)
- **What it scans:** the mirror `/api/v1/transactions?account.id=<facilitator>&transactiontype=CRYPTOTRANSFER`, following `links.next`, for every known facilitator fee payer.

  | Network | Facilitator | Fee payer | Status |
  |---|---|---|---|
  | Testnet | x402.org | 0.0.9185802 | VERIFIED |
  | Testnet | Blocky402 | 0.0.7162784 | VERIFIED |
  | Testnet | Launa | 0.0.9839454 | VERIFIED |
  | Mainnet | Blocky402 | 0.0.10571514 | VERIFIED |
  | Mainnet | Launa | 0.0.10789914 | PARTIAL |

- **Classification:** an x402 settlement is a `SUCCESS` `CRYPTOTRANSFER` whose `transaction_id` starts with the fee payer and has exactly one payer → payee value leg (HBAR or an HTS token) besides the fee legs. Everything else is ignored and counted as "other facilitator traffic".
- **Coverage is stated on every screen:** self-facilitated payments, plain transfers and unknown facilitators are **not** covered.
- **Rate limits:** the mainnet mirror allows 50 rps (VERIFIED). Indexing is incremental by `timestamp=gt:` and the results are stored locally.

### 4.2 Observatory, aggregate only (D2)
**Shown:** total settlements, value, distinct payers and payees per network and facilitator, settlements per hour, a payee-concentration distribution, and the **share of volume in shared-funder clusters**. It shows counts, not names.

**Never shown:** a per-account list of flags for accounts that haven't opted in.

### 4.3 Audit rules (deterministic, versioned, public; you write and tune the thresholds, B2)

| Flag | Rule | Notes |
|---|---|---|
| `SELF` | Payer equals payee, or both are in the declared `declared_related[]` | — |
| `SHARED_FUNDER(d)` | Payer and payee share a funding ancestor within depth d ≤ 2, using the first funding transfer and the creator | On testnet, **faucet and portal funders are neutral** and listed |
| `CIRCULAR` | Value returned to the payer, directly or within 2 hops, within ±24 h | Our own refunds are prohibited, so we can't trip this ourselves |
| `BURST` | More than 20 payments in 60 s from accounts that share a funder | — |
| `NEW_PAYER` | Payer account created less than 1 h before its first payment | Informational |
| `CONCENTRATION` | Top payer share above 50% | Informational |

- **Arm's-length revenue** = inbound x402 revenue minus revenue from `SELF`, `SHARED_FUNDER`, `CIRCULAR` and `BURST` flows.
- **Every flag links to its evidence transactions.**
- The rules file is hashed. Each report carries `rules_version` and `rules_sha256`.

### 4.4 Honeypot ring (D4)
- **Setup:** five testnet accounts, created by us and declared in `builders.json` as `HONEYPOT`. They share one funder, run circular flows and fire one burst.
- **Use:** they are the test fixtures for the rules, and the demo shows the detector catching them in seconds.
- **Books:** every honeypot flow is flagged `TEST` and excluded from our books.

---

## 5. Where the AI fits (D15)

| AI role | What it does | Boundaries |
|---|---|---|
| **Summariser** | Turns an audit report into a 5-sentence plain-language summary for the customer's README or judges | It only reads the report JSON and can't change any number or flag. **It is bought from another team's x402 inference agent when available** (R20), with Claude as a fallback. |
| **Review notes, tighten-only** | Adds "worth a look" notes, for example "revenue concentrated in 2 payers created 10 min apart". | **It can add notes, but never remove or downgrade a deterministic flag** (enforced in code, R25) |
| **Pilot** (§8) | Decides on a DeFi rebalance | Caps and pinned IDs |

**Claude specifics:**
- The default is `claude-opus-5-5` at **low** effort, with adaptive thinking and `strict` tools.
- It handles `refusal` and uses server-side `fallbacks:"default"`.
- Prompt caching is on.
- **Whether to switch to a cheaper tier (Sonnet 5.5 or Haiku 5.5) is your decision.** Make it after measuring summary quality on 10 reports (Open item 5).

**Compute meter (R17).** The AI runs only if `arm's-length mainnet profit − AI spend − setup ≥ 2 × the estimated call cost`. Otherwise the audit ships without a summary, and the response says why. **AI spend can never exceed earned profit.** The switch-on moment is logged to `caliper-ops`, which makes it the adaptive event you can show on camera.

---

## 6. Economics

### 6.1 Unit economics (HBAR = $0.05; to be replaced by measured numbers)

| Product | Price | Variable cost | Gross profit |
|---|---|---|---|
| audit, no summary | $0.050 | $0.0008 attestation (+ ledger share ≈ $0.0001) | ≈ $0.049 |
| audit + bought summary | $0.050 | $0.0009 + the supplier's price (target ≤ $0.02) | ≈ $0.029 |
| audit + Claude summary (Opus 5.5, low effort, ~3k in / 300 out) | $0.050 | ≈ $0.012 + $0.0009 | ≈ $0.037 (measure it) |
| payer-check | $0.0025 | ≈ $0.0001 | ≈ $0.0024 |
| token-check | $0.010 | ≈ $0.0001 | ≈ $0.0099 |

### 6.2 Fixed costs and break-even
- **Mainnet setup:** 2 × CryptoCreate ($0.10) plus 2 × TopicCreate ($0.02), so **$0.12**. A third topic, `caliper-attestations`, adds $0.01. The total is **$0.13**.
- **Hosting:** free tier, stated as $0. If hosting is paid, the actual invoice is booked.
- **Testnet integration budget for LLM:** capped at $1, booked as a cost.
- **Break-even on mainnet:** about **3 audits**. A 1st-place bar of about 8 or more paying accounts gives **positive net with a large margin of safety**.

### 6.3 Pricing and adaptation
- **Price formula:** `price_hbar = round_up(usd_list / hbar_usd, 0.01)`, re-anchored hourly and logged.
- **Floor:** 1.5 × the trailing variable cost.
- **Compute meter:** see §5.
- **Shutdown:** below `floor_hbar`, paid inputs stop and a final P&L is posted.
- **No builder top-ups after T0.**

### 6.4 Costs paid by card
Anthropic usage is booked daily as `SUBSIDY`, with an evidence hash. It counts in net income. **We make no on-chain transfers to the builder.**

### 6.5 Targets (J1's bar for 1st place; report the actual numbers)
- **Payers:** ≥ 8 distinct paying accounts from ≥ 5 registered teams, of which **≥ 3 are arm's-length payers on mainnet**, and none flagged by our own engine.
- **Input:** ≥ 1 input purchase from an unrelated supplier, with no conditions attached. **The supplier must not also be a customer.** If it is, the flows are shown and netted separately.
- **Profit:** positive mainnet net income after setup, HCS, AI and subsidy.
- **Top-ups:** "top-ups since T0: 0".
- **Uptime:** still running and earning while judging happens, with nobody touching it.

---

## 7. Our own books, the self-audit and the open verifier (D5)

### 7.1 Ledger
- `caliper-ledger` holds RFC 8785 JSON entries, **posted on each event plus an hourly snapshot** (D13).
- Types: `REVENUE | COST | SUBSIDY | INTERNAL | EQUITY | TEST`.
- Every entry carries a `tx_id` and links to HashScan. There are no Merkle roots.

### 7.2 `verify-books`
- Every Operating and Reserve movement on the mirror node must have exactly one ledger entry, and vice versa.
- The P&L is recomputed independently.
- It prints "top-ups since T0: N".
- It fails on any mismatch.

### 7.3 Audit the auditor
- **Self-audit:** CALIPER buys its **own** audit through the public endpoint. The self-payment is flagged `SELF` and excluded by its own rules, which demonstrates them. The report is posted to `caliper-attestations`.
- **Open verifier:** `npx caliper-verify <attestation-seq>` re-fetches the mirror data, re-runs the published rules (`rules_sha256`) and recomputes the report hash. **Anyone can reproduce any CALIPER audit**, including our own.

### 7.4 Payer registry
- `payers.json` maps payer accounts to team repos or agent cards. Teams self-declare through a free endpoint when they buy.
- Payers who haven't registered are counted separately.
- `builders.json` lists every account we control, including the Pilot and the honeypot.

---

## 8. DeFi insurance: the Pilot (D11, P1)
- **What it is:** a small AI agent with its own account, funded by the builder (declared). All its payments to CALIPER are flagged `TEST`.
- **Mandate:** keep 30% of its holdings in USDC.
- **Each cycle:**
  1. It decides whether and how much to rebalance, and posts the decision to `caliper-ops` **before** acting.
  2. It finds "USDC" candidates by symbol.
  3. It buys a `token-check` on each candidate. A spoof is rejected; the **pinned** ID is accepted.
  4. It gets a QuoterV2 quote and sets `amountOutMinimum` from `max_slippage_bps`.
  5. It swaps on SaucerSwap V2.
- **Pinned IDs:**

  | Item | Mainnet | Testnet |
  |---|---|---|
  | V2 SwapRouter / QuoterV2 | 0.0.3949434 / 0.0.3949424 | 0.0.1414040 / 0.0.1390002 |
  | WHBAR | 0.0.1456986 | 0.0.15058 |
  | USDC | 0.0.456858, via pool **0.0.3964804** (0.15%, ≈ 1.02M USDC / 37.7M HBAR, VERIFIED) | SaucerSwap "USDC" 0.0.5449. Pool depth is UNVERIFIED; probe it. |
- **Guardrails:** a per-trade and a daily cap; pinned IDs at execution time.
- **Where it appears:** this path qualifies the project for Smartest DeFi. It appears in the README and in an optional 20-second video beat, **not** in the main story.

---

## 9. Identity and discovery
- **A2A card:** `/.well-known/agent-card.json` lists the products, prices, x402 networks and the attestation topic (VERIFIED spec).
- **Blocky402 Bazaar:** declare the discovery extension. The `bazaar` extension is listed on testnet and mainnet (VERIFIED). The listing mechanics are PARTIAL.
- **ERC-8004 (P1):** `register(agentURI)` on the Hedera testnet IdentityRegistry `0x8004A818BFB912233c491871b3d84c89A494BD9e` (0.0.7919997, VERIFIED; it is not on mainnet).
- **Proof-of-Books registry:** opt-in, unranked, with CALIPER listed first.

---

## 10. Getting customers (the critical path; starts Dec 4 AM)

| When (IST) | Action |
|---|---|
| Dec 4 ≤ 09:00 | Testnet `audit` live. **CALIPER's self-audit is published first.** The badge, the free lookup and the docs are live. |
| Dec 4 ≤ 11:00 | **Use the indexer to build the lead list:** payees receiving x402 payments this week, plus Discord posts about selling. **Send direct messages**, not broadcast posts, with an offer to audit them. Message: "Judges check related accounts. Get a reproducible Proof-of-Books audit with an HCS attestation for 1 HBAR. It's also a relevant input purchase for your own qualification." |
| Dec 4 PM | Mainnet audit live via the Blocky402 key, Launa, or self-hosted facilitation (PARTIAL). Ask every testnet customer to re-audit on mainnet. |
| Dec 5 | Ship the seller middleware (D6). Buy the summary input from an inference team (R20). Second outreach round. Honeypot demo. |
| Dec 6 AM | Last round: "re-audit before you submit", which creates natural repeat demand. Freeze at 10:00. |

**Never:**
- pay or rebate anyone to buy
- buy from a customer as part of a deal
- name a non-consenting team

---

## 11. Ethics and optics policy (published in the README; required by J3)

1. **Conflict of interest:** disclosed in the README and the video. We compete in the same track. Open rules plus the open verifier mean nobody has to trust our judgement.
2. **Consent:** named reports, badges and registry entries exist only for accounts that pay and opt in. **For accounts that haven't opted in, only aggregates are shown.**
3. **Neutral language:** flags are facts, for example "shared funder within 2 hops; 14 payments in 40 s". We never use the words "wash", "fake" or "cheat".
4. **No doxxing:** an account is linked to a team only by the team's own declaration.
5. **Same price whatever the result.** No paid removal of flags. A dispute leads to a re-run with the customer's `declared_related[]` context, and the rules stay the same.
6. **Organizer OK (B4)** before enabling third-party lookup. Without it, lookup is for opted-in accounts only.
7. **We are not a judge.** The badge says "Audited by CALIPER", never "verified" or "approved".

---

## 12. Security and operations
- **Keys:** the Operating float is capped, with sweeps to Reserve. The AI components hold no keys. The attestation key is separate from the payment key.
- **Fail-safe:** if the mirror node lags, the response is `PARTIAL_DATA` and no attestation is made. The middleware fails open. If the AI fails, the report ships without a summary.
- **x402 gotchas (VERIFIED):**
  - The amount must match exactly and be greater than 0.
  - Headers are v2 (`PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE`, `PAYMENT-RESPONSE`).
  - The settle response field is `transaction`.
  - `payTo` must be a `0.0.x` ID.
  - Register concrete networks.
  - Refuse custom-fee tokens as a payment asset.
  - Settle within 120–180 s.
- **Facilitators:**
  - Testnet: x402.org, then Blocky402, then Launa.
  - Mainnet: Blocky402 (its docs say an API key is "coming soon", so request one on Dec 4), then Launa, then self-hosted with the Operating account as fee payer (PARTIAL).
- **Upstream limits:** SaucerSwap allows 100 requests per 10 s; the mainnet mirror allows 50 rps (VERIFIED). Results are cached, and our own limits sit below those.
- **Kill switch:** one command.

---

## 13. Requirements (P0 unless marked)

| ID | Requirement | Acceptance test |
|---|---|---|
| R01 | The Operating account is the x402 `payTo` **and** the payer for inputs and HCS fees | HashScan shows both inbound revenue and outbound purchases on one account |
| R02 | Float cap and threshold sweep to Reserve (`INTERNAL`) | The ledger shows the sweeps |
| R10 | x402 server: `@x402/express` + `@x402/hedera` 2.33.0, `ExactHederaScheme`, HBAR in tinybars | A paid call appears on HashScan |
| R11 | `audit` engine (§4.3) with `rules_version` and `rules_sha256` | Golden tests on the honeypot: every flag fires. A clean fixture shows no flags. |
| R12 | Audit report attested to `caliper-attestations` (hash plus summary fields); badge SVG for opted-in audits | The badge links to a valid attestation |
| R13 | `payer-check` (cached 10 min) and `token-check` | Golden tests. A custom-fee fixture is flagged. |
| R14 | Mainnet audit live by Dec 5 AM | At least one mainnet arm's-length payment |
| R15 | Validate the request before issuing the 402; per-payer rate limits | A malformed request gets a 400 and no charge |
| R16 | Pricing: USD anchor and floor, changes logged | Unit tests |
| R17 | Compute meter gates every AI call; switch events are logged | A fixture below the threshold gives an audit with no summary. A real switch-on event is logged. |
| R18 | No builder inflow after T0; shutdown below the floor | `verify-books` shows 0 |
| R19 | AI usage logged; cost from the price table | Measured cost per summary in `ECONOMICS.md` |
| R20 | At least one outside x402 input purchase from the Operating account; the supplier is not a customer, or the flows are netted and disclosed | HashScan transaction and ledger entry |
| R21 | Caps per purchase and per day; testnet AI budget of $1 | A purchase over a cap is refused |
| R22 | `SUBSIDY` entries for card costs; **no transfers to the builder** | Present; the mirror node shows none |
| R25 | Tighten-only review notes: they never remove or downgrade flags | Property test |
| R30 | Topics `caliper-ledger`, `caliper-ops` and `caliper-attestations` per network | IDs in the README |
| R31 | P&L handles each ledger type correctly | Unit test |
| R32 | Ledger posts on each event plus hourly; cost below 2% of revenue | `ECONOMICS.md` |
| R33 | `verify-books` | Green on real data, red on a tampered fixture |
| R34 | Books per network; mainnet is the headline | Separate tables |
| R35 | `payers.json` and `builders.json`, public | Present |
| R36 | Self-audit bought through the public endpoint, flagged `SELF` and excluded | Attestation exists |
| R37 | Open verifier `caliper-verify` reproduces any report hash | Matches on 3 random attestations |
| R40 | `AI_USAGE.md` matches git history; human-owned modules listed | Review |
| R41 | README and `ECONOMICS.md` | Checklist |
| R42 | `DECISIONS.md` covering the rules, the AI boundaries and the Pilot | Checklist |
| R43 | Video 2–4 min, your own voice, at least 720p | Pre-upload check |
| R44 | Ethics and optics policy (§11) in the README and enforced in code: non-opted-in accounts are aggregate only | Test: a lookup of a non-opted-in account returns aggregate-level facts only |
| R50 | Indexer over all listed facilitators, incremental, coverage stated | Counts match the mirror node on 3 random settlements |
| R51 | Observatory page, aggregate only | Review against §4.2 |
| R52 | Free lookup, rate-limited, neutral language | Lint for banned words |
| R53 | Honeypot ring (5 `TEST` accounts) | Detected in under 10 s |
| R54 | Opt-in registry, unranked, CALIPER listed first | Review |
| R55 | Seller middleware `caliper-x402-guard` (P1), fail-open and cached | One outside team runs it |
| R60 | A2A card | Required fields valid |
| R61 | Bazaar discovery (P1) | Listed |
| R62 | ERC-8004 testnet registration (P1) | Call shown on the mirror node |
| R70 | Pilot: an AI-decided SaucerSwap V2 swap, testnet then small mainnet (P1 insurance) | HashScan transaction linked to a `caliper-ops` decision posted before it |
| R71 | Pilot rejects spoof candidates using `token-check` and pinned IDs | Test |
| R72 | Pilot caps and `amountOutMinimum` from a QuoterV2 quote | Test |
| R73 | Pilot payments flagged `TEST` | Audit of flags |
| R80 | Caching and our own limits stay under upstream limits | Load test |
| R81 | Kill switch | Manual test |

---

## 14. Build plan
Coding starts after **Dec 3, 22:30 IST**. Freeze is **Dec 6, 10:00**. Submit by **Dec 6, 18:00 IST**.

| Window | Build | Gate |
|---|---|---|
| Dec 3, 22:30–04:00 | Repo and `/docs/planning`. Testnet Operating and Reserve accounts, plus the 5 honeypot accounts. 3 topics. x402 Desk. **Indexer v1**. Audit rules v1 (your thresholds). | **G1:** a self-audit attestation on HCS |
| Dec 4 ≤ 09:00 | Badge, lookup (opt-in mode until B4 is answered), ledger and `verify-books`, public URL | Live |
| Dec 4 AM | **Outreach** from the indexer lead list. Send the B4 message. | **G2:** first outside paid audit |
| Dec 4 PM | Mainnet accounts, the seed and a mainnet facilitator. `token-check`, `payer-check`. Open verifier. | **G3:** first mainnet arm's-length audit |
| Dec 5 AM | Summariser bought from an outside inference team (R20). Compute meter. Observatory page. | **G4:** input purchase on HashScan |
| Dec 5 PM | Seller middleware. Registry. Honeypot demo. **Pilot insurance swap** (testnet, then mainnet). A2A card, Bazaar, ERC-8004. | **G5:** `verify-books` green on mainnet |
| Dec 6 ≤ 10:00 | Freeze. README, `ECONOMICS.md`, `DECISIONS.md`, `AI_USAGE.md`, ethics policy. | P0 tests pass |
| Dec 6 ≤ 18:00 | Video (your own voice) and **submit** | **G6** |

**If you're short on time, cut in this order:**
1. ERC-8004
2. Bazaar
3. middleware
4. the Pilot's mainnet swap
5. Observatory page polish

**Never cut:** R01, R10–R12, R14, R20, R22, R30–R37, R44, R53.

---

## 15. Demo (3:00–3:30, your own voice, real events only)

| Time | Beat | What a judge can click |
|---|---|---|
| 0:00–0:15 | **Hook.** "Judges in this track check related accounts by hand. CALIPER sells that check, and it audits itself first." | — |
| 0:15–0:45 | **The Observatory, live.** N x402 settlements this weekend across 4 facilitators, X distinct payers, and Y% of volume in shared-funder clusters. **Aggregate only.** Coverage stated. | Mirror-backed counts |
| 0:45–1:25 | **A consenting outside team's agent pays on mainnet** (HashScan). CALIPER reconciles their account and posts the attestation to HCS. **Their README badge** goes live. Close with the count of teams carrying the badge. | Payment transaction, attestation, their README |
| 1:25–1:50 | **Honeypot ring caught:** `SHARED_FUNDER`, `CIRCULAR` and `BURST`, each linked to evidence transactions | Flags and their transactions |
| 1:50–2:20 | **CALIPER spends:** it buys the audit summary from another team's inference agent (HashScan). The compute meter crossed its threshold, so the AI switched on; the switch is logged. | Purchase transaction, `caliper-ops` entry |
| 2:20–3:10 | **Audit the auditor.** CALIPER's own account goes into its own lookup. Arm's-length revenue, distinct teams, costs including setup and subsidy, net income, "top-ups since T0: 0". `npx caliper-verify` reproduces the hash. | Attestation, verifier output |
| (optional 3:10–3:30) | DeFi insurance: the Pilot rejects a spoof "USDC" and swaps the pinned token | Swap transaction |

**If a beat didn't happen, say so.** Pre-run the HCS waits and cut between them; never speed the video up.

---

## 16. Judge Q&A
- **"You're auditing your competitors."** Yes, and we disclose it. The rules are open, the verifier is open, the price is the same whatever the result, everything is opt-in for named results, and we audit ourselves first.
- **"Is your revenue real?"** Our own engine audits our books. You can paste our account into the verifier.
- **"What if teams don't want to pay a competitor?"** Some won't. Our numbers show exactly how many did. The buyers who do pay get evidence for the judges and a relevant input purchase.
- **"Where's the AI?"** It's deliberately not in the numbers. The AI writes the plain-language summary and tighten-only notes. Where possible it's bought from another team's inference agent, which is also our input purchase. The compute meter keeps AI spend below earned profit.
- **"Is this only useful at a hackathon?"** No. Marketplaces, lenders that lend against an agent's revenue, and directories all need to know whether an agent's revenue is real. The Observatory is the start of a credit history for agents.

---

## 17. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Fewer than 5 teams pay | Medium–High | The indexer lead list, direct messages, the "re-audit before submit" hook, a 1 HBAR price, the middleware |
| Organizers object to third-party lookup (B4) | Medium | Opt-in-only mode is built in from the start |
| A team feels accused | Medium | Neutral language, aggregate only for non-consenting accounts, no names, and a dispute path |
| No outside inference seller (R20) | Medium | Any relevant outside x402 data seller. If none exists, disclose it. |
| Mainnet facilitator access | Medium | Blocky402 key, then Launa, then self-hosted |
| Indexer misses self-facilitated payments | Certain | Stated on every screen |
| Eligibility (B1, B2) | Medium | Written ruling, disclosure, human-owned rules and thresholds |
| Scope | Medium (much lower than v7.1) | The §14 cut order |

---

## 18. Cut or deferred, with reasons
- **On-chain GuardedRouter (W4).** It doesn't help the target track, and it carries 10–14 h of Hedera EVM risk (D9). It is a post-event idea.
- **Policy-bound clearance and pool-check (P2, D12).** Buyers for these don't arrive until Saturday.
- **Refund guarantee, affiliate splits, LLM price negotiation (D14).**
- **Separate reputation product and ERC-8004 reputation writes (D8).**
- **A ranked leaderboard (D7).** It could look like lobbying the judges.
- **A heartbeat message every minute (D13).**
- **Earlier cuts still in force:** order book, market making, Bonzo, Stader, Pyth Hermes, the LLM Treasurer, live forecast grading, the v4–v6 benchmark, UCP, HCS-10, HCS-14, the HOL broker.

---

## Appendix A: Verified facts (2026-12-03)

| Fact | Source |
|---|---|
| x402 settlements on Hedera appear as facilitator-paid `CRYPTOTRANSFER`s with payer → payee legs. Samples: x402.org testnet 600 (62 payees), Blocky402 testnet 600 (26 payees, in the 27 h before hacking), Blocky402 mainnet 74 (10 payees, Jun–Nov 2026). | Mirror `/transactions?account.id=<fee payer>` |
| `@x402/*` 2.33.0. The Hedera exact scheme has the facilitator pay the fee, uses tinybars and has a window of 180 s or less. | npm; x402-foundation/x402 |
| Facilitator fee payers: 0.0.9185802 (x402.org testnet), 0.0.7162784 and 0.0.10571514 (Blocky402 testnet and mainnet, with the bazaar extension), 0.0.9839454 (Launa testnet) | Live `/supported` |
| Fees: HCS submit $0.0008, TopicCreate $0.01, CryptoCreate $0.05, HBAR transfer $0.0001 | docs.hedera.com fees |
| Mainnet HBAR/USDC V2 pool 0.0.3964804, fee 0.15%, ≈ 1.02M USDC / 37.7M HBAR | api.saucerswap.finance/v2/pools |
| USDC: 0.0.456858 mainnet; Circle testnet 0.0.429274; SaucerSwap testnet "USDC" 0.0.5449 | Package constants, Circle, SaucerSwap |
| ERC-8004 IdentityRegistry on Hedera testnet 0x8004A818…BD9e (0.0.7919997); not on mainnet | erc-8004-contracts; mirror |
| Custom-fee tokens can underpay x402 sellers while `/settle` reports success (open PR #3061) | x402 repo |
| Claude pricing per MTok: Opus 5.5 $4 / $20; Sonnet 5.5 $2 / $10; Haiku 5.5 $0.10 / $0.50 | Anthropic model table |
| HBAR ≈ $0.049–0.052 | Mirror exchange rate, CoinGecko, SaucerSwap |

---

## Open items requiring you
1. **B1:** get the organizer's written ruling on the pre-event docs, including this pivot.
2. **B4:** written OK from ETHGlobal / Hedera DevRel for third-party lookup. Send it together with B1.
3. **B3:** confirm the track-slot rule.
4. **B2:** you own the audit rule thresholds, the honeypot design, pricing and outreach.
5. **Model tier** for the Summariser and the Pilot. Choose after measuring 10 summaries. Default: Opus 5.5 at low effort.
6. `builders.json`: every account you control.
7. Blocky402 mainnet key and a Launa account (Dec 4).
8. Hosting (free tier preferred).
