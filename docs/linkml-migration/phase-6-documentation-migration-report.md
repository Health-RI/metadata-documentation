# Phase 6 — Reference LinkML documentation migration

**Verdict: PASS — Track 2 implementation complete on the fork.** The 18 committed HTML property-table fragments are byte-identical to their pre-migration versions; the final documentation generator no longer reads Excel. The optional Bikeshed dry-run could not be executed because Bikeshed is not installed/on PATH in the sandbox. Hosted CI and site publication were not run.

## 1. Git and fork safety

| Item | Exact value |
|---|---|
| Write target | `pedropaulofb/metadata-documentation` |
| Dedicated branch | `linkml/phase-6-docs` |
| Authorized branch base, upstream `main` | `06c4e204623a8ffb096f3585804319017bf14097` |
| Unchanged fork `main` | `8e0e7227fe33a8c716f3a15245888671db0d7126` |
| Read-only metadata source | `pedropaulofb/health-ri-metadata`, `linkml/phase-5-cutover` @ `723b3184900f4b468367c2f42037a103af63b5e9` |
| Read-only automation implementation | `pedropaulofb/metadata-automation`, `linkml/phase-5b-automation` @ `42653dd1da9e421e85a8f767a0fe9857695c5477` |
| Model version | 2.1.0 |

The original fork-main equality preflight was intentionally aborted because the SHAs differed. The project lead then explicitly approved Option 2: seed only the new dedicated branch directly from the verified upstream SHA, retaining fork main unchanged. The new remote branch was successfully verified at the approved upstream base before authoring. Local working tree is a separate clone at that exact base with the fork as origin. The read-only reference was the already verified Step 5B external scratch checkout (Git tree `87e2211de6ff66edc8c4eede00780a72b9d98969`, local materialization commit `96fe55c6f8bf2138477211f827c13e0291129c40`, matching the remote tree, not the same local commit SHA); the source remained read-only and unmodified.

No writes to upstream Health-RI repositories, metadata or automation forks, fork main or historical branches. No PR, release or site publication was initiated.

### File inventory

| Status | Path |
|---|---|
| Added | `src/linkml/consolidated-reference.yaml` |
| Added | `src/linkml/vocabularies.yaml` |
| Added | `src/linkml/SOURCE.json` |
| Added | `src/python/LinkML_To_Html.py` |
| Added | `src/python/requirements.txt` |
| Added | `src/python/tests/test_linkml_to_html.py` |
| Added | `docs/linkml-migration/phase-6-documentation-migration-report.md` |
| Modified | `.github/workflows/version-consistency.yml` |
| Modified | `src/README.md` |
| Modified | `src/excel/README.md` |
| Modified | `src/property/README.md` |
| Modified | `src/python/README.md` |

The three short directory guides were updated only to remove conflicting descriptions of Excel as the current source; the designated maintainer guide retains Bikeshed, presentation-link and release guidance.

**Zero** changes to existing HTML property tables, historical Excel workbooks, historical Excel generator, `links.json`, existing tests, `index.bs`, `src/class/`, `src/chapter/`, `src/table/`, `src/images/`, `releases/` or the GitHub Pages/Bikeshed publication workflow. No generated preview or scratch artifacts are committed.

## 2. Canonical Reference input and generation

The exact published files were copied from the approved read-only reference, verified byte-for-byte, and pinned by SHA-256 in `src/linkml/SOURCE.json`.

| Input from the metadata repo | Bytes | SHA-256 |
|---|---:|---|
| `dist/linkml/consolidated-reference.yaml` | 295726 | `5ed54a961f88b51ff28a4f09f16c4fe80a7c3b67c8424ab551937a6df0a5d803` |
| `vocabularies/vocabularies.yaml` | 60543 | `6ce104d8cd02f27bb6ab1eb589ba592bf7b2a78e4196f8bb2dbedaeb3ba5b2e4` |

The canonical source is validated before rendering: the source provenance identifies the Reference export, both input hashes must match the pin, and SchemaView must resolve a standalone Reference model. The generator verifies each induced slot's cardinality/requirement and conceptual range against its Reference annotations, and fails before writing files if these disagree. A copied/renamed FDP file fails checksum validation; even if a test fixture checksum is recomputed, an FDP-style cardinality or range override fails semantic validation. No derived FDP schema was used for documentation generation.

Output uses the historic lowercased sheet filenames, including `properties-catalogue.html`, `properties-adms_identifier.html`; 18 tables for 19 classes, since Resource has no properties. Source-row annotations restore workbook property order despite the split between shared induced slots and local attributes. The six display columns are unchanged: Property label, Definition, Property URI, Range, Cardinality, Usage note. Requirement levels are reflected by validated Reference cardinalities (not a new table column). Controlled-vocabulary presentation text and URLs come from the pinned vocabulary records, preserving label mapping and canonicalization using unchanged `src/python/links.json`. Legacy formatting, including HTML entities, deprecation markup and URL selection, is retained; no pandas Excel loading or historical generator import occurs in the new generator.

| Mandatory Reference-only check | Semantic metadata | Generated HTML |
|---|---|---|
| Catalogue / dcat:dataset | Mandatory; required=true; nested Dataset | `1..n` |
| Distribution / dct:title | Recommended; required=false | `0..n` |

### Exact HTML parity

