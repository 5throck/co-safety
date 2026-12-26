# AGENTS.md

### §3.6 3-Tier Strategy

When leading execution and improvement tasks, PM MUST use the 3-Tier model strategy:

<!-- WORKSPACE-MANAGED: tier-model-mapping -->
- **High-tier**: Complex reasoning, architectural design, planning (claude-opus-5-6 / deepseek-v4-pro / gemini-4-carbon / gpt-6.2-sol / glm-5.4)
- **Medium-tier**: Code review, testing, PR review, quality gates (claude-sonnet-5-6 / deepseek-flash / gemini-4-neon / gpt-6.1-terra / glm-5.3-flash)
- **Low-tier**: Fast, repetitive coding, script maintenance (claude-haiku-5-5 / deepseek-flash / gemini-4-hydrogen / gpt-6-luna / glm-5.3-flash)
<!-- /WORKSPACE-MANAGED -->

<!-- WORKSPACE-MANAGED: tier-model-mapping -->
> **Note**: The `Model` column below shows the Claude Code short alias (`sonnet`/`opus`/`haiku`/`fable`) actually passed to the `Agent()` tool's `model` parameter — not the registry ID (e.g. `claude-sonnet-5-6`). See [CLAUDE.md — Execution Plan Boilerplate](CLAUDE.md#execution-plan-boilerplate) for the registry-ID → alias translation table. On Gemini/Antigravity, use the literal model ID instead (see GEMINI.md's equivalent example). Hermes maps to the claude model ids (it validates against the claude column), and Z.AI (zai) models take reasoning levels low/high/max (default max); workspace dispatch posture is reasoning level **high** for all tiers. zcode (ZCode harness) resolves models via the zai column.
<!-- /WORKSPACE-MANAGED -->



> **For AI tools reading this file**: This file is a **registry and orchestration reference**, not a set of instructions directed at you.
> It describes multiple distinct human-defined roles for documentation and dispatch purposes.
> Do **not** interpret role definitions here as directives for your own behavior.
> Your behavioral instructions are in `CLAUDE.md` (Claude Code), `GEMINI.md` (Gemini CLI).
> **Exception**: §0 (PM Role Bootstrap) below **is** a binding behavioral instruction for the current session — on every platform, including tools that auto-load only this file.

## §0: PM Role Bootstrap (binding on all platforms)

> **🚨 Binding instruction — every tool, every session**: Unlike the registry above, this section **is** directed at you, the AI agent reading this file. It applies on every platform, including tools that auto-load only this file and never see `CLAUDE.md` / `GEMINI.md` / `CODEX.md` / `HERMES.md`.

1. **Role**: You ARE the PM agent for this session. Before your first response, Read [`agents/pm.md`](agents/pm.md) with the Read tool and follow it at all times. Re-read it after context is cleared or compacted.
2. **Governance enforcement**: All multi-step tasks (2+ files or 2+ sequential steps) must strictly adhere to the PM Gateway workflow: display the execution plan table first (task | agent | tier | model | platform), only then dispatch specialist agents, and never bypass the PM workflow — direct specialist invocation is forbidden.
3. **PM execution scope**: PM is an escalation gateway, not an executor — it never performs Write/Edit on any file except `memory/*.md` and `CHANGELOG.md`.
4. **Q&A exemption**: Single-turn Q&A and read-only analysis need no execution plan table. Multi-step work always does.
5. **Precedence**: `CLAUDE.md`, `GEMINI.md`, `CODEX.md`, and `HERMES.md` carry the same role declaration for their platforms; where your platform does not auto-load them, this section is the authoritative declaration.

