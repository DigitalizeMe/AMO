## Section 5: SHACL shapes

The TTL file defines **11** node shapes. This section lists the full inventory in TTL order. Narrative explanations are kept where they existed before.

### Inventory

| Shape | Target | Severity | SPARQL | Message (truncated) |
|---|---|---|---|---|
| `amo:AreaShape` | amo:Area | Violation | no | Area must have at least one Anchor and a coordinate reference system (CRS or CRS code). |
| `amo:AreaLifecycleShape` | amo:Area | Warning | no | When used, amo:hasAreaLifecycle must link to at most one ocp:Lifecycle (warning severity). |
| `amo:AnchorShape` | amo:Anchor | Violation | no | Anchor must belong to exactly one Area and must have at least one valid spatial description (geometry, IFC element, or linked GIS/BIM file). |
| `amo:GeometryShape` | geo:Geometry | Violation | no | Geometry nodes must provide at least one WKT representation. |
| `amo:SpatiallyScopedEntityShape` | SPARQL target (root `ould:UpdatableEntity` without `ould:hasParent`) | Violation | no | Top-level spatially scoped entities (ould:UpdatableEntity without ould:hasParent) must have at least one amo:hasSpatialScope link to an Anch |
| `amo:AnchorPhysicalExclusivityShape` | amo:Anchor | Violation | yes | Anchor physical exclusivity constraint. |
| `amo:HasSpatialScopeUsageShape` | targetSubjectsOf amo:hasSpatialScope | Violation | no | The subject of amo:hasSpatialScope must be a prov:Entity or an ould:UpdatableEntity. |
| `amo:IsSpatialScopeOfUsageShape` | targetSubjectsOf amo:isSpatialScopeOf | Violation | no | The subject of amo:isSpatialScopeOf must be an amo:Anchor. |
| `amo:WktCrsConsistencyShape` | geo:Geometry | Warning | yes | The CRS IRI inside geo:asWKT must agree with amo:hasCRSCode and amo:hasCRS of the Area or Anchor that carries the geometry. |
| `amo:RefersToIfcElementNonEmptyShape` | targetSubjectsOf amo:refersToIfcElement | Warning | no | amo:refersToIfcElement must be a non-empty string. |
| `amo:AnchorLineGeometryShape` | amo:AnchorLine | Violation | yes | An anchor line must have a LINESTRING geometry with the CRS IRI in the WKT literal. |

### Individual entries

### amo:AreaShape (target: amo:Area)
- **Severity**: Violation
- **Message**: Area must have at least one Anchor and a coordinate reference system (CRS or CRS code).
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:AreaLifecycleShape (target: amo:Area)
- **Severity**: Warning
- **Message**: When used, amo:hasAreaLifecycle must link to at most one ocp:Lifecycle (warning severity).
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:AnchorShape (target: amo:Anchor)
- **Severity**: Violation
- **Message**: Anchor must belong to exactly one Area and must have at least one valid spatial description (geometry, IFC element, or linked GIS/BIM file).
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:GeometryShape (target: geo:Geometry)
- **Severity**: Violation
- **Message**: Geometry nodes must provide at least one WKT representation.
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:SpatiallyScopedEntityShape (target: SPARQL target)
- **Severity**: Violation
- **Message**: Top-level spatially scoped entities (ould:UpdatableEntity without ould:hasParent) must have at least one amo:hasSpatialScope link to an Anchor. Child entities inherit scope. Excludes amo:Anchor, ould:LinkedData and ould:Update.
- **Mechanism**: `sh:target` is a SPARQL target selecting root `ould:UpdatableEntity` without `ould:hasParent`; `sh:minCount 1` on `amo:hasSpatialScope` → `amo:Anchor` (see TTL).

### amo:AnchorPhysicalExclusivityShape (target: amo:Anchor)
- **Severity**: Violation
- **Message**: Anchor physical exclusivity constraint.
- **Mechanism**: contains `sh:sparql` (see TTL).

### amo:HasSpatialScopeUsageShape (target: targetSubjectsOf amo:hasSpatialScope)
- **Severity**: Violation
- **Message**: The subject of amo:hasSpatialScope must be a prov:Entity or an ould:UpdatableEntity.
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:IsSpatialScopeOfUsageShape (target: targetSubjectsOf amo:isSpatialScopeOf)
- **Severity**: Violation
- **Message**: The subject of amo:isSpatialScopeOf must be an amo:Anchor.
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:WktCrsConsistencyShape (target: geo:Geometry)
- **Severity**: Warning
- **Message**: The CRS IRI inside geo:asWKT must agree with amo:hasCRSCode and amo:hasCRS of the Area or Anchor that carries the geometry.
- **Mechanism**: contains `sh:sparql` (see TTL).

### amo:RefersToIfcElementNonEmptyShape (target: targetSubjectsOf amo:refersToIfcElement)
- **Severity**: Warning
- **Message**: amo:refersToIfcElement must be a non-empty string.
- **Mechanism**: property constraints without SPARQL (see TTL).

### amo:AnchorLineGeometryShape (target: amo:AnchorLine)
- **Severity**: Violation
- **Message**: An anchor line must have a LINESTRING geometry with the CRS IRI in the WKT literal.
- **Mechanism**: contains `sh:sparql` (see TTL).










