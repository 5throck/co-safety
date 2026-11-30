---
sync_version: 1
translated_from_hash: 15c29a01aa5049e0d0e99827b86e58617e34be157a1143e5f3b924dc83229d75
lang: ko
lang_reason: source-material
---

# Safety OS — AI 기반 EHS/GxP 플랫폼

> 2-Tier 기능×산업 매트릭스 아키텍처 기반 대한민국 EHS/GxP 규정 준수 자동화
> 영문 가이드: [README.md](README.md)

---

## 📖 처음 오신 분들을 위해 — 여기서 시작하세요

> **처음이신가요?** 에이전트 팀과 워크플로우 활용법을 설명하는 핵심 문서들:

| # | 문서 | 학습 내용 |
|---|------|-----------|
| 1 | **[튜토리얼](docs/_shared/tutorial_ko.md)** | 온보딩 튜토리얼 — Safety OS 시작부터 끝까지 |
| 2 | **[사용자 시나리오](docs/_shared/user-scenarios_ko.md)** | 5개 실전 워크스루: 신규 화학물질 도입, 임상 SAE 보고, 건설 일일 안전, 의약품 냉장유통, 화학공장 정기보수 |
| 3 | **[사용자 가이드](docs/_shared/user-guide_ko.md)** | 올바른 도메인 선택과 에이전트 dispatch 패턴 (매트릭스 코디네이터) |
| 4 | **[도메인 분류 가이드](docs/_shared/domain-classification-guide_ko.md)** | 3-tier 체계 (기능/산업/공통) — 각 도메인이 담당하는 영역 |

---

## 수록 도메인 (30개)

### 기능 레이어 (Tier 1) — 산업 공통 방법론 및 데이터 서비스

| 도메인 | 커버리지 | 워크플로우 수 |
|--------|----------|-----------|
| `psm` | 공정안전관리 (OSHA 14요소) | 15 |
| `msds` | 화학물질 안전데이터 / GHS Rev 9 | 7 |
| `training` | 안전보건교육 관리 (OSHA-KR 제13/29/31/32/114조) | 8 |
| `risk-assessment` | 위험성평가 / OSHA-KR 제36조 (4M법법, JSA, MOC연동, 사후평가) | 5 |
| `incident-investigation` | 사고 조사 및 RCA / OSHA-KR 제57조 + SAPA 제5조 (5-Why, 보타이, CAPA) | 5 |
| `asset-integrity` | 설비 자산 무결성 및 예방 정비 / OSHA-KR 제38조 + KOSHA Guide M-155 | 4 |
| `contractor-safety` | 수급업체 안전관리 (TAR/대정수 인력 서지 시나리오) | 1 |
| `occupational-health` | 작업환경 보건 감시 (TAR/대정수 건강스크리닝) | 1 |

### 산업 레이어 (Tier 2) — 산업별 운영

