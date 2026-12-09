# Arr Dashboard Documentation

Welcome to the Arr Dashboard documentation! Arr Dashboard is a unified dashboard for managing multiple **Sonarr**, **Radarr**, **Prowlarr**, **Lidarr**, **Readarr**, **Plex**, **Tautulli**, **Jellyfin**, **Emby**, and **Seerr** instances.

> **Before upgrading Docker SQLite to v2.25.1 or later**, pause automatic container updates and check your database mount. A persistent directory mount is required. Keep the original container and verify a backup if you currently use the writable layer. [Read the startup advisory](https://github.com/Kha-kis/arr-dashboard/releases/tag/v2.25.0#sqlite-startup-advisory).

## Quick Links

### Getting Started
- [[Quick Start]] - Get up and running in 5 minutes
- [[Environment Variables]] - Complete configuration reference
- [[Settings]] - Configure services, auth, appearance, and system
- [[Unraid Deployment]] - Unraid-specific installation guide

### Core Features
- [[Dashboard]] - Queue, statistics, Plex widgets, and activity overview
- [[Library and Search]] - Browse your library, search indexers, manage content
- [[Calendar and History]] - Upcoming releases and download history
- [[Statistics]] - Aggregated health and library metrics
- [[Discover]] - TMDB trending, popular, and upcoming content

### Integrations
- [[Plex and Tautulli Integration]] - Now playing, analytics, watch history
- [[Jellyfin and Emby Integration]] - Media server analytics at full Plex parity
- [[qUI Integration]] - Torrent state, seed health, cross-seed visibility, and audited actions
- [[Seerr Integration]] - Media request management and approval
- [[Lidarr and Readarr Support]] - Music and book management
- [[TRaSH Guides Integration]] - Quality profiles, custom formats, and naming
- [[Naming Scheme Deployment]] - Deploy TRaSH naming conventions

### Automation
- [[Hunting Auto Search]] - Automated missing content search
- [[Queue Cleaner]] - Automated queue management
- [[Library Cleanup]] - Rule-based library cleanup with approval workflow
- [[Auto Tagger]] - Criteria-based Sonarr/Radarr tagging with composite rules and Connect webhooks
- [[Label Sync]] - Mirror tags any-to-any across Sonarr, Radarr, Plex, Jellyfin, Emby
- [[Notification System]] - Multi-channel notification system

### Security & Privacy
- [[Authentication Guide]] - Password, OIDC, and Passkey setup
- [[Security Best Practices]] - Hardening and deployment recommendations
- [[Incognito Mode]] - Hide sensitive data for screenshots and demos

### Maintenance
- [[Backup and Restore]] - Encrypted backup system
- [[Troubleshooting]] - Common issues and solutions
- [[FAQ]] - Frequently asked questions

---

## Overview

Arr Dashboard consolidates your media automation management into a single interface:

| Feature | Description |
|---------|-------------|
| **Unified Dashboard** | View queue, calendar, and history across all instances |
| **Global Search** | Search indexers across all Prowlarr instances |
| **Library Management** | Manage movies, TV shows, music, and books in one place |
| **TMDB Discovery** | Discover trending and popular content |
| **TRaSH Guides** | Apply quality profiles, custom formats, and naming schemes |
| **Automated Hunting** | Auto-search for missing content and upgrades |
| **Library Cleanup** | Rule-based cleanup with approval workflow |
| **Auto-Tagger** | Criteria-based Sonarr/Radarr tagging with composite (AND/OR) rules, Connect webhooks for sub-second tagging, and TMDb/Trakt list-membership rule types |
| **Label Sync** | Mirror tags any-to-any across Sonarr, Radarr, Plex, Jellyfin, and Emby |
| **Queue Cleaner** | Identify and resolve queue issues across instances |
| **Plex Analytics** | Now playing, watch history, on-deck, leaderboards, and a 14-card Statistics tab — Tautulli is now optional enrichment, not required |
| **Jellyfin/Emby Analytics** | Full Plex-tab parity — same 14 cards, same leaderboards, sourced from native APIs |
| **qUI Integration** | Torrent state, seed health, ratios, cross-seed visibility, and audited reversible actions |
| **Seerr** | View and manage media requests from the dashboard |
| **Notifications** | Multi-channel alerts (Discord, Telegram, Email, Gotify, Ntfy, Pushover, Slack, Webhooks) |
| **Multi-Auth** | Password, OIDC, or Passkey authentication |
| **Encrypted Backups** | AES-256-GCM encrypted backup system |
| **Validation Health** | Runtime validation monitoring with drift detection |
| **Incognito Mode** | Privacy mode to hide sensitive data on screen |

## Supported Services

| Service | Type | Purpose |
|---------|------|---------|
| **Sonarr** | *arr | TV show management |
| **Radarr** | *arr | Movie management |
| **Prowlarr** | *arr | Indexer management |
| **Lidarr** | *arr | Music management |
| **Readarr** | *arr | Book management |
| **Plex** | Media Server | Library and playback |
| **Tautulli** | Optional enrichment | Adds richer codec, LAN/WAN bandwidth, and platform metadata to captured Plex sessions |
| **Jellyfin** | Media Server | Library, playback, and native analytics |
| **Emby** | Media Server | Library, playback, and native analytics (shares Jellyfin backend) |
| **qUI** | Torrent observability | qBittorrent state, seed health, ratios, and cross-seed visibility |
| **Seerr** | Requests | Media request management |

## Version

**Current stable:** [2.25.4](https://github.com/Kha-kis/arr-dashboard/releases/tag/v2.25.4)

**v2.25.2** reclaims abandoned Plex and Jellyfin inventory staging, spaces out retries, and corrects Docker listener precedence and IPv6 transport.

**v2.25.3** Reduces unnecessary SQLite writer contention during protected retention and improves Radarr artwork, new-device notifications, and Plex freshness alerts. See the [release notes](https://github.com/Kha-kis/arr-dashboard/releases/tag/v2.25.3).

**v2.25.4** Resumes supported Sonarr Missing season searches and improves Queue Cleaner safety, SQLite storage continuity, PostgreSQL startup, and sign-in and credential settings. See the [release notes](https://github.com/Kha-kis/arr-dashboard/releases/tag/v2.25.4).

See the [Changelog](https://github.com/Kha-kis/arr-dashboard/blob/main/CHANGELOG.md) for version history.

## Support

- **GitHub Issues:** [Report bugs or request features](https://github.com/Kha-kis/arr-dashboard/issues)
