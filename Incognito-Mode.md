# Incognito Mode Guide

Incognito Mode disguises all sensitive data in the Arr Dashboard UI with Linux ISO-themed replacements, making it safe to take screenshots, record demos, or share your screen without revealing your media library contents.

## Overview

When enabled, Incognito Mode replaces all identifying information across the entire dashboard with plausible Linux distribution-related names, paths, and identifiers. Movie titles become ISO filenames, usernames become Linux personas, and server names become generic hostnames.

The feature uses deterministic hashing so the same input always produces the same disguised output, maintaining visual consistency across the interface.

---

## How to Enable

1. Look for the **eye icon** in the top navigation bar
2. Click it to toggle Incognito Mode on or off
3. The setting persists via `localStorage` and survives page refreshes
4. The setting syncs across browser tabs automatically

No server-side changes are made. All anonymization happens client-side in the browser.

---

## What Gets Hidden

### Media Titles

All movie, series, episode, album, artist, and book titles are replaced with Linux ISO filenames:

| Original | Incognito |
|----------|-----------|
| The Dark Knight | `ubuntu-24.04.1-desktop-amd64.iso` |
| Breaking Bad S01E01 | `fedora-server-dvd-x86_64-42.iso` |
| Abbey Road | `archlinux-2024.12.01-x86_64.iso` |

The replacement pool includes 45+ real Linux distribution ISO filenames spanning Ubuntu, Debian, Fedora, Arch, Pop!_OS, Mint, openSUSE, Manjaro, Kali, and many others.

### Usernames

Usernames are replaced with Linux-themed personas:

| Original | Incognito |
|----------|-----------|
| john_doe | `tux` |
| admin_user | `penguin` |
| media_admin | `sysadmin` |

Available personas: `tux`, `penguin`, `root`, `admin`, `sysadmin`, `devops`, `operator`, `maintainer`.

### Email Addresses

Email addresses are anonymized using the Linux username mapping:

| Original | Incognito |
|----------|-----------|
| user@example.com | `tux@linux.local` |
| admin@domain.org | `admin@linux.local` |

### Server and Instance Names

Instance names are replaced with generic service names:

| Original | Incognito |
|----------|-----------|
| Home Sonarr 4K | `Sonarr Main` |
| NAS Radarr | `Radarr 4K` |
| My Prowlarr | `Prowlarr` |

Server names (e.g., Plex server friendly names) become generic hostnames like `linux-server`, `media-server`, `home-server`, `nas-server`, or `plex-host`.

### File Paths

All file paths are replaced with Linux-themed download paths:

| Original | Incognito |
|----------|-----------|
| /media/movies/The Dark Knight (2008)/ | `/home/downloads/distributions` |
| /data/tv/Breaking Bad/ | `/mnt/storage/linux-isos` |

### Poster and Backdrop Images

Media artwork is hidden and replaced with fallback icons. No poster, backdrop, or thumbnail images are displayed in incognito mode.

### Device and Player Names

Plex/Tautulli device and player names are replaced with generic devices:

| Original | Incognito |
|----------|-----------|
| Living Room Apple TV | `ThinkPad X1` |
| iPhone 15 Pro | `Raspberry Pi` |
| Samsung TV | `Dell Server` |

Available devices: `ThinkPad X1`, `Raspberry Pi`, `Dell Server`, `NUC Gateway`, `Workstation`, `Home Terminal`.

### Download Client Names

All download client names are replaced with a single generic name:

| Original | Incognito |
|----------|-----------|
| SABnzbd | `Transmission` |
| qBittorrent | `Transmission` |
| Deluge | `Transmission` |

### Indexer Names

All indexer and tracker names are replaced:

| Original | Incognito |
|----------|-----------|
| NZBgeek | `LinuxTracker` |
| Torrentleech | `LinuxTracker` |

### URLs

All service URLs are replaced:

| Original | Incognito |
|----------|-----------|
| https://sonarr.mydomain.com | `http://localhost` |
| http://192.168.1.50:8989 | `http://localhost` |

