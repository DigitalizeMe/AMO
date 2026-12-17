## AMO Competency Questions (CQs)

The following 6 CQs verify that the AMO ontology covers the central use cases. They can be executed over all 22 example ABoxes in `ABOX/series/`.

### CQ1 – Which Areas exist and which Anchors do they contain?

Inventory of all Areas and their Anchors. Basis for spatial overviews.

### CQ2 – What spatial scope applies to an IFC file or document?

Mapping of `prov:Entity` (IFC, PDF, etc.) to their spatial scopes (Anchors).

### CQ3 – What geometry (WKT) and CRS does each Anchor have?

Spatial details per Anchor – for GIS analysis and visualizations. The height 125 on the height-reference point is a chosen example value in metres and has no survey source.

### CQ4 – Which Areas have an Area-Lifecycle (amo:hasAreaLifecycle)?

Identification of Areas with temporal project tracking via OCP.

### CQ5 – Which entities are bound to which Anchor?

Overview of all spatially located artefacts (IFC, cMods, documents) per Anchor.

### CQ6 – Which files with a path belong to one Anchor?

The query is fixed to anchor `ex:Anchor_Building2_A` and returns rows only for ABoxes that contain this anchor.

File paths via `ould:hasOfflineData` and `ould:hasOnlineData` for one fixed example anchor. Other series graphs do not contain that anchor and return an empty result.

---

**SPARQL Queries** (one .rq file per CQ, reproducible like OCP/OCCP):

| CQ | File |
|----|------|
| CQ1 | `SPARQL/series/CQ1_Areas_and_Anchors.rq` |
| CQ2 | `SPARQL/series/CQ2_Spatial_Scope_of_Entity.rq` |
| CQ3 | `SPARQL/series/CQ3_Anchor_Geometry_and_CRS.rq` |
| CQ4 | `SPARQL/series/CQ4_Areas_with_Lifecycle.rq` |
| CQ5 | `SPARQL/series/CQ5_Entities_per_Anchor.rq` |
| CQ6 | `SPARQL/series/CQ6_Files_of_Anchor.rq` |

**Execution** (from project root, after `pip install -r requirements.txt`):

```powershell
python _runner/validate.py
```

**Verification**: The runner compares the results with expected_results. All 132 queries (22 ABoxes × 6 CQs) must match.
