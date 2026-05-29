# NHSPS Programme Manager — Power Apps Code App

Pro-code Power Apps application (React + TypeScript + Vite) for programme intake,
planning, team allocation, and weekly roadmap (Gantt) visualisation, with
SharePoint and Azure DevOps integration.

Companion to:
- `NHSPS_Programme_Manager_Technical_Spec_v1.0.docx` (build specification)
- `NHSPS_Programme_Manager_Wireframes_v1.0.docx` (screen wireframes)

---

## Run locally (mock data — no Power Platform needed yet)

```bash
npm install
npm run dev      # http://localhost:3000
```

The app boots with `USE_MOCK = true` (see `src/services/index.ts`) so every
screen renders against `src/lib/mockData.ts`. No connectors, licences, or
`pac` auth required to develop UI.

Other scripts:
```bash
npm run build        # type-check + production build
npm run typecheck    # tsc --noEmit
npm run preview      # preview the production build
npm test             # Vitest — service invariants + week math (14 tests)
npm run test:watch   # Vitest watch mode
```

## Tests

`npm test` runs Vitest over the pure logic and the service layer (mock mode).
Each service test imports a fresh module graph so the in-memory stores reset.
Locks in the key invariants: convert→promote (atomic), push→epic-id persisted,
calendar save round-trip, capacity = sum of assignments, duplicate-assignment
blocked, and **the DevOps PAT never leaks** through any getter.

## Backend / deployment

See [`dataverse/README.md`](dataverse/README.md) for the Dataverse schema
(`schema.json`), a Web API table-creation script, and the `pac` scripts for
auth → `code init` → data sources → solution export/import (DEV→Test→Prod).

---

## Project structure

```
src/
  main.tsx              App entry — wraps in PowerProvider + Router
  App.tsx               Routes + role gating
  PowerProvider.tsx     Power Platform runtime context (user, role, env)  ← SDK init goes here
  index.css             All styling (palette from the wireframes)
  components/
    NavRail.tsx          Persistent left navigation (role-gated)
    TopBar.tsx           Screen header + environment chip
    Chip.tsx             Priority / RAG / status chips
    Gantt.tsx            Weekly CSS-grid Gantt (W1–W52, today marker)
  screens/
    IntakeScreen.tsx     Gallery + detail + sync
    PlanningScreen.tsx   Kanban status board + convert-to-project
    TeamScreen.tsx       Projects by phase + engineer capacity
    RoadmapScreen.tsx    Filters + Gantt
    AdminScreen.tsx      Tabs + SharePoint connection wizard
  services/
    index.ts             Service seam — mock today, connector clients later
  models/
    types.ts             Clean domain types (Dataverse logical names noted)
  lib/
    weeks.ts             FY week calendar + Gantt math
    mockData.ts          Local sample data
```

---

## Going live (wire to Power Platform)

1. **Prerequisites**: Managed Environment + Premium per-user licences;
   Code Apps enabled in the environment.
2. **Auth**: `pac auth create --environment <DEV env URL>`
3. **Initialise the code app** (adds the Power Apps SDK):
   ```bash
   pac code init --displayName "NHSPS Programme Manager"
   ```
   Then initialise the SDK inside `src/PowerProvider.tsx` (replace the mock
   user resolution with the real `initialize()` + Office365Users `getMyProfile`).
4. **Add data sources** (generates typed clients):
   ```bash
   pac code add-data-source --apiId .../dataverse
   pac code add-data-source --apiId .../sharepointonline
   pac code add-data-source --apiId .../office365users
   ```
5. **Flip the seam**: set `USE_MOCK = false` in `src/services/index.ts` and
   implement the `// LIVE:` branches, mapping generated `nhsps_*` models to the
   domain types in `src/models/types.ts`.
6. **Run against the platform / deploy**:
   ```bash
   pac code run     # local dev against Power Platform (dev tunnel)
   pac code push    # publish to the environment
   ```

> The `pac code` flags above are indicative — confirm against current Microsoft
> Learn docs, as the Code Apps feature has evolved quickly.

---

## Notes / decisions

- **No Power Fx**: business logic from the spec lives in TypeScript
  (`src/lib/weeks.ts`, services, components).
- **Domain types vs connector models**: the UI never touches `nhsps_*` shapes
  directly — the service layer maps them. This isolates SDK regeneration churn.
- **Delegation still applies**: push filters/paging into Dataverse OData queries
  in the `// LIVE:` branches; don't pull whole tables to the client.
- **Gantt**: MVP is a hand-rolled CSS-grid renderer. Swap for PCF/Syncfusion if
  drag-to-reschedule or dependency links are needed (Spec §5).
- **Secrets**: never commit PATs/connection secrets — store DevOps PATs in
  `nhsps_adminconfig` / a secure store, not in the repo.
```
# Project-manager
