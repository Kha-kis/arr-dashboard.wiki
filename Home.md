# Arr Dashboard Documentation

Welcome to the Arr Dashboard documentation! Arr Dashboard is a unified dashboard for managing multiple **Sonarr**, **Radarr**, **Prowlarr**, **Lidarr**, **Readarr**, **Plex**, **Tautulli**, and **Seerr** instances.

## Quick Links

### Getting Started
- [[Quick Start]] - Get up and running in 5 minutes
- [[Environment Variables]] - Complete configuration reference
- [[Unraid Deployment]] - Unraid-specific installation guide

### Features
- [[TRaSH Guides Integration]] - Quality profiles, custom formats, and naming schemes
- [[Naming Scheme Deployment]] - Deploy TRaSH naming conventions
- [[Hunting Auto Search]] - Automated missing content search
- [[Library Cleanup]] - Rule-based library cleanup with approval workflow
- [[Notification System]] - Multi-channel notification system
- [[Queue Cleaner]] - Automated queue management
- [[Plex and Tautulli Integration]] - Media server analytics and now playing
- [[Seerr Integration]] - Request management and approval
- [[Lidarr and Readarr Support]] - Music and book management
- [[Incognito Mode]] - Hide sensitive data for screenshots
- [[Backup and Restore]] - Encrypted backup system

### Security & Auth
- [[Authentication Guide]] - Password, OIDC, and Passkey setup

### Help
- [[Troubleshooting]] - Common issues and solutions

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
| **Queue Cleaner** | Identify and resolve queue issues across instances |
| **Plex/Tautulli Analytics** | Now playing, watch history, on-deck, and library stats |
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
| **Tautulli** | Analytics | Plex watch history and stats |
| **Seerr** | Requests | Media request management |

## Version

**Current Version:** 2.9.1

See the [Changelog](https://github.com/Kha-kis/arr-dashboard/blob/main/CHANGELOG.md) for version history.

## Support

- **GitHub Issues:** [Report bugs or request features](https://github.com/Kha-kis/arr-dashboard/issues)
