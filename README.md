# lexiread

Offline-first mobile dictionary, translator, and spaced-repetition learning app built with React Native (Expo) and TypeScript. Designed for reading books in foreign languages without requiring constant internet access.

## Planned Architecture (v1)
- **Mobile:** Expo SDK 58 (Dev Builds), TypeScript, Expo Router, Zustand, TanStack Query
- **Local Data:** `expo-sqlite` (FTS5) + Drizzle ORM (`user_data.db` split from downloadable `dict_*.db` packs)
- **Offline Translation:** Python ETL (Kaikki.org Wiktionary + Tatoeba) + OS-native NMT behind an adapter
- **Learning Engine:** `ts-fsrs` (spaced repetition) + rule-based exercises
- **Backend (replaceable via Ports & Adapters):** Supabase (PostgreSQL, RLS, Auth, Edge Functions)

## Documentation
- Architecture Decision Records: [`docs/adr/`](./docs/adr/)

## Status
Stage A (Finals Month) — repository setup, architecture documentation, and Python ETL prototyping.
