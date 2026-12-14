# Google AI Studio Execution Guide — Stage-Gated Prompt Pack (Stages 1–3)

> **Purpose:** Execute **Stages 1, 2, and 3** inside Google AI Studio Build mode with strict **Human Verification Gates** between stages — preventing schema drift, hallucinated mock data, or premature backend fakery.  
> **Visual Spec:** [theme-1-editorial-workbench.html](../prototypes/theme-1-editorial-workbench.html) (Editorial Research Workbench)  
> **Architecture Spec:** [initial-design.md](./initial-design.md)

---

## Before You Start in Google AI Studio

1. Start a new **Build** project in Google AI Studio (React + TypeScript + Vite).
2. Attach or paste these two files as initial context:
   - `doc/initial-design.md`
   - `prototypes/theme-1-editorial-workbench.html`
3. Run **one prompt at a time**. Do **not** paste the next prompt until you complete the **Human Verification Gate** for the current stage.

---

## Prompt 1 — Stage 1: Data Contracts, Stub Hub Bundle & Fixtures

Copy and paste the block below into Google AI Studio:

```text
STAGE 1 ONLY — DO NOT BUILD THE FULL UI YET AND DO NOT CALL THE GEMINI API YET.

We are building "Web3 Security Monitor" (Theme 1: Editorial Research Workbench) as a peer satellite of the federated Web3 Protocols Hub.
First, establish the strict TypeScript data contracts, adapter boundaries, and realistic seed fixtures so Stages 2–4 have zero schema drift.

Create these exact modules:
1. `src/contracts/intel.ts`
   - Mandatory `EvidenceEnvelope`: `{ source, observedAt, methodology, limitations, schemaVersion }`.
   - Strict separation between `RawObservedFacts` (severity, duplicateCount, totalWardens, lossUsd, payoutUsd, chain, commitHash, rawProtocolSlug, sourceUrl, observedAt, contentSha256) and `DerivedSecurityAnalysis` (noveltyTier, primaryLens, seamId, taxonomyVersion, attentionScore, brokenInvariant, attackFlow, howToLearn, codeSmells, auditQuestions, foundryIdea, methodDelta, aiResistance).
   - 5 Streams: `contest` | `bounty` | `hack` | `craft` | `macro`.
   - 4 Novelty Tiers: `NOVEL` | `EVOLVED_CLASSIC` | `BUSINESS_LOGIC` | `TYPICAL`.
   - Stage-5 Lenses: `5A` | `5B` | `5C` | `5D` | `Beyond Round-1`.
   - Separate `MacroReportSynthesis` schema for Stream 5 (including mandatory `scopeCaveat` separating smart-contract bugs from CeFi/private-key/phishing losses, risingSeams, saturatingSeams, strategicFocus).
   - `TriageStatus`: `inbox` | `deep_dive` | `promoted_checklist` | `dismissed`.
   - Deep domain proposer record types: `CalibrationCase`, `Stage2CardDelta`, `IncidentProposal`.
   - Enforce `unknown ≠ fail`: `canonicalProtocolId`, `duplicateCount`, `lossUsd`, `payoutUsd`, `seamId` must be explicitly nullable (`| null`), never guessed.

2. `src/contracts/hub-adapter.ts`
   - Minimal Web3 Protocols Hub Phase-0 contracts: `HubRegistryEntry`, `HubProtocolRelation` (`version_of` | `fork_of` | `depends_on`), `HubTaxonomy`, `HubSummaryRollup`, `HubProtocolSignal`, `HubMappingProposal`.
   - `HubClient` interface supporting `Hub Down ≠ Satellite Down`:
     - `isAvailable(): boolean`
     - `setOffline(offline: boolean): void`
     - `resolve(rawSlug: string, repo?: string): { protocolId: string | null; confidence: 'exact' | 'fuzzy' | 'none'; candidateFamily?: string }`
     - `getProtocolContext(protocolId: string): HubRegistryEntry | null`
     - `getBlastRadius(protocolId: string | null, archetypes: string[]): BlastRadiusMatch[]`

3. `src/contracts/sources.ts`
   - `DataSourceConfig` (id, stream, name, approach, cadenceLane: `fast` | `standard` | `slow` | `manual`, frequencyLabel) and `SyncRunRecord` (sourceId, lastAttemptAt, lastSuccessAt, httpStatus, status: `ok` | `warn` | `err`, itemsNew, itemsSkipped, note).

4. `src/contracts/store.ts`
   - Clean `IntelStore` repository interface (listItems, upsertItem, updateTriage, listChecklist, listProposals, listSyncRuns) with a Stage-1/2 `LocalStorageIntelStore` implementation so Stage 4 can swap in SQLite/libSQL without rewriting UI code.

5. `src/fixtures/hub-stub.ts` & `src/fixtures/intel-seed.ts`
   - Seed the 6 Hub MVP protocols: `uniswap-v4`/`uniswap-v3`, `aave-v3`, `euler-v1`/`euler-v2`, `enzyme`, `loopfi`, `tare` (`taxonomyVersion: "seam-v0.4"`).
   - Seed realistic records across all 5 streams matching `theme-1-editorial-workbench.html`, including:
     - `uniswap-v4` solo-find NOVEL (Code4rena)
     - `tare` async ERC-4626 NOVEL (Sherlock)
     - `enzyme` BUSINESS_LOGIC bounty ($400k, Immunefi)
     - `euler-v1` EVOLVED_CLASSIC post-audit upgrade PoC (DeFiHackLabs) with lineage blast radius to `euler-v2`, `aave-v3`, `loopfi`
     - `soroban-blend-v2` unmapped (`canonicalProtocolId: null`) Rust/Soroban finding eligible for gated "Propose to Hub"
     - 1 `TYPICAL` high-dup finding (collapsed by default)
     - Stream 4 Auditor Craft playbooks & Stream 5 SlowMist H2 Macro Report synthesis
     - All 11 configured data sources across Fast (3h), Standard (12h), Slow (24h/Wk), and On-Demand lanes (including Rekt RSS `500` warning).

For now, render only a minimal contract-verification page showing record counts and TypeScript compilation status. STOP here and wait for my verification before Stage 2.
```