| 도메인 | 적용 산업 | 워크플로우 |
|--------|-----------|------------|
| `gmp` | 의약품 제조 품질 | 10 |
| `gdp` | 의약품 유통 / GDP | 8 |
| `glp` | 비임상시험 / OECD GLP | 8 |
| `gcp` | 임상시험 관리 / ICH E6(R3) | 8 |
| `gvp` | 시판 후 약물감시 / ICH E2 | 8 |
| `ehsconst` | 건설안전 / SAPA 제5조 | 9 |
| `ehschem` | 화학공장 / 정유·석유화학·정밀화학 | 8 |
| `gasterm` | 가스터미널 / LNG·LPG·수소 | 12 |
| `powergen` | 발전설비 / 화력·신재생 (원자력 제외) | 8 |
| `meddevice` | 의료기기 / KGMP-MD·ISO 13485·ISO 14971 | 8 |
| `food` | 식품 / HACCP & 식품위생법 | 5 |
| `cosmetics` | 화장품 / CGMP & ISO 22716 | 6 |
| `semicon` | 반도체 및 디스플레이 / 클린룸 & 특수가스(NF3/SiH4/HF) | 5 |
| `battery` | 이차전지 및 폐배터리 리사이클링 / 열폭주 예방 & NMP 회수 | 5 |
| `shipbuilding` | 조선 및 해양 플랜트 / 선박 탱크 밀폐공간 & 대형 크레인 인양 | 3 |
| `steelmaking` | 철강 및 금속 제련 / 용광로 LOTO & 부생가스(CO) 누출 방지 | 3 |
| `datacenter` | 데이터센터 및 IT 인프라 / 리튬이온 UPS 화재 & 고전압 Arc Flash | 5 |
| `logistics` | 항만 물류 및 물류센터 / 크레인 인양 & AGV & 냉동창고 냉매가스 | 5 |
| `railway` | 철도 및 도시철도 / 25kV 전차선 감전 & 야간 선로 정비 밀폐 | 3 |
| `waste` | 폐기물 및 수자원/하수 / 하수조 H2S 질식 예방 & 소각로 LOTO | 3 |
| `defense` | 방위산업 및 총포·화약 / 추진제 ESD 정전기 & 유도무기 극저온가스 | 5 |
| `biotech` | 바이오 CDMO 및 연구소 / 배터리용 Bioreactor SIP 멸균 & LMO 유해인자 | 5 |

### 공통 서비스 (Tier 3)

| 서비스 | 영역 |
|--------|------|
| `emergency/` | 9개 비상 대응 시나리오 (화재, 재해, 의료, 화학, 폭발, 구조, 감전, 기계) |
| `daily/` | `daily/manufacturing/` 하위 6개 일일 EHS 워크플로우 (위험성평가, 작업허가서, 계약자관리, 설비점검, 안전순찰, 안전교육); `chemical/`, `construction/`, `datacenter/`, `semiconductor/`는 아직 실제 워크플로우가 없는 `_INDEX.md` 스텁 |

---

## 2-Tier 매트릭스 아키텍처

### 전통 EHS 및 GxP 산업군

| 기능 서비스 (Tier 1) | `GxP` (제약) | `ehschem` (화학) | `gasterm` (가스/에너지) | `powergen` (발전) | `ehsconst` (건설) | `meddevice` (의료기기) | `food` (식품) | `cosmetics` (화장품) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `psm` (공정안전) | | ✓ | ✓ | ✓ | | | | |
| `msds` (화학데이터) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `training` (안전교육) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `emergency` (공통 대응) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 첨단 제조 및 인프라 산업군

| 기능 서비스 (Tier 1) | `semicon` (반도체) | `battery` (배터리) | `shipbuilding` (조선) | `steelmaking` (철강) | `datacenter` (데이터센터) | `logistics` (물류) | `railway` (철도) | `waste` (폐기물) | `defense` (방산) | `biotech` (바이오) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `psm` (공정안전) | ✓ | | | | | | | | ✓ | |
| `msds` (화학데이터) | ✓ | ✓ | ✓ | ✓ | | ✓ | | ✓ | ✓ | ✓ |
| `training` (안전교육) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `emergency` (공통 대응) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

> `✓` = 해당 산업 도메인에 기능 서비스 적용 · 빈칸 = 해당 없음 · `GxP` = GMP, GDP, GLP, GCP, GVP  
> `contractor-safety`와 `occupational-health`는 대정수(TAR) 이벤트 기반으로 화학·가스·중공업 도메인에서 트리거됨 (고정 열이 아닌 이벤트 기반).
>
> **산업 도메인 (Tier 2, 열) = 매트릭스 코디네이터.** 공정안전(PSM), 화학데이터(MSDS), 교육(Training) 등 기능 서비스(Tier 1, 행)에 dispatch합니다. [자세히 보기 →](docs/_shared/domain-classification-guide_ko.md)

---

## 📚 주요 문서

