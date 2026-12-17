### AMO Cheat Sheet (DE)

Kurzreferenz zur AMO-Ontologie (Area Model). Bezeichner bleiben bewusst **englisch**.

**Kernklassen**: amo:Area, amo:Anchor, amo:AnchorLine  
**Object Properties**: amo:hasAnchor, amo:isAnchorOf, amo:hasSpatialScope, amo:hasAreaLifecycle, amo:hasCRS, amo:hasGeometry, amo:hasBoundary  
**Datatype Properties**: amo:hasCRSCode, amo:refersToIfcElement  
**SHACL-Shapes**: amo:AreaShape, amo:AreaLifecycleShape (Warning), amo:AnchorShape, amo:GeometryShape, amo:SpatiallyScopedEntityShape, amo:AnchorPhysicalExclusivityShape, amo:HasSpatialScopeUsageShape, amo:IsSpatialScopeOfUsageShape, amo:WktCrsConsistencyShape (Warning), amo:RefersToIfcElementNonEmptyShape (Warning), amo:AnchorLineGeometryShape (Violation)

**Minimal-Checkliste**: Gebiet hat ≥1 Anker + CRS; jeder Anker hat genau 1 Gebiet + CRS + räumliche Beschreibung; jede root ould:UpdatableEntity (ohne ould:hasParent) hat ≥1 amo:hasSpatialScope; dateiartige Objekte sind ould:UpdatableEntity (siehe amo:SpatiallyScopedEntityShape; ausgenommen amo:Anchor, ould:Update und ould:LinkedData); Kind-Entitäten erben über die Hierarchie.

Siehe `Abschnitt_6_Anwendungsbeispiele_und_Best_Practices.md` für RDF-Skizzen und SPARQL-Queries.
