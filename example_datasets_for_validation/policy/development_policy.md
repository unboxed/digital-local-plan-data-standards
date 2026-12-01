---
title: Example local plan policy data model
status: Alpha Co-design Draft
---

This page suggests how policies in a local plan might be recorded on planning.data. Changes to each dataset are shown as diffs in `diff.md`.

## Entity relationships

```mermaid
---
config:
  layout: elk
---
erDiagram
    direction LR
    chapter }o--|| development-plan-document : "part of"
    vision }o--|| development-plan-document : "part of"
    aim }|--|| vision : "part of"
    objective }|--|| aim : "part of"
    development-policy }o--|| development-plan-document : "belongs to"
    development-policy }o--o| chapter : "sits in"
    development-policy }o--o{ objective : "delivers"
    development-policy-section }|--|| development-policy : "part of"
    development-policy-visual-aid }o--|| development-policy-section : "illustrates"
    development-policy-area }o--o{ development-policy : "where applies"
    development-policy-metric }o--|| development-policy : "set by"
    development-policy }o..o{ related-policy : "relates to"
    development-policy ||..o{ site-allocation : "allocates"
```

Dotted lines are relationships that may not always apply.

| Dataset | Typology | Status |
| :--- | :--- | :--- |
| `development-plan-document` | document | Existing, published, change proposed |
| `development-plan-document-type` | category | Existing, published |
| `chapter` | – | Proposed |
| `vision` | – | Proposed |
| `aim` | – | Proposed |
| `objective` | – | Proposed |
| `strategic` | boolean | Proposed |
| `development-policy` | policy | Existing draft, changes proposed |
| `development-policy-section` | – | Proposed |
| `development-policy-visual-aid` | – | Proposed |
| `development-policy-area` | geography | Existing draft |
| `development-policy-metric` | metric | Existing draft |
| `development-metric` | category | Existing draft, entries proposed |
| `development-policy-type` | category | Proposed |
| `development-policy-status` | category | Proposed |
| `development-policy-category` | category | Existing, published |
| `related-policy` | category | Proposed, replaces `requirement` |
| `related-policy-type` | category | Proposed |
| `site-allocation` | geography | To be checked against existing planning.data datasets |
| `plan-event` | category | Existing, published, used as-is |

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
| `organisation` | string (CURIE) | yes | Datasets published by authorities only, not national codelists. |

Field cardinality is 1 unless marked as a list.

## Plan

"Plan" may eventually cover any development plan document, including local plans, minerals and waste plans and supplementary plans.

### `development-plan-document`

A document that makes up an authority's development plan, such as a local plan.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `description` | string | | |
| `development-plan` | string (CURIE) | | The plan the document is part of. |
| `document-types` | string (list) | | From `development-plan-document-type`. |
| `document-url` | url | | Link to the document. |
| `documentation-url` | url | | Page on the authority's website that links to it. |
| `spatial-strategy` | string (CURIE) | | **New.** The spatial strategy the plan adheres to, e.g. a spatial development strategy. Blank if there is none. |

### `chapter`

A chapter of a development plan. Fields to be confirmed.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `development-plan` | string (CURIE) | yes | The plan the chapter is in. |
| `chapter-number` | string | | As shown in the plan, e.g. `5`. |
| `order` | integer | | Position within the plan. |

### `vision`

The plan's vision. Can change during plan-making. Fields to be confirmed.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `development-plan` | string (CURIE) | yes | The plan the vision belongs to. |
| `text` | text | | The wording of the vision. |

### `aim`

**New.** An aim that delivers the vision. Fields to be confirmed.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `vision` | string (CURIE) | yes | The vision the aim belongs to. |
| `text` | text | | The wording of the aim. |
| `order` | integer | | Position within the vision. |

### `objective`

**New.** An objective that delivers an aim, and that policies deliver. Fields to be confirmed.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `aim` | string (CURIE) | yes | The aim the objective belongs to. |
| `text` | text | | The wording of the objective. |
| `order` | integer | | Position within the aim. |

