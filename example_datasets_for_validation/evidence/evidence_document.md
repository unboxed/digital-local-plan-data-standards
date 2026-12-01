---
title: Local plan evidence data model
status: Alpha Co-design Draft
---

This page suggests how the evidence documents that support a local plan might be recorded on planning.data. Changes to each dataset are shown as diffs in `diff.md`.

Documents that make up the plan itself, such as the local plan, stay in `development-plan-document` (see `development_policy.md`). The datasets that evidence documents draw on are set out in `evidence_dataset.md`.

## Entity relationships

```mermaid
---
config:
  layout: elk
---
erDiagram
    direction LR
    evidence-document }o--o{ development-policy : "informs"
    evidence-document }o--o{ evidence-dataset : "draws on"
    evidence-document }o--o| evidence-document : "replaces"
    evidence-document }o--o{ evidence-document : "supplements"
    evidence-appendix }o--|| evidence-document : "part of"
    evidence-document }o..o{ consultant : "prepared by"
```

Dotted lines are relationships that may not always apply. Codelists are listed separately below.

| Dataset | Typology | Status |
| :--- | :--- | :--- |
| `evidence-document` | document | Proposed, based on the existing `document` dataset |
| `evidence-appendix` | document | Proposed |
| `consultant` | organisation | Proposed |
| `evidence-document-type` | category | Proposed, with entries moved from `development-plan-document-type` |
| `consultant-type` | category | Proposed |
| `replacement-reason` | category | Proposed |

## Common fields

Every dataset has these fields. They are not repeated in the tables below.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `reference` | string | yes | Unique within the dataset and persistent. |
| `name` | string | yes | |
| `notes` | text | | |
| `prefix` | string | yes | |
| `entity` | integer | yes | Assigned by planning.data. |
| `entry-date` | datetime | yes | When the record was created or changed. |
| `start-date` | datetime | | When it came into force. |
| `end-date` | datetime | | When it stopped being in force. Records are ended, not deleted. |

Field cardinality is 1 unless marked as a list.

## Evidence

### `evidence-document`

An evidence document produced or procured to support policies in a plan, such as a strategic flood risk assessment or a viability study.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `description` | string | | |
| `evidence-document-types` | string (list) | | From `evidence-document-type`. |
| `document-url` | url | | Link to the document. |
| `organisations` | string (list) | yes | Organisations the document belongs to. |
| `statutory` | boolean | | Whether the document is a statutory requirement. |
| `development-policies` | string (list) | | Policies the document informs. A document can inform many policies, including policies in more than one plan, so the link lives here rather than on the policy. |
| `evidence-datasets` | string (list) | | Datasets the document draws on. See `evidence_dataset.md`. |
| `consultants` | string (list) | | Consultants who prepared the document. Blank if prepared in-house. |
| `commissioned-date` | datetime | | When the document was commissioned, if relevant. |
| `commenced-date` | datetime | | When work on the document began. |
| `finalised-date` | datetime | | When the document was signed off. |
| `replaces` | string (CURIE) | | The `evidence-document` this edition replaces in full. Blank for a first edition. |
| `replacement-reason` | string (CURIE) | | Why this edition was produced. Only used with `replaces`. |
| `supplements` | string (list) | | Evidence documents this one adds to without replacing, e.g. an addendum, or a Level 2 SFRA alongside a Level 1. |

### `evidence-appendix`

**New.** A supporting document or appendix that belongs to an evidence document.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `evidence-document` | string (CURIE) | yes | The evidence document the appendix belongs to. |
| `document-url` | url | | Link to the appendix. |
| `organisation` | string (CURIE) | yes | |

### `consultant`

**New.** A firm that prepares evidence. `name` is the firm's name.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `consultant-type` | string (CURIE) | | e.g. `viability`, `heritage`, `ecology`. |

## Codelists

