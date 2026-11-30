---
content_hash: 15c29a01aa5049e0d0e99827b86e58617e34be157a1143e5f3b924dc83229d75
---
# Safety OS

> AI-driven Korean EHS/GxP compliance orchestration platform with 2-Tier functional × industry matrix architecture.
> Korean guide: [README_ko.md](README_ko.md)

---

## 📖 For New Users — Start Here

> **First time?** These documents explain how to use the agent team and workflows:

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 1 | **[Tutorial](docs/_shared/tutorial.md)** | Onboarding tutorial — getting started with Safety OS end-to-end |
| 2 | **[User Scenarios](docs/_shared/user-scenarios.md)** | 5 real-world walkthroughs: new chemical introduction, clinical SAE reporting, construction daily safety, pharma cold chain, chemical plant turnaround |
| 3 | **[User Guide](docs/_shared/user-guide.md)** | How to select the right domain and dispatch agents (matrix coordinator pattern) |
| 4 | **[Domain Classification Guide](docs/_shared/domain-classification-guide.md)** | 3-tier system (functional / industry / cross-cutting) — which domain handles what |

---

## Active Domains (30)

### Functional Layer (Tier 1) — cross-industry methodology & data services

| Domain | Maturity | Coverage | Workflows |
|--------|:---:|----------|-----------|
| `psm` | T3 | Process Safety Management (OSHA 14 elements) | 15 |
| `msds` | T2 | Chemical Substance Safety / GHS Rev 9 | 7 |
| `training` | T1 | Safety Training Management (OSHA-KR Art 13/29/31/32/114) | 8 |
| `risk-assessment` | T1 | Workplace Risk Assessment / OSHA-KR Art 36 (4M, JSA, MOC-triggered, post-incident) | 5 |
| `incident-investigation` | T1 | Incident Investigation & RCA / OSHA-KR Art 57 + SAPA Art 5 (5-Why, Bow-Tie, CAPA) | 5 |
| `asset-integrity` | T1 | Equipment Integrity & Preventive Maintenance / OSHA-KR Art 38 + KOSHA Guide M-155 | 4 |
| `contractor-safety` | T0 | Contractor Safety Management (TAR/Major Turnaround surge scenarios) | 1 |
| `occupational-health` | T0 | Occupational Health Surveillance (TAR/Major Turnaround health screening) | 1 |

> **Maturity** = domain completeness level: **T3** (Mature, production-ready) · **T2** (Operational) · **T1** (Scaffolded) · **T0** (Placeholder). See [Domain Maturity Matrix](docs/_meta/domain-maturity-matrix.md) for criteria.

### Industry Layer (Tier 2) — industry-specific operations

| Domain | Maturity | Coverage | Workflows |
|--------|:---:|----------|-----------|
| `gmp` | T3 | Pharmaceutical Manufacturing Quality | 10 |
| `gdp` | T3 | Pharmaceutical Distribution / GDP | 8 |
| `glp` | T3 | Non-Clinical Laboratory Studies / OECD | 8 |
| `gcp` | T3 | Clinical Trial Management / ICH E6(R3) | 8 |
| `gvp` | T3 | Post-Market Pharmacovigilance / ICH E2 | 8 |
| `ehsconst` | T3 | Construction Safety / SAPA Article 5 | 9 |
| `ehschem` | T2 | Chemical Plant / Refining·Petrochemical·Specialty | 9 |
| `gasterm` | T3 | Gas Terminal / LNG·LPG·Hydrogen | 13 |
| `powergen` | T3 | Power Generation / Thermal·Renewable (nuclear excluded) | 9 |
| `meddevice` | T2 | Medical Device / KGMP-MD·ISO 13485·ISO 14971 | 8 |
| `food` | T2 | Food & Beverage GxP / HACCP & Food Sanitation Act | 5 |
| `cosmetics` | T2 | Cosmetics GxP / CGMP & ISO 22716 | 6 |
| `semicon` | T2 | Semiconductor & Display / Cleanroom & Special Gas (NF3/SiH4/HF) | 5 |
| `battery` | T2 | Secondary Battery & Recycling / Thermal Runaway & NMP Recovery | 5 |
| `shipbuilding` | T2 | Shipbuilding & Offshore / Ship Tank Confined Space & Goliath Crane | 5 |
| `steelmaking` | T2 | Steelmaking & Heavy Metals / Molten Metal LOTO & Byproduct Gas (CO) | 5 |
| `datacenter` | T2 | Data Center & IT Infrastructure / Lithium UPS Fire & High-Voltage Arc Flash | 5 |
| `logistics` | T2 | Port Logistics & Warehouse / Crane Lifting & AGV & Cold Storage Refrigerant | 5 |
| `railway` | T2 | Railway & Transit Infrastructure / 25kV Catenary Electric & Track Confined | 5 |
| `waste` | T2 | Environmental Waste & Water / Sewage H2S Asphyxiation & Shredder LOTO | 5 |
| `defense` | T2 | Defense & Explosives / Munitions Propellant ESD & Missile Cryogenic | 5 |
| `biotech` | T2 | Biopharmaceutical CDMO & Bio-Labs / Bioreactor SIP & LMO Biohazard | 5 |