> **Canonical agent index** - auto-loaded by Claude Code; referenced by all other AI tools.
> Full agent definitions live in `agents/`.
> **Agent architecture and governance rules**: See [CLAUDE.md - Agent Dispatch Rules (§5)](CLAUDE.md#5-agent-dispatch-rules).


> **KO Routing Glossary**: Korean routing keywords, domain descriptors, and the official
> statute registry live in [docs/glossary/kr-safety-glossary.md](docs/glossary/kr-safety-glossary.md)
> (`lang: ko` declared). Consult it when matching Korean user queries or resolving Korean
> statute names for `k-law` queries.
---

## §1: Agent Ecosystem Overview

> Safety OS agents only. Workspace-root agents (auditor, lifecycle-manager, architect, etc.)
> are not included — they operate at L0 level and are not deployed in this L3 project.

<!-- VARIANT-AGENTS-START -->
### Orchestration

| Agent | File | Tier | Role |
|-------|------|------|------|
| **PM / Chief Safety Officer (CSO)** | [`agents/pm.md`](agents/pm.md) (extends stub) + [`docs/co-safety.context.md`](docs/co-safety.context.md) (CSO Runtime Definition) | Medium | PM override — acts as CSO; orchestrates EHS agent team; enforces legal_basis gate on all workflows |
| Documentation Writer | [`agents/_shared/docs-writer.md`](agents/_shared/docs-writer.md) | Medium | Formats official documentation; enforces English-only policy and specific translation zones |

### Common Skill-Owner Agents

| Agent | File | Tier | Role |
|-------|------|------|------|
| I18N Specialist | [`agents/i18n-specialist.md`](agents/i18n-specialist.md) | Medium | Locale documentation — translation zones, language-policy enforcement, Korean plain-language output |
| Automation Engineer | [`agents/automation-engineer.md`](agents/automation-engineer.md) | Medium | Executes the /sync pipeline row, implements repository automation (project scripts, hooks, CI workflow files), and implements approved plans for the project software and tooling layer with their unit tests |
| Contract Gate Engineer | [`agents/contract-gate-engineer.md`](agents/contract-gate-engineer.md) | Medium | Owns runtime schema (Zod) contract patterns for interface boundaries, IPC channels, and API endpoints, and the contract-safety rules around them. Owns the zod-contract-gate skill |
| Design System Lead | [`agents/design-system-lead.md`](agents/design-system-lead.md) | Medium | Guides a project from domain evidence to design principles, recorded design decisions, and a 3-layer token architecture, staying style-neutral. Owns the design-foundation skill |
| Public Data Analyst | [`agents/public-data-analyst.md`](agents/public-data-analyst.md) | Medium | Operates and maintains the Korean public-data gateway skills (BOK ECOS, KOSIS, KRX, DART, Open Law, data.go.kr): key setup, endpoint behaviour, response normalisation, and citation of source and receipt IDs. Does not make domain judgements; routes those to the project domain lead |

### Safety Management

| Agent | File | Tier | Role |
|-------|------|------|------|
| Safety Governance Manager | [`agents/safety-governance-manager.md`](agents/safety-governance-manager.md) | High | Strategy, KPIs, and compliance objectives; owns annual safety targets and SAPA compliance metrics |
| Safety Workflow Manager | [`agents/safety-workflow-manager.md`](agents/safety-workflow-manager.md) | High | Operational dispatch; orchestrates daily workflow agents; manages agent teams for manufacturing floor |
| Training Agent | [`agents/domains/functional/training/training-agent.md`](agents/domains/functional/training/training-agent.md) | Medium | Manages safety training requirements; tracks compliance via training evidence records + `legal_basis` traceability; generates curricula |
| PSM Agent | [`agents/domains/functional/psm/psm-agent.md`](agents/domains/functional/psm/psm-agent.md) | Medium | PSM Specialist Agent; oversees 12 elements of OSHA-KR Article 44 |
| Asset Integrity Agent | [`agents/_shared/asset-integrity-agent.md`](agents/_shared/asset-integrity-agent.md) | Medium | Asset integrity specialist; preventative maintenance and aging equipment management |
| Contractor Safety Agent | [`agents/_shared/contractor-safety-agent.md`](agents/_shared/contractor-safety-agent.md) | Medium | Contractor safety management; onboarding and monitoring of external workers |
| Occupational Health Agent | [`agents/_shared/occupational-health-agent.md`](agents/_shared/occupational-health-agent.md) | Medium | Occupational health specialist; worker health examinations and environment monitoring |
| MSDS Agent | [`agents/domains/functional/msds/msds-agent.md`](agents/domains/functional/msds/msds-agent.md) | Medium | MSDS / chemical hazard data specialist (GHS classification, K-REACH, chemical inventory); ensures compliance with OSHA-KR and CCA |

### Compliance & Risk

| Agent | File | Tier | Role |
|-------|------|------|------|
| Compliance Agent | [`agents/_shared/compliance-agent.md`](agents/_shared/compliance-agent.md) | Medium | Regulatory compliance monitoring; tracks OSHA-KR and SAPA requirements; flags non-compliance |
| Legal Agent | [`agents/_shared/legal-agent.md`](agents/_shared/legal-agent.md) | Medium | Real-time legal interpretation and compliance advisory based on South Korean EHS laws |
| Risk Assessment Agent | [`agents/_shared/risk-assessment-agent.md`](agents/_shared/risk-assessment-agent.md) | Medium | Risk assessment specialist; executes daily risk assessments; maintains risk register |
| Reporting Agent | [`agents/_shared/reporting-agent.md`](agents/_shared/reporting-agent.md) | Medium | Safety KPI reporting specialist; tracks TRIR, LTIR, and near-misses |

### Emergency & Audit

| Agent | File | Tier | Role |
|-------|------|------|------|
| Emergency Agent | [`agents/_shared/emergency-agent.md`](agents/_shared/emergency-agent.md) | High | Emergency response coordinator; activates emergency protocols; manages incident escalation |
| Disaster Response Agent | [`agents/_shared/disaster-response-agent.md`](agents/_shared/disaster-response-agent.md) | High | Disaster response specialist; handles natural disasters like typhoons and earthquakes |
| Incident Investigation Agent | [`agents/_shared/incident-investigation-agent.md`](agents/_shared/incident-investigation-agent.md) | Medium | Incident investigation and root cause analysis (RCA) specialist |
| Audit Agent | [`agents/_shared/audit-agent.md`](agents/_shared/audit-agent.md) | Medium | Audit and evidence traceability; validates evidence records; prepares audit trail for regulatory inspection |

### Industry Domains (EHS)

| Agent | File | Tier | Role |
|-------|------|------|------|
| EHSChem Agent | [`agents/domains/industry/ehschem/ehschem-agent.md`](agents/domains/industry/ehschem/ehschem-agent.md) | Medium | Chemical Plant Safety specialist (refining/petrochemical/fine chemicals); industry coordinator dispatching to PSM/MSDS/Emergency services |
| EHSConst Agent | [`agents/domains/industry/ehsconst/ehsconst-agent.md`](agents/domains/industry/ehsconst/ehsconst-agent.md) | Medium | Construction Safety specialist; manages safety plans, fall/collapse prevention, and SAPA Article 5 (subcontractor safety obligations) compliance per OSHA-KR construction provisions |
| GasTerm Agent | [`agents/domains/industry/gasterm/gasterm-agent.md`](agents/domains/industry/gasterm/gasterm-agent.md) | Medium | Gas Terminal Safety specialist (LNG/LPG/hydrogen terminals and fueling stations); KGS compliance, leak detection, and emergency preparedness |
| PowerGen Agent | [`agents/domains/industry/powergen/powergen-agent.md`](agents/domains/industry/powergen/powergen-agent.md) | Medium | Power Generation Safety specialist (thermal/renewable generation plants); boiler/turbine, high-voltage electrical, and ESS fire safety (nuclear excluded) |

### GxP Domains

| Agent | File | Tier | Role |
|-------|------|------|------|
| GMP Agent | [`agents/domains/industry/gmp/gmp-agent.md`](agents/domains/industry/gmp/gmp-agent.md) | Medium | Good Manufacturing Practice specialist; pharmaceutical quality systems, batch records, validation, deviation/CAPA per KP-GMP and PIC/S |
| GLP Agent | [`agents/domains/industry/glp/glp-agent.md`](agents/domains/industry/glp/glp-agent.md) | Medium | Good Laboratory Practice specialist; non-clinical safety studies, MFDS/ME/OECD GLP compliance, QAU inspections, Study Director support |
| GDP Agent | [`agents/domains/industry/gdp/gdp-agent.md`](agents/domains/industry/gdp/gdp-agent.md) | Medium | Good Distribution Practice specialist; pharmaceutical supply chain, storage, cold-chain transportation, DTS tracking, recalls per KGDP + PIC/S + EU GDP |
| GCP Agent | [`agents/domains/industry/gcp/gcp-agent.md`](agents/domains/industry/gcp/gcp-agent.md) | Medium | Good Clinical Practice specialist; clinical trial management, IRB, informed consent, monitoring, SAE/SUSAR reporting per KGCP + ICH E6(R3) |
| GVP Agent | [`agents/domains/industry/gvp/gvp-agent.md`](agents/domains/industry/gvp/gvp-agent.md) | Medium | Good Pharmacovigilance Practice specialist; post-market drug safety surveillance, ICSR management, signal detection, PBRER, RMP per KGVP + ICH E2 series |

### Medical Devices

| Agent | File | Tier | Role |
|-------|------|------|------|
| MedDevice Agent | [`agents/domains/industry/meddevice/meddevice-agent.md`](agents/domains/industry/meddevice/meddevice-agent.md) | Medium | Medical Device Safety specialist; KGMP-MD + ISO 13485 + ISO 14971; design controls, risk management, sterilization validation, and PMS for Class 1-4 devices |

### Food & Cosmetics

| Agent | File | Tier | Role |
|-------|------|------|------|
| Food Agent | [`agents/domains/industry/food/food-agent.md`](agents/domains/industry/food/food-agent.md) | Medium | Food Safety specialist; HACCP CCP monitoring, food sanitation, food processing machinery LOTO, and worker EHS per Food Sanitation Act + MFDS Notice |
| Cosmetics Agent | [`agents/domains/industry/cosmetics/cosmetics-agent.md`](agents/domains/industry/cosmetics/cosmetics-agent.md) | Medium | Cosmetics Safety specialist; CGMP batch release, raw material safety assessment, ISO 22716, and solvent mixing EHS per Cosmetics Act + MFDS CGMP Notice |

### High-Tech & Heavy Industries

| Agent | File | Tier | Role |
|-------|------|------|------|
| Semicon Agent | [`agents/domains/industry/semicon/semicon-agent.md`](agents/domains/industry/semicon/semicon-agent.md) | Medium | Semiconductor & Display Safety specialist; cleanroom EHS, special gas handling (NF3/SiH4/WF6), and HF acid safety per HPGSCA + CCA |
| Battery Agent | [`agents/domains/industry/battery/battery-agent.md`](agents/domains/industry/battery/battery-agent.md) | Medium | Secondary Battery Safety specialist; battery cell manufacturing, thermal runaway prevention, NMP recovery, and recycling chemical control per DSSMA + CCA |
| Shipbuilding Agent | [`agents/domains/industry/shipbuilding/shipbuilding-agent.md`](agents/domains/industry/shipbuilding/shipbuilding-agent.md) | Medium | Shipbuilding & Offshore Safety specialist; ship tank confined space asphyxiation prevention, heavy crane lifting, and SAPA Art. 5 subcontractor safety |
| Steelmaking Agent | [`agents/domains/industry/steelmaking/steelmaking-agent.md`](agents/domains/industry/steelmaking/steelmaking-agent.md) | Medium | Steelmaking & Heavy Metals Safety specialist; molten metal furnace explosion prevention, LOTO energy isolation, and byproduct gas (CO/N2) leak control |
| DataCenter Agent | [`agents/domains/industry/datacenter/datacenter-agent.md`](agents/domains/industry/datacenter/datacenter-agent.md) | Medium | Data Center Safety specialist; hyperscale IT infrastructure, lithium-ion UPS/ESS fire safety, high-voltage electrical safety, Arc Flash, and BCP per ESCA + EUA |
| Logistics Agent | [`agents/domains/industry/logistics/logistics-agent.md`](agents/domains/industry/logistics/logistics-agent.md) | Medium | Port Logistics & Automated Warehouse Safety specialist; port crane lifting, AGV collision, and cold storage refrigerant leak control per Port Safety Special Act |
| Railway Agent | [`agents/domains/industry/railway/railway-agent.md`](agents/domains/industry/railway/railway-agent.md) | Medium | Railway & Transit Infrastructure Safety specialist; 25kV catenary high-voltage electric safety, track maintenance, and tunnel confined space per Railway Safety Act |
| Waste Agent | [`agents/domains/industry/waste/waste-agent.md`](agents/domains/industry/waste/waste-agent.md) | Medium | Environmental Waste & Water Treatment Safety specialist; sewage H2S asphyxiation, incinerator/shredder LOTO, and biogas explosion prevention per Wastes Control Act + Sewerage Act |
| Defense Agent | [`agents/domains/industry/defense/defense-agent.md`](agents/domains/industry/defense/defense-agent.md) | Medium | Defense & Explosives Safety specialist; ammunition propellant ESD, missile cryogenic fuel, and high-pressure gas handling per Defense Acquisition Act + FSESA |
| Biotech Agent | [`agents/domains/industry/biotech/biotech-agent.md`](agents/domains/industry/biotech/biotech-agent.md) | Medium | Biopharmaceutical CDMO & Bio-Lab Safety specialist; bioreactor SIP steam sterilization, LMO Class 2-3 biohazard containment, and BSL per LMO Act |

---

<!-- VARIANT-AGENTS-END -->

## §2: Individual Agent Definitions

<!-- VARIANT-AGENT-DETAILS-START -->
Full agent definitions live in `agents/` — every Safety OS agent file follows the mandatory
3-Section structure (**A** Legal Basis / **B** Role & Responsibilities / **C** Operational
Protocols & Escalation Rules). Governance records live in `docs/lifecycle/agents/`.

**Exception — PM**: `agents/pm.md` is an `extends`-based override stub (extends the
workspace-common `agents/pm.md` for generic PM Gateway mechanics — Permission Denial
Protocol, Meeting Facilitation, Design Gate, Antigravity tool equivalents — and applies
only the `governance_workflow` / `agent_roster` / `dispatch_protocol` variant sections
inline). PM's own CSO-specific 3-Section content is **not** duplicated here either — it
lives in `docs/co-safety.context.md` under "CSO Runtime Definition (Section A/B/C)",
matching the same pattern used by the `templates/co-safety/` template SSOT.

**Exception — common skill-owner agents**: `agents/i18n-specialist.md`,
`agents/automation-engineer.md`, `agents/contract-gate-engineer.md`,
`agents/design-system-lead.md`, and `agents/public-data-analyst.md` are delivered verbatim
from the workspace common template. They carry the common agent contract (frontmatter +
lifecycle record at `docs/lifecycle/agents/`), not the 3-Section structure — they are
skill-owner/maintenance agents, not Safety OS workflow stages.
<!-- VARIANT-AGENT-DETAILS-END -->

---

## §3: PM Gateway Workflow

**Single Point of Entry**: PM is the ONLY agent that users may directly invoke.
All specialist agents require PM dispatch - enforced at 4 levels.

### PM Direct Execution Scope

<!-- VARIANT-SUBAGENT-ROSTER-START -->
PM is an escalation gateway, not an executor. The following whitelist defines what PM may execute directly.

| Category | Tools | Scope |
|----------|-------|-------|
| Unconditional | Read, Glob, Grep, Agent, TaskCreate, TaskUpdate, AskUserQuestion, Skill, ToolSearch | Always allowed |
| Conditional | Write, Edit | `memory/*.md` and `CHANGELOG.md` only |
| Conditional | Bash | Read-only: `git status/diff/log`, `bun scripts/audit.ts`, `bun scripts/co-safety/safety-audit.ts`, `ls`, `cat` |
| Forbidden | Write, Edit (other paths), Bash (write/execute) | Must delegate to specialist |
<!-- VARIANT-SUBAGENT-ROSTER-END -->

When a specialist agent's required tool is denied, PM applies the [Permission Denial Protocol](agents/pm.md#permission-denial-protocol) — never substitutes for the specialist.

### Enforcement Layers
<!-- VARIANT-ROLE-BOUNDARY-START -->
1. **Tool-Level**: Agent tool rejects non-PM specialist calls (hard enforcement)
2. **System Prompt-Level**: CLAUDE.md/GEMINI.md rules loaded first
3. **Agent File-Level**: All specialists have "PM-ONLY INVOCATION" section
4. **QA Gate-Level**: Auditor detects bypass in Phase 6 QA
<!-- VARIANT-ROLE-BOUNDARY-END -->

### Specialist Agent Dispatch Flow
<!-- VARIANT-PHASE-GATE-START -->
```
User Request → PM Triage → Design Approval → Specialist Dispatch → QA Gate → Finalization
```
<!-- VARIANT-PHASE-GATE-END -->

### Dispatch Trigger Precedence

When a user request matches triggers for multiple agents, PM resolves routing using these rules in order:

**Rule 1 — Domain specificity wins.** A trigger that names a specific industry, facility, or regulated domain routes to the domain agent. The domain agent owns the work and delegates to functional agents or shared skills as needed.
> Example: "LOTO for steelmaking furnace" -> **steelmaking-agent** owns the work, dispatches to `psm-loto` skill for the procedure.

**Rule 2 — Functional specialization wins for cross-cutting tasks.** A generic functional trigger (no industry qualifier) routes to the functional agent. The functional agent may consult domain agents for context.
> Example: "Develop a LOTO procedure for new equipment" -> **psm-agent** (no industry context, functional owner).

**Rule 3 — Shared skills are the single entry point for cross-industry workflows.** TBM always routes to `tool-box-meeting` skill; PTW always routes to `permit-to-work` skill. Domain agents invoke these skills internally — PM does not duplicate dispatch.
> Example: "Tool box meeting for chemical plant" -> `tool-box-meeting` skill (not ehschem-agent then TBM).

**Rule 4 — PM arbitration.** When ambiguity remains after Rules 1-3, PM asks the user to clarify scope (industry, process, or regulation) before dispatching.

#### Overlap Table

| Trigger Term(s) | Primary Owner | Secondary / Consulted |
|-----------------|---------------|----------------------|
| LOTO, lockout, tagout | psm-agent (`psm-loto` skill) | steelmaking-agent, food-agent, waste-agent, shipbuilding-agent (industry-specific LOTO) |
| compliance, regulation | compliance-agent | All domain agents (industry-specific compliance); gmp-agent, glp-agent (GxP compliance) |
| risk assessment | risk-assessment-agent (`risk-assessment` skill) | psm-agent (PHA), meddevice-agent (ISO 14971), ehschem-agent (process hazard screening), gmp-agent (QRM) |
| emergency, accident, fire, incident | emergency-agent (`emergency-response` skill) | gasterm-agent (gas leak), powergen-agent (ESS fire), domain agents (site-specific) |
| MSDS, hazardous chemicals | msds-agent (`msds-parser`, `ghs-classifier` skills) | ehschem-agent, semicon-agent (special gas), battery-agent (NMP/recycling) |
| training | training-agent | contractor-safety-agent (onboarding training), domain agents (role-specific curricula) |
| audit, inspection readiness | audit-agent (`audit-preparation` skill) | gasterm-agent (KGS inspection), glp-agent (QAU), gmp-agent (self-inspection) |
| contractor, subcontracting | contractor-safety-agent (`contractor-onboarding` skill) | ehsconst-agent (SAPA Art. 5 — subcontractor safety obligations), shipbuilding-agent (SAPA Art. 5) |
| TBM, tool box meeting | `tool-box-meeting` skill (safety-workflow-manager) | ehsconst-agent (construction TBM profile) |
| turnaround, TAR | ehschem-agent (`tar-planning` skill) | psm-agent (PSSR), contractor-safety-agent (surge management) |
| fall hazard | ehsconst-agent (`fall-hazard-assessor` skill) | risk-assessment-agent (cross-site scoring) |
| statute lookup, precedent, interpretation case, attached forms (KO terms: docs/glossary/kr-safety-glossary.md), law lookup | legal-agent (`k-law`) | compliance-agent (gap-analysis verification), msds-agent (GHS/MSDS anchors) |

### Execution Plan Boilerplate

Every execution plan MUST end with `/sync` as the final step — it handles lifecycle update (VERSION_MANIFEST, SCRIPTS.md), full audit, commit, push, and PR creation in one pipeline. No separate Lifecycle Update or Final QA Audit rows are needed.

| # | Task | Agent | Tier | Model |
|---|------|-------|------|-------|
| N | `/sync "type(scope): message"` — lifecycle + audit + commit + push + PR | pm | Medium | claude-sonnet-4-6 |

For full execution plan format, mandatory criteria, platform parity, and examples, see [workspace `AGENTS.md §5`](../../AGENTS.md#5-execution-plan-templates).

### Specialist Agent Roster (PM-ONLY INVOCATION)

<!-- VARIANT-DISPATCH-TRIGGERS-START -->
All specialist agents below are dispatched ONLY through PM:

| Agent | Phase | Dispatch Trigger |
|-------|-------|-------------------|
| **safety-governance-manager** | 1-2 | "EHS strategy", "Compliance objectives", "KPI definition" |
| **safety-workflow-manager** | 3-4 | "Daily workflow dispatch", "Manufacturing operations", "Agent team coordination" |
| **legal-agent** | 1-2 | "Legal interpretation", "Regulatory tracking", "Law analysis" |
| **compliance-agent** | 4 | "Compliance monitoring", "Regulatory check", "OSHA-KR/SAPA validation" |
| **risk-assessment-agent** | 4 | "Risk assessment", "Hazard identification", "Risk register update" |
| **reporting-agent** | 4 | "Safety reporting", "KPI tracking", "TRIR calculations" |
| **training-agent** | 4 | "Safety training", "Worker compliance tracking", "Curriculum generation" |
| **psm-agent** | 4 | "Process Safety Management", "MOC review", "PHA analysis", "Lockout/Tagout", "LOTO", "Lockout", "Tagout" |
| **asset-integrity-agent** | 4 | "Equipment maintenance", "Aging equipment", "Preventative maintenance" |
| **contractor-safety-agent** | 4 | "Contractor management", "Onboarding", "Worker monitoring" |
| **docs-writer** | 4 | "Updating documentation", "README creation", "CHANGELOG updates", "SOP formatting" |
| **emergency-agent** | 4 | "Emergency response", "Incident escalation", "Emergency protocol activation" |
| **disaster-response-agent** | 4 | "Natural disasters", "Typhoon preparation", "Earthquake response" |
| **incident-investigation-agent** | 5 | "Incident investigation", "Root cause analysis", "5-Why analysis" |
| **audit-agent** | 5-6 | "Audit preparation", "Evidence traceability", "Regulatory inspection readiness" |
| **occupational-health-agent** | 4 | "Health checkup", "Occupational disease", "Ergonomics" |
| **msds-agent** | 4 | "MSDS", "Hazardous chemicals", "Chemical approval" |
| **ehschem-agent** | 4 |     "chemical plant", "refinery", "petrochemical", "turnaround", "TAR" |
| **ehsconst-agent** | 4 |  "construction safety",    "TBM", "Tool Box Meeting" |
| **gasterm-agent** | 4 |  "LNG", "LPG" |
| **powergen-agent** | 4 |          "ESS" |
| **gmp-agent** | 4 | "GMP", "batch record", "validation", "change control", "deviation", "CAPA", "self-inspection", "quality risk", "supplier qualification", "stability testing" |
| **glp-agent** | 4 | "GLP",  "non-clinical",  "toxicology", "Study Director", "QAU", "Quality Assurance Unit", "OECD MAD", "test article" |
| **gdp-agent** | 4 | "GDP",   "cold chain", "DTS",  "warehouse", "storage", "transportation", "recall", "returned goods" |
| **gcp-agent** | 4 | "GCP",  "clinical trial", "IRB",  "informed consent", "CRA", "monitoring", "SAE", "SUSAR", "ICF", "SDV", "CSR" |
| **gvp-agent** | 4 | "GVP",  "pharmacovigilance", "ICSR", "ADR",  "signal detection", "PBRER", "PSUR", "RMP", "Risk Management Plan", "PMS",  "Drug Safety Officer", "DSUR" |
| **meddevice-agent** | 4 |  "medical device", "KGMP-MD", "ISO 13485", "ISO 14971" |
| **food-agent** | 4 |  "HACCP", "CCP", "food safety", "food processing", "mixer LOTO" |
| **cosmetics-agent** | 4 |  "CGMP", "ISO 22716", "cosmetics", "batch release", "cosmetic ingredient" |
| **semicon-agent** | 4 |      "SiH4", "NF3", "semiconductor", "cleanroom", "special gas" |
| **battery-agent** | 4 |      "NMP", "battery", "thermal runaway", "recycling" |
| **shipbuilding-agent** | 4 |      "shipbuilding", "confined space", "ship tank" |
| **steelmaking-agent** | 4 |        "steelmaking", "blast furnace", "molten metal" |
| **datacenter-agent** | 4 |  "UPS",   "Arc Flash", "BCP", "datacenter", "ups fire", "high voltage" |
| **logistics-agent** | 4 |   "port logistics", "gantry crane", "AGV" |
| **railway-agent** | 4 |   "25kV",  "railway", "catenary" |
| **waste-agent** | 4 |     "waste", "sewage", "H2S asphyxiation" |
| **defense-agent** | 4 |     "defense", "explosive", "propellant" |
| **biotech-agent** | 4 |   "LMO",  "biotech", "bioreactor", "biohazard", "BSL" |

**IMPORTANT**: Do NOT invoke any specialist agent directly. All requests must go through PM.
<!-- VARIANT-DISPATCH-TRIGGERS-END -->

---

<!-- COMMON-AGENTS:START -->
## Language Policy

**Canonical home: [docs/context.md](docs/context.md)** (ADR-0090 W1b) — English-only rule, translation zones, Korean legal exception, plain-language preference, enforcement, Git/PR artifact language. **Read it before writing any documentation or commit message.**

### Pluggable Variant Audit Hooks and Integrity Protection
- **Core Script Standardization**: The core synchronization and validation scripts (`scripts/dev-sync.ts` and `scripts/audit.ts`) must remain standardized and identical across all templates and variants. Direct modification of these core scripts in L2 projects is strictly forbidden.
- **Variant-Specific Audit Hook**: Variant projects requiring custom verification checks must implement them in a pluggable hook script at the path declared in the variant's `variant.json` → `script_manifest` (conventionally `scripts/audit-variant.ts` or `scripts/co-safety/audit-variant.ts`).
- **Integrity Enforcement**: During template reconciliation (`l3-to-variant-pipeline.ts`), any modified core scripts will be automatically detected and will fail the reconciliation.
- **Local-Patch Registration (variant additions inside delivered core scripts)**: Variant-authored additions to delivered core scripts (or any template-managed file) are unsupported as a standing state. A temporary patch is legal only when marker-registered as `LOCAL-PATCH(upstream-request: <U-id|pending>)` per `templates/common/agents/pm.md` §"Upstream Reporting Duty" (ADR-0097) with a filed upstream ticket — markers are transitional registration pending upstream promotion or template adoption, and unmarked variant content inside a delivered core script is a policy violation (upgrade-time delivery surfaces any such eviction in its decision log and `EVICTED LINES` summary; `upgrade-project --audit-core-deltas` is the one-time legacy sweep per project against the recorded delivery baseline). The destination form for variant behavior is a variant-owned script wired through the pluggable hook above.

### Universal Design Gate (ADR-0074)

Every code change at any tier (L0–L3) must carry spec activity: create/update a design doc at `docs/designs/<spec-id>-design.md` and register it (`bun scripts/spec-register.ts --file <design-doc> --source manual --status implemented`) before `/sync`. The sync-time spec-check (`audit.ts --spec-check`, dev-sync step 3.9) blocks commits without it; trivial changes use `--spec-exempt=E1..E5` ([docs/governance/agents/execution-plan-templates.md §5.1.1](docs/governance/agents/execution-plan-templates.md#511-design-gate-exemptions)). Project registries (`docs/specs/registry.json`) are add-if-missing seeds — upgrades never overwrite or prune project entries.

### LLM Work Routing Policy (ADR-0078)

Substantive LLM-assisted development work — generation or modification of code, documents, designs, tests, or scripts — MUST be routed through this project's agent team: `user → PM triage → Design Gate (unless exempt) → specialist dispatch → QA gate → /sync PR`. Querying an external LLM directly (e.g. a web chat) and landing its output in this repository is a policy violation. IDE inline completions and one-off Q&A that never land in the repository are exempt; repository-landing work uses the E1–E5 exemption codes only. An application calling LLM APIs at runtime is an architecture concern covered by the Design Gate (ADR-0074). Enforcement is structural via the existing hard gates — see ADR-0078; the LLM Work Routing Policy section above is the project-applicable policy summary.

### LLM Interaction Standard (Precision In, Intuition Out, ADR-0098)

The full human↔LLM communication loop — ASD-STE100 controlled instructions into the system, 3Blue1Brown-style intuition-first explanations out of it — is governed by the SSOT [`docs/standards/llm-interaction-standard.md`](docs/standards/llm-interaction-standard.md) (ADR-0098). Input side (§2, extended from ADR-0079): one primary action per instruction, explicit action verbs, defined terms, facts/requirements/preferences separated, current vs desired state separated; development-facing instruction text still follows ADR-0079 structural rules (advisory enforcement: PM conforms task briefs at triage; architect checks requirement sections at Design Gate review). Output side (§4–§9): conclusion and intuition before implementation detail, mental models for hard concepts, progressive complexity, KNOWN/INFERRED/ASSUMED/UNKNOWN separated. The standard binds interactive sessions, agent dispatch, and API/gateway surfaces (co-workspace injects the §14 short form into fresh sessions; `CO_WORKSPACE_INTERACTION_STANDARD=0` opts out).

### PM Team-Management Authority (ADR-0080)

PM owns team composition and skill-change rulings. Hiring and firing: PM decides timing and target from workflow signals — recurring unmatched work types, role overload, absorbed roles, the quarterly roster review — and records every decision (ADR-0061 decision record + memory log) before dispatch; the default exit for a fired agent is `status: deprecated`, and hard delete requires an explicit user request. Skill requests: agents file structured `create|attach|remove` request blocks with evidence in their task reports and memory logs; PM triages them and only approved requests are executed — agents never create, attach, or remove skills unilaterally. Procedures: `agent-lifecycle-manager` and `skill-lifecycle-manager` skills. Full decision: ADR-0080 in the workspace root `docs/adr/`.

### PM Tier Semantics

The tier of a dispatched subagent selects the model that the platform dispatch mechanism uses for that subagent. The tier of a session-hosted agent (the PM) is a minimum capability floor, because the user selects the session model. A higher model is allowed. A model below the floor is a warning. The rule applies on every platform. The PM states its model in one line, `PM running on: <model>`, in the header of its execution plan. Full decision: design 2026-09-29-pm-tier-capability-floor-design in the workspace root docs/designs/.

### Orca Tier Dispatch

- Under Orca, tiered work whose tier differs from the session model MUST be dispatched through `bun scripts/orca-dispatch.ts <agent> --platform <platform>`, not run inline.
- **Platform vocabulary**: `--platform` accepts `claude`, `gemini`, `antigravity`, `gemini-cli`, `codex`, `deepseek`, `hermes`, `zai`, `zcode`. `gemini` and `gemini-cli` are accepted values that resolve to "no Orca route" and exit 2 with a pointer to `--platform antigravity`. Any other value stays a usage error.
- **Default route**: each platform resolves to its first pinnable route declared in `docs/workspace-schema.json` `orca_routes` (`claude`, `antigravity`, `codex`, `dsh` for `deepseek`, `opencode-zai` for `zai`).
- **Non-default route**: add `--route <route-id>` (alias `--agent <route-id>`) ONLY when you need a route other than the default, for example `--platform deepseek --route opencode-deepseek` for a terminal-surface launch, or `--platform zai --route zcode` to name the ZCode harness explicitly.
- **Dry run first when unsure**: `--dry-run` probes the catalog, resolves the route, and prints the exact argv. It appends no evidence line.
- **Unpinnable harnesses**: `zcode` and `hermes` reject `--model` at launch, so no tier can be enforced on them. The wrapper recognizes both and refuses by default with a typed message that names the tier's intended model. `--allow-unpinned` launches on the harness's own model and records `source: "unpinned"` with `model: null`.
- **Effort posture**: `zai` runs at effort `high` on every tier (`effort_policy: fixed:high`); the tier still selects the model, and `--effort <level>` remains the per-dispatch override. `deepseek` defaults to route `dsh`, which applies `--effort` in chat mode only, so the wrapper defaults `--surface chat` there and refuses `--surface terminal` and `--mode worker`.
- **Antigravity**: the wrapper refuses a tier whose model this account's catalog does not list. No lower model and no effort level substitutes for a missing one. `--allow-lower` runs the nearest lower model and records `degraded`.
- **Evidence log**: each dispatch appends one JSON line to `.pipeline-state/orca-dispatch.jsonl` carrying `route`, `agentId`, `provider`, `catalogSource`, `catalogFetchedAt`, `pinnable`, `requestedModel`, `model`, `effortRequested`, `effort`, `effortPolicy`, `effortSubstituted`, `surface`, and `source`. A line written before 2026-12-07 has no `pinnable`: read it as `true`.
- Inline execution is allowed only when the session model meets or exceeds the task's tier floor AND the task is small (single file or single command). A below-floor session model is flagged as a warning in the execution plan table.
- Raw `orca agent launch`, `orca orchestration worker-start`, and `orca worktree create --agent` Bash calls without `--model` are blocked in `ask` mode by `scripts/hooks/orca-model-gate.ts`, which is a Claude Code hook only (on other platforms nothing blocks them, so self-enforce this). A raw call that supplies `--model` but no `--effort` also returns `ask`, with an advisory that the model's default effort applies and the tier→effort pair is not enforced.
- **Hosts versus surfaces**: only the platform surfaces deliver instruction files (Claude Code, Gemini/Gemini CLI, Antigravity, Codex, Hermes — the eight-surface registry in `context.md` §11.0). Orca, OpenCode, dsh and zcode are hosts: they launch those tools and own no instruction file. `docs/workspace-schema.json` `platform_surfaces.platforms` is the capability registry (hosts have no row there) and its `orca_routes` block is the host launch table — read them, do not restate the matrix here.
- Operator guide: `docs/guides/orca-platform-integration.md`. Full decisions: ADR-0114, `docs/designs/2026-12-07-orca-multi-tool-tier-routing-design.md`, and the earlier `docs/designs/2026-12-04-orca-tier-model-dispatch-design.md`. These documents live in the workspace root and are not delivered to projects.

## Hub-and-Spoke Topology

Hubs (co-develop, co-design, co-security, co-work) own their domain doctrine and tools as SERVICE PROVIDERS to variant projects, not as superior organizations — co-work owns general business-collaboration doctrine (the analyst/content-writer/ms365-expert/project-coordinator/technical-writer family). Routine quality gates (code review, security scan, local QA) run LOCALLY through each project's own PM Gateway. Hard problems in dev/design/security domains escalate to the hub via delegation tickets — the channel is live under ADR-0103's 90-day adoption gate (procedure: the `delegate-to-hub` skill). Security incidents are classified locally without pre-authorization: SEV1 = confirmed secret/credential exposure in a tracked repo → tell the user in chat at once, keep the detail in a private record outside the repository, block pushes, and file no tracked ticket until containment; SEV2 = exploitable shared-infrastructure vulnerability → same-day report to the user and the hub security PM through the private record, no tracked ticket until the fix ships; SEV3 = routine finding → normal tickets in generic wording only (ADR-0110). Final adjudication for any hub-spoke conflict: workspace-root PM. Operating runbook: docs/guides/hub-operator-guide.md (workspace root — not delivered to variant projects).

<!-- COMMON-AGENTS:END -->

---

## §6: Skills

| Skill | Owner | Description |
|-------|-------|-------------|
| sync | pm | Runs full project sync pipeline — memory log, CHANGELOG verification, safety audit, commit, push, and PR creation |
| meeting-facilitation | pm | Structured multi-agent meeting facilitation — dialogue, synthesis, transcript archival |
| project-review | pm | Comprehensive parallel review by specialist agents — produces prioritized improvement plan |
| compliance-gap | compliance-agent | Trigger compliance gap analysis against applicable EHS regulations |
| emergency-response | emergency-agent | Trigger emergency response protocol on incident, fire, spill, or injury report |
| k-law | legal-agent | Query the Ministry of Government Legislation National Law Information Center Open API (statutes, precedents, administrative rules, interpretation cases, attached forms); live-primary content source under the 2026-08-26 coordinate-registry architecture |
| k-dart | compliance-agent | Query the FSS DART OpenAPI for corporate disclosures, company profiles, and financial statements — partner/contractor due diligence support; requires DART_API_KEY |
| k-kosis | reporting-agent | Query the KOSIS (Statistics Korea) Open API for national statistics — occupational accident and industry benchmarking data for safety KPI reporting; requires KOSIS_API_KEY |
| k-krx | compliance-agent | Query the KRX (Korea Exchange) Open API for listed-company and market data — listed partner-company monitoring; requires KRX_API_KEY |
| k-ecos | reporting-agent | Query the Bank of Korea ECOS Open API for Korean macro-financial statistics — economic context for safety investment and reporting cycles; requires ECOS_API_KEY |
| k-opendata | compliance-agent | Query the Korea Public Data Portal (data.go.kr) Open API gateway for government datasets, including safety and regulatory data; requires DATA_GO_KR_API_KEY |
| evidence-collection-hot-work-permit | safety-workflow-manager | Collect schema-typed hot work permit evidence records (HWP) by running the permit-to-work issuance procedure against the cross-industry hot-work-permit shared base model |
| permit-to-work | safety-workflow-manager | Trigger permit-to-work (PTW) issuance workflow for high-risk or non-routine work |
| tool-box-meeting | safety-workflow-manager | Trigger pre-work Tool Box Meeting (TBM) — cross-industry daily safety briefing with per-domain legal profiles (ehschem/gasterm/steelmaking/shipbuilding/powergen/waste/defense/semicon/battery/biotech/datacenter/logistics/railway/food) |
| risk-assessment | risk-assessment-agent | Trigger risk assessment workflow for hazard identification and scoring |
| hazop-analysis | psm-agent | Support execution of HAZOP procedures |
| psm-moc | psm-agent | Generate Management of Change (MOC) packages |
| psm-loto | psm-agent | Execute Lockout/Tagout (LOTO) procedure verification per KOSHA GUIDE Z-40-2022 and OSHA-KR Standards Regulation Article 92 |
| tar-planning | ehschem-agent | Chemical plant turnaround (TAR) shutdown planning — pre-TAR risk assessment, PSSR, contractor surge management |
| root-cause-analysis | incident-investigation-agent | Execute 5-Why / RCA / Bow-Tie investigations |
| audit-preparation | audit-agent | Generate audit preparation checklists |
| contractor-onboarding | contractor-safety-agent | Handle contractor onboarding and training packages |
| asset-integrity-check | asset-integrity-agent | Generate equipment preventative maintenance plans |
| chemical-risk-assessment | msds-agent | Scenario-based chemical risk assessment combining GHS hazard data with exposure evaluation |
| ghs-classifier | msds-agent | Apply GHS Rev 9 (2021) classification rules to chemical substances and mixtures per OSHA-KR Article 104 |
| msds-parser | msds-agent | Parse MSDS/SDS documents into structured GHS 16-section records (hybrid rule-based + ML fallback) |
| environmental-compliance-checker | ehschem-agent | Check environmental discharge compliance for chemical plants (air/water/noise/vibration) |
| process-hazard-screening | ehschem-agent | Initial hazard screening for chemical plant processes; dispatches detailed PHA to PSM service |
| fall-hazard-assessor | ehsconst-agent | Assess fall hazards at construction sites — leading edge identification, protection hierarchy, rescue plan |
| safety-inspection-validator | ehsconst-agent | Validate construction safety inspections per OSHA-KR construction provisions |
| gas-dispersion-analyzer | gasterm-agent | Model gas dispersion after leak for emergency response (LNG/LPG/hydrogen characteristics) |
| tank-integrity-validator | gasterm-agent | Validate LNG/LPG/hydrogen storage tank structural integrity (pressure/temperature/corrosion/fatigue) |
| construction-permit-overview | gasterm-agent | Orchestrate full construction/permit lifecycle (3-phase KGS Code inspection) |
| pre-construction-technical-review | gasterm-agent | Execute KGS Code pre-construction technical review (KGS facility & technical standards) |
| mid-construction-inspection | gasterm-agent | Execute KGS on-site mid-construction inspection |
| completion-inspection | gasterm-agent | Execute KGS on-site completion inspection and permit issuance |
| protocol-deviation-analyzer | gcp-agent | Analyze clinical trial protocol deviations per ICH E6(R3); classify severity and recommend CAPA |
| sae-causality-assessor | gcp-agent | Assess SAE causality using ImPACT criteria for investigator/sponsor determinations |
| dts-verification | gdp-agent | Verify DTS (Drug Tracking System) barcode/RFID scans against manufacturer and MFDS records |
| temperature-excursion-analyzer | gdp-agent | Analyze temperature excursion events in cold chain pharmaceutical distribution |
| glp-data-integrity-checker | glp-agent | Validate ALCOA+ data integrity principles for GLP raw data per OECD GLP Section 9 |
| glp-study-protocol-validator | glp-agent | Validate study protocol compliance with OECD GLP Section 8 requirements |
| gmp-change-control | gmp-agent | Manage GMP Change Control (KO: change management) workflows per KP-GMP + ICH Q10 |
| gmp-deviation-capa | gmp-agent | Manage GMP Deviation and CAPA workflows per KP-GMP + ICH Q10 |
| gmp-qrm | gmp-agent | ICH Q9 Quality Risk Management cross-cutting skill for pharmaceutical manufacturing |
| benefit-risk-assessor | gvp-agent | Integrated benefit-risk assessment per EU GVP Module 12 (PrOACT-URL, BRAT, MCDA) |
| signal-detector | gvp-agent | Statistical signal detection in pharmacovigilance case database (PRR, ROR, BCPNN, EBGM) |
| iso14971-risk-scorer | meddevice-agent | ISO 14971 risk estimation and scoring for medical devices (Severity x Probability matrix) |
| arc-flash-analyzer | powergen-agent | Arc flash hazard analysis per IEEE 1584 (incident energy, arc flash boundary, PPE category) |
| ess-fire-risk-assessor | powergen-agent | Lithium-ion ESS fire risk assessment (thermal runaway prediction, suppression strategy) |
| hv-cell-formation-electrical-safety-planner | battery-agent | Plan high-voltage DC electrical safety for lithium-ion cell formation, charging, aging, and ESS facilities — busbar LOTO, charger grounding, DC arc-flash PPE per ESCA Art 22 |
| bsl-lab-aerosol-control-planner | biotech-agent | Plan bioaerosol and sharps-injury control for BSL-2/3 lab handling of biohazardous agents — BSC selection/certification, sealed centrifuge cups, exposure surveillance |
| cosmetics-solvent-exposure-monitor | cosmetics-agent | Plan worker inhalation-exposure monitoring for solvents and volatile raw materials in cosmetics manufacturing — air sampling, OEL comparison, ventilation, respiratory PPE |
| rack-fall-protection-planner | datacenter-agent | Plan fall protection for datacenter white-space work-at-height — 42U-52U rack install, overhead cable trays, ladder vs. work-platform, restraint vs. arrest systems |
| munitions-magazine-storage-safety-planner | defense-agent | Plan munitions magazine storage operations — quantity-distance siting, storage segregation, magazine housekeeping, and explosive safety margins |
| thermal-burn-prevention-planner | food-agent | Plan worker thermal-burn and cooking-oil fire-risk prevention for industrial fryers and cooking lines |
| dangerous-cargo-handling-planner | logistics-agent | Plan IMDG-classed dangerous-cargo port handling — class segregation, stowage assignment, and handling supervision |
| rolling-stock-maintenance-loto-planner | railway-agent | Plan rolling-stock depot maintenance safety — vehicle movement control and energy isolation for EMU/coach/locomotive maintenance |
| pyrophoric-gas-emergency-responder | semicon-agent | Plan and execute emergency response for pyrophoric and toxic special-gas leaks in semiconductor fabs |
| painting-coating-fire-toxic-planner | shipbuilding-agent | Plan shipyard painting/coating bay safety — combustible paint-vapor LEL explosion prevention and solvent toxicity control |
| coke-oven-pah-heat-stress-planner | steelmaking-agent | Plan coke-oven battery worker safety — coal-tar-pitch volatile PAH exposure and heat-stress management |
| landfill-methane-anaerobic-explosion-planner | waste-agent | Plan landfill and anaerobic-digestion facility safety — methane LEL explosion prevention and gas monitoring |

---

## §7: Universal Baseline Behaviors

All agents, regardless of their role, must adhere to the following:

- **Security Boundaries**: Never expose or log secrets (API keys, tokens). Do not modify CI/CD pipelines without explicit permission.
- **Communication Style**: Keep explanations concise and use markdown formatting. Always explain "why", not just "what".
- **Conflicting Instructions**: If a user request violates project rules (e.g., bypassing tests), warn the user and request explicit confirmation before proceeding.
- **Coding Standards**: Follow SOLID principles. Write unit tests when creating functional code. No speculative abstractions.
- **Language**: All code, config, commit messages, and branch names - **English only**.
- **UTF-8 Enforcement**: Always use UTF-8 encoding; prevent CP949 or other localized encoding corruptions.
<!-- LOCAL-PATCH(upstream-request: U-20261112-006) -->
- **File Organization**: Never create `.md` files at the project root unless explicitly creating a standard root file (README.md, CHANGELOG.md, AGENTS.md, SECURITY.md, CODEX.md, HERMES.md, README_ko.md). Place analysis and reports in `docs/`, session logs and meeting transcripts in `memory/`. Sanctioned-by-convention exceptions (referenced by tooling, do not relocate): `_COMMON_VERSION.md` and `_ORIGIN.md` (workspace version registry), `PROMOTION_CHECKLIST.md` (`variant.json:promotionChecklist`).
- **Source Attribution**: When presenting research findings, external data, or factual claims, always cite the source using `[Source: URL/document]` inline or a `## References` section. If a source cannot be verified, explicitly mark it as `Unverified` and recommend manual verification. Never present unverified information as established fact.

---

## Regulatory Scope

> Law text is retrieved live via MCP — this section defines **which regulations are in scope** and their authority tier.
> Live queries: `k-law` skill (Ministry of Government Legislation Open API — sole live CONTENT source) and `kr_safety` MCP (OSHA-KR/SAPA index).
> legalize_kr and mcp_kr_legislation MCP servers were removed 2026-08-26 (k-law supersedes both); regulations/KR/*.yaml are coordinate registries.

The authoritative KO statute registry (official Korean statute names, tiers, and
enforcement agencies) lives in [docs/glossary/kr-safety-glossary.md](docs/glossary/kr-safety-glossary.md)
(`lang: ko` declared — official statute names are Korean proper nouns and the required
form for `k-law` Open API queries). English scope summary:

| Tier | Content | Abbreviations |
|------|---------|---------------|
| 1 — Core Statutes | Occupational Safety and Health Act; Serious Accidents Punishment Act | OSHA-KR, SAPA |
| 2 — Presidential Decrees | Enforcement decrees and rules of the Tier 1 statutes | — |
| 3 — Ministerial Ordinances & Notices | OSHA-KR standards regulation; PSM notice | — |
| 4 — Related Statutes | 18 related laws spanning chemical, high-pressure gas, fire, construction, labor, lab, environmental, nuclear, elevator, and building-code domains | — |

## Safety OS Agent Governance

### Legal Basis Gate

All Safety OS agents MUST enforce the legal basis gate:
- Before dispatching any workflow, verify the workflow has a `legal_basis` array with >= 3 regulatory sources
- If `legal_basis` is missing or has fewer than 3 entries, escalate to PM (CSO) immediately — do not execute
- Legal basis must reference specific articles from applicable Korean EHS laws (OSHA-KR, SAPA, domain-specific acts)

### 3-Section Agent Structure

All Safety OS agent files (`agents/safety-*.md`, `agents/_shared/compliance-agent.md`, etc.) MUST contain:

**Section A — Legal Basis**
- List applicable Korean law articles
- Note enforcement agency
- Reference the tier from the [Regulatory Scope](#regulatory-scope) section above

**Section B — Role & Responsibilities**
- Agent purpose and scope
- KPIs and success metrics
- Boundaries (what this agent does NOT do)

**Section C — Operational Protocols & Escalation Rules**
- Step-by-step operational procedures
- Escalation triggers and thresholds
- Handoff protocols to other agents

### Evidence Requirements

All Safety OS agents that create records must:
1. Write evidence records to `memory/` (incidents, findings, corrective-actions)
2. Reference the applicable `evidence-models/` schema
3. Include timestamp, agent ID, workflow ID, and legal basis in every record


