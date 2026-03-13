# UX Strategy: Three User Personas

> **Origin:** First real-world beta feedback (TrueNAS user, 2026-03-13) revealed that MapArr's one-size-fits-all analysis approach doesn't serve all users well. This document captures the persona model, UI strategy, and the API integration vision that emerged from the design session.

---

## The Three Personas

### The Firefighter (~50-60% of users)

**Motivation:** "I pasted the error. Give me the fix."

They hit an import failure in Sonarr/Radarr, googled it, found MapArr. They want the answer, not the education. Every second spent reading explanations is a second they're not watching their show.

- Arrives via paste flow almost exclusively
- Wants a single button that solves their problem
- Doesn't care about path philosophy or TRaSH Guides
- Success = error goes away

**What MapArr must do:** Big green button. Fix the thing. Confirm it's fixed. Done.

### The Pragmatist (~25-35% of users)

**Motivation:** "My setup works. I just need this one issue fixed."

They have a running setup -- often on a NAS, often "weird" by TRaSH standards, often evolved over months or years. They know enough to be dangerous. They don't want MapArr to restructure everything; they want it to respect what works and fix what doesn't.

The TrueNAS user who triggered this design is a perfect example: NAS datasets at `/mnt/truenas/TV`, paths that MapArr correctly flagged as mismatched, but the suggestion to `mkdir -p` and restructure was misleading for NAS mounts that already exist.

- Arrives via either pathway
- Wants targeted fixes, not full restructure
- Gets frustrated by suggestions that ignore their existing infrastructure
- Values RPM Wizard highly -- gives them the specific mapping without restructure
- Success = their specific problem is solved, everything else is left alone

**What MapArr must do:** Acknowledge what works. Offer the minimum change. Never imply their setup is "wrong" when it's just "different."

### The Architect (~10-15% of users)

**Motivation:** "I want to do it the right way."

They're setting up fresh or willing to restructure. They read TRaSH Guides. They want MapArr's full analysis with corrected YAML, mkdir suggestions, the works. MapArr's current default behaviour suits them well.

- Often arrives via pipeline/browse flow
- Wants the full picture: every conflict, every recommendation
- Happy to restructure paths to follow best practices
- Values educational explanations
- Success = a clean, compliant setup

**What MapArr must do:** Full analysis, corrected YAML, mkdir suggestions. The current experience, essentially.

---

## The Strategy-Based UI

### Core Concept: Progressive Disclosure via Strategy Cards

Instead of forcing every user through the same analysis flow, present **strategy options** that route to the appropriate depth. The key insight: all three personas get the same analysis engine underneath -- the UI just presents results differently.

### Pipeline Flow (Browse)

After a stack is selected and analysis completes, the results screen offers three tiers:

1. **Big green button** (top) = Firefighter path. The most common fix, one click. For path conflicts this is typically "add this remote path mapping" or "correct this volume mount."
2. **Targeted Fix card** = Pragmatist path. Shows only the conflicts that are actually causing problems. Respects existing structure. RPM Wizard lives here.
3. **Full Compliance card** = Architect path. Current full analysis with corrected YAML, all recommendations, mkdir suggestions.

The green button is contextual -- it shows the single most impactful fix for the detected issues. If there are multiple Category A conflicts, it shows the primary one with an "and N more" indicator.

### Paste Flow

The paste flow is inherently Firefighter-oriented. Someone pasting an error message wants the answer, not a tour of their infrastructure.

```
[Paste error] -> [Parse] -> [Match to conflict] -> [Show fix]
```

Strategy cards appear below the fix result for users who want to go deeper, but the default experience is: paste -> answer -> done.

### NAS-Aware Messaging

When paths contain NAS indicators (truenas, nas, nfs, smb, cifs, mnt/, dataset-like structures), MapArr should:

- **Skip** `mkdir -p` suggestions (those directories are mount points, not things to create)
- **Soften** restructure language ("Your NAS paths work differently -- here's how to bridge them" vs "Your paths are wrong")
- **Prefer** RPM/targeted fixes over volume restructure
- **Acknowledge** that NAS setups are intentionally structured around dataset/share boundaries

