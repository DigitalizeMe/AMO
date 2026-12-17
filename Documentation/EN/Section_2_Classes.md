## Section 2: Classes (Core Elements)

The AMO ontology defines three core classes, `amo:Area`, `amo:Anchor` and `amo:AnchorLine`, and otherwise relies on PROV-O, OULD, and GeoSPARQL.

### amo:Area
- Spatial regions (project area, construction site, plot, construction section)
- At least one Anchor via `amo:hasAnchor`, at least one CRS specification
- Optionally, a boundary via `amo:hasBoundary` pointing to a geo:Geometry node (e.g., project outline polygon, site envelope)
- Top-level spatial container in the AMO model

### amo:Anchor
- Subclass of `ould:UpdatableEntity`; every anchor can therefore carry its own update chain (`ould:hasUpdateChain`), e.g. for introducing or changing its LinkedData.
  - In CMA2 S01 to S04 the Building 2 anchor carries, for example purposes, a georeferenced placeholder file with the footprint polygon and its own update chain. The building IFC model linked via `amo:hasSpatialScope` is thereby georeferenced indirectly.
- Spatial anchors within an Area
- Exactly one Area via `amo:isAnchorOf`, at least one CRS specification, at least one spatial description (geometry, IFC ref, or LinkedData)
- Docking point for spatial references

### amo:AnchorLine
Subclass of `amo:Anchor` and therefore of `ould:UpdatableEntity`. An anchor line is an anchor. Its spatial description is a LINESTRING. A leading CRS IRI in the WKT literal is allowed and not required. Exclusivity, the area and spatial scope apply as for every anchor. Stationing and IFC linear placement are not part of this class. Points and polygons remain WKT variants of `amo:Anchor` and have no class of their own.

See `TBOX/AMO_TBOX.ttl` for full definitions. For detailed per-class descriptions, SHACL constraints, and examples, refer to the German `Abschnitt_2_Klassen.md` and the source ontologies.
