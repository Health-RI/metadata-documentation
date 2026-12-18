# Pinned Reference LinkML inputs

These files are copied from the reviewed Health-RI metadata model release. They are inputs to documentation generation, not editable model sources.

| File | Purpose |
|---|---|
| [consolidated-reference.yaml](consolidated-reference.yaml) | Canonical Reference model, with imports resolved |
| [vocabularies.yaml](vocabularies.yaml) | Vocabulary guidance and links used in the property tables |
| [SOURCE.json](SOURCE.json) | Source repository, branch, commit, version, paths and SHA-256 checksums |

The [generator](../python/LinkML_To_Html.py) verifies the pins and rejects non-Reference inputs before writing [property tables](../property/). Update all three files together from a reviewed metadata release; never substitute the derived FDP schema. See the [maintainer guide](../README.md#generate-property-tables).
