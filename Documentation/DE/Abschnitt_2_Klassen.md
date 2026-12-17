## Abschnitt 2: Klassen (Kern-Elemente)

Die AMO-Ontologie definiert drei eigene Kernklassen, `amo:Area`, `amo:Anchor` und `amo:AnchorLine`, und stützt sich ansonsten auf PROV-O, OULD und GeoSPARQL.

### amo:Area
- Räumliche Regionen (Projektareal, Baustelle, Grundstück, Bauabschnitt)
- Mindestens ein Anker via `amo:hasAnchor`, mindestens eine CRS-Information
- Optional: Boundary via `amo:hasBoundary` auf einen geo:Geometry-Knoten (z. B. Projektumriss-Polygon, Site-Envelope)
- Oberster räumlicher Container im AMO-Modell

### amo:Anchor
- Unterklasse von `ould:UpdatableEntity`; jeder Anker kann daher eine eigene Updatekette (`ould:hasUpdateChain`) tragen, z. B. für die Einführung oder Änderung seiner LinkedData.
  - In CMA2 S01 bis S04 trägt der Anker von Gebäude 2 zu Beispielzwecken eine georeferenzierte Platzhalterdatei mit dem Grundrisspolygon und eine eigene Updatekette. Das über `amo:hasSpatialScope` verknüpfte IFC-Modell des Gebäudes ist damit indirekt georeferenziert.
- Räumliche Anker innerhalb eines Gebiets
- Genau ein Gebiet via `amo:isAnchorOf`, mindestens eine CRS-Information, mindestens eine räumliche Beschreibung (Geometrie, IFC-Ref oder LinkedData).
- „Andockpunkt“ für räumliche Referenzen

### amo:AnchorLine
Unterklasse von `amo:Anchor` und damit von `ould:UpdatableEntity`. Die Linie ist ein Anker. Ihre räumliche Beschreibung ist eine LINESTRING. Ein führendes CRS-IRI im WKT-Literal ist zulässig und nicht Pflicht. Exklusivität, Gebiet und Spatial Scope gelten wie bei jedem Anker. Stationierung und IFC-Linearplatzierung gehören nicht zu dieser Klasse. Punkt und Polygon bleiben WKT-Varianten von `amo:Anchor` und haben keine eigene Klasse.

Siehe `TBOX/AMO_TBOX.ttl` für die vollständigen Definitionen.
