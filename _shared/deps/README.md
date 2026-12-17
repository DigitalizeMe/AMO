# Abhängigkeiten von AMO

OCP und OULD (owl:imports). OCCP-TBox/SHACL und CONSTRUCT 10, weil ABoxen occp-Terme nutzen und die AMO-Pipeline `10_phase_realization_flags` ausführt. Keine CMA-Dateien.
Im Suite-Lauf gelten die Paketordner unter dem Suite-Root, nicht diese Kopien.

- `OCP/`: `TBOX`, `SHACL`
- `OULD/`: `TBOX`, `SHACL`
- `OCCP/`: `TBOX`, `SHACL`, `SPARQL/construct/10_phase_realization_flags.rq`