Detection heuristic: if any host path in the compose file matches NAS patterns, flag the entire stack as NAS-managed and adjust messaging globally for that analysis.

---

## The API Integration Vision (v2.0)

### The Breakthrough

MapArr currently analyzes compose files and tells you what's wrong. But the dream -- the original motivation for the entire product -- is to **fix it for you**. With API access to Sonarr/Radarr, MapArr can:

1. **Read** download client configurations (`GET /api/v3/downloadclient`)
2. **Read** existing remote path mappings (`GET /api/v3/remotepathmapping`)
3. **Read** import history to detect failures (`GET /api/v3/history`)
4. **Detect** the exact mismatch between download client paths and library paths
5. **Add** the correct remote path mapping via API (`POST /api/v3/remotepathmapping`)

This transforms MapArr from "here's what's wrong" to **"I fixed it."**

### How It Works

```
MapArr reads compose YAML
  -> identifies path conflict between Sonarr and SABnzbd
  -> calls Sonarr API: what download client paths do you see?
  -> calls Sonarr API: what remote path mappings exist?
  -> calculates the missing mapping
  -> presents: "Add this mapping? [Yes]"
  -> calls Sonarr API: POST the mapping
  -> confirms: "Done. Your next import will work."
```

### Onboarding Flow

For API integration, MapArr needs API keys. The onboarding becomes:

1. **First run:** "Which arr apps do you use?" (checkboxes: Sonarr, Radarr, Lidarr, etc.)
2. **For each selected:** "Paste your API key" (with link to where to find it in Settings > General)
3. **MapArr validates** each key with a test call
4. **Keys stored** in MapArr config (not in compose files)

This is a one-time setup. After that, MapArr has full read/write access to the arr ecosystem.

### API Endpoints of Interest

| App | Endpoint | Purpose |
|-----|----------|---------|
| Sonarr/Radarr | `GET /api/v3/downloadclient` | What download clients are configured |
| Sonarr/Radarr | `GET /api/v3/remotepathmapping` | Current RPM entries |
| Sonarr/Radarr | `POST /api/v3/remotepathmapping` | Add new RPM entry |
| Sonarr/Radarr | `GET /api/v3/history` | Import success/failure records |
| Sonarr/Radarr | `GET /api/v3/rootfolder` | Configured library paths |
| Sonarr/Radarr | `GET /api/v3/system/status` | Version, OS, paths |
| SABnzbd | `GET /api?mode=get_config` | Download paths, categories |
| qBittorrent | `GET /api/v2/app/preferences` | Save paths |

### What This Enables

- **Automatic import failure detection:** Poll Sonarr/Radarr history for recent failures, correlate with known path mismatches
- **One-click RPM fix:** Calculate and apply the correct remote path mapping
- **Proactive alerting:** "Sonarr just failed an import. I can see why -- want me to fix it?"
- **Download client config validation:** Compare what the arr app thinks the download path is vs what's actually mounted
- **Cross-app consistency check:** Ensure all arr apps have consistent RPM entries

### Phasing

| Phase | What | When |
|-------|------|------|
| **Beta (current)** | Strategy UI with current compose-only engine | v1.6 |
| **v1.7** | NAS-aware messaging, strategy cards, refined paste flow | Near term |
| **v2.0** | API integration -- read arr configs, one-click RPM fix | Headline release |
| **v2.x** | Proactive import failure detection, auto-remediation | Post-launch |

---

## Design Principles (Updated)

These extend the principles in [Design Decisions](Design-Decisions):

- **You win either way.** Every strategy card leads to a working setup. The Firefighter gets a quick fix. The Pragmatist keeps their structure. The Architect gets best practice. None of them are wrong.
- **Respect what works.** If a NAS user's paths are functional, don't tell them to restructure. Offer the bridge (RPM) instead of the demolition.
- **The green button is earned.** It only appears when MapArr is confident in the fix. If the analysis is ambiguous, fall back to strategy cards.
- **API integration is opt-in.** MapArr works fully without API keys. Keys unlock the "I'll fix it for you" tier. No user is left behind.
- **Explain when asked, act when told.** Default to action (Firefighter). Offer depth (Architect) to those who seek it. The Pragmatist gets both -- targeted action with enough context to trust it.
