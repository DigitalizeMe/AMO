## Section 6: Application Examples and Best Practices

This section presents typical ABOX scenarios for AMO as well as recommended modelling patterns. The examples correspond to the ABOX files under `ABOX/series/`.

### 6.1 Simple Valid Scenario: One Area with Multiple Anchors and Linked Artefacts

**Description**  
A project Area with three Anchors:
- a site Anchor with polygon,
- a building Anchor with polygon + IFC reference,
- a building Anchor with LinkedData (IFC file).
Several IFC and ABox files are bound to these Anchors via `amo:hasSpatialScope`.
The Area also has an Area-Lifecycle (`amo:hasAreaLifecycle`) with a minimal planning phase, representing the temporal dimension of the overall project.

**RDF sketch (simplified)**:

```turtle
ex:AMO_cMod_1 a prov:Collection ;
    dct:title "Area Model cMod for Project Area A"@en ;
    prov:hadMember ex:Area_A , ex:IFC_AMO_A , ex:GM1_cMod , ex:GM2_cMod .

ex:Area_A a amo:Area ;
    dct:title "Project Area A"@en ;
    amo:hasCRS <http://www.opengis.net/def/crs/EPSG/0/25832> ;
    amo:hasAnchor ex:Anchor_Site_A , ex:Anchor_Building1_A , ex:Anchor_Building2_A ;
    amo:hasAreaLifecycle ex:Area_A_LC .   # NEW: Area-Lifecycle

ex:Anchor_Site_A a amo:Anchor ;
    amo:isAnchorOf ex:Area_A ;
    amo:hasCRS <http://www.opengis.net/def/crs/EPSG/0/25832> ;
    amo:hasGeometry ex:Geom_Site_A .

ex:Geom_Site_A a geo:Geometry ;
    geo:asWKT "<http://www.opengis.net/def/crs/EPSG/0/25832> POLYGON((0 0, 100 0, 100 100, 0 100, 0 0))"^^geo:wktLiteral .

ex:Anchor_Building1_A a amo:Anchor ;
    amo:isAnchorOf ex:Area_A ;
    amo:hasCRSCode "EPSG:25832" ;
    amo:hasGeometry ex:Geom_Building1_A ;
    amo:refersToIfcElement "IFC-Guid-123" .

ex:IFC_AMO_A a prov:Entity , ould:UpdatableEntity ;
    dct:title "Area Model IFC v1"@en ;
    dct:format "application/x-ifc" ;
    amo:hasSpatialScope ex:Anchor_Site_A , ex:Anchor_Building1_A , ex:Anchor_Building2_A .
```

**SHACL validation**  
This scenario satisfies:
- `amo:AreaShape` (at least one Anchor, CRS present),
- `amo:AnchorShape` (exactly one Area, CRS + spatial description per Anchor),
- `amo:GeometryShape` (WKT for all geometries),
- `amo:SpatiallyScopedEntityShape` (spatial scope for root `ould:UpdatableEntity` without `ould:hasParent`, excluding `amo:Anchor`, `ould:LinkedData` and `ould:Update`),
- `amo:AnchorPhysicalExclusivityShape` (no overlapping physical presence at the same Anchor; only actual times, `ocp:hasActualTime`, are counted),
- `ocsh:ActivePhasePrerequisiteShape` in the OCCP shapes (a real phase with an actual boundary is a violation only when the process has neither an actual construction start nor an actual completion; a PhaseD_Usage with an actual beginning needs an actual completion; PhaseX and PhaseH are excluded; estimated phases only are planning).

**Application**  
Ideal as a **baseline** for AMO models: demonstrates how a cMod consistently links an Area, its Anchors and multiple data-bearing artefacts (IFC, ABoxes, reports). The canonical example also includes optional `amo:hasBoundary` for the Area (project outline polygon).

---

### 6.2 Area with Boundary (AMO_abox_area_with_boundary)

**Description**  
Minimal example demonstrating the optional `amo:hasBoundary` property: an Area may define its boundary via a geo:Geometry node (e.g., project outline polygon, site envelope). The boundary geometry must provide `geo:asWKT`.

**RDF sketch (simplified)**:

```turtle
ex:Area_With_Boundary a amo:Area ;
    amo:hasCRSCode "EPSG:25832" ;
    amo:hasAnchor ex:Anchor_Site_Boundary ;
    amo:hasBoundary ex:Geom_Area_Boundary .

ex:Geom_Area_Boundary a geo:Geometry ;
    geo:asWKT "POLYGON((0 0, 200 0, 200 150, 0 150, 0 0))"^^geo:wktLiteral .
```

**Application**  
Use when the overall project area outline or site envelope should be explicitly modelled as a polygon, e.g. for map visualisation or spatial containment checks.

---

### 6.3 Best Practices for AMO Modelling

- **Incremental build-up**: Area → optional Area-Lifecycle → Anchors → geometries/IFC/LinkedData → artefacts with hasSpatialScope
- **Maintain CRS consistently**: Use a consistent CRS for all Areas and Anchors
- **Prefer explicit geometry modelling**: Add WKT even when IFC/LinkedData is present
- **Example ABOXes as reference**: `ABOX/series/` contains AMO_abox_valid (canonical, incl. optional `amo:hasBoundary`), AMO_abox_area_with_boundary (Area with boundary polygon), Anchor variants (Point, IFC-only, GIS-only, 3-point set, Multi-Anchor) and invalid test cases

---

Example ABOX files are under [../../ABOX/](../../ABOX/).

### 6.4 Competency Questions (CQs)

6 CQs as `SPARQL/series/CQ*.rq` (CQ1 to CQ6). The runner executes them via `_runner/validate.py`. `SPARQL/AMO_publication_CQs.ttl` is a parallel catalogue of the same questions and is not loaded by the runner.

1. **CQ1**. Which Areas exist and which Anchors do they contain?
2. **CQ2**. Which spatial scope applies to an entity?
3. **CQ3**. What geometry (WKT) and CRS does each Anchor have?
4. **CQ4**. Which Areas have an Area-Lifecycle (amo:hasAreaLifecycle)?
5. **CQ5**. Which entities (IFC, cMods, documents) are bound to which Anchor?
6. **CQ6**. Which files with a path belong to one Anchor?

**Execution**: `python _runner/validate.py` (from project root)
