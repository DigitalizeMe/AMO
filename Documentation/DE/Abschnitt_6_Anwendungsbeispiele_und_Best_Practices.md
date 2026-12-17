## Abschnitt 6: Anwendungsbeispiele und Best Practices

Dieser Abschnitt zeigt typische ABOX-Szenarien für AMO sowie empfohlene Modellierungsmuster. Die Beispiele entsprechen den ABOX-Dateien unter `ABOX/series/`.

### 6.1 Einfaches, gültiges Szenario: Ein Gebiet mit mehreren Ankern und verknüpften Artefakten

**Beschreibung**  
Ein Projektgebiet mit drei Ankern:
- ein Standort-Anker mit Polygon,
- ein Gebäude-Anker mit Polygon + IFC-Referenz,
- ein Gebäude-Anker mit LinkedData (IFC-Datei).
Mehrere IFC- und ABox-Dateien sind über `amo:hasSpatialScope` an diese Anker gebunden.
Das Gebiet besitzt zudem einen Gebiet-Lebenszyklus (`amo:hasAreaLifecycle`) mit einer minimalen Planungsphase, der die zeitliche Dimension des Gesamtprojekts abbildet.

**RDF-Skizze (vereinfacht)**:

```turtle
ex:AMO_cMod_1 a prov:Collection ;
    dct:title "Area Model cMod for Project Area A"@en ;
    prov:hadMember ex:Area_A , ex:IFC_AMO_A , ex:GM1_cMod , ex:GM2_cMod .

ex:Area_A a amo:Area ;
    dct:title "Project Area A"@en ;
    amo:hasCRS <http://www.opengis.net/def/crs/EPSG/0/25832> ;
    amo:hasAnchor ex:Anchor_Site_A , ex:Anchor_Building1_A , ex:Anchor_Building2_A ;
    amo:hasAreaLifecycle ex:Area_A_LC .   # NEU: Area-Lifecycle

ex:Anchor_Site_A a amo:Anchor ;
    amo:isAnchorOf ex:Area_A ;
    amo:hasCRS <http://www.opengis.net/def/crs/EPSG/0/25832> ;
    amo:hasGeometry ex:Geom_Site_A .

ex:Geom_Site_A a geo:Geometry ;
    geo:asWKT "<http://www.opengis.net/def/crs/EPSG/0/25832> POLYGON((0 0, 100 0, 100 100, 0 100, 0 0))"^^geo:wktLiteral .

ex:Anchor_Building1_A a amo:Anchor ;
    amo:isAnchorOf ex:Area_A ;
    amo:hasCRSCode "EPSG:25832" ;
    amo:hasGeometry ex:Geom_Building1_A ;
    amo:refersToIfcElement "IFC-Guid-123" .

ex:IFC_AMO_A a prov:Entity , ould:UpdatableEntity ;
    dct:title "Area Model IFC v1"@en ;
    dct:format "application/x-ifc" ;
    amo:hasSpatialScope ex:Anchor_Site_A , ex:Anchor_Building1_A , ex:Anchor_Building2_A .
```

**SHACL-Validierung**  
Dieses Szenario erfüllt:
- `amo:AreaShape` (mindestens ein Anker, CRS vorhanden),
- `amo:AnchorShape` (genau ein Gebiet, CRS + räumliche Beschreibung pro Anker),
- `amo:GeometryShape` (WKT für alle Geometrien),
- `amo:SpatiallyScopedEntityShape` (räumlicher Scope für Root-`ould:UpdatableEntity` ohne `ould:hasParent`, ausgenommen `amo:Anchor`, `ould:LinkedData` und `ould:Update`),
- `amo:AnchorPhysicalExclusivityShape` (keine überlappende physische Präsenz am selben Anker; gezählt werden nur Ist-Zeiten, `ocp:hasActualTime`),
- `ocsh:ActivePhasePrerequisiteShape` der OCCP-Shapes (eine reale Phase mit Ist-Grenze ist nur ein Verstoß, wenn der Prozess weder Ist-Baubeginn noch Ist-Fertigstellung hat; eine PhaseD_Usage mit Ist-Beginn braucht eine Ist-Fertigstellung; PhaseX und PhaseH sind ausgenommen; nur geschätzte Phasen sind Planung).

