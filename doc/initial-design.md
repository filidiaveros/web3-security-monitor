# Web3 Security Monitor — Initial Design

> **Status:** Initial design draft (v3 — Federated Hub + Data Source Strategy + Single-User Access Control)  
> **Audience / Access:** Single-user personal workbench — protected by **default-deny access control** (no multi-tenant signup, no unauthenticated LLM/write endpoints).  
> **Role in Ecosystem:** Peer satellite in the 4-Satellite + **Web3 Protocols Hub** federated ecosystem — acting as the public-intel, proposer-only upstream intelligence & alpha-triage engine alongside `Defi_monitor`, `audit_bug_bounty_inspect`, and `web3_protocols_economic_monitor`.

---

## 1. Core Product Thesis

Most Web3 security aggregators fail experienced auditors because they optimize for completeness and volume rather than **learning ROI per hour**. Senior auditors already recognize textbook reentrancy, missing `onlyOwner`, and basic spot-price oracle manipulation.

The organizing question for this project is:

> *"Out of the hundreds of findings, post-mortems, threads, and reports published this week, which 5–10 actually upgrade my mental model, help me find a High/Critical in my next audit, or refine our inspection pipeline?"*

Instead of a chronological news feed, this project is a **filtering, classification, playbook-extraction, and proposer-only intelligence pipeline** supporting both **Solidity/EVM** and **Rust/Soroban/Solana** (plus cross-chain and ZK) as first-class tracks.

---

## 2. Five-Stream Intelligence Architecture

| Stream | Granularity | Primary Reliable Sources | Primary Output | Feeds Into |
|---|---|---|---|---|
| **1. Public Audit Contests** | Finding-level (Gem Density + Duplicate Count) | GitHub repos/APIs: Code4rena, Sherlock, CodeHawks, Spearbit/Cantina, Cyfrin, Trail of Bits, OpenZeppelin | `NOVEL` / `EVOLVED_CLASSIC` / `BUSINESS_LOGIC` card + Calibration case | Round-2 study, Stage 2/5 deltas, Calibration Corpus, Hub signals |
| **2. Bug Bounty Results** | Crown-jewel disclosure | Immunefi disclosures/blog, Cantina & Hats disclosures, Web3 GitHub Security Advisories (GHSAs), protocol post-mortems | High-EV card + Post-audit seam analysis | Round-2 study, Protocol watch history, Calibration Corpus, Hub signals |
| **3. Recent Hack Incidents** | Exploit + PoC | DeFiLlama Hacks API, DeFiHackLabs GitHub (runnable Foundry PoCs), BlockSec / SlowMist / PeckShield / Rekt / SEAL write-ups | Attack path + Stage-7/8 fork/invariant check idea | Round-2 study, Calibration Corpus, `Defi_monitor` proposals, Hub signals |
| **4. Auditor Craft & Tricks** | Reusable methodology (evergreen) | Curated RSS/Substack/GitHub/blogs (Zellic, Trail of Bits, Spearbit researchers, Pashov, RareSkills, Paradigm, Flashbots, Certora, top wardens) + on-demand URL/thread import | Playbook / fuzzing / invariant / diff-audit technique | Round-2 Craft Library, Stage 0/5/7 patterns |
| **5. Industry Security Reports** | Macro / quarterly / thematic | SlowMist security reports & KB, Immunefi quarterly/annual reports, BlockSec, PeckShield, Trail of Bits, SEAL 911 (URL, Markdown, or uploaded PDF) | Trend shifts, emerging attack surfaces, strategic focus allocation | Engagement prioritization, `Defi_monitor` macro context, Hub `MACRO_SEAM_SHIFT` signals |

