## AMO Competency Questions (CQs)

Die folgenden 6 CQs prüfen, ob die AMO-Ontologie die zentralen Anwendungsfälle abdeckt. Sie können über alle 22 Beispiel-ABOXen in `ABOX/series/` ausgeführt werden.

### CQ1 – Welche Gebiete existieren und welche Anker enthalten sie?

Inventar aller Gebiete und ihrer Anker. Basis für räumliche Übersichten.

### CQ2 – Welcher räumliche Scope gilt für eine IFC-Datei oder ein Dokument?

Zuordnung von `prov:Entity` (IFC, PDF, etc.) zu ihren räumlichen Geltungsbereichen (Ankern).

### CQ3 – Welche Geometrie (WKT) und welches CRS hat jeder Anker?

Räumliche Details pro Anker – für GIS-Auswertungen und Visualisierungen. Die Höhe 125 im Höhenreferenzpunkt ist ein gewählter Beispielwert in Metern ohne Vermessungsquelle.

### CQ4 – Welche Gebiete haben einen Gebiet-Lebenszyklus (amo:hasAreaLifecycle)?

Identifikation von Gebieten mit zeitlicher Projektverfolgung über OCP.

### CQ5 – Welche Entitäten sind an welchen Anker gebunden?

Übersicht aller räumlich verorteten Artefakte (IFC, cMods, Dokumente) pro Anker.

### CQ6 – Welche Dateien mit Pfad gehören zu einem Anker?

Die Abfrage ist auf den Anker `ex:Anchor_Building2_A` festgelegt und liefert nur für ABoxen mit diesem Anker Zeilen.

Dateipfade über `ould:hasOfflineData` und `ould:hasOnlineData` für einen festen Beispielanker. Andere Seriengraphen enthalten diesen Anker nicht und liefern ein leeres Ergebnis.

---

**SPARQL-Queries** (je CQ eine .rq-Datei, reproduzierbar wie OCP/OCCP):

| CQ | Datei |
|----|-------|
| CQ1 | `SPARQL/series/CQ1_Areas_and_Anchors.rq` |
| CQ2 | `SPARQL/series/CQ2_Spatial_Scope_of_Entity.rq` |
| CQ3 | `SPARQL/series/CQ3_Anchor_Geometry_and_CRS.rq` |
| CQ4 | `SPARQL/series/CQ4_Areas_with_Lifecycle.rq` |
| CQ5 | `SPARQL/series/CQ5_Entities_per_Anchor.rq` |
| CQ6 | `SPARQL/series/CQ6_Files_of_Anchor.rq` |

**Ausführung** (vom Projektroot, nach `pip install -r requirements.txt`):

```powershell
python _runner/validate.py
```

**Verifikation**: Der Runner vergleicht die Ergebnisse mit expected_results. Alle 132 Abfragen (22 ABOXen × 6 CQs) müssen übereinstimmen.
