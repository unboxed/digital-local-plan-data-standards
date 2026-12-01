---
title: Suggested changes to planning.data datasets
status: Alpha Co-design Draft
---

This page shows the suggested changes from `development_policy.md`, `evidence_document.md`, `evidence_dataset.md` and `examination.md` as diffs against the current [planning.data specification](https://github.com/digital-land/specification). Fields are listed alphabetically, as in the specification.

Lines marked `+` are added and lines marked `-` are removed. New datasets are shown in full.

## Summary

| Dataset | Change |
| :--- | :--- |
| `development-plan-document` | Field added |
| `chapter` | New |
| `vision` | New |
| `aim` | New |
| `objective` | New |
| `development-policy` | Fields added; `reference` changes meaning |
| `development-policy-section` | New |
| `development-policy-visual-aid` | New |
| `development-policy-area` | Field added |
| `development-policy-metric` | No change |
| `development-metric` | Field and entries added |
| `development-plan-document-type` | Entries added and moved out |
| `development-policy-type` | New codelist |
| `development-policy-status` | New codelist |
| `related-policy` | New codelist, replaces `requirement` |
| `related-policy-type` | New codelist |
| `evidence-document` | New, based on `document` |
| `evidence-appendix` | New |
| `consultant` | New |
| `evidence-document-type` | New codelist, entries moved in |
| `consultant-type` | New codelist |
| `replacement-reason` | New codelist |
| `evidence-dataset` | New |
| `evidence-dataset-area` | New, replaces `evidence-document-area` |
| `evidence-dataset-type` | New codelist |
| `examination` | New |
| `hearing-session` | New |
| `miq` | New |
| `hearing-statement` | New |
| `modification` | New |
| `author-type` | New codelist |
| `development-policy-version` | Optional, new |

No longer proposed: `evidence-document-area` (now `evidence-dataset-area`), `evidence-document-role` (replaced by `evidence-appendix`), `requirement` (now `related-policy`), `development-policy-area-type`.

## Plan

### `development-plan-document`
```diff
  dataset: development-plan-document
  fields:
    - description
    - development-plan
    - document-types
    - document-url
    - documentation-url
    - end-date
    - entity
    - entry-date
    - name
    - notes
    - organisation
    - prefix
    - reference
+   - spatial-strategy
    - start-date
```

### `chapter`

```diff
+ dataset: chapter
+ fields:
+   - chapter-number
+   - development-plan
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - order
+   - organisation
+   - prefix
+   - reference
+   - start-date
```

### `vision`

```diff
+ dataset: vision
+ fields:
+   - development-plan
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - organisation
+   - prefix
+   - reference
+   - start-date
+   - text
```

### `aim`

```diff
+ dataset: aim
+ fields:
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - order
+   - organisation
+   - prefix
+   - reference
+   - start-date
+   - text
+   - vision
```

### `objective`

```diff
+ dataset: objective
+ fields:
+   - aim
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - order
+   - organisation
+   - prefix
+   - reference
+   - start-date
+   - text
```

### `development-plan-document-type`

No field changes. Entries:

```diff
  entries:
-   - strategic-flood-risk-assessment
-   - strategic-housing-market-assessment
-   - viability-assessment
-   - sustainability-appraisal
-   - financial-viability-study
-   - sustainability-apprasial
+   - neighbourhood-plan
+   - minerals-and-waste-plan
+   - supplementary-plan
```

The removed entries move to `evidence-document-type`.

## Policy

### `development-policy`

`reference` is now a unique identifier for the policy. The number used in the plan, e.g. `H3`, moves to `policy-number`.

```diff
  dataset: development-policy
  fields:
+   - chapter
    - description
    - development-plan-document
    - development-policy-categories
+   - development-policy-status
+   - development-policy-type
+   - downstream-policies
    - end-date
    - entity
    - entry-date
    - name
    - notes
+   - objectives
    - organisation
+   - plan-event
+   - policy-number
    - prefix
    - reference
+   - site-allocations
    - start-date
+   - strategic
+   - upstream-policies
+   - vision
```

### `development-policy-section`

```diff
+ dataset: development-policy-section
+ fields:
+   - development-policy
+   - end-date
+   - entity
+   - entry-date
+   - label
+   - name
+   - notes
+   - order
+   - organisation
+   - prefix
+   - reference
+   - section-type
+   - start-date
+   - text
```

### `development-policy-visual-aid`

```diff
+ dataset: development-policy-visual-aid
+ fields:
+   - development-policy-section
+   - document-url
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - organisation
+   - prefix
+   - reference
+   - start-date
+   - visual-aid-type
```

### `development-policy-area`

```diff
  dataset: development-policy-area
  fields:
    - development-policies
    - document-url
    - documentation-url
    - end-date
    - entity
    - entry-date
    - geometry
    - name
    - notes
    - organisation
+   - plan-event
    - point
    - prefix
    - reference
    - start-date
```

### `development-metric`

```diff
  dataset: development-metric
  fields:
+   - description
    - end-date
    - entity
    - entry-date
    - name
    - notes
    - prefix
    - reference
    - start-date
```

Entries:

```diff
  entries:
+   - housing-target
+   - affordable-housing-percentage
+   - commercial-floorspace
+   - play-space
+   - amenity-space
+   - urban-greening-factor
```

### `development-policy-type`

```diff
+ dataset: development-policy-type
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `restrictive`, `permissive`.

### `development-policy-status`

```diff
+ dataset: development-policy-status
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `draft`, `active`, `superseded`.

### `related-policy`

```diff
+ dataset: related-policy
+ fields:
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - related-policy-type
+   - start-date
```

Entries to be confirmed in co-design, e.g. `nppf-paragraph-160`, `flood-water-management-act-2010`.

### `related-policy-type`

```diff
+ dataset: related-policy-type
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `national-requirement`, `local-priority`.

## Evidence

### `evidence-document`

Based on the existing `document` dataset, shown as a diff against it.

```diff
  dataset: evidence-document
  fields:
+   - commenced-date
+   - commissioned-date
+   - consultants
    - description
+   - development-policies
-   - document-types
    - document-url
    - end-date
    - entity
    - entry-date
+   - evidence-datasets
+   - evidence-document-types
+   - finalised-date
    - name
    - notes
    - organisations
    - prefix
    - reference
+   - replacement-reason
+   - replaces
    - start-date
+   - statutory
+   - supplements
```

### `evidence-appendix`

```diff
+ dataset: evidence-appendix
+ fields:
+   - document-url
+   - end-date
+   - entity
+   - entry-date
+   - evidence-document
+   - name
+   - notes
+   - organisation
+   - prefix
+   - reference
+   - start-date
```

### `consultant`

```diff
+ dataset: consultant
+ fields:
+   - consultant-type
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

### `evidence-document-type`

```diff
+ dataset: evidence-document-type
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries, moved from `development-plan-document-type`:

```diff
  entries:
+   - strategic-flood-risk-assessment
+   - strategic-housing-market-assessment
+   - viability-assessment
+   - sustainability-appraisal
+   - financial-viability-study
+   - sustainability-apprasial
```

`financial-viability-study` and `sustainability-apprasial` keep their `end-date`.

### `consultant-type`

```diff
+ dataset: consultant-type
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries to be confirmed, e.g. `viability`, `heritage`, `ecology`.

### `replacement-reason`

```diff
+ dataset: replacement-reason
+ fields:
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `scheduled-update`, `examination-request`, `national-change`, `consultation-response`, `correction`, `monitoring-cycle`.

### `evidence-dataset`

```diff
+ dataset: evidence-dataset
+ fields:
+   - commenced-date
+   - conclusions
+   - description
+   - development-policies
+   - development-policy-categories
+   - end-date
+   - entity
+   - entry-date
+   - evidence-dataset-type
+   - finalised-date
+   - methodology
+   - name
+   - notes
+   - organisation
+   - prefix
+   - raw-data-url
+   - reference
+   - replacement-reason
+   - replaces
+   - source-url
+   - start-date
+   - supplements
+   - valid-until
```

### `evidence-dataset-area`

```diff
+ dataset: evidence-dataset-area
+ fields:
+   - end-date
+   - entity
+   - entry-date
+   - evidence-dataset
+   - geometry
+   - name
+   - notes
+   - organisation
+   - point
+   - prefix
+   - reference
+   - start-date
```

### `evidence-dataset-type`

```diff
+ dataset: evidence-dataset-type
+ fields:
+   - description
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `internal`, `third-party`, `national`.

## Examination

### `examination`

```diff
+ dataset: examination
+ fields:
+   - development-plan-document
+   - end-date
+   - entity
+   - entry-date
+   - inspectors
+   - name
+   - notes
+   - organisation
+   - prefix
+   - programme-officer
+   - reference
+   - report-issued-on
+   - start-date
+   - status
+   - submitted-on
```

### `hearing-session`

```diff
+ dataset: hearing-session
+ fields:
+   - attendees
+   - date
+   - end-date
+   - entity
+   - entry-date
+   - examination
+   - miqs-discussed
+   - name
+   - notes
+   - organisation
+   - prefix
+   - reference
+   - start-date
```

### `miq`

```diff
+ dataset: miq
+ fields:
+   - development-policies
+   - end-date
+   - entity
+   - entry-date
+   - examination
+   - name
+   - notes
+   - organisation
+   - prefix
+   - raised-by
+   - reference
+   - start-date
```

### `hearing-statement`

```diff
+ dataset: hearing-statement
+ fields:
+   - author
+   - author-type
+   - document-url
+   - end-date
+   - entity
+   - entry-date
+   - miqs
+   - name
+   - notes
+   - organisation
+   - prefix
+   - reference
+   - start-date
```

### `modification`

```diff
+ dataset: modification
+ fields:
+   - development-policy-sections
+   - end-date
+   - entity
+   - entry-date
+   - examination
+   - hearing-session
+   - hearing-statements
+   - name
+   - notes
+   - organisation
+   - prefix
+   - recommended-by
+   - reference
+   - start-date
```

### `author-type`

```diff
+ dataset: author-type
+ fields:
+   - end-date
+   - entity
+   - entry-date
+   - name
+   - notes
+   - prefix
+   - reference
+   - start-date
```

Entries: `lpa`, `other-stakeholder`.

## Option: policy versions

Only if `development-policy-version` is adopted (see `development_policy_version.md`).

### `development-policy-version`

```diff
+ dataset: development-policy-version
+ fields:
+   - development-policy
+   - end-date
+   - entity
+   - entry-date
+   - evidence-documents
+   - name
+   - notes
+   - organisation
+   - plan-event
+   - prefix
+   - reference
+   - start-date
+   - version
```

### Knock-on changes

`plan-event` moves from `development-policy` to the version, and sections link to a version rather than the policy:

```diff
  dataset: development-policy
  fields:
    - chapter
    - description
    - development-plan-document
    - development-policy-categories
    - development-policy-status
    - development-policy-type
    - downstream-policies
    - end-date
    - entity
    - entry-date
    - name
    - notes
    - objectives
    - organisation
-   - plan-event
    - policy-number
    - prefix
    - reference
    - site-allocations
    - start-date
    - upstream-policies
    - vision
```

```diff
  dataset: development-policy-section
  fields:
-   - development-policy
+   - development-policy-version
    - end-date
    - entity
    - entry-date
    - label
    - notes
    - order
    - organisation
    - prefix
    - reference
+   - section-key
    - section-type
    - start-date
    - text
```