### 시작하기 (모든 사용자)
| 문서 | 용도 |
|------|------|
| **[튜토리얼](docs/_shared/tutorial_ko.md)** | 온보딩 튜토리얼 |
| **[사용자 시나리오](docs/_shared/user-scenarios_ko.md)** | 5개 실전 워크스루 |
| **[사용자 가이드](docs/_shared/user-guide_ko.md)** | 도메인 선택 + dispatch 패턴 |
| **[도메인 분류 가이드](docs/_shared/domain-classification-guide_ko.md)** | 3-tier 분류 + 매트릭스 dispatch |

### 아키텍처 및 설계
| 문서 | 용도 |
|------|------|
| [아키텍처 개요 (EN)](docs/_meta/architecture-overview.md) | 30-도메인 시스템 아키텍처 (기능 8개 + 산업 22개) |
| [도메인 추가 가이드](docs/_shared/domain-onboarding-guide_ko.md) | 신규 도메인 11단계 SOP + Active Domains Registry |
| [Reference 워크플로우 패턴](docs/_shared/reference-workflow-pattern_ko.md) | Reference 워크플로우 설계 (10개 적용) |

### 통합
| 문서 | 용도 |
|------|------|
| [MCP 통합 가이드](docs/_shared/mcp-integration-guide_ko.md) | 한국 법령 MCP 서버 연결 |

### 도메인 Scope 문서
| 도메인 | Scope |
|--------|-------|
| 기능 | [MSDS](docs/domains/functional/msds/scope.md) · [Training](docs/domains/functional/training/scope.md) |
| GxP 및 헬스케어 | [GMP](docs/domains/industry/gmp/scope.md) · [GDP](docs/domains/industry/gdp/scope.md) · [GLP](docs/domains/industry/glp/scope.md) · [GCP](docs/domains/industry/gcp/scope.md) · [GVP](docs/domains/industry/gvp/scope.md) · [meddevice](docs/domains/industry/meddevice/scope.md) · [food](docs/domains/industry/food/scope.md) · [cosmetics](docs/domains/industry/cosmetics/scope.md) |
| EHS 및 중공업 | [ehsconst](docs/domains/industry/ehsconst/scope.md) · [ehschem](docs/domains/industry/ehschem/scope.md) · [gasterm](docs/domains/industry/gasterm/scope.md) · [powergen](docs/domains/industry/powergen/scope.md) · [shipbuilding](docs/domains/industry/shipbuilding/scope.md) · [steelmaking](docs/domains/industry/steelmaking/scope.md) |
| 첨단 기술 및 인프라 | [semicon](docs/domains/industry/semicon/scope.md) · [battery](docs/domains/industry/battery/scope.md) · [datacenter](docs/domains/industry/datacenter/scope.md) · [logistics](docs/domains/industry/logistics/scope.md) · [railway](docs/domains/industry/railway/scope.md) · [waste](docs/domains/industry/waste/scope.md) · [defense](docs/domains/industry/defense/scope.md) · [biotech](docs/domains/industry/biotech/scope.md) |

---

## 빠른 시작

### 사전 요구사항

