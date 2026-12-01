# Digital Local Plan Data Standards (Exploratory)

This is an experimental, public repository for co-designing data standards for the local plan-making ecosystem. Nothing here is a finished or agreed standard.

It is informed by prototypes and user research from the Digital Local Plans Discovery and Alpha, carried out with the City of London, and builds on work already underway and coordinated by MHCLG data teams.

## Purpose

* provide concrete examples for co-design sessions
* surface gaps and ambiguities
* prompt discussion
* begin drafting schemas for technical co-design

## Approach

The examples follow the [planning.data specification](https://github.com/digital-land/specification) conventions, so they can be compared directly with existing MHCLG datasets.

An ecosystem standard for exchanging data between plan-making tools would likely take a different form: a JSON Schema with an agreed exchange format. This will be developed in a later stage of the project.

An exchange standard would not necessarily cover the same data as the national datasets. Some data, such as the structure of consultation responses, is worth standardising so that plan-making tools can share it, but may not need to be collected nationally.

The models support publishing data at any plan-making stage. When data is collected is a decision for MHCLG.

## Key suggestions so far

* Hold policy wording as sections, distinguishing binding wording from explanatory text, with visual aids attached to the section they illustrate.
* Separate a policy's number in the plan, e.g. `H3`, from its unique reference.
* Link policies to a chapter, the vision and the objectives they deliver, with aims sitting between the vision and objectives.
* Record whether a policy is restrictive or permissive, strategic or non-strategic, and its status: draft, active or superseded.
* Link policies to related policies upstream, such as the NPPF or a spatial development strategy, and downstream, such as a supplementary plan. A policy may relate to a national requirement or a local priority, or to neither.
* Give metrics a defined list of types, such as housing target or urban greening factor.
* Record the plan-making stage on a policy with `plan-event`, using planning.data's fact history to track changes. A separate versions dataset, and plan-level snapshots for exchange between tools, are set out as options.
* Hold evidence documents and evidence datasets separately. Documents draw on datasets, and both link to the policies they inform.
* Link evidence editions through `replaces` and `supplements`.
* Hold spatial evidence with datasets rather than documents.
* Record examinations, hearing sessions, MIQs, hearing statements and modifications, with modifications pointing to the policy sections they amend.

## Contents

* `example_datasets_for_validation/policy/development_policy.md` – policies and related datasets
* `example_datasets_for_validation/policy/development_policy_version.md` – options for policy versions and plan-level snapshots
* `example_datasets_for_validation/evidence/evidence_document.md` – evidence documents
* `example_datasets_for_validation/evidence/evidence_dataset.md` – evidence datasets
* `example_datasets_for_validation/diff.md` – all changes as diffs against the planning.data specification