### Human Verification Gate 1 (Check Before Prompt 2)
- [ ] `RawObservedFacts` and `DerivedSecurityAnalysis` are strictly separated in `src/contracts/intel.ts`.
- [ ] `canonicalProtocolId` and unknown fields are nullable (`| null`), with mandatory `EvidenceEnvelope`.
- [ ] `HubClient` supports offline toggling (`Hub Down ≠ Satellite Down`) and all 6 Hub MVP seed protocols are present.
- [ ] `IntelStore` is an interface (not hardcoded React state everywhere) so Stage 4 SQLite/libSQL drops in cleanly.

---

## Prompt 2 — Stage 2: Theme-1 Editorial Research Workbench UI Shell

After passing Gate 1, copy and paste:

```text
STAGE 2 ONLY — DO NOT WIRE LIVE GEMINI API CALLS YET.

Build the complete interactive UI matching `prototypes/theme-1-editorial-workbench.html` (Theme 1: Editorial Research Workbench), powered strictly by our Stage-1 `IntelStore` and stub `HubClient`.

Design & Visual Fidelity Rules:
- Preserve Theme 1's warm alabaster paper canvas (`#faf9f6`), crisp white surfaces (`#ffffff`), muted warm borders (`#e5e2d9`), deep ink typography (`#161614`), serif titles, monospace metadata badges, and muted semantic tier badges (NOVEL emerald, EVOLVED_CLASSIC amber, BUSINESS_LOGIC indigo, TYPICAL slate).
- Top navigation across 4 focused views:
  1. `Alpha Triage & Workbench`: Sticky 2-column Master-Detail split pane. Left: scannable feed with filters (Stream 1–3, Tier, Stack, Stage-5 Lens) and `TYPICAL` collapsed by default (toggle button shows hidden count). Right: full Playbook Workbench showing Broken Invariant & Attack Flow, Transparent Attention Score bars, How to Learn (with Hub-resolved `Defi_monitor` deep-link), How to Apply (Code Smells + Foundry Idea), Blast Radius (via Hub Lineage), Pipeline Method Delta (Stage 0 / Stage 2 / Stage 7-8), Evidence Envelope, and interactive actions (`+ Promote to Checklist`, `+ Calibration Corpus`, `+ Stage-2 Card Delta`, and gated `Propose to Hub` only when `canonicalProtocolId === null`).
  2. `Craft & Macro Reports`: Dedicated evergreen view for Stream 4 (Auditor Craft playbooks) and Stream 5 (SlowMist Macro Report synthesis with highlighted Scope Caveat box and `MACRO_SEAM_SHIFT` badge).
  3. `Protocol Watch & Hub Bridge`: Table of the 6 canonical Hub MVP seed protocols (`/dossiers/{protocol_id}`) + two cleanly separated export panels: **Hub Sync Outbox (Thin — Admission Rule)** (`rollups.json`, `signals.json`, `mapping-proposals.json`) vs. **Domain Proposer Queues (Deep — Owned Here)** (`calibration-cases.json`, `stage2-card-deltas.md`, `incident-proposals.json`, plus Personal Checklist Markdown).
  4. `Data Sources, Ingestor & Health`: Pipeline Firewall & LLM Budget summary (`SHA-256 + High/Med + Dup Count` → `Flash` triage → `Pro` deep card, `12/20` cap), Single-User Access Control posture banner (documenting fail-closed Stage-4 server gate), interactive Cadence Lane filters (`All`, `Fast 3h`, `Standard 12h`, `Slow 24h/Wk`, `On-Demand`) over all 11 sources with `sync_runs` status (visibly showing Rekt RSS `500`), and the On-Demand Ingestor form (stubbed submit for Stage 2).