> **Separation of Streams:** Streams 1–3 are **case-centric**, Stream 4 is **craft-centric** (kept in an evergreen Playbooks & Craft Library so it isn't drowned out by daily alerts), and Stream 5 is **macro-centric** (uses its own Macro Report Synthesis Schema rather than a single-bug schema).

### 2.1 Data Source Acquisition Strategy, Frequencies & Cost Guardrails

**Core Ingestion Principles:**
- **API & Git-First, Scrape-Last:** Default to GitHub REST/GraphQL APIs (authenticated PAT: 5,000 req/hr with `ETag`/`since` cursors), structured JSON APIs (DeFiLlama), and RSS/Atom feeds. For Cloudflare/anti-bot-gated platforms (X/Twitter, Immunefi web app, quarterly PDFs), use the **On-Demand Ingestor** rather than brittle scrapers.
- **Deterministic Firewall + Two-Tier LLM Routing:** Run SHA-256 content-hash dedup, severity/label filtering (`High`/`Medium`/`selected-for-report`), and deterministic `dup_count` extraction *before* calling Gemini. Route initial `TYPICAL` vs. high-signal triage to a fast/cheap model (`Flash`), and invoke deeper structured analysis (`Pro`) only on high-signal items and Stream-5 PDFs—cached once in `IntelStore`.
- **Provenance & Copyright Hygiene:** Store structured metadata, derived takeaways, and primary source URLs (`evidence_envelope`) rather than republishing verbatim third-party reports.

| Stream | Acquisition Approach | Recommended Frequency | Key Deterministic Signals Extracted |
|---|---|---|---|
| **1. Public Audit Contests** | GitHub REST/GraphQL API over `code-423n4/*-findings`, `sherlock-audit/*-judging`, `Cyfrin/codehawks-audits`, and Spearbit/Cantina/ToB/OZ report repos; split reports by `[H-xx]`/`[M-xx]` headings pre-LLM | **Every 6–12 hours** *(judged reports publish weekly)* | `severity`, exact `duplicate_count`, `language`, Foundry PoC presence, report-level **Gem Density** |
| **2. Bug Bounty Results** | GitHub GraphQL (`securityAdvisories` for Web3 ecosystems & Hub `canonicalRepos`) + Immunefi/Cantina/Hats/protocol blog RSS + On-Demand URL/Markdown paste | **Every 12 hours** *(low volume, ~2–8/week, high EV)* | `payout_usd` (if disclosed), `survived_prior_audits`, `patched_commit`, `protocol_id` match |
| **3. Recent Hack Incidents & PoCs** | GitHub Commits/Trees API watching `SunWeb3Sec/DeFiHackLabs` `src/test/*_exp.sol` (parse `@KeyInfo` headers + Solidity PoC) + DeFiLlama `/hacks` trigger + security firm RSS (explicitly flagging flaky feeds like Rekt) | **Every 2–4 hours** *(fastest-moving stream; enables same-day Hub Blast-Radius alerts)* | `loss_usd`, `chain`, `tx_hash`, `block_number`, runnable Foundry PoC path, `attack_vector` |
| **4. Auditor Craft & Tricks** | RSS/Atom + GitHub watcher for curated research blogs/Substacks + **Human-Assisted On-Demand Paste** for X/Twitter threads | **Daily (24h)** for RSS/blogs + **On-Demand** for X threads | `technique_type` (fuzzing, invariant, diff-audit, VM quirk), `audit_phase`, `stack` |
| **5. Industry Security Reports** | GitHub watcher (`slowmist/Blockchain-Security-Reports`, KB) + **On-Demand PDF Upload / URL Ingestor** via Gemini long-context PDF parsing | **Weekly** repo check + **On-Demand** for quarterly/annual PDFs | `scope_caveat` (smart-contract vs. key/phishing split), rising/saturating `seam_ids`, Hub `MACRO_SEAM_SHIFT` signal |

**Scheduling Lanes & Reliability Guardrails:**
- **3 Cadence Lanes** (GitHub Actions cron or local/Tailscale worker): **Fast Lane (3h)** for Stream 3 · **Standard Lane (12h)** for Streams 1 & 2 · **Slow Lane (daily/weekly)** for Streams 4 & 5 + Hub Mode-1 snapshot sync.
- **Per-Source `sync_runs` Health Table:** Records `{ sourceId, lastAttemptAt, lastSuccessAt, httpStatus, itemsNew, itemsSkipped, error }`; partial failures (e.g., Rekt RSS `500`) never block other collectors and always surface in Source Health.
- **Per-Run LLM Cap & Bounded Lookback:** Cap automated LLM extractions per cron run (e.g., 15–20 items, prioritized: DeFiHackLabs PoCs → Bounties → Low-Dup Highs) and start V1 with a **30–60 day lookback** (backfilling landmark cases selectively via On-Demand Ingestor).

---

## 3. Processing Engine: Raw Facts vs. Derived Signal

Every ingested item runs through a two-stage pipeline:
1. **Deterministic metadata extraction** (raw observed facts: severity, duplicate count, loss USD, chain, commit hash, raw protocol slug, source URL, `observedAt`).
2. **Schema-validated LLM security analysis** (cached in `IntelStore`; strictly separated from raw facts, with explicit `unknown ≠ fail` nullability and mandatory `evidence_envelope`: `{ source, observedAt, methodology, limitations, schemaVersion }`).

### 3.1 Four-Tier Signal Classification (Streams 1–3)
- **`NOVEL` (Unique / Emerging Primitive):** Attack surfaces from newer mechanisms or standards (Uniswap v4 hooks, EIP-7702 delegation pitfalls, async ERC-4626 vaults, intent/solver settlement, restaking accounting, ZK under-constrained circuits, Solana/Soroban VM quirks).
- **`EVOLVED_CLASSIC` (Sophisticated Twist on Known Class):** Familiar bug class in a non-obvious form (cross-protocol read-only reentrancy, multi-step rounding compounding, `TSTORE`/transient storage leakage, compiler/optimizer edge cases).
- **`BUSINESS_LOGIC` (Invariant / Economic Break):** Syntactically clean code violating accounting, state-machine, or game-theoretic invariants.
- **`TYPICAL` (Standard / Commoditized):** Textbook bugs with high dup-risk or trivially caught by static analyzers / 1-shot LLMs. **Collapsed by default** (searchable for stats, never cluttering the main triage inbox).

### 3.2 Transparent "Auditor Attention Score" (Aligned with Stage 5E Confidence vs. EV Split)
Exposed as inspectable, user-reweightable components rather than a black box:
- **Novelty & Twist:** How non-obvious is the trigger or mechanism?
- **Transferability:** One-off protocol typo (low) vs. reusable pattern across forks/primitives (high).
- **Solo-Find / Low-Dup Signal (`dup_risk`):** Backed by actual contest duplicate counts when available (1–3 wardens out of 500 ≫ 90 duplicates).
- **AI-Resistance (Human Edge):** Whether it requires cross-contract state modeling, economic reasoning, or spec-vs-code synthesis rather than 1-shot LLM pattern matching.
- **Impact Realism:** Direct drain / insolvency / permanent lock vs. contrived preconditions.
- **Economic Context Weight (Optional Hub Enrichment):** When Hub `summaries.json` includes `web3_protocols_economic_monitor` rollups (`mainPoolTvlUsd`, `7d/30d netFlow`, `regimeTag`, `utilizationMax`), highlight blast-radius targets carrying high or growing organic capital.

### 3.3 Native Lens & Hub-Pinned Seam Mapping
Instead of generic SWC/CWE buckets, findings map directly to the Hub's canonical version-pinned `shared_taxonomies` (`taxonomyVersion`):
- **Primary Detection Lens:** `5A` Asset-Flow · `5B` Participant-Behavior · `5C` External-Composition · `5D` Coverage-Gap · `Beyond Round-1` (compiler/toolchain, post-audit upgrade, off-chain/economic seam).
- **Seam Taxonomy & Archetypes:** Consumed directly from the Hub (`taxonomies.json`), eliminating taxonomy drift across repos.

### 3.4 Structured Outputs
- **Auditor Takeaway Card (Streams 1–3):**
  - Broken Invariant & Attack Flow (3–4 concrete steps)
  - Why It's Worth Your Time (Tier + Seam + `dup_risk` + AI-Resistance)
  - Who Should Focus On This (canonical archetype specialization tags)
  - How to Learn It (minimum mental model + dynamic `Defi_monitor` primer deep-links resolved via Hub)
  - How to Apply It (code smells / grep anchors, 2–3 sharp audit questions, Foundry/fork invariant verification idea)
  - **Blast Radius (via Hub Lineage):** Sibling versions (`v3 ↔ v4`, `v1 ↔ v2`), forks (`fork_of`), dependencies (`depends_on`), and same-archetype tracked protocols with optional economic/bounty indicators
  - Optional **Method Delta** (Stage-0 grep lead, Stage-2 knowledge card delta tagged to `{solidity,evm,cross_chain,rust,soroban}`, Stage-7/8 executable check + negative control)
- **Macro Report Synthesis (Stream 5):**
  - Vector & Seam Shifts (with explicit scope caveats, e.g., separating CeFi/phishing/key-compromise from smart-contract bugs)
  - Newly Emerging Threat Patterns
  - Linked micro-cases (Streams 1–3), canonical `seam_ids`, and Strategic Focus Allocation
- **Additional High-Leverage Signals:**
  - Report-level **Gem Density** (mine individual findings inside 50–100+ page contest reports)
  - **Fix-Diff & Incomplete-Patch Radar** (mitigation PRs introducing new bugs)
  - **Personal Audit Checklists** (Inbox → Deep Dive → Promoted to Checklist → Dismissed; Markdown export)

---

## 4. Federated Ecosystem & Hub Integration Architecture

Rather than maintaining brittle `N × N` point-to-point wiring across sibling repos, `web3_security_monitor` connects as a **peer satellite** to the **Web3 Protocols Hub & Orchestrator** (see `web3_protocols_database_discussions/doc/initial-design.md`), obeying the Hub's **Admission Rule** (*thin cross-cutting spine in the Hub; deep domain data stays in each owning satellite*).

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                       Web3 Protocols Hub & Orchestrator (Spine)                        │
│  Layer 1 (Git): Canonical protocol_id · Lineage/Fork Graph · Crosswalks · Taxonomies   │
│  Layer 2 (SQLite/libSQL): Materialized Registry · Thin Rollups · Signals · Proposals   │
└───────┬────────────────────────┬───────────────────────────┬───────────────────────┬───┘
        │                        │                           │                       │
        ▼                        ▼                           ▼                       ▼
┌───────────────┐    ┌────────────────────────┐   ┌────────────────────┐   ┌───────────────────────┐
│ Defi_monitor  │    │ audit_bug_bounty_      │   │ web3_protocols_    │   │ web3_security_monitor │
│ Primers,      │    │ inspect                │   │ economic_monitor   │   │ (This Project)        │
│ SEAM-WATCH,   │    │ Stages 0–8 runs, PoCs, │   │ Canonical Markets, │   │ 5-Stream public intel,│
│ curated       │    │ engagements, verdicts, │   │ Price vs Flow,     │   │ NOVEL triage, craft,  │
│ incidents.json│    │ method cards           │   │ utilization regimes│   │ macro reports, lists  │
└───────────────┘    └────────────────────────┘   └────────────────────┘   └───────────────────────┘
```

### 4.1 Inbound from the Hub (`HubClient` — Progressive Modes 1 → 2 → 3)
`web3_security_monitor` talks to the Hub through one versioned `HubClient` adapter:
- **Mode 1 (Day 1 — Zero Coupling):** Reads versioned, dated, read-only snapshot bundles (`registry.json`, `crosswalk.json`, `taxonomies.json`, `summaries.json`) from a configurable local directory (`HUB_SNAPSHOT_DIR`).
- **Mode 2 (Near-Term):** Swaps to `@web3-hub/client` / read-only SQLite/libSQL (Turso) client with Mode-1 snapshot fallback.
- **Mode 3 (Future):** Connects to the Hub Orchestrator HTTP API (`/v1/resolve`, `/v1/protocols/:id`, `/v1/taxonomies/:name`).

**Consumed Capabilities:**
1. Canonical `protocol_id` resolution & external ID crosswalks (`defillama`, `immunefi`, `sherlock`, `code4rena`, `github`).
2. Version-pinned `shared_taxonomies` (`seam_taxonomy`, `archetypes`, `chains`, Stage-5 `lenses`).
3. Protocol lineage & dependency graph (`version_of`, `fork_of`, `depends_on`) powering automated **Blast Radius** lookups.
4. Cross-project deep-link templates (env-configurable `DEFI_MONITOR_URL`, `ECON_MONITOR_URL`, `AUDIT_INSPECT_URL`) and thin economic/coverage badges.

### 4.2 Outbound Split: Thin Hub Exports vs. Deep Domain Proposer Artifacts
Strict proposer-only governance applies everywhere — `web3_security_monitor` **never** mutates the Hub's Git Layer 1, `Defi_monitor`'s `incidents.json`, or `audit_bug_bounty_inspect`'s `method/` cards directly.

1. **Thin Hub Exports (Obeys Hub Admission Rule — pulled by `hub sync` in Mode 1 or pushed via `POST /v1/ingest/*` in Mode 3):**
   - `exports/hub/rollups.json` → `project_summary_rollups` per `protocol_id` (high-signal finding count, latest tier, top `seam_ids`, deep-link `/dossiers/{protocol_id}`, mandatory `evidence_envelope`).
   - `exports/hub/signals.json` → append-only `protocol_signals` (`NOVEL_FINDING_PUBLISHED`, `BOUNTY_DISCLOSURE`, `HACK_POC_INDEXED`, `ARCHETYPE_BLAST_RADIUS_ALERT`, `MACRO_SEAM_SHIFT`).
   - `exports/hub/mapping-proposals.json` → `mapping_proposals` for unmatched slugs or newly discovered `fork_of`/`depends_on` edges.
2. **Deep Domain Proposer Artifacts (Kept out of the Hub; keyed by Hub `protocol_id` + `taxonomyVersion`):**
   - `exports/calibration-cases.json` → Ground-truth public contest/bounty/hack cases (`repo_url`, vulnerable/patched commits, PoC ref, severity, dup count, expected lens) for `audit_bug_bounty_inspect`'s Calibration Scorer.
   - `exports/stage2-card-deltas.json` → Proposed Markdown patches for `audit_bug_bounty_inspect`'s `method/{solidity,rust}/*` (human PR review).
   - `exports/incident-proposals.json` → Detailed exploit narratives/sources for `Defi_monitor`'s human-curated `incidents.json` review flow.
   - Personal Markdown hunting checklists (local export).

### 4.3 Non-Negotiable Integration Rules
- **Failure Isolation (`Hub Down ≠ Satellite Down`):** If the Hub snapshot/DB/API is missing or stale, `web3_security_monitor` keeps ingesting, triaging, and displaying findings normally with `protocol_id: null (unmapped)` and explicit `hub: unavailable` status.
- **No Duplication with Siblings:** `Defi_monitor` retains target selection (bounty scan, contest board), `repositories.json`, and curated `incidents.json`; `audit_bug_bounty_inspect` retains private engagements and Stage 0–8 runs; `web3_protocols_economic_monitor` retains raw pool time-series and capital flows. `web3_security_monitor` owns **post-publication security intelligence**.
- **Anti-Spam Rule for `mapping_proposals`:** Because Streams 1–3 frequently ingest brand-new pre-launch contest protocols not yet in the Hub registry, `canonicalProtocolId` remains `null` by default. Emit a `mapping_proposal` only when (a) a high-signal finding fuzzy-matches an existing Hub family/repo/slug (probable alias or new version), or (b) the user explicitly clicks **"Propose to Hub"**.

---

## 5. Local Storage Strategy (`IntelStore` Inside `web3_security_monitor`)

Harmonized with the Hub's Layer-2 stack to avoid unnecessary infrastructure fragmentation:

| Layer inside `web3_security_monitor` | Technology | Owns |
|---|---|---|
| **Domain Operational DB (`IntelStore`)** | Local JSON fixtures in Stages 0–3 → **SQLite / libSQL (Turso)** long-term (matching Hub Layer 2, portable to Postgres) | Full 5-stream corpus (raw observed facts strictly separated from cached LLM analysis), contest report finding decompositions, Stream-5 macro syntheses, personal triage states (`inbox`/`deep_dive`/`promoted`/`dismissed`), personal checklists, collector `sync_runs` health logs |
| **Pulled Hub Context Cache** | Read-only Mode-1 JSON snapshot dir (`HUB_SNAPSHOT_DIR`, `.gitignore`d at runtime) or Mode-2 read client | Local read-only copy of Hub `registry`, `crosswalk`, `taxonomies`, `summaries` — never hand-edited |
| **Outbox Exports** | Schema-validated JSON / Markdown | Hub outbox (`rollups`, `signals`, `mapping-proposals`) + deep domain proposer bundles |

Every persisted intelligence item stores:
- Mandatory `evidence_envelope` (`source`, `observedAt`, `methodology`, `limitations`, `schemaVersion`)
- Nullable `canonicalProtocolId` + preserved `rawProtocolSlug` (`unknown ≠ fail`)
- Pinned `taxonomyVersion`

---

## 6. Proposed Application Surfaces (5 Focused Views)

1. **Alpha Triage Feed:** Anti-noise default (`TYPICAL` collapsed). Multi-axis filters: Stream (1–5), Novelty Tier, Stack (Solidity/EVM, Rust/Soroban/Solana, Cross-chain, ZK), Stage-5 Lens + Hub Seam, `dup_risk`, Time Window. Displays canonical `protocol_id` badge (or `unmapped` pill with 1-click **"Propose to Hub"**) plus optional Hub cross-project indicator pills (`Primer`, `Econ TVL/Regime`, `Inspect Tracked`) that degrade cleanly when unavailable.
2. **Finding & Playbook Workbench:** Deep-dive panel with Broken Invariant & Attack Flow, Attention Score breakdown, Evidence Envelope, Who Should Focus, How to Learn (Hub-resolved `Defi_monitor` deep-links), How to Apply (Code Smells + Invariant/Fuzz Test), **Blast Radius (via Hub Lineage)**, Method Delta, and 1-click Promote to Checklist / Calibration Queue.
3. **Auditor Craft & Macro Reports Hub:** Dedicated evergreen view for Stream 4 (auditor methodologies, fuzzing/formal tricks, VM quirks) + Stream 5 (SlowMist / industry report syntheses) cross-linked to concrete micro-cases and canonical `seam_ids`.
4. **Protocol Watch & Hub Bridge (`/dossiers/{protocol_id}`):** Security-intel slice per canonical `protocol_id` (matching the Hub's `project_protocol_links` target route) showing public audit findings, disclosed bounties, hack PoCs, and matching blast-radius alerts + 1-click jump links back to Hub and sibling projects — without duplicating `audit_bug_bounty_inspect`'s engagement dossier. Houses export queues split cleanly into **Hub Sync Outbox (Thin)** vs. **Domain Proposer Queues (Deep)**.
5. **On-Demand Ingestor & Source Health:** Paste any contest finding, GitHub report URL, DeFiHackLabs PoC, X/blog thread, or upload a Stream-5 PDF to run the structured processor immediately (auto-running `HubClient.resolve()`), alongside live per-collector health diagnostics **and** a Hub Snapshot/Connection Freshness status row.

---

## 7. Stage-Gated Google AI Studio Execution Plan

To leverage Google AI Studio effectively without schema drift, hallucinated mock data, or blocking on Hub Phase 1, execution is split into **6 gated stages**. Each stage requires explicit **Human Verification** before advancing:

| Stage | Deliverable | Human Verification Gate |
|---|---|---|
| **Stage 0: Static HTML & IA Lock** | Standalone static HTML prototype(s) in `prototypes/` seeded with the **Hub's 5–6 MVP seed protocols** (`uniswap-v3`/`v4`, `aave-v3`, `euler-v1`/`v2`, `enzyme`, `loopfi`, `tare`) across all 5 streams | Inspect in browser; iterate layout, density, filters, Blast Radius panel, and card anatomy until locked as visual spec |
| **Stage 1: Data Contracts & Fixtures** | `contracts/intel.ts` (5-stream raw facts, derived analysis, checklists, deep proposer records) + `contracts/hub-adapter.ts` (Hub Phase-0 subset: `registry`, `crosswalk`, `taxonomies`, `rollups`, `signals`, `mapping_proposals`, `evidence_envelope`) + sanitized stub Mode-1 Hub bundle | Verify field names, `unknown ≠ fail` nullability, Hub taxonomy alignment, and export contracts |
| **Stage 2: UI Shell (Google AI Studio)** | Interactive app matching the locked static HTML against Stage-1 fixtures + Mode-1 stub `HubClient` | Verify visual fidelity, anti-noise defaults (`TYPICAL` collapsed), graceful `Hub Down ≠ Satellite Down` fallback, filtering, and card readability |
| **Stage 3: Gemini Extraction Pipeline** | On-Demand Ingestor (URL / Markdown / PDF for Stream 5) with schema-validated Gemini structured output + `HubClient.resolve()` | Test against 5 real items (1 per stream); verify accuracy, raw-vs-derived separation, `evidence_envelope`, and zero hallucinated facts |
| **Stage 4: Live Collectors + `IntelStore` DB + Access Control** | Automated collectors (3 cadence lanes) + SQLite/libSQL `IntelStore` + single-user default-deny auth gate + Source & Hub Health panel | Verify unauthenticated requests are rejected (401/redirect), graceful degradation on source errors (429/500), and persistent triage/checklist state |
| **Stage 5: Hub & Domain Export Bridges** | Mode-1 Hub outbox bundles (`rollups`, `signals`, `mapping-proposals`) ready for `hub sync` + deep domain proposer bundles (`calibration-cases`, `stage2-card-deltas`, `incident-proposals`) | Dry-run `hub sync` and diff/import against Hub Phase-1 & sibling repo schemas (upgradable to Hub Mode 2/3 later with zero UI rewrite) |

---

## 8. Access Control, Engineering Hygiene & Safeguards

### 8.1 Single-User Access Control (Default-Deny)
Because this workbench is built for **one owner** and exposes cost-incurring Gemini extraction endpoints, personal triage/checklist mutations, and private-network Hub context at runtime, **all routes and APIs must be protected by default-deny access control**:

- **Zero Multi-Tenant Complexity:** No public signup, no user-registration tables, no open anonymous write or LLM endpoints.
- **Interactive UI Auth (Single-Owner Session Gate):**
  - **Private Hosting (Preferred, matching `audit_bug_bounty_inspect`):** Bind SSR app to `127.0.0.1` behind Tailscale + default-deny middleware checking an `HttpOnly`, `Secure`, `SameSite=Lax` signed session cookie verified against an `.env`-configured owner password hash (`OWNER_PASSWORD_HASH` + `SESSION_SECRET`).
  - **Cloud Hosting (Vercel / Render / AI Studio deploy):** Same default-deny middleware gating **every** UI route and `/api/*` endpoint (except `/login` and `/api/health`), ensuring unauthenticated visitors cannot view personal checklists, trigger Gemini extraction, or query exports.
- **Machine-to-Machine Collector / Hub Auth:** Automated GitHub Actions cron collectors and future Hub Mode-3 sync calls authenticate via a separate high-entropy bearer secret (`CRON_SECRET` / `SYNC_API_KEY`) validated in constant time, scoped strictly to ingest/export endpoints.
- **Fail-Closed Startup:** If `SESSION_SECRET` or `OWNER_PASSWORD_HASH` is missing in production, auth middleware fails closed (blocks all protected requests rather than falling back to open access).

### 8.2 Repository Hygiene & Integration Safeguards
- **Public GitHub Account vs. Personal Hub Data Leakage (Critical Safeguard):**
  - The Web3 Protocols Hub is single-user/personal and intentionally has no internal public/private split, whereas `web3_security_monitor` will be pushed to a separate GitHub account (and prototyped in Google AI Studio).
  - **Rule:** Never commit real Hub `summaries.json` (which may carry private `audit_bug_bounty_inspect` fields such as `myStatus: "working"` on an active live bounty) into this repo. Commit only public-safe schemas and sanitized mock fixtures; load real Hub snapshots/DB at runtime via `.gitignore`d paths and `.env` (`HUB_SNAPSHOT_DIR`, `HUB_DB_URL`, `DEFI_MONITOR_URL`, `ECON_MONITOR_URL`, `AUDIT_INSPECT_URL`).
- **Separate GitHub Account Setup:** Configure repo-local git identity (`git config --local user.name` / `user.email`) and dedicated SSH host/credentials before the first push. Zero hardcoded Tailscale URLs (`*.ts.net`), secrets, or local machine paths.
- **No Chicken-and-Egg Blocking:** Stage 0–4 run seamlessly against a sanitized stub Mode-1 Hub bundle for the 6 MVP seed protocols; once Hub Phase 1 ships, swap `HUB_SNAPSHOT_DIR` to the real Hub output without touching application code.
- **Static HTML First:** Iterate UI/UX in zero-dependency `.html` files before prompting Google AI Studio so visual and density decisions are locked upfront.