> **Maturity** = domain completeness level: **T3** (Mature) · **T2** (Operational) · **T1** (Scaffolded) · **T0** (Placeholder). See [Domain Maturity Matrix](docs/_meta/domain-maturity-matrix.md) for criteria.

### Cross-Cutting (Tier 3)

| Service | Coverage |
|---------|----------|
| `emergency/` | 9 scenarios (fire, disaster, medical, chemical, explosion, rescue, electrical, mechanical) |
| `daily/` | 6 EHS daily workflows under `daily/manufacturing/` (risk-assessment, permit-to-work, contractor-management, equipment-inspection, safety-patrol, safety-training); `chemical/`, `construction/`, `datacenter/`, `semiconductor/` are placeholder `_INDEX.md` stubs pending real workflows |

---

## 2-Tier Matrix Architecture

### Legacy & GxP Industries

| Functional Service (Tier 1) | `GxP` (Pharma) | `ehschem` (Chemical) | `gasterm` (Gas/Energy) | `powergen` (Power) | `ehsconst` (Construction) | `meddevice` (MedDevice) | `food` (Food) | `cosmetics` (Cosmetics) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `psm` (Process Safety) | | ✓ | ✓ | ✓ | | | | |
| `msds` (Chemical Data) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `training` (Safety Education) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `risk-assessment` (Workplace Risk) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `incident-investigation` (RCA) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `asset-integrity` (Equipment) | | ✓ | ✓ | ✓ | ✓ | | | |
| `emergency` (Cross-Cutting) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Advanced Manufacturing & Infrastructure Industries

| Functional Service (Tier 1) | `semicon` (Fab) | `battery` (Battery) | `shipbuilding` (Ship) | `steelmaking` (Steel) | `datacenter` (DC) | `logistics` (Port) | `railway` (Rail) | `waste` (Waste/Water) | `defense` (Defense) | `biotech` (BioTech) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `psm` (Process Safety) | ✓ | | | | | | | | ✓ | |
| `msds` (Chemical Data) | ✓ | ✓ | ✓ | ✓ | | ✓ | | ✓ | ✓ | ✓ |
| `training` (Safety Education) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `risk-assessment` (Workplace Risk) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `incident-investigation` (RCA) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `asset-integrity` (Equipment) | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | | ✓ | |
| `emergency` (Cross-Cutting) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

> `✓` = functional service applies to this industry domain · (blank) = not applicable · `GxP` = GMP, GDP, GLP, GCP, GVP
> `risk-assessment` and `incident-investigation` apply universally to all industry domains (OSHA-KR Art 36/57 statutory requirement).
> `asset-integrity` applies to equipment-intensive industries where OSHA-KR Art 38 statutory inspection obligations exist — not applicable to GxP pharma/food/cosmetics (batch-quality focus) or logistics/biotech/waste (non-heavy-equipment).
> `contractor-safety` and `occupational-health` apply to TAR/Major-Turnaround surge scenarios across chemical, gas, and heavy industry domains (event-triggered, not fixed columns).
>
> **Industry domains (Tier 2, columns) = matrix coordinators.** They dispatch to functional services (Tier 1, rows) for cross-cutting concerns. [Learn more →](docs/_shared/domain-classification-guide.md)

---

## 📚 Key Documents

### Getting Started (for all users)
| Document | Purpose |
|----------|---------|
| **[Tutorial](docs/_shared/tutorial.md)** | Onboarding tutorial |
| **[User Scenarios](docs/_shared/user-scenarios.md)** | 5 real-world walkthroughs |
| **[User Guide](docs/_shared/user-guide.md)** | Domain selection + dispatch patterns |
| **[Domain Classification Guide](docs/_shared/domain-classification-guide.md)** | 3-tier classification + matrix dispatch |

