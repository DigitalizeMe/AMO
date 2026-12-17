## Anhänge

### Glossar

Alphabetische Liste zentraler Begriffe aus der AMO-Ontologie (plus eng verbundene Begriffe aus GeoSPARQL und OULD).

- **amo:Anchor**: Klasse für räumliche Anker innerhalb einer `amo:Area`. Unterklasse von `ould:UpdatableEntity`. Jeder Anker gehört genau zu einem Gebiet (`amo:isAnchorOf`) und muss mindestens eine räumliche Beschreibung besitzen (Geometrie, IFC-Referenz oder LinkedData).
- **amo:AnchorLine**: Unterklasse von `amo:Anchor`. Die räumliche Beschreibung ist eine LINESTRING. Ein führendes CRS-IRI im WKT ist zulässig und nicht Pflicht. Exklusivität, Gebiet und Spatial Scope gelten wie bei jedem Anker. Stationierung und IFC-Linearplatzierung gehören nicht zu dieser Klasse.
- **amo:Area**: Klasse für räumliche Geltungsbereiche (z. B. Projektgebiete, Baufelder, Teilareale). Ein Gebiet hat mindestens einen Anker (`amo:hasAnchor`) und mindestens eine CRS-Information (`amo:hasCRS` oder `amo:hasCRSCode`).
- **amo:AreaShape**: SHACL-NodeShape für `amo:Area`. Erzwingt mindestens einen Anker und mindestens eine CRS-Information.
- **amo:AreaLifecycleShape**: SHACL-NodeShape für `amo:Area` (Warning-Severity). Falls `amo:hasAreaLifecycle` gesetzt ist, darf höchstens ein `ocp:Lifecycle` verlinkt sein.
- **amo:AnchorShape**: SHACL-NodeShape für `amo:Anchor`. Erzwingt genau eine Gebietszuordnung, mindestens eine CRS-Information und mindestens eine räumliche Beschreibung. Optional: `amo:isSpatialScopeOf` (inverse von hasSpatialScope, typischerweise per CONSTRUCT materialisiert).
- **amo:GeometryShape**: SHACL-NodeShape für `geo:Geometry`. Erzwingt mindestens ein `geo:asWKT` vom Typ `geo:wktLiteral`.
- **amo:SpatiallyScopedEntityShape**: SHACL-NodeShape (mit SPARQL-Target) für Top-Level-Entitäten mit räumlichem Scope. Root-`ould:UpdatableEntity` (ohne `ould:hasParent`) benötigen mindestens eine `amo:hasSpatialScope`-Beziehung zu einem Anker; Kind-Entitäten erben den Scope über die Hierarchie. Ausgenommen sind `ould:Update` und `ould:LinkedData` (sowie `amo:Anchor` selbst). Konvention: Dateiartige Objekte im AMO-Kontext sind `ould:UpdatableEntity`; eine reine `prov:Entity` wird nicht geprüft (keine Warnung).
- **amo:AnchorPhysicalExclusivityShape**: SHACL-NodeShape für physische Exklusivität pro Anker (höchstens eine physisch präsente Entität pro Anker zu jedem Zeitpunkt). Kind, Vorfahr und Geschwister mit gemeinsamem Anker-Vorfahr sind Ausnahmen der Query, keine zusätzlichen Treffer.
- **amo:AnchorLineGeometryShape**: SHACL-NodeShape für `amo:AnchorLine` (Violation). Die Geometrie muss eine LINESTRING sein.
- **amo:hasAnchor**: Object Property (Gebiet → Anker). Verknüpft ein Gebiet mit einem oder mehreren Ankern.
- **amo:isAnchorOf**: Object Property (Anker → Gebiet). Inverse von `amo:hasAnchor`. Verknüpft einen Anker mit genau einem Gebiet.
- **amo:hasSpatialScope**: Object Property. Erwartete Subjekte sind `prov:Entity` oder `ould:UpdatableEntity`. Erwartetes Objekt ist `amo:Anchor`. Diese Typen stehen nicht als `rdfs:domain` oder `rdfs:range`. SHACL prüft sie in `amo:HasSpatialScopeUsageShape`.
- **amo:hasAreaLifecycle**: Object Property (Gebiet → ocp:Lifecycle). Verknüpft ein Gebiet mit seinem OCP-Lifecycle.
- **amo:hasCRS**: Object Property. Die TBox setzt kein `rdfs:domain` und kein `rdfs:range`. SHACL verlangt an Gebiet und Anker mindestens `amo:hasCRS` oder `amo:hasCRSCode` und verlangt für `amo:hasCRS` eine IRI.
- **amo:hasCRSCode**: Datatype Property. Die TBox setzt kein `rdfs:domain`. Der Range bleibt `xsd:string`. SHACL verlangt an Gebiet und Anker mindestens `amo:hasCRS` oder `amo:hasCRSCode`.
- **amo:hasGeometry**: Object Property (Anker → `geo:Geometry`). Verknüpft Anker mit GeoSPARQL-Geometrien.
- **amo:hasBoundary**: Object Property (Gebiet → `geo:Geometry`). Optionale Umrissgeometrie des Gebiets.
- **amo:isSpatialScopeOf**: Object Property (Anker → Entity). Inverse von `amo:hasSpatialScope`, typischerweise per CONSTRUCT materialisiert.
- **amo:refersToIfcElement**: Datatype Property (Anker → `xsd:string`). Referenz auf IFC-Elemente (z. B. GlobalIds).
- **geo:Geometry**: Klasse aus GeoSPARQL für geometrische Objekte. Wird von AMO über `amo:hasGeometry` genutzt; muss mindestens ein `geo:asWKT` besitzen.
- **geo:asWKT**: Datatype Property (Geometry → `geo:wktLiteral`). Speichert WKT-Repräsentationen von Geometrien.
- **ould:LinkedData**: Klasse aus OULD für verlinkte Dateien (z. B. IFC, Shapefile, GeoJSON). Kann von Ankern über `ould:hasLinkedData` referenziert werden.
- **ould:hasLinkedData**: Object Property aus OULD, mit der eine Entität (e.g. `amo:Anchor`) auf `ould:LinkedData`-Instanzen verweist.

