# Architecture

## Overview

MapArr is a single-page web application with a FastAPI backend and vanilla JavaScript frontend. No framework, no build step, no database.

```
Browser (app.js ~8.5K LOC)
    ↕ REST API + SSE
FastAPI Backend (main.py → pipeline.py → analyzer.py)
    ↕ YAML parsing
Docker Compose files on disk
```

## Analysis Engine

### Pipeline Scan
`run_pipeline_scan()` in `pipeline.py` is the main entry point:
1. Discover compose files recursively from a root directory
2. Parse each file, identify media services (arr apps, download clients, media servers)
3. Run full 4-pass analysis per stack (~5ms/stack)
4. Return aggregated results with health tiers

### 4-Pass Analysis
1. **Path conflicts** — mount tree comparison, shared root detection, host path overlap
2. **Hardlink breakage** — cross-device detection, named volume isolation, remote filesystem detection
3. **Permissions** — PUID/PGID mismatch, missing PUID, root execution, UMASK inconsistency, TZ mismatch
4. **Platform recommendations** — WSL2 performance, Windows paths, SMB/UNC paths

### Conflict Categories
| Category | Examples | Action | Fix Generated? |
|----------|----------|--------|----------------|
| A (Path) | `no_shared_mount`, `different_host_paths`, `named_volume_data` | Volume YAML fix | Yes |
| B (Permission) | `puid_pgid_mismatch`, `umask_inconsistent`, `tz_mismatch` | Environment YAML fix | Yes (high sev) |
| C (Infrastructure) | `wsl2_performance`, `remote_filesystem`, `windows_path` | Guidance only | No |
| D (Observation) | `latest_tag`, `privileged`, `missing_restart` | Collapsed info | No |

**Single source of truth:** `CONFLICT_CATEGORIES` dict in `analyzer.py` controls all routing, tab selection, and fix generation.

### Health Tiers
- **Excellent** (green) — no conflicts
- **Good** (green) — observations only (Cat D)
- **Fair** (yellow) — low/medium severity issues
- **Poor** (red) — high severity path or permission conflicts

## Key Backend Modules

| Module | Responsibility |
|--------|---------------|
| `main.py` | FastAPI app, routes, rate limiter, security middleware |
| `pipeline.py` | Pipeline scan orchestration, `PipelineResult` dataclass |
| `analyzer.py` | 4-pass analysis engine, conflict detection, fix generation (~3,900 LOC) |
| `cross_stack.py` | Cross-compose-file analysis (sibling service parsing) |
| `parser.py` | Error text parsing, service extraction, context inference |
| `resolver.py` | Compose file resolution (Docker CLI or manual YAML merge) |
| `apply_multi.py` | Batch apply-fix with path boundary validation |
| `smart_match.py` | Fuzzy service matching for paste flow |

## Frontend Architecture

Single-file vanilla JS (`app.js` ~8.5K LOC) with no framework or build step:

- **State:** Global `state` object — services, conflicts, pipeline data, UI mode
- **Rendering:** DOM manipulation via helper functions, no virtual DOM
- **SSE:** Server-sent events for real-time log streaming
- **Navigation:** `backToStackList()`, `backToDashboard()`, drill-in via `drillIntoConflict()`

### Key UI Flows
1. **Pipeline Dashboard** — grid of service cards with health dots, expandable details
2. **Analysis View** — tabbed conflict display (Path Fix, Fix Permissions, Observations)
3. **Apply Fix** — diff preview modal → apply → redeploy banner → optional restart
4. **RPM Wizard** — 5-gate guided walkthrough for Remote Path Mapping configuration
5. **Paste Flow** — error text → parser → service identification → auto-drill to conflict

## Security Model

- **Rate limiter:** Per-IP sliding window. Write endpoints (10/min), analysis exempt, SSE via separate limiter
- **Path boundary:** All file writes validated against `MAPARR_STACKS_PATH`. 403 if unset.
- **DOCKER_HOST:** Regex allowlist prevents SSRF (`unix://`, `tcp://127.*`, `tcp://localhost`)
- **Proxy trust:** `MAPARR_TRUSTED_PROXIES` env var for X-Forwarded-For parsing
- **Error sanitization:** `_categorize_analysis_error()` prevents `str(e)` leaks to frontend
- **Secret redaction:** `_redact_secrets()` strips sensitive values from diagnostic exports
- **Directory blocklist:** `/etc`, `/proc`, `/sys`, `/root`, `/home`, `C:\Windows` blocked from scanning

## Service Classification

27 core services across 3 roles:
- **arr apps:** Sonarr, Radarr, Lidarr, Readarr, Whisparr, Prowlarr, Bazarr, Mylar3, LazyLibrarian
- **Download clients:** qBittorrent, Transmission, Deluge, SABnzbd, NZBGet, rTorrent, Aria2, JDownloader2
- **Media servers:** Plex, Jellyfin, Emby, Navidrome, Kodi (headless)

Everything else is classified as `"other"` — shown on dashboard but not analyzed. See [Design Decisions](Design-Decisions) for why.

## Image Family Detection

7 families with different environment variable patterns:
| Family | PUID/PGID vars | Example images |
|--------|---------------|----------------|
| LinuxServer.io | `PUID`, `PGID` | `lscr.io/linuxserver/*` |
| Hotio | `PUID`, `PGID` | `ghcr.io/hotio/*` |
| jlesage | `USER_ID`, `GROUP_ID` | `jlesage/*` |
| Plex | `PLEX_UID`, `PLEX_GID` | `plexinc/pms-docker` |
| Binhex | `PUID`, `PGID` | `binhex/*` |
| Official | Varies | `linuxserver/*` (Docker Hub) |
| Unknown | Keyword fallback | Custom/private registry images |
