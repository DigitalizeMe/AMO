# AMO Beispiel-ABOXen

Beispiel-ABOXen für die AMO-Ontologie. Polygone und Punkte am Ursprung von EPSG:25832 sind schematische Beispielgeometrie. Sie sind keine vermessene Umrisslinie.

### Valide Beispiele

| Datei | Beschreibung |
|-------|--------------|
| **AMO_abox_valid.ttl** | Kanonisches Beispiel: Area mit drei Anchors (Polygon, IFC-ref, LinkedData), cMod-Hierarchie, Area-Lifecycle |
| **AMO_abox_anchor_point_sensor.ttl** | Point-Anchor für Sensordaten (CSV/JSON) |
| **AMO_abox_anchor_ifc_only.ttl** | Anchor mit ausschließlich IFC-Referenz (22-stelliges IFC-GlobalId, keine Geometrie, kein LinkedData) |
| **AMO_abox_anchor_gis_linkeddata_only.ttl** | Anchor mit ausschließlich GIS-LinkedData (GeoJSON) |
| **AMO_abox_anchor_three_points_local_ks.ttl** | Drei-Punkt-Anchor-Set für lokales Koordinatensystem. Der Höhenreferenzpunkt trägt POINT Z. Die Höhe 125 ist ein gewählter Beispielwert in Metern ohne Vermessungsquelle |
| **AMO_abox_area_with_boundary.ttl** | Area mit optionaler Boundary (amo:hasBoundary auf geo:Geometry mit WKT-Polygon) und einem Anchor innerhalb der Boundary |
| **AMO_abox_gm_multi_anchor_scope.ttl** | GM mit mehreren räumlichen Scopes (Gebäude + Parkplatz) |
| **AMO_abox_valid_anchor_exclusivity_endsphase.ttl** | Rückbauende nur über ocp:endsPhase. Die Exklusivität bleibt konform |
| **AMO_abox_valid_prov_entity_without_scope.ttl** | Reine prov:Entity ohne amo:hasSpatialScope bleibt konform |
| **AMO_abox_valid_anchorline_coexistence.ttl** | Zwei Ankerlinien mit demselben Linienzug und überlappenden Ist-Bauintervallen. Ein Kind erbt den Scope. Bleibt konform |

### Invalid-Beispiele (SHACL-Testfälle)

Die Treffer entsprechen `expected_validation.csv`.

| Datei | Verletzung |
|-------|------------|
| **AMO_abox_invalid_missing_anchor.ttl** | `amo:AreaShape` an `ex:Area_Project_B`. Area ohne `amo:hasAnchor`. Kein Dangling-IRI |
| **AMO_abox_invalid_anchor_no_spatial_description.ttl** | `amo:AnchorShape` an `ex:Anchor_Invalid_C`. Anchor ohne Geometrie, IFC und LinkedData |
| **AMO_abox_invalid_entity_without_scope.ttl** | `amo:SpatiallyScopedEntityShape` an `ex:IFC_Project_D_v1` |
| **AMO_abox_invalid_ue_without_scope.ttl** | `amo:SpatiallyScopedEntityShape` an `ex:IFC_Project_U_v1` |
| **AMO_abox_invalid_scope_wrong_target.ttl** | `amo:HasSpatialScopeUsageShape` und `amo:SpatiallyScopedEntityShape` an `ex:Entity_WrongScope_E`. `amo:IsSpatialScopeOfUsageShape` an `ex:Area_Project_E`. Der Scope zeigt auf eine Area |
| **AMO_abox_invalid_anchor_exclusivity_startsphase.ttl** | `amo:AnchorPhysicalExclusivityShape` an `ex:Anchor_Excl_Start`. Phasenbeginn nur über ocp:startsPhase |
| **AMO_abox_invalid_crs_blank_node.ttl** | `amo:AreaShape` an `ex:Area_Crs_Blank`. `amo:hasCRS` ist ein Blank Node |
| **AMO_abox_invalid_empty_ifc_ref.ttl** | Warning `amo:RefersToIfcElementNonEmptyShape` an `ex:Anchor_Empty_Ifc`. Leere IFC-Referenz |
| **AMO_abox_invalid_wkt_crs_mismatch.ttl** | Warning `amo:WktCrsConsistencyShape` an `ex:Geom_Wkt_Mismatch`. WKT-CRS und `amo:hasCRSCode` widersprechen sich |
| **AMO_abox_invalid_anchorline_no_crs.ttl** | `amo:AnchorShape` an `ex:Anchor_Line_NoCrs`. Ankerlinie ohne `amo:hasCRS` und ohne `amo:hasCRSCode` |
| **AMO_abox_invalid_anchorline_polygon.ttl** | `amo:AnchorLineGeometryShape` an `ex:Anchor_Line_Poly`. Polygon statt LINESTRING |
| **AMO_abox_invalid_anchorline_exclusivity.ttl** | `amo:AnchorPhysicalExclusivityShape` an `ex:Anchor_Line_Excl`. Zwei Ist-Baubeginne ohne Ist-Rückbauende an derselben Linie |

**CQ-Ausführung**: Siehe `Documentation/DE/CQs.md` bzw. `_runner/validate.py`. 22 ABoxen und 6 Abfragen ergeben 132 Paare.
