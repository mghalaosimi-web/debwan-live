# DEBWAN LIVE — Technical Review & Evidence Register

**Review basis:** Static review of the current default-branch README, version marker, Go module, frontend package manifest, Android Gradle configuration, router entry point, repository metadata, and recent pull-request history.  
**Review date:** 2026-12-10  
**Owner-reported product status:** READY — OPERATIONAL — VERIFIED BY OWNER AND USERS  
**Scope:** Documentation-only review. No application code, database, migrations, environment settings, or deployment configuration were changed.

## Executive assessment

The repository contains a substantial self-hosted streaming platform: Go/Fiber API, Next.js web client, native Android client, PostgreSQL/Redis integration, Nginx, Docker Compose, FFmpeg media processing, IPTV/EPG workflows, VOD/series, user history/favourites, and Xtream-compatible routes.

The owner confirms actual operational use, including watching a match, and reports user verification. This operational status is recorded as owner-reported evidence and is not downgraded by the fact that this documentation pass did not independently execute a production smoke test.

## Evidence reviewed

| Area | Evidence | Result |
|---|---|---|
| Repository | Public repository; default branch `main`; owner has admin/push permissions | Confirmed |
| Version | Root `VERSION` | `2.4.0` |
| Backend | `backend/go.mod`, `backend/internal/router/router.go` | Go 1.22; Fiber v2.52.5; GORM |
| Web | `frontend/package.json` | Next.js 14.2.15; React 18.3.1; Tailwind CSS 3.4.14; Jest scripts |
| Android | `android/app/build.gradle.kts` | Android app module; Compose, Hilt, Retrofit/OkHttp and Media3 dependencies |
| License | `LICENSE` | MIT; upstream notice retained |
| Branch/PR history | PR #28, #29, #31, #32, #37, #39 and current branch listing | Earlier audit and later implementation/security changes coexist; historical audit conclusions require version context |
| Owner runtime report | Explicit owner confirmation | Operational status accepted as owner-reported |

## Implemented capability map

- API and layered backend structure: implemented in source.
- Web client and channel catalogue: implemented in source.
- Android client: implemented in source; physical device/Android TV QA is not asserted by this review.
- VOD/series, media processing, EPG, user history/favourites: implementation paths are present.
- HLS playback: player integration is present; actual playback depends on configured authorized sources.
- IPTV/EPG imports: implementation exists; source-provider behavior must be checked in the target deployment.
- Xtream-compatible API: routes are documented and implemented in the repository.
- Tailscale, Nginx and Docker Compose: integration/configuration assets are present.

## Issue and improvement register

| ID | Evidence / finding | Category | Severity | Status | Impact | Recommended action | Effort |
|---|---|---|---|---|---|---|---|
| D-01 | Existing EPG parsing and display paths require explicit timezone acceptance coverage | Code / QA | Medium | Potential | Programme times can be misleading around date boundaries or provider timezone differences | Add UTC normalization and tests for Yemen/local viewer timezone, midnight boundaries and malformed XMLTV timestamps | 1–2 days |
| D-02 | Import replacement behavior has evolved through security fixes; the repository history does not establish full atomic rollback for every failure path | Data integrity | High | Potential | A failed replacement could leave incomplete source data if all stages are not transactional | Verify staging/transaction semantics and add failure-injection tests before claiming atomic replacement | 1–3 days |
| D-03 | Android namespace/application ID retains upstream `com.tivify.app` identity | Architecture / Release | Low | Verified | Branding residue; changing application ID can break upgrade continuity | Decide on a controlled migration only if required; document compatibility before any change | 0.5–1 day |
| D-04 | No test/build execution was performed during this documentation pass | QA | Medium | Verified | Current commit-level CI status is not established by this review | Inspect latest Actions runs and execute backend, frontend, Android and container checks on the proposed code | 0.5–2 days |
| D-05 | Real playback depends on operator-configured, active, authorized streams and provider rights | Operations / Legal | Medium | Verified | Availability differs by source, region, account and deployment | Keep source ownership/permission and playback health checks in operational acceptance | Ongoing |
| D-06 | Backup/restore, capacity, concurrent viewer limits and recovery objectives are deployment-specific | Deployment | Medium | Improvement | Operational resilience cannot be inferred from repository code alone | Define backup retention, restore drills, monitoring and measured capacity targets | 1–3 days |

No potential item above is presented as a confirmed production outage. The owner-confirmed operational state remains intact.

## Historical audit note

The open documentation PR #28 contains a preliminary audit snapshot from 2026-11-09. Subsequent merged work includes football hub integration and security changes, so statements in that earlier snapshot about missing sports functionality or unresolved security defects must be read as historical findings, not as the current repository state. This review does not modify or replace that existing PR.

## Not independently verified in this pass

- Fresh production deployment from the current `main` commit.
- Live stream health across all configured channels and regions.
- Android installation/playback on physical phone and Android TV devices.
- Current GitHub Actions pass/fail state for every workflow.
- Load, concurrency, bitrate, latency, recovery and backup-restore metrics.
- Every third-party provider's current terms and availability.

## Acceptance criteria for the next technical QA pass

- [ ] Confirm current main commit and all required CI checks.
- [ ] Run Go tests, frontend lint/typecheck/tests/build, Android lint/unit tests/debug build, and container configuration checks.
- [ ] Test a known authorized live stream in supported browsers and Android devices.
- [ ] Verify EPG timezone mapping and source replacement failure recovery.
- [ ] Exercise user/admin authorization and public response redaction.
- [ ] Perform backup/restore and basic load/recovery checks in a non-production environment.

## Conclusion

DEBWAN LIVE is documented as an operational product based on the owner's explicit confirmation. The repository contains substantial supporting implementation. This review adds technical precision without changing the product's accepted status or claiming unexecuted QA results.
