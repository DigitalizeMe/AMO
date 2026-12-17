## Abschnitt 1: Überblick über die AMO-Ontologie

### Ontologie-Metadaten
Die AMO-Ontologie ist als leichtgewichtiges Modul für **räumliche Modellierung** im cMod-Kontext konzipiert. Sie integriert bestehende Standards (PROV-O, DCTerms, GeoSPARQL, OULD) und stellt eine minimale, aber präzise Vokabularbasis für Gebiete, Anker und räumliche Geltungsbereiche bereit.

- **Ontologie-IRI**: `https://w3id.org/cmod/amo` (Term-Namespace: `https://w3id.org/cmod/amo#`)
- **Prefix**: `amo: <https://w3id.org/cmod/amo#>`
- **Imports**: OWL-Time (`http://www.w3.org/2006/time#`), PROV-O, DCTerms, OULD, GeoSPARQL, OCP (ermöglicht `amo:hasAreaLifecycle` als Subproperty von `ocp:hasLifecycle`)
- **Kernklassen**: `amo:Area`, `amo:Anchor`, `amo:AnchorLine`
- **Kern-Properties**: `amo:hasAnchor` / `amo:isAnchorOf`, `amo:hasSpatialScope`, `amo:hasCRS` / `amo:hasCRSCode`, `amo:hasGeometry` / `amo:refersToIfcElement`, `amo:hasAreaLifecycle`

### Gesamtaufbau
Der Aufbau von AMO ist bewusst kompakt gehalten. Statt ein vollständiges räumliches GIS-Modell bereitzustellen, definiert AMO **nur die minimal notwendigen Bausteine**, um cMods, IFC-Dateien und Dokumente sauber an räumliche Bereiche zu binden.

### Logik der Area Model Ontology (AMO)
Die Kernlogik von AMO besteht aus drei Schritten:
1. **Definition eines Projektgebiets (`amo:Area`)** – Gebiet mit CRS erstellen
2. **Anlage von Ankern innerhalb des Gebiets** – mit mindestens einer räumlichen Beschreibung (Geometrie, IFC-Ref oder LinkedData)
3. **Räumliche Verknüpfung von Artefakten** – über `amo:hasSpatialScope` an Anker binden

### Verhältnis zu anderen Ontologien
- **OULD**: Generische Container; AMO nutzt diese für räumliche Scope-Informationen
- **OCP/OCCP**: Zeitliche Abläufe; AMO ergänzt um räumliche Dimension

### Abdeckung und Grenzen
- **Abgedeckt**: Gebiet, Anker, Spatial Scope, CRS, Geometrie, SHACL, `amo:hasAreaLifecycle`, physische Präsenz-Constraints
- **Nicht abgedeckt**: Reifizierte räumliche Parthood-Modelle; keine lange ABOX-Lernserie wie bei OCP (stattdessen gezielte Beispiele in `ABOX/series/`)
- **Entwurfsgrenze GeoSPARQL**: `amo:Area` und `amo:Anchor` sind keine `geo:Feature`. Die Geometrie liegt nur als WKT.

### Vollständige Funktionsübersicht

| Komponente | Ort | Funktion |
|------------|-----|----------|
| **TBox** | TBOX/AMO_TBOX.ttl | `amo:Area`, `amo:Anchor`, `amo:AnchorLine`, hasSpatialScope, hasAreaLifecycle, CRS, Geometrie |
| **SHACL** | SHACL/AMO_SHACL-Shapes.ttl | AreaShape, AreaLifecycleShape, AnchorShape, GeometryShape, SpatiallyScopedEntityShape, AnchorPhysicalExclusivityShape, HasSpatialScopeUsageShape, IsSpatialScopeOfUsageShape, WktCrsConsistencyShape, RefersToIfcElementNonEmptyShape, AnchorLineGeometryShape |
| **CONSTRUCT** | (1) AMO-Paket: `01_isSpatialScopeOf.rq`; (2) OCCP **Minimal:** `10_phase_realization_flags.rq` für `phaseRealization`, Voraussetzung von `ocsh:ActivePhasePrerequisiteShape` und nicht von `amo:AnchorPhysicalExclusivityShape`; (3) **Volle CMA-Kette:** [`../../_shared/materialize_cma_publication.py`](../../_shared/materialize_cma_publication.py) / `_runner/validate.py` |
| **SPARQL** | SPARQL/series/*.rq | 6 CQ-Queries; Referenzergebnisse in expected_results/ |
| **Abhängigkeiten** | OCP, OCCP | amo:hasAreaLifecycle. Die Exklusivität liest Ist-Zeiten und nicht occp:phaseRealization. |
