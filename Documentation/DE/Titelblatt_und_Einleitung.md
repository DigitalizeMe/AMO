# Dokumentation der AMO-Ontologie: Area Model Ontology

## Titelblatt
- **Titel**: Dokumentation der AMO-Ontologie: Area Model Ontology (AMO) für cMod
- **Autor**: Albrecht Vaatz
- **Version**: 1.0 (Stand: Veröffentlichungspaket)
- **Datum**: 2026-10-27
- **Lizenz**: CC-BY-4.0 (siehe [LICENSE](../../LICENSE))
- **Quellen**: `TBOX/AMO_TBOX.ttl`, `SHACL/AMO_SHACL-Shapes.ttl`, `ABOX/series/*.ttl`, `SPARQL/series/`
- **Aufbau**: Abschnitte 1–7, Anhänge, CQs

## Einleitung

### Überblick
Die Area Model Ontology (AMO) ist eine leichte, räumliche Erweiterung für das cMod-Ökosystem. Sie definiert Projektflächen („Gebiete") und räumliche Ankerpunkte („Anker") als Referenzrahmen, an die Dateien, cMods und weitere Artefakte gebunden werden können. Während OCP zeitliche Abläufe (Prozesse, Lifecycles) modelliert, fokussiert AMO auf räumliche Verortung und Geltungsbereiche von Informationen – insbesondere IFC-Modelle, ABoxes und Dokumente.

Eine `amo:Area` beschreibt einen räumlichen Geltungsbereich (z. B. Projektgebiet, Baustelle, Gebäude-Ensemble). Innerhalb dieses Gebiets werden ein oder mehrere `amo:Anchor`-Instanzen definiert, die konkrete räumliche Ausschnitte repräsentieren (z. B. Gebäude, Teilflächen, Bauabschnitte). Artefakte (z. B. IFC-Dateien, cMods, Berichte) werden dann mit `amo:hasSpatialScope` an diese Anker gebunden. Die Geometrie der Anker wird über GeoSPARQL (`geo:Geometry`, `geo:asWKT`) oder über Referenzen auf IFC-Elemente bzw. verlinkte GIS/BIM-Dateien (`ould:LinkedData`) beschrieben.

Durch diese Struktur bietet amo:
- Konsistente räumliche Verortung für heterogene Dateien und cMods
- Explizite Angabe des Koordinatenreferenzsystems (CRS) pro Gebiet/Anker
- Validierung über SHACL, um typische Modellierungsfehler (fehlende Anker, fehlende Geometrie/Scope) frühzeitig zu erkennen

### Metadaten der Ontologie
- **Ontologie-IRI**: `https://w3id.org/cmod/amo` (Term-Namespace: `https://w3id.org/cmod/amo#`)
- **Prefix**: `amo: <https://w3id.org/cmod/amo#>`
- **Imports**: PROV-O, DCTerms, OULD, GeoSPARQL, OCP, OWL-Time
- **Kernklassen**: `amo:Area`, `amo:Anchor`, `amo:AnchorLine`
- **Kern-Properties**: `amo:hasAnchor`/`amo:isAnchorOf`, `amo:hasSpatialScope`, `amo:hasCRS`/`amo:hasCRSCode`, `amo:hasGeometry`/`amo:refersToIfcElement`, `amo:hasAreaLifecycle`
- **Lizenz**: CC-BY-4.0 (siehe [LICENSE](../../LICENSE)).

### Aufbau der Dokumentation
1. Überblick
2. Klassen
3. Object Properties
4. Datatype Properties
5. SHACL-Shapes
6. Anwendungsbeispiele und Best Practices
7. Rolle im cMod-Ökosystem
8. Anhänge (inkl. Glossar, ABOX-Serienübersicht, Referenzen, Index)
9. CQs (Competency Questions)
