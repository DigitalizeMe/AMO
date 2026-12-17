## Section 7: Role of AMO in the cMod Ecosystem

### Positioning

AMO is the spatial module of the cMod ecosystem. It defines Areas and Anchors and binds artefacts to spatial scope. AMO imports OCP and OULD. It does not redefine OCP time properties.

### Layers of the cMod ecosystem

Four ontology modules work as layers in one ecosystem. Each layer answers a different modelling question. The layers do not mean that only three ontologies exist.

| Layer focus | Module | Contribution |
|-------------|--------|----------------|
| When in general | OCP | Chronological processes, lifecycles, temporal parthood |
| When in construction | OCCP | Construction phases, instants, cycles |
| Who or what evolves | OULD | Versionable entities, update chains, linked data |
| Where | AMO | Spatial areas, anchors, scopes of validity |

### Chronology axes

Building chronology on an update uses `ocp:hasActualTime` or `ocp:hasEstimatedTime`. OCP defines these properties in its TBox. Later modules reuse them. They do not redefine them. Update registration time on `ould:Update` uses `time:inXSDDateTime`. File snapshot time for linked data objects uses `prov:generatedAtTime`.

### Relationships to other ontologies

**AMO to OULD.** AMO uses `ould:UpdatableEntity` and `ould:LinkedData` for scoped artefacts and file references. Root `ould:UpdatableEntity` individuals without `ould:hasParent` need spatial scope to an Anchor. The shape excludes `amo:Anchor`, `ould:LinkedData` and `ould:Update`.

**AMO to OCP.** `amo:hasAreaLifecycle` is a subproperty of `ocp:hasLifecycle`. It links `amo:Area` to OCP lifecycles for project level time structure.

**AMO to OCCP.** `amo:AnchorPhysicalExclusivityShape` reasons over construction phase instants that OCCP defines. It uses actual OCP time properties on those phases. It does not read `occp:phaseRealization`. That flag matters for separate OCCP shapes.

### Role alongside suite examples

The suite documentation describes how to use the complete cMod suite. It also describes how to build a Chronological Model ABox (CMA) from OCP, OCCP, OULD and AMO. The suite documentation is available at [cMod](https://w3id.org/cmod/).

### Summary

| Aspect | AMO contribution |
|--------|------------------|
| **Spatial scope** | Areas, Anchors, `amo:hasSpatialScope`, CRS and geometry constraints |
| **OCP** | Optional `amo:hasAreaLifecycle` as a subproperty of `ocp:hasLifecycle` |
| **OULD** | Scoped entities and linked files used with AMO anchors |
| **Validation** | SHACL file `AMO_SHACL-Shapes.ttl` loaded with the AMO shapes graph IRI |

AMO is the where layer alongside the temporal and artefact layers of the suite.