**Anwendung**  
Ideal als **Baseline** für AMO-Modelle: zeigt, wie ein cMod ein Gebiet, seine Anker und mehrere datenhaltige Artefakte (IFC, ABoxen, Berichte) konsistent verknüpft. Das kanonische Beispiel enthält zudem optional `amo:hasBoundary` für das Gebiet (Projektumriss-Polygon).

---

### 6.2 Gebiet mit Boundary (AMO_abox_area_with_boundary)

**Beschreibung**  
Minimales Beispiel für die optionale Property `amo:hasBoundary`: ein Gebiet kann seinen Umriss über einen geo:Geometry-Knoten definieren (z. B. Projektumriss-Polygon, Site-Envelope). Die Boundary-Geometrie muss `geo:asWKT` bereitstellen.

**RDF-Skizze (vereinfacht)**:

```turtle
ex:Area_With_Boundary a amo:Area ;
    amo:hasCRSCode "EPSG:25832" ;
    amo:hasAnchor ex:Anchor_Site_Boundary ;
    amo:hasBoundary ex:Geom_Area_Boundary .

ex:Geom_Area_Boundary a geo:Geometry ;
    geo:asWKT "POLYGON((0 0, 200 0, 200 150, 0 150, 0 0))"^^geo:wktLiteral .
```

**Anwendung**  
Einsatz, wenn der Gesamt-Projektumriss oder die Site-Envelope explizit als Polygon modelliert werden soll, z. B. für Kartenvisualisierung oder räumliche Containment-Prüfungen.

---

### 6.3 Best Practices für AMO-Modellierung

- **Schrittweiser Aufbau**: Gebiet → optional Gebiet-Lebenszyklus → Anker → Geometrien/IFC/LinkedData → Artefakte mit hasSpatialScope
- **CRS konsequent pflegen**: Konsistentes CRS für alle Gebiete und Anker
- **Geometrien bevorzugt explizit modellieren**: WKT ergänzen, auch wenn IFC/LinkedData vorhanden
- **Beispiel-ABOXen als Referenz**: `ABOX/series/` enthält AMO_abox_valid (kanonisch, inkl. optionalem `amo:hasBoundary`), AMO_abox_area_with_boundary (Gebiet mit Boundary-Polygon), Anker-Varianten (Point, IFC-only, GIS-only, 3-Punkt-Set, Multi-Anker) und Invalid-Testfälle

---

Beispiel-ABOX-Dateien liegen unter [../../ABOX/](../../ABOX/).

### 6.4 Competency Questions (CQs)

6 CQs als `SPARQL/series/CQ*.rq` (CQ1 bis CQ6). Der Runner führt sie über `_runner/validate.py` aus. `SPARQL/AMO_publication_CQs.ttl` ist ein paralleler Katalog derselben Fragen, wird vom Runner nicht geladen.

1. **CQ1**. Welche Gebiete existieren und welche Anker enthalten sie?
2. **CQ2**. Welcher räumliche Scope gilt für eine Entität?
3. **CQ3**. Welche Geometrie (WKT) und welches CRS hat jeder Anker?
4. **CQ4**. Welche Gebiete haben einen Gebiet-Lebenszyklus (amo:hasAreaLifecycle)?
5. **CQ5**. Welche Entitäten (IFC, cMods, Dokumente) sind an welchen Anker gebunden?
6. **CQ6**. Welche Dateien mit Pfad gehören zu einem Anker?

**Ausführung**: `python _runner/validate.py` (vom Projektroot)