### IP Addresses

Non-local IP addresses are anonymized:

| Original | Incognito |
|----------|-----------|
| 192.168.1.50 | `192.168.1.100` |
| 10.0.0.5 | `192.168.1.100` |
| 127.0.0.1 | `127.0.0.1` (preserved) |
| localhost | `localhost` (preserved) |

### Plex Library Sections

Library section names are replaced with Linux-themed categories:

| Original | Incognito |
|----------|-----------|
| Movies | `Distributions` |
| TV Shows | `Server ISOs` |
| Music | `Desktop ISOs` |

### Health Messages

Instance health messages are sanitized, replacing embedded indexer names, series/movie titles, and download client references.

### Queue Status Messages

Queue item error and status messages are sanitized, replacing embedded release names, episode patterns, and media-specific text with generic Linux distribution references.

---

## Pages Covered

Incognito Mode covers all pages and their sub-components:

| Page | What Gets Anonymized |
|------|---------------------|
| **Dashboard** | Queue items, now playing, on deck, recently added, watch history, server info |
| **Calendar** | Event titles, episode names |
| **Library** | All media titles, file paths, detail modals |
| **Search** | Search results, indexer names |
| **Discover** | TMDB titles and descriptions |
| **Indexers** | Indexer names, URLs |
| **History** | Download titles, indexer names, download clients |
| **Statistics** | Watch history, device charts, user analytics, quality breakdowns |
| **Hunting** | Activity log titles, instance names |
| **Queue Cleaner** | Queue item titles, instance names, status messages |
| **Library Cleanup** | Media titles, file paths |
| **Requests** | Request titles, usernames, issue descriptions |
| **Settings** | Instance names, URLs, API keys (already masked), account info |
| **TRaSH Guides** | Instance names in deployment targets |

Modals, charts, filters, and tooltips within each page are also covered.

---

## Use Cases

### Safe Screenshots

Take screenshots for bug reports, forum posts, or social media without revealing your media library.

### Demos and Presentations

Show off Arr Dashboard to others without exposing your personal content collection.

### Screen Sharing and Streaming

Share your screen during video calls or live streams while keeping your library private.

### Documentation

Create documentation or tutorials using real UI with anonymized data.

---

## Technical Details

### Deterministic Hashing

All anonymization functions use a simple character code sum hash to map input strings to replacement values. This means:

- The same movie title always maps to the same Linux ISO name
- Consistency is maintained across page navigations and refreshes
- No randomness, so screenshots taken at different times remain consistent

### Client-Side Only

All anonymization happens in the browser. No data is modified on the server. The API returns real data; the React components apply the incognito transformations before rendering.

### localStorage Persistence

The incognito state is stored under the key `arr-dashboard-incognito-mode` in the browser's `localStorage`. Clearing browser data will reset the setting to off.

### Cross-Tab Sync

Toggling incognito mode in one tab automatically updates all other open tabs via the `storage` event listener and a custom `incognito-mode-changed` event.

---

## Limitations

### HTML Alt Attributes

Some image `alt` attributes may still contain original titles in the DOM, even though the images themselves are hidden. These are not visible to users but could be seen in browser developer tools.

### Dynamic Content

Content that loads after the initial render (e.g., via WebSocket updates or polling) is anonymized as it arrives, but there may be brief moments during loading transitions where original data flashes before the incognito transformation is applied.

### Browser Extensions

Browser extensions that inspect or modify the DOM may see or cache original data before incognito transformations are applied.

### Copy/Paste from API

If you open the browser's Network tab, API responses contain the original unanonymized data. Incognito mode only affects the rendered UI.

---

## Tips

### Quick Toggle

The eye icon in the top bar is always visible, making it easy to toggle before taking a screenshot or starting a screen share.

### Verify Before Sharing

After enabling incognito mode, scroll through the content you plan to share to verify everything looks properly anonymized.

### Combine with Browser Tools

For maximum privacy during screen shares, combine incognito mode with your browser's built-in privacy features (e.g., hiding the address bar, using a clean browser profile).
