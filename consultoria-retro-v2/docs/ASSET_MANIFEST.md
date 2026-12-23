# 3D Asset Manifest

This file is the project-side index. It does not replace or modify source assets in Google Drive.

## Status vocabulary
- approved: owner explicitly approved this exact version for use.
- candidate: available for review; not approved for runtime.
- preliminary: preview, draft or incomplete source; not approved for runtime.

## Known Drive state (2026-12-23)
| Asset | Source status | Runtime status | Notes |
|---|---|---|---|
| Room 01 — Atendimento | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Room 02 — Direção | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Room 03 — Financeiro | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Room 04 — Marketing | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Room 05 — Programação | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Room 06 — Descanso | Approved preview; GLB not delivered | preliminary | Do not invent a GLB or treat preview as model. |
| Room 07 — Fumódromo | GLB exists in Drive | preliminary until copied/versioned and re-confirmed | Preserve source. |
| Composite hub | Concept approved; existing GLB predates latest room models | candidate | Needs recomposition from latest approved room versions. |
| Jolly mascot | Visual reference provided | candidate reference only | No generated model is approved. |

## Required fields for each future manifest entry
- assetId
- assetType (room, character, prop, texture, animation)
- displayName
- companyId or global
- sourceSystem
- sourceFileId / sourceUrl
- sourceVersion
- workingCopyPath
- format
- status
- ownerApproval (who, when, exact version)
- checksum (when available)
- notes

## Rules
- Never overwrite Drive originals.
- Never promote an asset to approved based on a preview image alone.
- Do not replace the Jolly reference with generic primitive geometry.
- Keep asset paths replaceable through the runtime manifest.
- Missing assets must be represented as missing/pending, not fabricated.
