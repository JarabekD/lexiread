# 1. Split Local SQLite Databases for Offline-First Architecture

- **Status:** Accepted
- **Date:** 2026-12-19

## Context and Problem Statement
Users read books in foreign languages where internet connectivity may be unavailable. The app must store both mutable personal data (saved words, collections, FSRS review logs) and large read-only bilingual dictionaries (tens to hundreds of MB per language pair) without exhausting device cloud backups or risking data loss during dictionary updates.

## Considered Options
1. Single SQLite database containing both user records and dictionary entries
2. Split SQLite architecture (`user_data.db` + per-pack read-only `dict_{src}_{tgt}.db`)
3. Remote-only dictionary lookups with an in-memory cache

## Decision Outcome
Chosen option: **2. Split SQLite architecture**.

### Positive Consequences
- Dictionary packs can be downloaded, SHA-256 verified, atomically replaced, or deleted without touching user data.
- `dict_*.db` files can be excluded from iCloud/Google Drive device backups while keeping `user_data.db` small and fast to sync.
- Enables offline FTS5 word lookups in under 50ms alongside offline FSRS reviews.

### Negative Consequences
- Requires managing multiple SQLite connections in the mobile client.
- Cannot perform a single cross-database SQL `JOIN` cleanly without `ATTACH DATABASE` (handled at the repository layer instead).