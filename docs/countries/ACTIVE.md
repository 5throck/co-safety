# Active Country Profile

Project state per `docs/country-profiles.md` — records which country profile this project operates under.

- **Active**: [KR](KR.md) — Republic of Korea, set 2026-12-06
- **Reason**: co-safety's operating context is Korean safety and compliance regulation: the project carries `regulations/KR/` coordinate registries (a KR-scoped asset in the `country_scoped_assets` registry of `docs/workspace-schema.json`), ADR-0002 adopts the `k-*` country-scoped skill family for Korean data systems, and ADR-0007 makes `k-law` the sole live-statute source for Korean statute verification. KR operational formats (KRW, `Asia/Seoul`, A4, metric) are the default assumption for deliverables.
- **Global-scope tasks**: when a task targets another market (e.g., US, JP), consult that market's profile for the task's duration and state the switch in the task log. Profiles are advisory context to verify, never auto-executed configuration.
- **Region-neutral work**: if no market is determinable, confirm the applicable jurisdiction with the client instead of assuming one.
