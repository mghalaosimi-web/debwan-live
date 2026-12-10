<p align="center">
  <img src="docs/brand/mghal-ecosystem-cover.svg" alt="DEBWAN LIVE — M.GH.AL Ecosystem" width="100%" />
</p>

<h1 align="center">DEBWAN LIVE</h1>
<p align="center"><strong>Self-hosted Live TV, Video-on-Demand and Sports Experience</strong></p>
<p align="center">
  <a href="https://github.com/mghalaosimi-web/debwan-live"><img src="https://img.shields.io/badge/Repository-DEBWAN%20LIVE-172B4D?style=flat-square" alt="Repository" /></a>
  <img src="https://img.shields.io/badge/Owner%20reported-Operational-315A85?style=flat-square" alt="Owner reported operational" />
  <img src="https://img.shields.io/badge/Version-2.4.0-B69A62?style=flat-square" alt="Version 2.4.0" />
  <img src="https://img.shields.io/badge/License-MIT-315A85?style=flat-square" alt="MIT License" />
</p>

> **Operational status:** READY — OPERATIONAL — VERIFIED BY OWNER AND USERS. The owner reports successful real-world use, including watching a match, and confirms that users have also exercised the service. This is an owner/user operational confirmation; it is distinct from the source-level checks and automated tests recorded in this repository.

## Owner's Declaration / إقرار المالك

**العربية:** أنا، محمد غالب العصيمي، أعددت هذا التوثيق واعتمدت ما ورد فيه بصفتي مالك هذه المشاريع. أتحمل المسؤولية عن المعلومات والأوصاف وحالات التنفيذ التي أقرّها هنا، وعن تصحيحها عند تغير واقع المشاريع. أميز في هذا المستند بين ما يظهر في ملفات المصدر، وما تم التحقق منه تشغيلياً، وما لا يزال بحاجة إلى اختبار؛ ولا أعدّ وجود الكود وحده دليلاً على نجاح التشغيل أو الجاهزية للإنتاج.

**English:** I, Mohammed Ghaleb Alaosimi, authored and approved this documentation as the owner of these projects. I take responsibility for the information, descriptions, and implementation statuses stated here, and for correcting them as the projects evolve. This document distinguishes source-level implementation from operationally verified behavior and items that still require testing; the presence of code alone is not presented as proof of successful operation or production readiness.


DEBWAN LIVE is an independently branded, self-hosted media platform in the M.GH.AL ecosystem. It combines a web application, a Go API, an Android client, media-processing services, and infrastructure for managing authorized live channels and on-demand content.

## Project identity

| Field | Value |
|---|---|
| Product | DEBWAN LIVE |
| Product category | Self-hosted streaming and media management |
| Owner-reported status | READY — OPERATIONAL |
| Repository version marker | 2.4.0 (`VERSION`) |
| Default branch | `main` |
| License | MIT; upstream notice is retained |
| Ecosystem | M.GH.AL |

## Purpose and users

The platform provides a self-hosted environment for operators who manage authorized live-stream sources, media libraries, electronic programme guides, video-on-demand catalogues, user access, and compatible playback clients.

Target users include platform administrators, media-library operators, subscribers, and users of supported web and Android clients.

## Verified in source

The following capabilities have corresponding implementation or configuration evidence in the repository. Source presence does not by itself prove every provider connection or every deployment configuration is active.

- Go/Fiber REST API with authentication, user and administrative route groups.
- Web client built with Next.js, React, and Tailwind CSS.
- Native Android application using Kotlin, Jetpack Compose, and Media3/ExoPlayer dependencies.
- Channel catalogue and stream metadata, with HLS playback integration.
- VOD and series catalogue workflows, media upload/transcoding integration, and library scanning.
- XMLTV/EPG ingestion and programme-guide workflows.
- User favourites, watch history, and continue-watching support.
- Xtream-compatible API paths for supported third-party clients.
- PostgreSQL persistence and Redis integration in the containerized architecture.
- Nginx reverse-proxy configuration, Docker Compose deployment assets, and FFmpeg-based media processing.
- Tailscale integration paths for remote access.

### Feature status

| Capability | Classification | Evidence boundary |
|---|---|---|
| Owner/user operational use | **Verified & Working** | Confirmed by the project owner; not an independent load test |
| Go API and web application | **Verified in source** | Entry points and dependency manifests |
| Android client | **Verified in source** | Android module and Gradle configuration; physical-device QA is separate |
| Channel catalogue and HLS player integration | **Verified in source** | Backend and frontend implementation |
| VOD, series and EPG workflows | **Verified in source** | API, service and client structure |
| IPTV import and media processing | **Implemented — Needs Verification** | Provider-specific runtime and edge cases require environment testing |
| Third-party stream availability | **Configuration-dependent** | Requires a lawful, active source and provider permission |
| Automatic multi-source failover across all clients | **Implemented — Needs Verification** | Do not assume complete failover without device/browser tests |
| Additional analytics, scaling and delivery optimizations | **Planned / environment-dependent** | No unverified performance figures are claimed |

## Architecture

```mermaid
flowchart TB
  subgraph Clients
    WEB[Next.js Web Client]
    AND[Android Client]
    EXT[Compatible External Players]
  end
  EDGE[Nginx Reverse Proxy]
  API[Go / Fiber REST API]
  DB[(PostgreSQL)]
  CACHE[(Redis)]
  MEDIA[FFmpeg and Media Storage]
  SOURCES[Operator-configured Authorized Sources]
  WEB --> EDGE
  AND --> EDGE
  EXT --> EDGE
  EDGE --> API
  API --> DB
  API --> CACHE
  API --> MEDIA
  SOURCES --> API
  MEDIA --> WEB
  MEDIA --> AND
```