## Policy

### `development-policy`

A policy in a development plan.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `reference` | string | yes | **Changed:** now a unique identifier, e.g. `policy-tot-2026-h3`. The plan's number moves to `policy-number`. |
| `policy-number` | string | | **New.** As shown in the plan, e.g. `H3`. |
| `description` | string | | Short summary of what the policy does. |
| `development-plan-document` | string (CURIE) | | The plan document the policy belongs to. |
| `chapter` | string (CURIE) | | **New.** |
| `vision` | string (CURIE) | | **New.** |
| `objectives` | string (list) | | **New.** Objectives the policy delivers. |
| `development-policy-type` | string (CURIE) | | **New.** `restrictive` or `permissive`. |
| `development-policy-status` | string (CURIE) | | **New.** `draft`, `active` or `superseded`. `superseded` means replaced by a different policy. |
| `development-policy-categories` | string (list) | | Themes the policy covers. |
| `upstream-policies` | string (list) | | **New.** Related policies higher in the hierarchy, e.g. NPPF, spatial development strategy, London Plan. A policy may not address one. |
| `downstream-policies` | string (list) | | **New.** Related policies lower in the hierarchy, e.g. a supplementary plan. |
| `site-allocations` | string (list) | | **New.** Sites the policy allocates, if any. |
| `plan-event` | string (CURIE) | yes | **New.** The plan-making stage the published policy represents. See [Tracking changes](#tracking-changes-through-plan-making). |

### `development-policy-section`

**New.** One record for each numbered or lettered part of a policy's wording or explanatory text. Replaces a single policy text field.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `reference` | string | yes | e.g. `policy-tot-2026-h3-a`. Stays the same as the plan progresses, even if relabelled. |
| `development-policy` | string (CURIE) | yes | The policy the section belongs to. |
| `section-type` | string | yes | `policy-wording` (binding wording) or `explanatory-text` (reasoned justification). |
| `label` | string | | As shown in the plan, e.g. `a`, `3.2`. Can change between stages. |
| `order` | integer | yes | Position within the policy. |
| `text` | text | yes | The wording of the section. |

`name` is not needed for sections.

Sections let the policy wording be split into structured clauses and hold the explanatory text. Modifications at examination point to a section's `reference` (see `examination.md`).

### `development-policy-visual-aid`

**New.** An image, diagram or table that illustrates part of a policy. Linking to a section keeps it in the right place within the policy.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `development-policy-section` | string (CURIE) | yes | The section the visual aid illustrates. |
| `visual-aid-type` | string | yes | `image`, `diagram` or `table`. |
| `document-url` | url | | Link to the file. |

### `development-policy-area`

The spatial area a policy applies to, such as a town centre or a tall buildings zone.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `development-policies` | string (list) | | Policies that apply to the area. |
| `plan-event` | string (CURIE) | | **New.** The plan-making stage the published boundary represents. |
| `geometry` | multipolygon | | Boundary of the area. |
| `point` | point | | |
| `document-url` | url | | |
| `documentation-url` | url | | |

### `development-policy-metric`

A measurable value set by a policy, such as 35% affordable housing.

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `development-policy` | string (CURIE) | yes | The policy that sets the value. |
| `development-metric` | string (CURIE) | yes | The kind of measurement. |
| `value` | string | | e.g. `35`. |
| `period-start-date` | datetime | | Start of the period the value applies to. |
| `period-end-date` | datetime | | End of the period the value applies to. |

## Codelists

| Codelist | Purpose | Extra fields | Entries |
| :--- | :--- | :--- | :--- |
| `development-plan-document-type` | Types of plan document | `description` | Existing, e.g. `local-plan`, `site-allocations`. Proposed: `neighbourhood-plan`, `minerals-and-waste-plan`, `supplementary-plan`. Evidence types move to `evidence-document-type`. |
| `development-policy-type` | Types of policy | `description` | Proposed: `restrictive`, `permissive`. |
| `development-policy-status` | Status of a policy | `description` | Proposed: `draft`, `active`, `superseded`. |
| `development-policy-category` | Policy themes | | [Existing list](https://www.planning.data.gov.uk/dataset/development-policy-category), e.g. `affordable-housing`, `design`. |
| `development-metric` | Kinds of measurement | **New:** `description` | Proposed: `housing-target`, `affordable-housing-percentage`, `commercial-floorspace`, `play-space`, `amenity-space`, `urban-greening-factor`. |
| `related-policy` | Policies and requirements outside the plan that a policy relates to | `related-policy-type` | Proposed, e.g. `nppf-paragraph-160`, `flood-water-management-act-2010`. Replaces `requirement`. |
| `related-policy-type` | Kinds of related policy | `description` | Proposed: `national-requirement`, `local-priority`. |
| `plan-event` | Plan-making stages | | [Existing list](https://www.planning.data.gov.uk/dataset/plan-event). |

## Tracking changes through plan-making

A policy keeps one `reference` through plan-making. Each time it is republished at a new stage, `plan-event` records the stage, and planning.data's fact history keeps the earlier values.

Section references stay the same as the plan progresses, even when a section is relabelled, so changes to individual clauses can be followed.

A separate versions dataset is set out as an option in `development_policy_version.md`.

## Example

A policy:

```json
{
  "entity": 5023417,
  "prefix": "development-policy",
  "reference": "policy-tot-2026-h3",
  "name": "Affordable housing",
  "policy-number": "H3",
  "description": "Sets the proportion of affordable housing required on residential developments.",
  "development-plan-document": "doc-lp-2026-local-plan-01",
  "chapter": "chapter-tot-2026-housing",
  "vision": "vision-tot-2026",
  "objectives": ["objective-tot-2026-housing-02"],
  "strategic": true,
  "development-policy-type": "restrictive",
  "development-policy-status": "active",
  "development-policy-categories": ["affordable-housing"],
  "upstream-policies": ["london-plan-2021-h4"],
  "downstream-policies": [],
  "site-allocations": [],
  "plan-event": "adopted",
  "notes": "",
  "organisation": "local-authority-eng:TOT",
  "entry-date": "2026-10-12T14:00:00Z",
  "start-date": "2026-10-12T00:00:00Z",
  "end-date": ""
}
```

Its sections:

| reference | development-policy | section-type | label | order | text |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `policy-tot-2026-h3-a` | `policy-tot-2026-h3` | `policy-wording` | a | 1 | Residential developments of 10 or more homes will be required to provide at least 35% affordable housing. |
| `policy-tot-2026-h3-b` | `policy-tot-2026-h3` | `policy-wording` | b | 2 | Affordable housing should be provided on site unless off-site provision can be robustly justified. |
| `policy-tot-2026-h3-exp` | `policy-tot-2026-h3` | `explanatory-text` | 5.12 | 3 | The 35% requirement reflects the need identified in the Housing Needs Assessment. |

A metric it sets:

| reference | development-policy | development-metric | value |
| :--- | :--- | :--- | :--- |
| `metric-tot-2026-h3-ah` | `policy-tot-2026-h3` | `affordable-housing-percentage` | 35 |

## Questions for co-design

- **Status and stage:** how do `development-policy-status`, `plan-event` and `end-date` work together, and do any of them overlap?
- **Applicability:** how should we show when a policy applies and when it doesn't? Where conditions are objective, such as a threshold, a designation or a distance, can they be held as rules?
- **Monitoring:** how should a policy's metrics link to the data used to track them over time?
- **Vision, aims and objectives:** current guidance and the Model Local Plan work describe these differently. Which structure should the standard follow?
- **Site allocations:** "Submit a plan" will define the shape of this data. Will there be a planning.data dataset to link to?
- **Tables in policy wording:** should tables be held as visual aids, or structured within sections?