Initial scratch build matched 16/18 files. Three usage-note cells differed only in plain spaces versus historical `&nbsp;` presentation:
- Dataset/dct:accessRights: three indented paragraphs.
- Dataset/healthdcatap:healthTheme: double-space separator.
- Distribution/healthdcatap:retentionPeriod: double-space separator.

The renderer preserves indented prose and repeated-space separators as HTML entities. This is a general presentation rule, not a hardcoded replacement of individual property text. After applying it, all 18 fragments matched byte-for-byte, so neither the three affected cells nor any other output changed on the cutover. No residual R09, ordering, escaping, whitespace, line-ending, range, label, definition or vocabulary link differences remain.

| HTML file | Final comparison |
|---|---|
| properties-activity.html | identical |
| properties-adms_identifier.html | identical |
| properties-agent.html | identical |
| properties-attribution.html | identical |
| properties-catalogue.html | identical |
| properties-checksum.html | identical |
| properties-column.html | identical |
| properties-dataservice.html | identical |
| properties-dataset.html | identical |
| properties-datasetseries.html | identical |
| properties-distribution.html | identical |
| properties-kind.html | identical |
| properties-periodoftime.html | identical |
| properties-provenancestatement.html | identical |
| properties-qualitycertificate.html | identical |
| properties-relationship.html | identical |
| properties-table.html | identical |
| properties-tablegroup.html | identical |
| **Total** | **18/18 byte-identical; 165 property rows; 0 changed files** |

## 3. Environment and verification

External virtual environment: Python 3.12.16; pinned linkml-runtime 1.12.1, PyYAML 6.0.5, pytest 9.2.0, pandas 2.3.3 and openpyxl 3.1.5. No dependencies were installed into a repository working tree.

Run commands from documentation checkout root (the qualified venv's Python was used):

| Command / check | Exit | Result |
|---|---:|---|
| `python -B -m pytest -v src/python/tests` (untouched baseline) | 0 | 51 passed, 87 subtests passed; 5.22 s |
| `python src/python/check_version_consistency.py` (baseline) | 0 | Version 2.1.0, UML 2.1 image references exist |
| `python -m pip install -r src/python/requirements.txt` equivalent pinned packages | 0 | Exact requested environment installed before tests |
| `python -B src/python/LinkML_To_Html.py --output-dir ../phase6-scratch/generated` (final) | 0 | 18 files generated; comparison against original committed fragments 18/18 byte-identical |
| `python -B src/python/LinkML_To_Html.py` | 0 | All 18 regenerated in place; no tracked HTML diff |
| `python -B src/python/LinkML_To_Html.py --check` | 0 | Verified 18/18 property tables byte-for-byte |
| New tests: `python -B -m pytest -v src/python/tests/test_linkml_to_html.py` | 0 | 9 passed; 11.46 s |
| Full tests: `python -B -m pytest -v src/python/tests` | 0 | 60 passed, 87 subtests passed; 14.76 s; 0 failed, 0 skipped |
| Cross-seed regeneration (0 and 321), external cwd, in new tests | 0 | 18/18 identical on both seeds; equal to committed HTML, exactly 165 rows |
| One-byte scratch mutation, `--check` | nonzero (expected) | Exact file drift reported; scratch files unchanged by check |
| FDP filename and renamed fixture rejection | nonzero (expected) | No output directory created |
| Re-pinned fixture with FDP-style cardinality or range override | rejected (expected) | Both tests fail fast on semantic validation |
| Provenance checksum tests | 0 | Both pinned artifacts match SOURCE.json |
| `python src/python/check_version_consistency.py` (final) | 0 | Current-release version check passed |
| PyYAML parse of `.github/workflows/version-consistency.yml` | 0 | Existing triggers and read-only permissions retained |
| `command -v bikeshed` | 1 | Not installed/on PATH; dry-run unavailable (non-blocking per scope) |

Verbatim pytest summaries:

```
==================== 51 passed, 87 subtests passed in 5.22s ====================
============================== 9 passed in 11.46s ==============================
=================== 60 passed, 87 subtests passed in 14.76s ====================
```

Verbatim final version and drift check summaries:

```
Current-release version references:
  Bikeshed status version: 2.1.0 (index.bs:8)
  UML heading version: 2.1.0 (src/chapter/4-introduction.md:64)
  UML image version: 2.1 (src/chapter/4-introduction.md:66 -> src/images/HRI_metadata_V2.1.png)
  UML image version: 2.1 (src/chapter/4-introduction.md:67 -> src/images/HRI_metadata_V2.1.png)

Version consistency check passed.
Verified 18/18 property tables byte-for-byte
```

CI now selects Python 3.12, installs `src/python/requirements.txt`, runs the complete test suite, checks Reference HTML drift and runs the existing version checker. The existing publication workflow remains unchanged; no GitHub-hosted CI or Bikeshed build was executed here.

## 4. Track 1 + Track 2 readiness

The metadata fork's canonical Reference output and generated FDP artifacts remain synchronized at the approved Step 5A reference, and the automation fork supports the qualified isolated LinkML pipeline with its legacy default intact. Phase 6 connects documentation tables to the same canonical **Reference** data, retaining the exact published presentation, and completes the requested implementation on all three forks. The report is ready for management review; upstream integration/maintainer approval and any subsequent publication remain separate decisions.
