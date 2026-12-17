## Abschnitt 7: Rolle der AMO im cMod-Ökosystem

### Positionierung

AMO ist das räumliche Modul des cMod-Ökosystems. Sie definiert Gebiete und Anker und bindet Artefakte an räumlichen Geltungsbereich. AMO importiert OCP und OULD. Sie definiert die OCP-Zeit-Properties nicht neu.

### Ebenen des cMod-Ökosystems

Vier Ontologie-Module wirken als Ebenen in einem Ökosystem. Jede Ebene beantwortet eine andere Modellierungsfrage. Die Ebenen bedeuten nicht, dass nur drei Ontologien existieren.

| Ebenenfokus | Modul | Beitrag |
|-------------|-------|---------|
| Wann allgemein | OCP | Chronologische Prozesse, Lifecycles, temporale Parthood |
| Wann in der Bauwirtschaft | OCCP | Bauphasen, Instants, Zyklen |
| Wer oder was sich entwickelt | OULD | Versionierbare Entitäten, Update-Ketten, Linked Data |
| Wo | AMO | Räumliche Gebiete, Anker, Geltungsbereiche |

### Chronologie-Achsen

Die Bauwerkschronologie an einem Update nutzt `ocp:hasActualTime` oder `ocp:hasEstimatedTime`. OCP definiert diese Properties in seiner TBox. Spätere Module nutzen sie erneut. Sie definieren sie nicht neu. Die Registrierzeit eines Updates auf `ould:Update` nutzt `time:inXSDDateTime`. Die Datei-Snapshot-Zeit für Linked-Data-Objekte nutzt `prov:generatedAtTime`.

### Beziehungen zu anderen Ontologien

**AMO zu OULD.** AMO nutzt `ould:UpdatableEntity` und `ould:LinkedData` für Artefakte und Dateireferenzen. Root-`ould:UpdatableEntity` ohne `ould:hasParent` brauchen räumlichen Scope zu einem Anker. Die Shape nimmt `amo:Anchor`, `ould:LinkedData` und `ould:Update` aus.

**AMO zu OCP.** `amo:hasAreaLifecycle` ist ein Subproperty von `ocp:hasLifecycle`. Es verknüpft `amo:Area` mit OCP-Lifecycles für die zeitliche Struktur auf Projektebene.

**AMO zu OCCP.** `amo:AnchorPhysicalExclusivityShape` nutzt Ist-Instants aus OCCP-Bauphasen. Sie nutzt tatsächliche OCP-Zeit-Properties auf diesen Phasen. Sie liest `occp:phaseRealization` nicht. Diese Flagge betrifft getrennte OCCP-Shapes.

### Rolle neben Suite-Beispielen

Die Verwendung der vollständigen cMod-Suite ist in der Suite-Dokumentation beschrieben. Dort ist auch der Aufbau einer Chronological Model ABox (CMA) aus OCP, OCCP, OULD und AMO erläutert. Die Suite-Dokumentation steht unter [cMod](https://w3id.org/cmod/).

### Zusammenfassung

| Aspekt | AMO-Beitrag |
|--------|-------------|
| **Räumlicher Scope** | Gebiete, Anker, `amo:hasSpatialScope`, CRS- und Geometrie-Constraints |
| **OCP** | Optionales `amo:hasAreaLifecycle` als Subproperty von `ocp:hasLifecycle` |
| **OULD** | Geltungsentitäten und verlinkte Dateien zusammen mit AMO-Ankern |
| **Validierung** | SHACL-Datei `AMO_SHACL-Shapes.ttl` zusammen mit dem AMO-Shapes-Graphen-IRI |

AMO bildet die Wo-Ebene neben den zeitlichen und Artefakt-Ebenen der Suite.