### Architecture & Design
| Document | Purpose |
|----------|---------|
| [Architecture Overview](docs/_meta/architecture-overview.md) | 30-domain system architecture (8 functional + 22 industry) |
| [Domain Onboarding Guide](docs/_shared/domain-onboarding-guide.md) | 11-step SOP for adding new domains + Active Domains Registry |
| [Reference Workflow Pattern](docs/_shared/reference-workflow-pattern.md) | Reference workflow design (10 applications) |

### Integration
| Document | Purpose |
|----------|---------|
| [MCP Integration Guide](docs/_shared/mcp-integration-guide.md) | Korean legislation MCP server connection |

### Domain Scope Documents
| Domain | Scope |
|--------|-------|
| Functional | [MSDS](docs/domains/functional/msds/scope.md) · [Training](docs/domains/functional/training/scope.md) |
| GxP & Healthcare | [GMP](docs/domains/industry/gmp/scope.md) · [GDP](docs/domains/industry/gdp/scope.md) · [GLP](docs/domains/industry/glp/scope.md) · [GCP](docs/domains/industry/gcp/scope.md) · [GVP](docs/domains/industry/gvp/scope.md) · [meddevice](docs/domains/industry/meddevice/scope.md) · [food](docs/domains/industry/food/scope.md) · [cosmetics](docs/domains/industry/cosmetics/scope.md) |
| EHS & Heavy Industry | [ehsconst](docs/domains/industry/ehsconst/scope.md) · [ehschem](docs/domains/industry/ehschem/scope.md) · [gasterm](docs/domains/industry/gasterm/scope.md) · [powergen](docs/domains/industry/powergen/scope.md) · [shipbuilding](docs/domains/industry/shipbuilding/scope.md) · [steelmaking](docs/domains/industry/steelmaking/scope.md) |
| Advanced Tech & Infrastructure | [semicon](docs/domains/industry/semicon/scope.md) · [battery](docs/domains/industry/battery/scope.md) · [datacenter](docs/domains/industry/datacenter/scope.md) · [logistics](docs/domains/industry/logistics/scope.md) · [railway](docs/domains/industry/railway/scope.md) · [waste](docs/domains/industry/waste/scope.md) · [defense](docs/domains/industry/defense/scope.md) · [biotech](docs/domains/industry/biotech/scope.md) |

---

