# Discover Guide

The Discover page integrates with TMDB (The Movie Database) to help you find new movies and TV shows to add to your Sonarr and Radarr instances.

## Overview

Discover provides a browsable catalog of movies and TV shows powered by TMDB, with one-click adding to your *arr instances and availability status from Jellyseerr/Overseerr when connected.

---

## Prerequisites

### TMDB API Key

A TMDB API key is required to use the Discover feature.

1. Go to **Settings > Account**
2. Enter your TMDB API key
3. Save

To obtain a free API key, create an account at [themoviedb.org](https://www.themoviedb.org/) and request a key under Settings > API.

---

## Browse Modes

The Discover page offers several curated views:

| Mode | Description |
|------|-------------|
| **Trending** | Currently trending movies and TV shows (updated daily/weekly) |
| **Popular** | Most popular titles based on TMDB user activity |
| **Top Rated** | Highest-rated titles on TMDB |
| **Upcoming** | Movies with future release dates |

### Browse by Category

Narrow your browsing with additional filters:

| Filter | Description |
|--------|-------------|
| **Genre** | Action, Comedy, Drama, Horror, Sci-Fi, and all TMDB genres |
| **Network** | Filter TV shows by network (HBO, Netflix, AMC, etc.) |
| **Year** | Filter by release year or year range |

---

## Search

Use the search bar to query TMDB directly for specific titles. Search results include both movies and TV shows, with each result showing:

- Poster art
- Title and original title (if different)
- Release year
- TMDB rating
- Overview/synopsis

---

## Media Detail Modal

Clicking any title opens a detail modal with comprehensive information:

### Content Information

| Field | Description |
|-------|-------------|
| **Poster and Backdrop** | High-resolution artwork |
| **Title and Tagline** | Full title with optional tagline |
| **Overview** | Plot synopsis |
| **Release Date** | Theatrical release or first air date |
| **Runtime** | Movie runtime or episode runtime for series |
| **Genres** | Category tags |
| **Status** | Released, In Production, Post Production, Ended, etc. |

### Ratings

The detail modal displays ratings from available sources:

- **TMDB** rating with vote count
- **IMDb** rating (when available)

### Cast and Crew

- Top billed cast members with profile images
- Director and key crew members

### Trailers

When available, embedded YouTube trailers can be played directly from the modal.

### External Links

Direct links to external resources:

| Link | Description |
|------|-------------|
| **TMDB** | Full TMDB page |
| **IMDb** | IMDb page |
| **Trakt** | Trakt.tv page |
| **Homepage** | Official website (when available) |

---

## Adding Content

### One-Click Add

From any Discover card or detail modal, you can add content directly to your *arr instances:

1. Click the **Add** button on a movie or series
2. Select the target instance (Radarr for movies, Sonarr for series)
3. Choose quality profile, root folder, and monitoring options
4. Confirm to add

If you have multiple Radarr or Sonarr instances, a dropdown lets you select which instance should receive the content.

### Seerr Availability Badges

When a Jellyseerr or Overseerr instance is connected, Discover cards show availability badges:

| Badge | Meaning |
|-------|---------|
| **Available** | Already in your library and downloaded |
| **Requested** | Someone has requested this title |
| **Pending** | Request is pending approval |
| **Processing** | Request approved, download in progress |
| **Not Available** | Not yet in your library or requested |

These badges help avoid duplicate requests and give immediate visibility into what is already in your collection.

---

## API Reference

### Browse Discover

```bash
GET /api/discover?type=movie&category=trending&page=1
```

### Search TMDB

```bash
GET /api/discover/search?query=inception&page=1
```

### Get Movie Details

```bash
GET /api/discover/movie/:tmdbId
```

### Get Series Details

```bash
GET /api/discover/tv/:tmdbId
```
