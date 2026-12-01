---
title: Local plan evidence dataset model
status: Alpha Co-design Draft
---

This page suggests how the datasets behind local plan evidence might be recorded on planning.data. Changes to each dataset are shown as diffs in `diff.md`.

An evidence dataset is the data an evidence document draws on. One dataset can inform several documents, e.g. an economy study split into office, retail and leisure studies. Evidence documents are set out in `evidence_document.md`.

## Entity relationships

```mermaid
---
config:
  layout: elk
---
erDiagram
    direction LR
    evidence-dataset }o--o{ development-policy : "informs"
    evidence-document }o--o{ evidence-dataset : "draws on"
    evidence-dataset }o--o| evidence-dataset : "replaces"
    evidence-dataset }o--o{ evidence-dataset : "supplements"
    evidence-dataset ||..o| evidence-dataset-area : "mapped as"
    evidence-dataset }o--o{ development-policy-category : "tagged with"
```

Dotted lines are relationships that may not always apply.

| Dataset | Typology | Status |
| :--- | :--- | :--- |
| `evidence-dataset` | – | Proposed |
| `evidence-dataset-area` | geography | Proposed, replaces `evidence-document-area` |
| `evidence-dataset-type` | category | Proposed |
| `replacement-reason` | category | Proposed, shared with `evidence-document` |
| `development-policy-category` | category | Existing, published |

## Common fields

As in `evidence_document.md`. Field cardinality is 1 unless marked as a list.

## Evidence datasets

### `evidence-dataset`

A dataset used as evidence, such as flood zones, housing completions or retail floorspace.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `description` | string | | |
| `evidence-dataset-type` | string (CURIE) | | `internal`, `third-party` or `national`. |
| `source-url` | url | | Where the data comes from. |
| `raw-data-url` | url | | Link to the data, or a file. |
| `methodology` | text | | How the data was analysed. Text, or a link, e.g. a notebook or script. |
| `conclusions` | text | | What the analysis shows. |
| `valid-until` | datetime | | When the data goes out of date. |
| `development-policies` | string (list) | | Policies the dataset informs. |
| `development-policy-categories` | string (list) | | Themes, e.g. retail, leisure. |
| `commenced-date` | datetime | | When work on the dataset began. |
| `finalised-date` | datetime | | When the dataset was signed off. |
| `replaces` | string (CURIE) | | The `evidence-dataset` this edition replaces in full. |
| `replacement-reason` | string (CURIE) | | Why this edition was produced. Only used with `replaces`. |
| `supplements` | string (list) | | Datasets this one adds to without replacing. |
| `organisation` | string (CURIE) | yes | |

### `evidence-dataset-area`

The spatial layer for a dataset, where the data is spatial.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `evidence-dataset` | string (CURIE) | yes | The dataset the layer belongs to. |
| `geometry` | multipolygon | | Extent of the area. |
| `point` | point | | For data recorded as points. |
| `organisation` | string (CURIE) | yes | |

## Codelists

| Codelist | Purpose | Extra fields | Entries |
| :--- | :--- | :--- | :--- |
| `evidence-dataset-type` | Where a dataset comes from | `description` | Proposed: `internal`, `third-party`, `national`. |
| `replacement-reason` | Why a new edition was produced | | See `evidence_document.md`. |
| `development-policy-category` | Themes | | [Existing list](https://www.planning.data.gov.uk/dataset/development-policy-category). |

## Notes

- Datasets can be internal or third party, including national datasets.
- Spatial datasets can be mapped as a layer, through `evidence-dataset-area`.
- **Live datasets:** some datasets are live, e.g. flood risk data from an API. These are not modelled separately. The point in time used is taken from the date of the evidence document that draws on the dataset.
- The raw data, methodology and conclusions are held separately so people can understand how the evidence works.

## Example

```json
{
  "entity": 4019901,
  "prefix": "evidence-dataset",
  "reference": "dataset-tot-2026-flood-zones",
  "name": "Flood zones",
  "description": "Flood zone boundaries used in the Level 1 SFRA.",
  "evidence-dataset-type": "national",
  "source-url": "https://environment.data.gov.uk",
  "raw-data-url": "",
  "methodology": "Flood zone boundaries clipped to the district boundary.",
  "conclusions": "",
  "valid-until": "",
  "development-policies": ["policy-tot-2026-cc1"],
  "development-policy-categories": [],
  "commenced-date": "2025-04-12T09:00:00Z",
  "finalised-date": "2025-09-01T16:30:00Z",
  "replaces": "",
  "replacement-reason": "",
  "supplements": [],
  "organisation": "local-authority-eng:TOT",
  "notes": "",
  "entry-date": "2026-10-11T14:00:00Z",
  "start-date": "2026-10-11T00:00:00Z",
  "end-date": ""
}
```

## Questions for co-design

- **Scope and scale:** a single study can draw on tens of data sources. Capturing them all would take significant time and cost for councils and consultants. Which datasets are worth recording?
- **Raw data and baseline:** is the raw data the baseline data, or does baseline need its own treatment?
- **Methodology:** should methodology be text, a link to a notebook or script, or a separate document?
- **Live datasets:** is the date of the evidence document enough to show which snapshot was used?
- **Publication:** should evidence datasets be published nationally, or only exchanged between plan-making tools?
