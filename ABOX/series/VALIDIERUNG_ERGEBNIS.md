# AMO PUBLICATION – Validierungsergebnis

**Stand:** 2026-10-31. Maßgeblich ist der volle Lauf von `_runner/validate.py`.
**Skript:** `_runner/validate.py`
**Voller Lauf:** Exit-Code 0. Ergebnis-Digest `b58bcb8c89aefb486db397f787524f929be94ddcf4c3440e431650fc1d8f61a7`. Datum 2026-10-31T11:03:57+00:00. Dauer 1771.8 s. Jobs 3. Python 3.12.3. Der Lauf nutzte kein `--only`. Die AMO-Suiten dieses Laufs sind 22/22 SHACL, 1 CONSTRUCT-Datei und 1 Schritt, 132/132 Queries. Das Zertifikat hält python _runner/validate.py fest. Dieser Lauf hat diesen Digest gedruckt.

## Ausführung

From the tree root:

```powershell
python _runner/validate.py
```

## Ergebnisse (`_runner/validate.py`)

### 1. AMO_abox_valid – CONSTRUCT + SHACL

- **CONSTRUCT:** AMO `01_isSpatialScopeOf.rq`
- **SHACL:** conforms = true [OK]. 0 Violations. 0 Warnings.
- **Triples:** 175 roh, 185 nach CONSTRUCT (Wachstum 10)
- Geladene Hülle `OCP+OULD+AMO`. Shapes `AMO`.
- Enthält optional `amo:hasBoundary` (Projektumriss-Polygon)

### 2. AMO_abox_area_with_boundary – CONSTRUCT + SHACL

- **SHACL:** conforms = true [OK]. 0 Violations. 0 Warnings.
- **Triples:** 14 roh, 14 nach CONSTRUCT
- Geladene Hülle `OCP+OULD+AMO`. Shapes `AMO`.
- Demonstriert die optionale Area-Boundary via `amo:hasBoundary`

### 3. Failcase AMO_abox_invalid_anchor_no_spatial_description [OK]

- **Erwartet:** conforms = false (Anchor ohne räumliche Beschreibung)
- **Tatsächlich:** conforms = false [OK]

### 4. Failcase AMO_abox_invalid_scope_wrong_target [OK]

- **Erwartet:** conforms = false (`amo:hasSpatialScope` zeigt auf `amo:Area` statt `amo:Anchor`)
- **Tatsächlich:** conforms = false [OK]

### 5. Ankerlinie

- `AMO_abox_invalid_anchorline_no_crs.ttl`: eine Violation `amo:AnchorShape` an `ex:Anchor_Line_NoCrs`, 0 Warnings. Die Shape `amo:AnchorLineGeometryShape` bleibt still.
- `AMO_abox_invalid_anchorline_polygon.ttl`: eine Violation `amo:AnchorLineGeometryShape` an `ex:Anchor_Line_Poly`, 0 Warnings.
- `AMO_abox_invalid_anchorline_exclusivity.ttl`: eine Violation `amo:AnchorPhysicalExclusivityShape` an `ex:Anchor_Line_Excl`, 0 Warnings.
- `AMO_abox_valid_anchorline_coexistence.ttl`: conforms, 0 Violations, 0 Warnings. Zwei Ankerlinien mit demselben Linienzug und überlappenden Ist-Bauintervallen bleiben gültig. Das Kind ohne eigenen Spatial Scope bleibt gültig.

## Weitere AMO-Failcases (nur Batch)

Im PUBLICATION-Batch (vier Schichten OCP/OCCP/OULD/AMO, ohne CONSTRUCT-Pipeline) ebenfalls **amo: FAIL**, **OCP/OCCP/OULD: PASS**:

| Datei | AMO-Verletzung (Kurz) |
|-------|------------------------|
| `AMO_abox_invalid_entity_without_scope.ttl` | fehlendes `hasSpatialScope` |
| `AMO_abox_invalid_missing_anchor.ttl` | `amo:AreaShape` an `ex:Area_Project_B` |
| `AMO_abox_invalid_ue_without_scope.ttl` | fehlendes `hasSpatialScope` an Root-UpdatableEntity |

Details: `validation_out/report.md` des PUBLICATION-Runners.

## Regressionstests

- SHACL AMO_abox_valid: conforms = true
- SHACL AMO_abox_area_with_boundary: conforms = true
- Failcase anchor_no_spatial_description: conforms = false [OK]
- Failcase scope_wrong_target: conforms = false [OK]