| Codelist | Purpose | Extra fields | Entries |
| :--- | :--- | :--- | :--- |
| `evidence-document-type` | Types of evidence document | `description` | Proposed, moved from `development-plan-document-type`: `strategic-flood-risk-assessment`, `strategic-housing-market-assessment`, `viability-assessment`, `sustainability-appraisal`. |
| `consultant-type` | Kinds of consultant | `description` | Proposed, e.g. `viability`, `heritage`, `ecology`. |
| `replacement-reason` | Why a new edition was produced | | Proposed: `scheduled-update`, `examination-request`, `national-change`, `consultation-response`, `correction`, `monitoring-cycle`. Shared with `evidence-dataset`. |

## Notes

- **Replaces:** a new edition of the same evidence, e.g. a 2024 SFRA replacing the 2019 one.
- **Supplements:** adds to a document without replacing it, e.g. an addendum, or a Level 2 SFRA alongside a Level 1.
- Evidence can relate to policies across more than one plan.
- Evidence can be prepared in-house, by one or more consultants, or a mix.
- Policies relate to national requirements and local priorities directly, through `upstream-policies` (see `development_policy.md`), rather than through evidence.

## Tracking editions

Each edition of an evidence document is its own `evidence-document` record, with its own reference, URL and dates. Editions are linked through `replaces` (full replacement) and `supplements` (additions that do not replace).

This differs from policies. A policy keeps one reference through plan-making, and its changes are tracked in fact history (see `development_policy.md`). An evidence edition is a distinct publication, so it gets a distinct record.

An older edition is not invalid once replaced. It may still be the evidence an adopted plan was examined against. Validity is shown by `end-date` and the `replaces` chain, not by marking records as superseded.

### Limitation

`development-policies` links an evidence document to the stable policy, not to the policy at a particular plan-making stage. Which edition of the evidence supported which stage of a policy can only be inferred by comparing dates, such as the evidence's `finalised-date` against when the policy's `plan-event` changed.

If the optional `development-policy-version` dataset were adopted, each version would instead link to the evidence it relied on, through an `evidence-documents` field.

## Example

```json
{
  "entity": 4019283,
  "prefix": "evidence-document",
  "reference": "doc-lp-2026-flood-01",
  "name": "Strategic Flood Risk Assessment Level 1",
  "description": "Evidence base mapping spatial flood risk zones within the district boundary.",
  "evidence-document-types": ["strategic-flood-risk-assessment"],
  "document-url": "https://tottenham.gov.uk",
  "organisations": ["local-authority-eng:TOT"],
  "statutory": true,
  "development-policies": ["policy-tot-2026-cc1", "policy-tot-2026-inf4"],
  "evidence-datasets": ["dataset-tot-2026-flood-zones"],
  "consultants": ["consultant-example-flood-engineering"],
  "commissioned-date": "2025-02-03T09:00:00Z",
  "commenced-date": "2025-04-12T09:00:00Z",
  "finalised-date": "2026-02-10T16:30:00Z",
  "replaces": "evidence-document:doc-lp-2021-flood-01",
  "replacement-reason": "replacement-reason:scheduled-update",
  "supplements": [],
  "notes": "Updated following Environment Agency consultation reviews.",
  "entry-date": "2026-10-11T14:00:00Z",
  "start-date": "2026-10-11T00:00:00Z",
  "end-date": ""
}
```

## Questions for co-design

- **Scope and scale:** an SEA can run to 800+ pages with hundreds of appendices. Which evidence is worth structuring, and at what level of detail? "Just because we can doesn't mean we should".
- **Dates:** These are intended to gather MI data over time in order to track efficiency of evidence gathering and will be automatically populated in a plan-making service. Do you see a use for these as part of national data collection?
- **Linking to policies:** if `development-policy-version` were adopted, should `development-policies` point to a policy version or the policy as a whole?
- **Consultants:** should consultants be published nationally, or held only in plan-making tools?
- **Editions:** what values should `replacement-reason` hold?
