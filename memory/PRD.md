# BDL Command Center — Stabilization & Cleanup PRD

## Original Problem Statement
Full stabilization and architecture cleanup across 7 parts:
- Part 1: Backend startup stability (path resolution)
- Part 2: Player identity resolution (Sleeper ID bridge)
- Part 3: OpenAPI/Client sync
- Part 4: App.tsx refactor (conservative)
- Part 5: Config and workspace cleanup
- Part 6: Platform support honesty
- Part 7: Quality pass

## What's Been Implemented (March 2025)

### Part 1 — Backend Startup Stability ✅
- Created `src/lib/paths.ts` with centralized path resolution
- Replaced `import.meta.url` usage in ktcScraper.ts, ktcCache.ts, idpRankings.ts
- Added startup logging for resolved data paths and file existence
- Added PORT confirmation before `app.listen()`
- **Verified**: Built backend reaches `Server listening on port 8080`

### Part 2 — Player Identity Resolution ✅
- Created `src/services/playerIdentityRegistry.ts`
- Bridges Sleeper IDs to existing KTC/IDP keys after both data sources load
- Uses only `normalizePlayerName` and `normalizePosition` from normalize.ts
- Wired into consensus loading flow in App.tsx
- Does NOT modify valuation.ts

### Part 3 — OpenAPI/Client Sync ✅
- Updated `lib/api-spec/openapi.yaml` with accurate route schemas
- Routes: /healthz, /ktc-values, /ktc-coverage, /idp-rankings, /idp-coverage
- **Codegen succeeded** — regenerated api-zod and api-client-react

### Part 4 — App.tsx Refactor (Partial) ⚠️
- Extracted shared UI primitives to `src/components/ui/shared.tsx`:
  - PosTag, InjuryBadge, Card, SectionHeader, FallbackTag, ProviderBanner
- App.tsx: 1362 → 1305 lines (57 lines extracted)
- **Deferred**: Full tab component extraction (complex state dependencies, regression risk)

### Part 5 — Config and Workspace Cleanup ✅
- Deleted unused `dataSources (copy).ts`
- Confirmed mockup-sandbox not in root tsconfig references

### Part 6 — Platform Support Honesty ✅
- espn.ts: `"scaffolded"` → `"planned"`
- yahoo.ts: `"scaffolded"` → `"planned"`
- nfl.ts: `"unsupported"` (unchanged)
- sleeper.ts: `"working"` (unchanged)
- Added `"planned"` to interface status type

### Part 7 — Quality Pass ✅
- Removed unused `getDataDir` import from ktcScraper.ts
- No new dependencies added
- TypeScript strict mode maintained

## Backlog / Future Work
- **P1**: Complete App.tsx tab extraction (LeagueEntryScreen, RosterTab, etc.)
- **P1**: Add `myRosterId` localStorage with "Set as my team" button
- **P2**: Runtime verification of player ID resolution improvement stats
- **P2**: Enhanced error handling for missing data files

## Technical Stack
- Frontend: React + TypeScript + Vite
- Backend: Express + TypeScript + esbuild
- Monorepo: pnpm workspaces
- Data: KTC scraper, IDP seed files

## Verification Commands
```bash
# Typecheck
pnpm run typecheck

# Build backend
pnpm --filter @workspace/api-server run build

# Run backend
cd artifacts/api-server && PORT=8080 node dist/index.cjs

# OpenAPI codegen
pnpm --filter @workspace/api-spec run codegen
```
