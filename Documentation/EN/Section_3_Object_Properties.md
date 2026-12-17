## Section 3: Object Properties

Object Properties define the core relationships between Areas, Anchors and artefacts. See `TBOX/AMO_TBOX.ttl` for the full definitions.

### amo:hasAnchor / amo:isAnchorOf
- Area ↔ Anchors (bidirectional, inverse)

### amo:hasAreaLifecycle
- Area → ocp:Lifecycle (subproperty of ocp:hasLifecycle)
- Direct bridge between spatial and temporal modelling

### amo:hasSpatialScope / amo:isSpatialScopeOf
- `amo:hasSpatialScope` links an entity to an `amo:Anchor`. `amo:isSpatialScopeOf` is the inverse property and may be materialised via CONSTRUCT (`01_isSpatialScopeOf.rq`).
- Subjects of `amo:hasSpatialScope` have no fixed `rdfs:domain`/`rdfs:range` in the TBox. Expected types are enforced by `amo:HasSpatialScopeUsageShape` and `amo:IsSpatialScopeOfUsageShape`.
- Spatial scope of files, cMods, reports
- For bundles (`prov:Collection`, e.g. cMods) an own scope is optional; `prov:hadMember` does not inherit scope, neither from the bundle to its members nor vice versa.

### amo:hasCRS / amo:hasGeometry / amo:hasBoundary
- CRS resource (e.g. EPSG URI), geometry (geo:Geometry)
- `amo:hasBoundary`: optional Area → geo:Geometry for boundary/outline (project area polygon, site envelope); conceptually related to `amo:hasGeometry`; same geo:Geometry range

### ould:hasLinkedData (from OULD)
- In the AMO context: one of three permitted forms of spatial description of an Anchor