- Header includes a live `Hub Mode-1: Synced / Offline` toggle button. When toggled Offline, show the degraded-mode banner (`Hub Down ≠ Satellite Down`), disable cross-project badges & lineage gracefully, and keep local triage 100% functional.
- All triage promotions (`Checklist`, `Calibration`, `Stage-2 Delta`, `Propose to Hub`) must persist in `LocalStorageIntelStore` and immediately update counts in View 3.

STOP after Stage 2 and wait for my verification before Stage 3.
```

### Human Verification Gate 2 (Check Before Prompt 3)
- [ ] Visual aesthetic & density match Theme 1 (`Editorial Research Workbench`).
- [ ] `TYPICAL` finding is hidden by default and appears only when toggled.
- [ ] Toggling **Hub Mode-1 Offline** degrades cleanly (`unknown ≠ fail`) without breaking local triage.
- [ ] Promoting an item to Checklist / Calibration / Card Delta / Hub Proposal persists across page reload and updates View 3.
- [ ] Cadence Lane filter pills accurately filter all 11 data sources and visibly flag Rekt RSS `500`.

---

## Prompt 3 — Stage 3: Two-Tier Gemini Extraction (`Flash` → `Pro`) & Export Downloads

After passing Gate 2, copy and paste:

```text
STAGE 3 — WIRE LIVE TWO-TIER GEMINI EXTRACTION + REAL EXPORT DOWNLOADS.

Implement `src/services/gemini-extractor.ts` using `@google/genai` and connect it to the View 4 On-Demand Ingestor and View 3 Export buttons:

1. Deterministic Pre-Filter (`src/services/prefilter.ts`):
   - Compute SHA-256 content hash (`crypto.subtle.digest`) to detect duplicates already in `IntelStore`.
   - Deterministically extract obvious metadata when present (GitHub repo/issue URL, `[H-xx]`/`[M-xx]` severity markers, duplicate count hints, raw protocol slug).

