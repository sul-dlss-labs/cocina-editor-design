---
title: "argo-b3: Cocina Descriptive Editor"
author: Ed Summers
date: June 25, 2026
theme: default
colortheme: seahorse
aspectratio: 169
colorlinks: true
linkcolor: blue
urlcolor: blue
---

# Why build this?

A reaction to *agent-based* editing:

- Do curators really want to **type prose** about what they're doing to an
  item, instead of editing it directly?
- Could an editor help curators *learn* the Cocina schema and vocabulary?
- Could it help them understand the underlying Cocina JSON?
- What is lost when metadata editing isn't **deliberate**?

# "Use AI"

"Use AI" can mean adding user facing **agentic interface** to our applications.
But we can also use AI to:

* make design improvements
* add engineering rigor

... *without* always building (costly, unpredictable, service dependent) AI systems into our applications

# The problem

- Cocina is **recursive** and nearly every field is an array of objects that take different shapes.
- Editing via CSV spreadsheet is kinda awkward especially for a single item.
- An editor for the Cocina we have has proven hard to create.
- I was genuinely curious what Claude would propose.

# Process

- Worked in [`sul-dlss-labs/cocina-editor-design`](https://github.com/sul-dlss-labs/cocina-editor-design)
- Started from a single [design prompt](https://github.com/sul-dlss-labs/cocina-editor-design/blob/main/design-prompt.md):
    - gave Claude the Cocina schema
    - gave it examples: 3D, book, geo, image, ...
    - pointed it at [`dor-services-client`](https://github.com/sul-dlss/dor-services-client)
      and [`cocina_display`](https://github.com/sul-dlss/cocina_display)
- The implementation [transcript](https://github.com/sul-dlss-labs/cocina-editor-design/blob/main/chat-transcript.md)
  and the [plan](https://github.com/sul-dlss-labs/cocina-editor-design/blob/main/design.md)
  are captured in the repo

# Demo

[https://argo-poc.stanford.edu](https://argo-poc.stanford.edu)

# Suprises

- I assumed a client-side SPA (React / Svelte / Vue) but Claude **disagreed**  and suggested using the existing **Stimulus + Hotwire** stack
- Used `cocina_display` as a guide for the interface (ok I kind of suggested
  that)
- Strategy: curated fields for the **simple case**, raw **JSON as an escape
  hatch** for everything else

# Iterating

- Feedback from Andrew shaped the design:
    - always show the JSON (not just the escape hatched)
    - make the JSON **editable** and keep in sync with the form inputs
- **unit tests** were written largely after the fact, but I switched to writing them first (for regressions) which lead to more confidence
- iterating on the design documents is recorded in version control, but still feels clunky somehow?

# More iterating

- Removing the **last** descriptive element of a kind
- A **versioning** bug: the old version number was persisted to the form and
  resent
- `Temporal` → `Time` subject type (failed validation)
- Claude even noticed Cocina's move from **OpenAPI** to `json_schemer`

# Questions

- Aren't all the empty JSON lists distracting?
- When will changes to Cocina **necessitate** changes to the editor?
- How will we **notice** when changes are needed?
- Validation runs **before save** — so with the latest cocina-models, will it
  reliably catch anything the editor wrongly allows?
- I've barely read the generated code — how much should I?

# Keeping the form in sync with Cocina

A [proposal](https://github.com/sul-dlss-labs/cocina-editor-design/blob/main/design.md#proposal-keeping-controlled-vocabularies-in-sync-with-cocina-models)
that came out of the work:

- Drive the form's controlled vocabularies **from
  [cocina-models](https://github.com/sul-dlss/cocina-models) itself**
- Make the schema the single source of truth for the UI
- Catch drift automatically instead of hand-maintaining option lists
