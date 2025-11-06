# Daily Tracking System — ROADMAP.md

## 1. Purpose
- Provide a step-by-step roadmap you can follow to build two Flutter apps: **Worker App** and **Admin App**.  
- Use **Flutter + Riverpod** and **Firebase (Auth + Firestore)**.  
- Focus on Clean Architecture, offline support, and simple scalable Firestore design.

## 2. High-level architecture
- Presentation
  - Flutter UI
  - Riverpod providers (state, streams, computed)
- Domain
  - Entities
  - Use-cases (createEntry, updateEntry, getDailyStats, listBranches)
- Data
  - Repositories (Firestore + local cache implementations)
  - Mappers between Firestore documents and Dart entities
- Infra
  - Firebase Auth
  - Firestore (with offline persistence enabled)
  - Local storage: SharedPreferences or flutter_secure_storage

## 3. Project folder layout (suggested)
```
lib/
 ├─ src/
 │   ├─ presentation/
 │   │   ├─ features/
 │   │   │   ├─ auth/
 │   │   │   ├─ worker_home/
 │   │   │   ├─ history/
 │   │   │   └─ settings/
 │   │   └─ admin/
 │   ├─ domain/
 │   │   ├─ entities/
 │   │   ├─ usecases/
 │   │   └─ repositories/
 │   ├─ data/
 │   │   ├─ models/
 │   │   ├─ datasources/
 │   │   └─ repositories_impl/
 │   └─ core/
 │       ├─ utils/
 │       ├─ constants/
 │       └─ providers/
```

## 4. Firestore database design
- Goals
  - Fast queries per-branch and per-day
  - Minimal cross-collection joins
  - Real-time updates for both apps

### Primary structure
```
/branches/{branchId}
  - name: string
  - createdAt: timestamp
  - metadata: map

/branches/{branchId}/workers/{workerId}
  - name: string
  - email?: string
  - role: "worker" | "manager" | "admin"
  - createdAt: timestamp

/branches/{branchId}/entries/{entryId}
  - productCode: string
  - priceType: string
  - price: number
  - createdAt: timestamp
  - createdBy: workerId
  - editableUntil: timestamp
  - notes?: string
```

### Optional collections
- `/statistics/daily/{yyyy-MM-dd}_{branchId}`
  - `totalItems`: number
  - `totalByPriceType`: map<string, number>
  - `updatedAt`: timestamp

- `/app_metadata/config`
  - `version`: string
  - `branchesEnabled`: boolean

## 5. Why this Firestore structure
- Entries as subcollections under branches let you query per-branch easily.
- Storing `createdBy` and `editableUntil` enforces edit rules server-side.
- Optional `statistics/daily` reduces read cost on admin dashboards.

## 6. Index recommendations
- Index on `createdAt`, composite index on (`createdBy`, `createdAt`).
- Index on `priceType` for aggregated queries.

## 7. Security rules (core logic)
- Use Firebase Auth for identity.
- Worker create: allow if registered in `/branches/{branchId}/workers/{uid}`.
- Worker update: allow if `uid == createdBy` AND `now < editableUntil`.
- Admin full read/write if `/admins/{uid}` exists.

## 8. Riverpod providers
- `authProvider` — stream of Firebase user
- `entriesStreamProvider` — per branch & date
- `dailyStatsProvider` — daily aggregates
- `branchesProvider` — branch list
- `settingsProvider` — app settings

## 9. Worker App
- Login
- Home (entry form + stats)
- History (editable today’s entries)
- Settings

## 10. Admin App
- Login
- Branch list + stats
- Branch detail (entries list, edit any)
- Dashboard (totals, grouped by priceType)

## 11. Roadmap (steps)
1. Setup Flutter + Firebase
2. Implement Auth
3. Configure Firestore schema
4. Repositories and mappers
5. Worker Home + Entry
6. History + Edit logic
7. Admin pages
8. Statistics (client or Cloud Functions)
9. Offline caching
10. Testing & release

## 12. References
- https://firebase.google.com/docs/firestore
- https://riverpod.dev
- https://firebase.google.com/docs/auth