| 항목 | 설명 |
|------|------|
| **Bun** | `>= 1.0.0` — [bun.sh](https://bun.sh)에서 설치 |
| **AI 툴** | Claude Code CLI 또는 Gemini CLI |
| **API 키** (2개) | 국가법령정보센터 OC 키 + GitHub PAT (선택사항 — 아래 Step 2 참조) |

### Step 1 — Clone & Install

```bash
git clone <repo-url> && cd safety_os
cp .env.sample .env              # 환경변수 템플릿 복사
cd scripts && bun install         # 스크립트 의존성 설치
cd ..
```

### Step 2 — `.env` 설정

`.env` 파일을 열고 키를 입력합니다. **무료**입니다.

```env
# 1) 국가법령정보센터 Open API OC 키
#    → https://www.law.go.kr/LSO/openApi/openApiOcPage.do
#    → 필수: k-law 스킬을 통한 한국 법령 실시간 조회 (Safety OS의 유일한 실시간 법령 소스)
LAW_API_OC=your_oc_key_here
```

| 키 | 필수 여부 | 용도 |
|----|:---------:|------|
| `LAW_API_OC` | **필수** | k-law 스킬을 통한 국가법령정보센터 실시간 법령 API (법령 목록, 개정 이력, 조문 해석) |

> `GITHUB_TOKEN`은 제거된 `legalize_kr` MCP 서버(판례 검색) 전용이었습니다. 2026-08-26부로 `.env.sample`에서 삭제되었으며, 기존 사용자는 `.env`에서 제거해도 됩니다.

### Step 3 — 설치 확인

```bash
bun scripts/co-safety/safety-audit.ts              # 640+ 파일 검증, 0 오류
```

### Step 4 — AI 툴에서 사용하기

Claude Code 또는 Gemini CLI에서 프로젝트 디렉토리를 엽니다. `.mcp.json` 파일이 자동으로 감지되어 **1개 MCP 서버가 자동 기동**됩니다 — 한국 규제 인덱스 데이터를 사용할 수 있습니다:

| MCP 서버 | 도구 수 | 용도 |
|----------|--------|------|
| `kr_safety` | 5개 | 한국 안전 규제 검색 (OSHA-KR, SAPA, CCA), 컴플라이언스 갭 분석 |

법령 원문 조회는 `k-law` 스킬(법제처 Open API)을 통해 수행됩니다. 별도 MCP 설정 불필요 — AI 에이전트와 대화를 시작하면 됩니다.

> **최소 설정**: Clone → `scripts/`에서 `bun install` → `LAW_API_OC` 입력 → 완료.

---

## 고급 사용법

### Rule-Based 스킬 (실행 가능 TypeScript)

```bash
bun skills/gmp-qrm/fmea-scoring.ts                # FMEA 위해 평가 (GMP QRM)
bun skills/ghs-classifier/ghs-classifier.ts       # GHS 위해 분류
bun skills/fall-hazard-assessor/fall-hazard-assessor.ts  # 추락 위해 평가 (건설)
```

### 테스트 스위트

```bash
bun scripts/co-safety/test-domain-scenarios.ts                # 5개 실전 시나리오 (56 검증)
bun scripts/co-safety/test-cross-domain-integration.ts        # 도메인 간 통합 무결성 (8 검증)
```

### 동기화 파이프라인 (commit + push + PR)

```bash
bun scripts/dev-sync.ts "feat: 변경 내용 설명"
```

---

## 폴더 구조

```
agents/domains/functional/     ← PSM, MSDS, Training 에이전트
agents/domains/industry/       ← GxP (GMP/GDP/GLP/GCP/GVP), ehsconst, ehschem, gasterm, powergen, meddevice 에이전트 (22개 산업 도메인)
workflows/domains/functional/  ← 산업 무관 워크플로우
workflows/domains/industry/    ← 산업 특화 워크플로우
evidence-models/domains/       ← JSON 스키마 (functional/ + industry/)
skills/                        ← SKILL.md 스킬 (도메인 46 + 워크플로우 10) + 실행 가능 .ts 플래너
scripts/co-safety/             ← 변형 스크립트 (safety-audit, 도메인 스캐폴딩, 시나리오 테스트)
workflows/emergency/           ← 9개 공통 비상 대응 시나리오
workflows/daily/               ← 6개 일일 EHS 워크플로우 (daily/manufacturing/ 하위)
workflows/compliance/          ← 구조화된 컴플라이언스 체크리스트 예약 공간 (아직 미작성)
policies/                      ← SGM 승인 안전 정책 문서 (policies/README.md 참조)
docs/governance/                ← KPI 정의 (LTIFR, 감사 통과율, 시정조치 완료율)
regulations/KR/                ← 한국 규제 (OSHA-KR, SAPA, MFDS 등) + 정본 OSHA-KR.yaml/SAPA.yaml
regulations/international/     ← ICH, OECD, GHS
```

## 한국 규제 커버리지

약사법, 산업안전보건법 (OSHA-KR), 중대재해처벌법 (SAPA), K-REACH, GHS Rev 9, ICH E6(R3)/E2 series, OECD GLP (MAD), PIC/S GDP, 건설기술진혁법, 고압가스법, 전기사업법, 화학물질관리법, 대기/수질환경보전법, 의료기기법.

## 에이전트 팀과 스킬

매트릭스 구조에 따라 조직된 45개 에이전트 명단(`AGENTS.md` 및 `variant.json` 참조): PM 오케스트레이션, 기능 도메인 에이전트(PSM, MSDS, Training), 22개 산업 도메인 에이전트(GxP + EHS/중공업 + 첨단 제조/인프라), 플랫폼 에이전트(아키텍처, QA, DevOps, 보안, i18n, 공공 데이터).

스킬 목록(자동 생성 인덱스: [`skills/SKILLS.md`](skills/SKILLS.md)):

- **도메인 스킬 46개** — 위해 시나리오별 플래너/분석기 (예: `arc-flash-analyzer`, `gas-dispersion-analyzer`, `ess-fire-risk-assessor`, `sae-causality-assessor`, `gmp-qrm`, `psm-loto`, `tar-planning`)
- **워크플로우 스킬 10개** — permit-to-work, risk-assessment, hazop-analysis, emergency-response, root-cause-analysis, contractor-onboarding, compliance-gap, audit-preparation, asset-integrity-check, tool-box-meeting
- **플릿 스킬** — 프로세스(sync, gateguard, 라이프사이클 매니저, meeting-facilitation), 품질(i18n-audit, accessibility-audit), 구현(documentation-writing, api-documentation), KR 공공데이터(k-dart, k-law, k-ecos, k-kosis, k-krx, k-opendata), 계약 게이트(zod-contract-gate)

도메인 스킬 3개는 규칙 기반 점수/분류를 수행하는 실행형 TypeScript를 포함합니다: `gmp-qrm/fmea-scoring.ts`, `ghs-classifier/ghs-classifier.ts`, `fall-hazard-assessor/fall-hazard-assessor.ts` (k-ecos 스킬은 fetch/verify 도우미 스크립트를 별도로 포함).

## 자동화와 스크립트

핵심 스크립트는 `scripts/`에서 `templates/common`을 미러링하고(레지스트리: [`scripts/SCRIPTS.md`](scripts/SCRIPTS.md)), 변형 스크립트는 [`scripts/co-safety/`](scripts/co-safety/SCRIPTS.md)에 있습니다:

- `safety-audit.ts` — Safety OS 검증기: 워크플로우 스키마, 규제 신선도(90일 창), 레지스트리 마이그레이션 추적 (640+ 파일)
- `new-domain.ts` / `scaffold-industry.ts` — 11단계 도메인 온보딩 스캐폴딩 (v1.1.0: 입력 검증 + 덮어쓰기 방지)
- `risk-register-rollup.ts` — 도메인 간 위험 등록부 집계 (v1.0.1: 감사 추적 가드)
- `training-ingest.ts` — 교육 기록 수집
- `start-mcp.ts` — kr_safety MCP 서버 런처 (`.mcp.json` 참조)
- `test-domain-scenarios.ts` / `test-cross-domain-integration.ts` — 5개 실전 시나리오(56 검증) + 도메인 간 통합 무결성(8 검증)

## 테스트와 CI

`.github/workflows/`에 두 개의 워크플로우가 있습니다:

| 워크플로우 | 잡 |
|------------|-----|
| `ci.yml` (플릿 패리티) | Documentation Audit (`bun scripts/audit.ts`) · Dependency Audit · Secret Scan (gitleaks) · Unit Tests (`bun scripts/test-runner.ts all`, 선언 시 OS 레그) |
| `safety-audit.yml` (Safety OS Audit) | 브랜치명 검증 · `bun scripts/co-safety/safety-audit.ts` + 스코프 문서 커버리지 점검 · 시나리오 테스트 스위트 — 모든 PR과 `main` 푸시에서 실행 |

로컬에서는 `scripts/co-safety/test-*.ts`의 시나리오·통합 스위트와 프로필 스위트(`test-chemical-handling-profile.ts`, `test-pharma-general-profile.ts`, `test-runtime-tools.ts`)를 사용합니다.

## 문서 지도

엄선된 읽기 목록은 위의 [주요 문서](#-주요-문서)에 있고, 이 지도는 트리에서의 위치를 보여줍니다:

| 영역 | 위치 |
|------|-------|
| 프로젝트 컨텍스트·규칙 | [docs/context.md](docs/context.md) (공용) · [docs/co-safety.context.md](docs/co-safety.context.md) (변형 전용) |
| 온보딩·사용법 | [docs/_shared/](docs/_shared/) (튜토리얼, 사용자 시나리오/가이드, 도메인 분류, MCP 통합 가이드) · [docs/user-guide.md](docs/user-guide.md) ([한국어](docs/user-guide_ko.md)) |
| 도메인 | [docs/domains/](docs/domains/) — `functional/`과 `industry/` 아래 30개 도메인 스코프 문서 (색인 표는 [주요 문서](#-주요-문서) 참조) |
| 아키텍처·온보딩 | [docs/_meta/architecture-overview.md](docs/_meta/architecture-overview.md) · [docs/_shared/domain-onboarding-guide.md](docs/_shared/domain-onboarding-guide.md) · [docs/_shared/reference-workflow-pattern.md](docs/_shared/reference-workflow-pattern.md) |
| 워크플로·페이즈 | [docs/phase-definitions.md](docs/phase-definitions.md) |
| 거버넌스·기록 | [docs/adr/](docs/adr/) · [docs/decisions/](docs/decisions/) · [docs/governance/](docs/governance/) · [docs/lifecycle/](docs/lifecycle/) · [docs/evidence/](docs/evidence/) · [docs/security.md](docs/security.md) |
| 용어집 | [docs/glossary/](docs/glossary/) |
| 국가·표준 | [docs/countries/](docs/countries/) + [docs/country-profiles.md](docs/country-profiles.md) · [docs/standards/](docs/standards/) |
| 보고서·설계 | [docs/reports/](docs/reports/) · [docs/designs/](docs/designs/) |
| 레지스트리·프로젝션 | [skills/SKILLS.md](skills/SKILLS.md) · [scripts/SCRIPTS.md](scripts/SCRIPTS.md) + [scripts/co-safety/SCRIPTS.md](scripts/co-safety/SCRIPTS.md) · [docs/VERSION_MANIFEST.md](docs/VERSION_MANIFEST.md) · [docs/skill-graph.md](docs/skill-graph.md) |

## 새 소식 (2026-11)

- **템플릿 동기화 v0.31.0** (2026-11-27) — 플릿 템플릿 엔진에서 35개 파일 전달.
- **프로젝트 리뷰 보완** (2026-11-12) — `.mcp.json`의 kr_safety 블록 복원, `docs/phase-definitions.md` Phase 4 복원, AGENTS.md §6 스킬 레지스트리 완성, `new-domain.ts` v1.1.0(입력 검증 + 덮어쓰기 방지), `risk-register-rollup.ts` v1.0.1(감사 추적 가드). 스펙: 2026-11-12-project-review-remediation-design.
- **템플릿 동기화 v0.30.0** (2026-11-18) — 328개 파일 대량 전달; graft 등록 폐지 (`.mcp.json` trail-only, 2026-11-08).
- **미팅 명령 포크 선언** (2026-11-10) — co-safety 미팅 스킬 포크 스코프를 SKILL.md에 선언 (T-20261109-003).
- **템플릿 동기화 v0.27.0** (2026-11-01) — 31개 파일 전달.

## 라이선스

Safety OS는 [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0)에 따라 배포됩니다. 이 소프트웨어를 수정하여 네트워크 서비스로 제공하는 경우, 해당 서비스 이용자에게 수정본의 전체 소스코드를 제공해야 합니다.

## 면책 조항

본 시스템은 워크플로우 자동화 지원만 제공합니다. 규제 해석 및 최종 컴플라이언스 판단은 자격을 갖춘 법률/EHS/GxP 전문가의 책임입니다.

*최근 갱신: 2026-11-29*
