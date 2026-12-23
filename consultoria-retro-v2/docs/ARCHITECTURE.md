# Architecture — ConsultorIA Retrô V2

## Proposed stack
- React + TypeScript + Vite.
- React Three Fiber / Three.js for the interactive isometric office.
- Responsive 2D fallback for the same domain data and actions.
- Modular domain model, with companyId required on company-scoped records.

## Main modules
- Dashboard (Hoje)
- OfficeScene (3D scene, room selection, agent selection, camera controls)
- OfficeFallback (2D room/agent list)
- Companies (up to four isolated workspaces)
- Rooms (Conversa, Tarefas, Arquivos, Memória)
- Agents and Tasks
- File Registry and Asset Manifest
- Memory Explorer
- Approval Queue
- Audit Log
- Settings and Integration Adapters

## Data isolation
Every company-scoped record must carry companyId. Queries, selectors and mutations must be scoped to the active company at the domain/service layer, not only hidden by the UI. Shared/global records must be explicitly marked global. Avoid implicit cross-company search or memory retrieval.

## 3D scene
The scene should be assembled from replaceable GLB assets. Load room and character assets through a manifest rather than hard-coded paths. Keep the scene interactive and performant:
- Selectable rooms and agents.
- Camera orbit/zoom with bounded controls.
- Click targets with accessible 2D equivalents.
- Loading, missing-asset and WebGL-error states.
- Lazy loading of rooms/characters where practical.

Do not generate the Jolly from primitive shapes. Use only an owner-approved character asset. A missing asset should use a clearly labeled placeholder card, not an invented mascot.

## Asset pipeline
1. Preserve original Drive source.
2. Copy an asset to the project workspace with source ID/link, version and checksum if available.
3. Record status: approved, candidate or preliminary.
4. Require owner approval before promoting to approved runtime asset.
5. Keep asset replacement independent of scene logic.

## Pachat adapter
Until a supported API connection is confirmed, implement a documented adapter interface that produces a copyable message payload and marks delivery as manual/pending. Never show a false sent state.

## Persistence and audit
Use a repository/service boundary so storage can evolve without rewriting UI. All consequential mutations create audit events. Approval events must preserve the exact approved payload and actor.

## Quality gates
- Mobile 2D fallback is usable without WebGL.
- Company switching cannot leak data or memory.
- Missing integrations are visibly marked as unavailable/pending.
- Missing 3D assets do not break navigation.
- Every approval and change has a traceable history.
- Demo data is labeled as demo.