## Quick Start

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Bun** | `>= 1.0.0` — install from [bun.sh](https://bun.sh) |
| **AI tool** | Claude Code CLI or Gemini CLI |
| **API keys** (2) | Korea National Legal Information Center OC key + GitHub PAT (optional — see Step 2) |

### Step 1 — Clone & Install

```bash
git clone <repo-url> && cd safety_os
cp .env.sample .env              # Copy environment variable template
cd scripts && bun install         # Install script dependencies
cd ..
```

### Step 2 — Configure `.env`

Open `.env` and fill in the key. It is **free** — no paid plan required.

```env
# 1) Korea National Legal Information Center Open API OC key
#    → https://www.law.go.kr/LSO/openApi/openApiOcPage.do
#    → Required: enables real-time Korean law queries via the k-law skill —
#      the sole live statute source for Safety OS agents
#    → OC signup approval takes 1-2 business days; request the key before starting
LAW_API_OC=your_oc_key_here
```

| Key | Required? | What it enables |
|-----|:---------:|-----------------|
| `LAW_API_OC` | **Yes** | Real-time Korean legislation API via the k-law skill (statute lists, revision history, article interpretation) |

> `GITHUB_TOKEN` was only used by the removed `legalize_kr` MCP server (precedent search); the block was removed from `.env.sample` on 2026-08-26. Existing users may drop it from `.env`.

### Step 3 — Verify Installation

```bash
bun scripts/co-safety/safety-audit.ts              # 640+ files, 0 errors
```

### Step 4 — Start Using with AI Tools

Open this project directory in Claude Code or Gemini CLI. The `.mcp.json` file is auto-detected — **1 MCP server starts automatically**, providing Korean regulatory index data:

| MCP Server | Tools | Purpose |
|------------|-------|---------|
| `kr_safety` | 5 tools | Korean safety regulations search (OSHA-KR, SAPA, CCA), compliance gap analysis |

Statute content queries go through the `k-law` skill (MoLeg Open API). No additional MCP configuration needed — just start chatting with your AI agent.

> **Minimum viable setup**: Clone → `bun install` in `scripts/` → set `LAW_API_OC` → done.

---

## Advanced Usage

### Rule-Based Skills (executable TypeScript)

```bash
bun skills/gmp-qrm/fmea-scoring.ts                # FMEA risk scoring (GMP QRM)
bun skills/ghs-classifier/ghs-classifier.ts       # GHS hazard classification
bun skills/fall-hazard-assessor/fall-hazard-assessor.ts  # Fall hazard assessment (construction)
```

Domain and workflow skills are indexed in [`skills/SKILLS.md`](skills/SKILLS.md) — 46 domain skills (one planner/analyzer per hazard scenario), 10 workflow skills (permit-to-work, HAZOP, RCA, …), plus the fleet process/quality skills.

### Test Suites

```bash
bun scripts/co-safety/test-domain-scenarios.ts                # 5 real-world scenarios (56 checks)
bun scripts/co-safety/test-cross-domain-integration.ts        # cross-domain integrity (8 checks)
```

### Sync Pipeline (commit + push + PR)

```bash
bun scripts/dev-sync.ts "feat: description of changes"
```

---

## Repository Structure

```
agents/domains/functional/     ← PSM, MSDS, Training agents
agents/domains/industry/       ← GxP (GMP/GDP/GLP/GCP/GVP), ehsconst, ehschem, gasterm, powergen, meddevice agents (22 industry domains)
workflows/domains/functional/  ← cross-industry workflows
workflows/domains/industry/    ← industry-specific workflows
evidence-models/domains/       ← JSON schemas (functional/ + industry/)
skills/                        ← SKILL.md skills (46 domain + 10 workflow) + executable .ts planners
scripts/co-safety/             ← variant scripts (safety-audit, domain scaffolding, scenario tests)
workflows/emergency/           ← 9 cross-cutting emergency scenarios
workflows/daily/               ← 6 daily EHS workflows (under daily/manufacturing/)
workflows/compliance/          ← reserved for structured compliance checklists (not yet populated)
policies/                      ← SGM-approved safety policy documents (see policies/README.md)
docs/governance/               ← KPI definitions (LTIFR, Audit Pass Rate, Corrective Action Closure Rate)
regulations/KR/                ← Korean regulations (OSHA-KR, SAPA, MFDS, etc.) + canonical OSHA-KR.yaml/SAPA.yaml
regulations/international/     ← ICH, OECD, GHS
```

## Korean Regulatory Coverage

Pharmaceutical Affairs Act, Occupational Safety and Health Act (OSHA-KR), Serious Accidents Punishment Act (SAPA), K-REACH (ARECS), GHS Rev 9, ICH E6(R3)/E2 series, OECD GLP (MAD), PIC/S GDP, Construction Technology Promotion Act, High-Pressure Gas Safety Control Act, Electric Utility Act, Chemicals Control Act (CCA), Clean Air & Water Quality Conservation Acts, Medical Device Act.

## Agent Team and Skills

A 45-agent roster (see `AGENTS.md` and `variant.json`) organized by the matrix: PM orchestration, functional-domain agents (PSM, MSDS, Training), 22 industry-domain agents (GxP + EHS/heavy industry + advanced manufacturing/infrastructure), and platform agents (architecture, QA, DevOps, security, i18n, public data).

Skills inventory (auto-generated index: [`skills/SKILLS.md`](skills/SKILLS.md)):

- **46 domain skills** — one planner/analyzer per hazard scenario (e.g. `arc-flash-analyzer`, `gas-dispersion-analyzer`, `ess-fire-risk-assessor`, `sae-causality-assessor`, `gmp-qrm`, `psm-loto`, `tar-planning`)
- **10 workflow skills** — permit-to-work, risk-assessment, hazop-analysis, emergency-response, root-cause-analysis, contractor-onboarding, compliance-gap, audit-preparation, asset-integrity-check, tool-box-meeting
- **Fleet skills** — process (sync, gateguard, lifecycle managers, meeting-facilitation), quality (i18n-audit, accessibility-audit), implementation (documentation-writing, api-documentation), KR public data (k-dart, k-law, k-ecos, k-kosis, k-krx, k-opendata), contract gate (zod-contract-gate)

Three domain skills ship executable TypeScript (rule-based scoring/classification): `gmp-qrm/fmea-scoring.ts`, `ghs-classifier/ghs-classifier.ts`, `fall-hazard-assessor/fall-hazard-assessor.ts` (the k-ecos skill additionally carries its fetch/verify helper scripts).

## Automation and Scripts

Core scripts mirror `templates/common` in `scripts/` (registry: [`scripts/SCRIPTS.md`](scripts/SCRIPTS.md)); variant scripts live in [`scripts/co-safety/`](scripts/co-safety/SCRIPTS.md):

- `safety-audit.ts` — Safety OS validator: workflows schema, regulation freshness (90-day window), registry migration tracking (640+ files)
- `new-domain.ts` / `scaffold-industry.ts` — 11-step domain onboarding scaffolding (v1.1.0: input validation + overwrite guard)
- `risk-register-rollup.ts` — cross-domain risk register aggregation (v1.0.1: audit trail guard)
- `training-ingest.ts` — training-record ingestion
- `start-mcp.ts` — kr_safety MCP server launcher (see `.mcp.json`)
- `test-domain-scenarios.ts` / `test-cross-domain-integration.ts` — 5 real-world scenarios (56 checks) + cross-domain integrity (8 checks)

## Testing and CI

Two workflows in `.github/workflows/`:

| Workflow | Jobs |
|----------|------|
| `ci.yml` (fleet parity) | Documentation Audit (`bun scripts/audit.ts`) · Dependency Audit · Secret Scan (gitleaks) · Unit Tests (`bun scripts/test-runner.ts all`, + declared-only OS leg) |
| `safety-audit.yml` (Safety OS Audit) | Branch-name validation · `bun scripts/co-safety/safety-audit.ts` + scope-doc coverage check · scenario test suite — runs on every PR and push to `main` |

Locally: the scenario and integration suites under `scripts/co-safety/test-*.ts`, plus the profile suites (`test-chemical-handling-profile.ts`, `test-pharma-general-profile.ts`, `test-runtime-tools.ts`).

## Documentation Map

Curated reading lists live in [Key Documents](#-key-documents) above; this map shows where things live in the tree:

| Area | Where |
|------|-------|
| Project context & rules | [docs/context.md](docs/context.md) (shared) · [docs/co-safety.context.md](docs/co-safety.context.md) (variant-specific) |
| Onboarding & usage | [docs/_shared/](docs/_shared/) (tutorial, user scenarios/guide, domain classification, MCP integration guide) · [docs/user-guide.md](docs/user-guide.md) ([한국어](docs/user-guide_ko.md)) |
| Domains | [docs/domains/](docs/domains/) — 30 domain scope documents under `functional/` and `industry/` (index table in [Key Documents](#-key-documents)) |
| Architecture & onboarding | [docs/_meta/architecture-overview.md](docs/_meta/architecture-overview.md) · [docs/_shared/domain-onboarding-guide.md](docs/_shared/domain-onboarding-guide.md) · [docs/_shared/reference-workflow-pattern.md](docs/_shared/reference-workflow-pattern.md) |
| Workflow & phases | [docs/phase-definitions.md](docs/phase-definitions.md) |
| Governance & records | [docs/adr/](docs/adr/) · [docs/decisions/](docs/decisions/) · [docs/governance/](docs/governance/) · [docs/lifecycle/](docs/lifecycle/) · [docs/evidence/](docs/evidence/) · [docs/security.md](docs/security.md) |
| Glossary | [docs/glossary/](docs/glossary/) |
| Countries & standards | [docs/countries/](docs/countries/) + [docs/country-profiles.md](docs/country-profiles.md) · [docs/standards/](docs/standards/) |
| Reports & designs | [docs/reports/](docs/reports/) · [docs/designs/](docs/designs/) |
| Registries & projections | [skills/SKILLS.md](skills/SKILLS.md) · [scripts/SCRIPTS.md](scripts/SCRIPTS.md) + [scripts/co-safety/SCRIPTS.md](scripts/co-safety/SCRIPTS.md) · [docs/VERSION_MANIFEST.md](docs/VERSION_MANIFEST.md) · [docs/skill-graph.md](docs/skill-graph.md) |

## What's New (2026-11)

- **Template sync v0.31.0** (2026-11-27) — 35 files delivered from the fleet template engine.
- **Project review remediation** (2026-11-12) — kr_safety MCP block restored in `.mcp.json`, Phase 4 restored in `docs/phase-definitions.md`, AGENTS.md §6 skill registry completed, `new-domain.ts` v1.1.0 (input validation + overwrite guard), `risk-register-rollup.ts` v1.0.1 (audit-trail guard). Spec: 2026-11-12-project-review-remediation-design.
- **Template sync v0.30.0** (2026-11-18) — 328-file delivery wave; graft registration retired (`.mcp.json` trail-only, 2026-11-08).
- **Meeting command fork declared** (2026-11-10) — co-safety meeting skill fork scope declared in SKILL.md (T-20261109-003).
- **Template sync v0.27.0** (2026-11-01) — 31 files.

## License

Safety OS is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). If you run a modified version of this software as a network service, you must make the complete corresponding source code available to users of that service.

## Disclaimer

This system provides workflow automation assistance only. Regulatory interpretation and final compliance decisions are the responsibility of qualified legal/EHS/GxP professionals.

*Last Updated: 2026-11-30*