### Referenzen

- **OWL-Time / Zeitmodellierung**
  - Cox, S. & Little, C. (2022). *Time Ontology in OWL*. W3C Recommendation.

- **GeoSPARQL / Geometrie**
  - Open Geospatial Consortium (OGC). *OGC GeoSPARQL – A Geographic Query Language for RDF Data*.

- **PROV-O / Provenance**
  - Lebo, T., Sahoo, S. & McGuinness, D. (2013). *PROV-O: The PROV Ontology*. W3C Recommendation.

- **OULD / cMod-Ökosystem**
  - [OULD-Dokumentation](https://github.com/DigitalizeMe/OULD/tree/main/Documentation/).

- **Im Veröffentlichungspaket**
  - `TBOX/AMO_TBOX.ttl` – TBox-Definition der AMO-Ontologie.
  - `SHACL/AMO_SHACL-Shapes.ttl` – SHACL-Validierungsregeln für AMO.
  - `ABOX/series/` – AMO-Beispiel-ABOXen (valid, Anker-Varianten, invalid).
  - `SPARQL/series/CQ*.rq` – 6 Competency Questions (Ausführung über Runner und `_runner/validate.py`).
  - `SPARQL/AMO_publication_CQs.ttl` – paralleler CQ-Katalog (nicht vom Runner geladen).

### ABOX-Serienübersicht

Die AMO-ABOX-Serie umfasst gezielte Beispiele für räumliche Verortung (Gebiet, Anker, Spatial Scope). Seriendateien liegen in `ABOX/series/`.

**Valide Beispiele:**

| ABOX-Datei | Fokus |
|------------|-------|
| AMO_abox_valid | Kanonisches Beispiel: Gebiet, drei Anker (Polygon, IFC-Ref, LinkedData), cMod-Hierarchie, Gebiet-Lebenszyklus |
| AMO_abox_anchor_point_sensor | Punkt-Anker mit Sensor |
| AMO_abox_anchor_ifc_only | Anker ausschließlich mit IFC-Referenz |
| AMO_abox_anchor_gis_linkeddata_only | Anker ausschließlich mit LinkedData |
| AMO_abox_anchor_three_points_local_ks | Drei Punkte, lokales Koordinatensystem. Höhe 125 ist ein gewählter Beispielwert in Metern ohne Vermessungsquelle |
| AMO_abox_area_with_boundary | Gebiet mit Boundary. Polygon am Ursprung ist schematische Beispielgeometrie |
| AMO_abox_gm_multi_anchor_scope | Multi-Anker-Scope. Polygone am Ursprung sind schematische Beispielgeometrie |
| AMO_abox_valid_anchor_exclusivity_endsphase | Rückbauende nur über endsPhase, bleibt konform |
| AMO_abox_valid_prov_entity_without_scope | Reine prov:Entity ohne hasSpatialScope, bleibt konform |
| AMO_abox_valid_anchorline_coexistence | Zwei Ankerlinien mit demselben Linienzug und überlappenden Ist-Bauintervallen, Kind erbt den Scope, bleibt konform |

**Failcases (invalide):**

| ABOX-Datei | Fokus |
|------------|-------|
| AMO_abox_invalid_missing_anchor | `amo:AreaShape` an `ex:Area_Project_B`. Gebiet ohne Anker |
| AMO_abox_invalid_anchor_no_spatial_description | `amo:AnchorShape` an `ex:Anchor_Invalid_C` |
| AMO_abox_invalid_entity_without_scope | `amo:SpatiallyScopedEntityShape` an `ex:IFC_Project_D_v1` |
| AMO_abox_invalid_scope_wrong_target | `amo:HasSpatialScopeUsageShape` und `amo:SpatiallyScopedEntityShape` an `ex:Entity_WrongScope_E`. `amo:IsSpatialScopeOfUsageShape` an `ex:Area_Project_E` |
| AMO_abox_invalid_ue_without_scope | `amo:SpatiallyScopedEntityShape` an `ex:IFC_Project_U_v1` |
| AMO_abox_invalid_anchor_exclusivity_startsphase | `amo:AnchorPhysicalExclusivityShape` an `ex:Anchor_Excl_Start` |
| AMO_abox_invalid_crs_blank_node | `amo:AreaShape` an `ex:Area_Crs_Blank` |
| AMO_abox_invalid_empty_ifc_ref | Warning `amo:RefersToIfcElementNonEmptyShape` an `ex:Anchor_Empty_Ifc` |
| AMO_abox_invalid_wkt_crs_mismatch | Warning `amo:WktCrsConsistencyShape` an `ex:Geom_Wkt_Mismatch` |
| AMO_abox_invalid_anchorline_no_crs | `amo:AnchorShape` an `ex:Anchor_Line_NoCrs`. Ankerlinie ohne CRS-Indikator |
| AMO_abox_invalid_anchorline_polygon | `amo:AnchorLineGeometryShape` an `ex:Anchor_Line_Poly`. Polygon statt LINESTRING |
| AMO_abox_invalid_anchorline_exclusivity | `amo:AnchorPhysicalExclusivityShape` an `ex:Anchor_Line_Excl`. Zwei Ist-Baubeginne ohne Ist-Rückbauende |

**Validierung:** `_runner/validate.py` (CONSTRUCT aus OCCP-Paket + pyshacl). SPARQL: 6 CQ-Queries über 22 ABoxen (132 Paare) via `_runner/validate.py`. Referenzergebnisse in `ABOX/series/expected_results/`.

### Index

- **Klassen** (Abschnitt 2):  
  `amo:Area`, `amo:Anchor`, `amo:AnchorLine`, `geo:Geometry` (im Kontext von AMO), `ould:LinkedData` (im Kontext von AMO).

- **Object Properties** (Abschnitt 3):  
  `amo:hasAnchor`, `amo:isAnchorOf`, `amo:hasSpatialScope`, `amo:hasAreaLifecycle`, `amo:hasCRS`, `amo:hasGeometry`, `amo:hasBoundary`, `amo:isSpatialScopeOf`, `ould:hasLinkedData`.

- **Datatype Properties** (Abschnitt 4):  
  `amo:hasCRSCode`, `amo:refersToIfcElement`.

- **SHACL-Shapes** (Abschnitt 5):  
  `amo:AreaShape`, `amo:AreaLifecycleShape`, `amo:AnchorShape`, `amo:GeometryShape`, `amo:SpatiallyScopedEntityShape`, `amo:AnchorPhysicalExclusivityShape`, `amo:HasSpatialScopeUsageShape`, `amo:IsSpatialScopeOfUsageShape`, `amo:WktCrsConsistencyShape`, `amo:RefersToIfcElementNonEmptyShape`, `amo:AnchorLineGeometryShape`.
