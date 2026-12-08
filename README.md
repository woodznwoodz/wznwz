# WOODZONE CLICK Suite

**Live Portal:** https://sites.google.com/view/woodzoneclick/home

## Overview
WOODZONE CLICK Suite is a lightweight, zero-backend web toolkit designed to help music communities and volunteer campaign teams organize, cross-share, and streamline multi-platform music streaming and broadcast request workflows.

Initially built as three specialized web utilities—and currently being consolidated into a unified, modular open-source platform—this suite eliminates repetitive manual link formatting and enables non-developer team members to co-manage campaigns effortlessly.

## Core Modules

### 1. Multi-Platform Streaming List Builder (`streaming-builder.html`) — *Published*
A dual-mode (Admin Builder + Fan Player) single-file web application supporting Melon, Genie, and Bugs across iOS, Android, and PC:
- **Smart Playlist Auto-Composer:** Automatically calculates track combinations to hit target durations (e.g., 60m, 90m, 120m) while balancing target tracks, required tracks, and lockable filler tracks across rounds.
- **Duplicate-Safe Deep Link Chunking:** Automatically splits playlists into sequential deep-link batches whenever duplicate tracks appear, preventing mobile music apps from dropping repeated songs.
- **Phonetic & Alias Search Engine:** Supports space-insensitive matching and English-to-Korean phonetic/alias expansion for fast track lookup.
- **Serverless Fan Distribution:** Encodes entire multi-platform playlists into URL hash payloads (`#d=`) or exports standalone, self-contained HTML snapshots for static hosting (such as Google Sites) without requiring a backend database.

### 2. One-Click Radio Song Request Generator (`radio-request.html`) — *Migrating*
- Standardizes SMS song-request templates and broadcast station numbers so mobile users can send properly formatted radio requests in a single tap.

### 3. Community Campaign Notice & Gallery Generator (`campaign-notice.html`) — *Migrating*
- Browser-based visual guide ("Bilji") and schedule generator with `localStorage` state persistence for collaborative campaign announcements.

## Setup & Data Schema (for `streaming-builder.html`)
To connect your own track database, replace `YOUR_DATA_URL` in `streaming-builder.html` with a JSON endpoint (e.g., Google Apps Script Web App) returning:
```json
{
  "ok": true,
  "songs": [
    {
      "album": "Album Name",
      "title": "Track Title",
      "durationStr": "03:25",
      "durationSec": 205,
      "melon": "12345678",
      "genie": "87654321",
      "bugs": "11223344",
      "isTitle": true
    }
  ]
}
