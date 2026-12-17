# AMO-Paketrunner

Prüft nur AMO. Keine CMA-Demonstratoren. Aufruf aus dem AMO-Ordner: `python run_amo_offline.py`.

## Was geprüft wird

| Stufe | Inhalt |
|---|---|
| CONSTRUCT `amo` | OCCP `10_phase_realization_flags`, danach `SPARQL/construct/01_isSpatialScopeOf` |
| SHACL | `SHACL/AMO_SHACL-Shapes.ttl` plus importiertes OCP und OULD, OCCP wo Terme vorkommen |
| SELECT | CQ1–CQ6 gegen `ABOX/series/expected_results/` (eine JSON-Datei je ABox und Query) |
| Reihenfolge | `AMO_order` |

Es gibt keinen Ordner `ABOX/examples` und keine Failcases außerhalb der Serie. Die 22 Dateien in `ABOX/series/` sind die ABoxen (gültig und ungültig). Keine CONSTRUCT-Verifikation in diesem Paket.
