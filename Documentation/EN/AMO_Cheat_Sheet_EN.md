### AMO Cheat Sheet (EN)

Quick reference for the AMO ontology (Area Model). Identifiers remain intentionally **English**.

**Core Classes**: amo:Area, amo:Anchor, amo:AnchorLine  
**Object Properties**: amo:hasAnchor, amo:isAnchorOf, amo:hasSpatialScope, amo:hasAreaLifecycle, amo:hasCRS, amo:hasGeometry, amo:hasBoundary  
**Datatype Properties**: amo:hasCRSCode, amo:refersToIfcElement  
**SHACL Shapes**: amo:AreaShape, amo:AreaLifecycleShape (Warning), amo:AnchorShape, amo:GeometryShape, amo:SpatiallyScopedEntityShape, amo:AnchorPhysicalExclusivityShape, amo:HasSpatialScopeUsageShape, amo:IsSpatialScopeOfUsageShape, amo:WktCrsConsistencyShape (Warning), amo:RefersToIfcElementNonEmptyShape (Warning), amo:AnchorLineGeometryShape (Violation)

**Minimal Checklist**: Area has ≥1 Anchor + CRS; each Anchor has exactly 1 Area + CRS + spatial description; each root ould:UpdatableEntity (without ould:hasParent) has ≥1 amo:hasSpatialScope (see amo:SpatiallyScopedEntityShape; excludes amo:Anchor, ould:Update and ould:LinkedData); child entities inherit via hierarchy.

See `Section_6_Application_Examples_and_Best_Practices.md` for RDF sketches and SPARQL queries.
