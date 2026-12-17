## Abschnitt 5: SHACL-Shapes

Die Datei enthält **11** NodeShapes. Dieser Abschnitt führt das vollständige Inventar in der Reihenfolge der TTL-Datei. Ausführliche Erläuterungen stehen bei den Shapes, für die bereits narrative Texte vorlagen.

### Inventar

| Shape | Ziel | Severity | SPARQL | Meldung (gekürzt) |
|---|---|---|---|---|
| `amo:AreaShape` | amo:Area | Violation | nein | Area must have at least one Anchor and a coordinate reference system (CRS or CRS code). |
| `amo:AreaLifecycleShape` | amo:Area | Warning | nein | When used, amo:hasAreaLifecycle must link to at most one ocp:Lifecycle (warning severity). |
| `amo:AnchorShape` | amo:Anchor | Violation | nein | Anchor must belong to exactly one Area and must have at least one valid spatial description (geometry, IFC element, or linked GIS/BIM file). |
| `amo:GeometryShape` | geo:Geometry | Violation | nein | Geometry nodes must provide at least one WKT representation. |
| `amo:SpatiallyScopedEntityShape` | SPARQL-Target (Root-`ould:UpdatableEntity` ohne `ould:hasParent`) | Violation | nein | Top-level spatially scoped entities (ould:UpdatableEntity without ould:hasParent) must have at least one amo:hasSpatialScope link to an Anch |
| `amo:AnchorPhysicalExclusivityShape` | amo:Anchor | Violation | ja | Anchor physical exclusivity constraint. |
| `amo:HasSpatialScopeUsageShape` | targetSubjectsOf amo:hasSpatialScope | Violation | nein | The subject of amo:hasSpatialScope must be a prov:Entity or an ould:UpdatableEntity. |
| `amo:IsSpatialScopeOfUsageShape` | targetSubjectsOf amo:isSpatialScopeOf | Violation | nein | The subject of amo:isSpatialScopeOf must be an amo:Anchor. |
| `amo:WktCrsConsistencyShape` | geo:Geometry | Warning | ja | The CRS IRI inside geo:asWKT must agree with amo:hasCRSCode and amo:hasCRS of the Area or Anchor that carries the geometry. |
| `amo:RefersToIfcElementNonEmptyShape` | targetSubjectsOf amo:refersToIfcElement | Warning | nein | amo:refersToIfcElement must be a non-empty string. |
| `amo:AnchorLineGeometryShape` | amo:AnchorLine | Violation | ja | An anchor line must have a LINESTRING geometry with the CRS IRI in the WKT literal. |

### Einzeleinträge

### amo:AreaShape (Ziel: amo:Area)
- **Severity**: Violation
- **Meldung**: Area must have at least one Anchor and a coordinate reference system (CRS or CRS code).
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:AreaLifecycleShape (Ziel: amo:Area)
- **Severity**: Warning
- **Meldung**: When used, amo:hasAreaLifecycle must link to at most one ocp:Lifecycle (warning severity).
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:AnchorShape (Ziel: amo:Anchor)
- **Severity**: Violation
- **Meldung**: Anchor must belong to exactly one Area and must have at least one valid spatial description (geometry, IFC element, or linked GIS/BIM file).
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:GeometryShape (Ziel: geo:Geometry)
- **Severity**: Violation
- **Meldung**: Geometry nodes must provide at least one WKT representation.
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:SpatiallyScopedEntityShape (Ziel: SPARQL target)
- **Severity**: Violation
- **Meldung**: Top-level spatially scoped entities (ould:UpdatableEntity without ould:hasParent) must have at least one amo:hasSpatialScope link to an Anchor. Child entities inherit scope. Excludes amo:Anchor, ould:LinkedData and ould:Update.
- **Mechanismus**: `sh:target` ist ein SPARQL-Target für root-`ould:UpdatableEntity` ohne `ould:hasParent`; `sh:minCount 1` auf `amo:hasSpatialScope` → `amo:Anchor` (siehe TTL).

### amo:AnchorPhysicalExclusivityShape (Ziel: amo:Anchor)
- **Severity**: Violation
- **Meldung**: Anchor physical exclusivity constraint.
- **Mechanismus**: enthält `sh:sparql` (siehe TTL).

### amo:HasSpatialScopeUsageShape (Ziel: targetSubjectsOf amo:hasSpatialScope)
- **Severity**: Violation
- **Meldung**: The subject of amo:hasSpatialScope must be a prov:Entity or an ould:UpdatableEntity.
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:IsSpatialScopeOfUsageShape (Ziel: targetSubjectsOf amo:isSpatialScopeOf)
- **Severity**: Violation
- **Meldung**: The subject of amo:isSpatialScopeOf must be an amo:Anchor.
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:WktCrsConsistencyShape (Ziel: geo:Geometry)
- **Severity**: Warning
- **Meldung**: The CRS IRI inside geo:asWKT must agree with amo:hasCRSCode and amo:hasCRS of the Area or Anchor that carries the geometry.
- **Mechanismus**: enthält `sh:sparql` (siehe TTL).

### amo:RefersToIfcElementNonEmptyShape (Ziel: targetSubjectsOf amo:refersToIfcElement)
- **Severity**: Warning
- **Meldung**: amo:refersToIfcElement must be a non-empty string.
- **Mechanismus**: Property-Constraints ohne SPARQL (siehe TTL).

### amo:AnchorLineGeometryShape (Ziel: amo:AnchorLine)
- **Severity**: Violation
- **Meldung**: An anchor line must have a LINESTRING geometry with the CRS IRI in the WKT literal.
- **Mechanismus**: enthält `sh:sparql` (siehe TTL).