The backend follows a layered structure: HTTP handlers, business services, repositories/data access, and persistence. Nginx fronts the web/API and media routes. The Android client communicates with the API rather than sharing server-side credentials.

## Technology stack

| Layer | Repository evidence |
|---|---|
| Backend | Go 1.22, Fiber v2.52.5, GORM |
| Web | Next.js 14.2.15, React 18.3.1, Tailwind CSS 3.4.x |
| Android | Kotlin/Jetpack Compose, Hilt, Retrofit/OkHttp, Media3/ExoPlayer |
| Database | PostgreSQL |
| Cache | Redis |
| Media | FFmpeg, HLS |
| Edge and deployment | Nginx, Docker Compose |
| Remote access | Tailscale integration |

Version references above are taken from checked-in manifests and repository configuration. Transitive dependency versions and deployed runtime versions can differ.

## Main workflows

1. An administrator configures the platform and authorized media sources.
2. The backend imports and manages channel, programme-guide, VOD, and series metadata.
3. Web, Android, and compatible clients retrieve catalogue data through the API.
4. Playback requests are validated and routed through the configured media/proxy path.
5. User-specific favourites and watch history are stored against authenticated accounts.
6. Operators manage users, content, imports, and media-processing tasks through administrative workflows.

## Data and persistence

PostgreSQL is the primary relational store through GORM. Redis is used for caching/session-related runtime needs. Media files and generated/transcoded assets use the configured storage paths and media-processing services. Exact production retention, backup cadence, and storage sizing depend on the deployment and must be configured by the operator.

## API and integrations

The API is organized under `/api/v1/` and includes authentication, channel, VOD, series, category, EPG, favourites, history, search, and administrative operations. The repository also contains Xtream-compatible routes.

External integrations include operator-supplied IPTV/M3U and XMLTV sources, TMDB metadata enrichment, FFmpeg processing, and Tailscale. Sports-data and broadcaster integrations remain subject to their provider credentials, terms, territorial rights, and runtime availability.

## Security

The source includes JWT-based authentication, password hashing, role-based administrative middleware, request validation, rate limiting, CORS controls, security headers, and protected media access paths. Later security changes in the repository history address administrative route protection, remote-import request validation, and redaction of private stream headers from public channel responses.

Operational requirements:
- Use unique production secrets and credentials; never deploy example credentials.
- Restrict administrative access and protect the server's network egress.
- Import only media sources the operator is authorized to access and distribute.
- Keep provider keys server-side and out of client bundles and documentation.
- Configure TLS, backups, monitoring, and log retention for the actual deployment.

## Testing and quality assurance

The repository contains backend and frontend test/build tooling and Android build configuration. No passing test count or CI result is claimed in this document. The repository contains Go, frontend, Android, and Docker test/build tooling; release approval should be based on the actual workflow results for the exact release commit and on live playback validation. Use the repository workflows and verify the exact commit/run before making a release claim.

## Deployment and operations

The repository provides Docker Compose assets, a Makefile, Nginx configuration, environment templates, and service health-check paths. The documented local workflow uses Docker and Docker Compose. Production deployment still requires valid environment configuration, persistent database/media storage, TLS, authorized content sources, and capacity planning based on measured traffic.

See the repository's existing documentation for detailed setup:
- [Architecture](docs/ARCHITECTURE.md)
- [API reference](docs/API.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Development](docs/DEVELOPMENT.md)
- [Android](docs/ANDROID.md)

## Known limitations and technical review

I confirm the operational status stated above while distinguishing it from source-level evidence and automated test results. I also identify follow-up work, including EPG timezone coverage, atomic source replacement guarantees, real-device playback coverage, and production observability.

See [Technical Review](docs/MGHAL_ECOSYSTEM_REVIEW.md).

## License and upstream attribution

This repository is distributed under the MIT License. DEBWAN LIVE retains the upstream TIVIFY copyright and permission notice required by the license. See [LICENSE](LICENSE) and the acknowledgments in the repository history. Product branding and subsequent project changes remain independently maintained.

---

## M.GH.AL Technology Ecosystem | منظومة M.GH.AL التقنية

**Part of the M.GH.AL Technology Ecosystem**  
**Developed and maintained by Mohammed Ghaleb Alaosimi (M.GH.AL).**

An independent project identity within the M.GH.AL technology ecosystem.

This repository represents its own product and retains its product name, purpose, and visual identity while being documented under the M.GH.AL parent identity.

### Official Developer & Contact Links | الروابط الرسمية للمطور

- **Official Portfolio:** https://mghalaosimi-web.vercel.app
- **GitHub:** https://github.com/mghalaosimi-web
- **LinkedIn:** https://www.linkedin.com/in/mohammed-alaosimi-038155443/
- **ORCID:** https://orcid.org/0009-0000-6007-3170
- **Credly:** https://www.credly.com/users/mohammed-ghaleb-al-aosimi
- **Instagram:** https://www.instagram.com/q_v94/
- **TikTok:** https://www.tiktok.com/@m.gh.al.2006

---

<p align="center"><strong>Part of the M.GH.AL Technology Ecosystem</strong></p>
<p align="center">Developed and maintained by <strong>Mohammed Ghaleb Alaosimi</strong>.</p>
<p align="center">جزء من منظومة M.GH.AL التقنية — تطوير وصيانة محمد غالب العصيمي.</p>
