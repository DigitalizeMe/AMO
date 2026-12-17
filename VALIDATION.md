# AMO — validation certificate

**Certificate date:** 2026-12-15

## Command

From the suite root that contains the packages OCP, OCCP, OULD, AMO and cMod:

```text
python _runner/validate.py
```

**Observed exit code of the full run:** 0. Ergebnis-Digest `b8be3545257a2ff6e23b6d63e436fb684602d606bb2504e4902f268e72d78e85`.

Run date 2026-12-15T20:50:10+00:00. Duration 2603.9 s. Jobs 3. The full run used no `--only`. The AMO suites in that run are OK (SHACL 22/22, order 1 file and 1 step, queries 132/132). The certificate records python _runner/validate.py. That run printed this digest.

## Environment

| Field | Value |
|-------|-------|
| Python | 3.12.3 |
| rdflib | 7.6.0 |
| pyshacl | 0.40.2 |
| owlrl | 7.6.2 |
| Lock file | `_runner/requirements_lock.txt` |

## Results (suite scope with `--only AMO,AMO_order,AMO_queries`)

| Check | Expected | Observed |
|-------|----------|----------|
| SHACL series including failcases (suite `AMO`) | 22 jobs OK | 22/22 OK |
| CONSTRUCT order (suite `AMO_order`) | every `.rq` in `SPARQL/construct/` listed in `AMO_CONSTRUCT_STEMS` and vice versa | OK (1 file, 1 step) |
| SPARQL CQs (suite `AMO_queries`) | 6 CQs × 22 ABoxes against `ABOX/series/expected_results/` | 132/132 OK |

## SHACL engine note

**Reference implementation:** pyshacl with `inference=rdfs` and `advanced=True`. GraphDB SHACL may diverge on `sh:sparql` constraints.

## Runner disclaimer

The PUBLICATION runner is provided **as is**; run at your own risk.

## Documented gaps (no new shapes)

English. Three cases stay without an additional check (checklist 12.3). An empty `amo:hasCRSCode` still satisfies the CRS alternative on `amo:AreaShape` and `amo:AnchorShape`, because that property has no minimum length. A CRS code that is not an `EPSG:` code, an HTTP IRI, or `CRS84` is not mapped to a CRS IRI, and `amo:WktCrsConsistencyShape` stays silent for that code. `amo:hasAnchor` and `amo:isAnchorOf` are inverses, and each direction has its own cardinality check. The shapes do not require both directions to be asserted together.

Deutsch. Drei Fälle bleiben ohne zusätzliche Prüfung (Checkliste 12.3). Ein leerer `amo:hasCRSCode` erfüllt die CRS-Alternative in `amo:AreaShape` und `amo:AnchorShape` weiterhin, weil die Property keine Mindestlänge hat. Ein CRS-Code, der weder ein `EPSG:`-Code noch eine HTTP-IRI noch `CRS84` ist, wird nicht auf eine CRS-IRI abgebildet, und `amo:WktCrsConsistencyShape` bleibt für diesen Code still. `amo:hasAnchor` und `amo:isAnchorOf` sind invers, und jede Richtung hat eine eigene Kardinalitätsprüfung. Die Shapes verlangen nicht, dass beide Richtungen gemeinsam behauptet werden.
