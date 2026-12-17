## Abschnitt 3: Object Properties

Object Properties definieren die zentralen Beziehungen zwischen Gebieten, Ankern und Artefakten. Siehe `TBOX/AMO_TBOX.ttl` für die vollständigen Definitionen.

### amo:hasAnchor / amo:isAnchorOf
- Gebiet ↔ Anker (bidirektional, inverse)

### amo:hasAreaLifecycle
- Gebiet → ocp:Lifecycle (Subproperty von ocp:hasLifecycle)
- Direkte Brücke zwischen räumlicher und zeitlicher Modellierung

### amo:hasSpatialScope / amo:isSpatialScopeOf
- `amo:hasSpatialScope` verknüpft eine Entität mit einem `amo:Anchor`. `amo:isSpatialScopeOf` ist die inverse Property und kann per CONSTRUCT (`01_isSpatialScopeOf.rq`) materialisiert werden.
- Subjekte von `amo:hasSpatialScope` ohne festes `rdfs:domain`/`rdfs:range` in der TBox. Erwartete Typen erzwingen `amo:HasSpatialScopeUsageShape` und `amo:IsSpatialScopeOfUsageShape`.
- Räumlicher Scope von Dateien, cMods, Berichten
- Bei Bündeln (`prov:Collection`, z. B. cMods) ist ein eigener Scope optional; `prov:hadMember` vererbt keinen Scope, weder vom Bündel auf die Mitglieder noch umgekehrt.

### amo:hasCRS / amo:hasGeometry / amo:hasBoundary
- CRS-Ressource (z. B. EPSG-URI), Geometrie (geo:Geometry)
- `amo:hasBoundary`: optional Gebiet → geo:Geometry für Boundary/Umriss (Projektareal-Polygon, Site-Envelope); konzeptionell verwandt mit `amo:hasGeometry`; gleicher geo:Geometry-Range

### ould:hasLinkedData (aus OULD)
- Im AMO-Kontext: eine von drei zulässigen Formen der räumlichen Beschreibung eines Ankers