2. Two-Tier Gemini Structured Extraction (`src/services/gemini-extractor.ts`):
   - **Tier 1 (`gemini-2.5-flash` with `responseSchema`):** Fast triage pass classifying `stream` (`contest|bounty|hack|craft|macro`), `noveltyTier` (`NOVEL|EVOLVED_CLASSIC|BUSINESS_LOGIC|TYPICAL`), `stack`, `rawProtocolSlug`, and `isTypicalNoise`.
   - **Tier 2 (`gemini-2.5-pro` with `responseSchema`):** Runs ONLY when `noveltyTier !== 'TYPICAL'` (or when user clicks "Force Deep Analysis") and on Stream-5 PDFs:
     - For Streams 1–3: generates complete `DerivedSecurityAnalysis` (Broken Invariant, Attack Flow, Attention Score components, Primary Stage-5 Lens, Hub `seam-v0.4` ID, How to Learn, Code Smells, Audit Questions, Foundry Invariant Idea, and optional Method Delta).
     - For Stream 4: generates evergreen Auditor Craft playbook fields.
     - For Stream 5 (including uploaded PDF via multimodal inline data): generates `MacroReportSynthesis` with mandatory `scopeCaveat` separating smart-contract bugs from CeFi/private-key/phishing losses.
   - Strict Epistemic Guardrail in system instruction: NEVER fabricate commit hashes, payout amounts, duplicate counts, or loss numbers not present in the input — return `null` instead (`unknown ≠ fail`). Always populate `EvidenceEnvelope` (`source`, `observedAt`, `methodology`, `limitations`, `schemaVersion`).

3. Automatic Hub Resolution:
   - After extraction, call `HubClient.resolve(rawProtocolSlug)`. Attach `canonicalProtocolId` if matched; otherwise set `canonicalProtocolId: null` (do NOT auto-spam `mapping_proposals` — only mark eligible for user-clicked "Propose to Hub").
   - Save the resulting record into `IntelStore` and immediately navigate to / highlight it in the Workbench (or Craft/Macro Hub for Streams 4–5).

4. Real File Downloads in View 3 (`Protocol Watch & Hub Bridge`):
   - Wire every Export button to generate and download valid schema-compliant JSON/Markdown files:
     - Thin Hub Outbox: `rollups.json`, `signals.json`, `mapping-proposals.json`
     - Deep Domain Proposers: `calibration-cases.json`, `stage2-card-deltas.md`, `incident-proposals.json`, `personal-hunting-checklist.md`

5. Explicit Stage-4 Boundary:
   - Do NOT fake server-side authentication or background cron schedulers inside browser JS. Keep `IntelStore` and `HubClient` cleanly abstracted so we can export this codebase to our private GitHub repo (`filidiaveros/web3-security-monitor`) for Stage 4 (SQLite/libSQL DB, 3-lane GitHub Actions cron collectors, and fail-closed single-user server auth).
```

### Human Verification Gate 3 (Test on 5 Real Items Before Exporting to Local Repo)
Test the live On-Demand Ingestor on **5 real inputs (1 per stream)**:
- [ ] **Stream 1:** 1 real Code4rena or Sherlock High/Medium finding Markdown → verify `dup_risk`, `NOVEL`/`EVOLVED`/`BUSINESS_LOGIC` classification, and zero fabricated facts.
- [ ] **Stream 2:** 1 real Immunefi or protocol bug bounty post-mortem → verify `payoutUsd` is `null` if not in text (`unknown ≠ fail`).
- [ ] **Stream 3:** 1 real DeFiHackLabs `*_exp.sol` PoC → verify Attack Flow & Stage-7/8 Foundry invariant idea.
- [ ] **Stream 4:** 1 real senior auditor blog post or X thread paste → verify it lands in Craft Library, not cluttering daily alerts.
- [ ] **Stream 5:** 1 real SlowMist PDF report → verify `scopeCaveat` explicitly separates smart-contract bugs from phishing/private-key losses.
- [ ] Download `rollups.json`, `signals.json`, and `calibration-cases.json` and inspect JSON validity.

---

## After Gate 3 — Local Handoff to `filidiaveros/web3-security-monitor` (Stages 4–5)

Once Gate 3 passes in Google AI Studio:
1. Export/download the project files from Google AI Studio into `/Volumes/data_2/AI_applications/dynamaic_projects/web3_security_monitor/`.
2. Return here to implement **Stage 4** (SQLite/libSQL `IntelStore`, 3-lane automated GitHub Actions / cron collectors with `sync_runs`, and fail-closed single-user `OWNER_PASSWORD_HASH` + `SESSION_SECRET` + `CRON_SECRET` auth middleware) and **Stage 5** (real `HUB_SNAPSHOT_DIR` integration + dry-run `hub sync`).
