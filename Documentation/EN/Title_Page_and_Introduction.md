# Area Model Ontology (AMO) – Documentation

## Title Page
- **Title**: Documentation of the Area Model Ontology (AMO) for cMod
- **Version**: 1.0 (Publication package)
- **License**: CC-BY-4.0 (see [LICENSE](../../LICENSE))
- **Sources**: Based on `TBOX/AMO_TBOX.ttl`, `SHACL/AMO_SHACL-Shapes.ttl`, `ABOX/series/*.ttl`, `expected_results/`

## Introduction

### Overview
The Area Model Ontology (AMO) is a lightweight spatial extension for the cMod ecosystem. It defines **project areas ("Areas") and spatial anchor points ("Anchors") as reference frames** to which files, cMods, and other artefacts can be bound. While OCP models temporal flows (processes, lifecycles), AMO focuses on **spatial location and scope** of information – in particular IFC models, ABoxes, and documents.

Core idea: An `amo:Area` describes a spatial scope (e.g., project site, construction site, building ensemble). Within this Area, one or more `amo:Anchor` instances define **concrete spatial extents** (e.g., buildings, zones, construction sections). Artefacts (e.g., IFC files, cMods, reports) are then bound to these Anchors via `amo:hasSpatialScope`. Anchor geometry is described via GeoSPARQL (`geo:Geometry`, `geo:asWKT`) or via references to IFC elements or linked GIS/BIM files (`ould:LinkedData`).

This structure provides:
- **Consistent spatial location** for heterogeneous files and cMods
- **Explicit coordinate reference system (CRS)** per Area/Anchor
- **Validation via SHACL** to detect typical modeling errors (missing anchors, missing geometry/scope) early

### Ontology Metadata
- **Ontology IRI**: `https://w3id.org/cmod/amo` (term namespace: `https://w3id.org/cmod/amo#`)
- **Prefix**: `amo: <https://w3id.org/cmod/amo#>`
- **Author**: Albrecht Vaatz
- **Version 1.0 date**: 2026-10-27
- **Part of**: [cMod – Chronological Model Ontology Suite](https://w3id.org/cmod/)
- **Imports**: PROV-O, DCTerms, OULD, GeoSPARQL, OCP, OWL-Time

### Positioning vs. OCP and OULD
- **OULD** models generic, versionable entities and LinkedData files for the cMod ecosystem.
- **OCP** extends OWL-Time with chronological processes, lifecycles, and temporal parthood.
- **AMO** adds **spatial scopes**:
  - Where does a given cMod, IFC file, or report apply?
  - Which files cover the same Area or Anchor?
  - How can spatial conflicts and inconsistencies be detected?

The cMod suite layers spatial modelling with AMO alongside OULD and OCP and the construction module OCCP.
- **Who/What** (OULD)
- **When** (OCP and OCCP)
- **Where** (AMO Areas, Anchors, spatial scope)
