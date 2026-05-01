# cocina-editor: Description Metadata Editor — Design Proposal

## Scope

The MVP edits only `description` — the top-level property containing title, contributors, dates, subjects, notes, language, form/genre, and related resources. All other top-level cocina properties (access, structural, identification, administrative) are out of scope.

## Field Inventory

Across all 10 sample types, the `description` properties break down as:

| Field | Present in | MVP? | Notes |
|---|---|---|---|
| `title` | all | **yes** | 1–2 titles; simple or alternative |
| `contributor` | most | **yes** | person/org/conference with role |
| `event` | most | **yes** | publication date, publisher, place |
| `subject` | most | **yes** | topic, place, temporal, hierarchical |
| `note` | most | **yes** | abstract, statement of responsibility, etc. |
| `form` | most | **partial** | extent (free text) yes; resource type/genre defer |
| `language` | most | **yes** | language code + label |
| `relatedResource` | file, image | **yes** | finding aids, series |
| `access` (within description) | most | **yes** | shelf locator, repository contact |
| `adminMetadata` | most | **defer** | cataloging system data, not curator-facing |
| `geographic` | geo only | **defer** | bounding box; specialized |
| `identifier` (within description) | file, audio | **defer** | system identifiers |
| `purl` | all | read-only | display only |

## The Central Challenge: Polymorphic Arrays

Nearly every field is an array of objects that can take different shapes. For example, a contributor name can be either:

```json
{"value": "Hopkins, Albert A."}
```

or

```json
{"structuredValue": [
  {"value": "Hopkins, Albert A. (Albert Allis)", "type": "name"},
  {"value": "1869-1939", "type": "life dates"}
]}
```

And a subject can be a flat `{value, type}` or a compound LCSH heading as `structuredValue`.

**The MVP handles this with a two-tier approach:**

1. **Curated form fields** for the common/simple variants (flat `value`, structured names with a "name" + "life dates" pair)
2. **Per-item raw JSON textarea** as an escape hatch for any array item that doesn't fit the common pattern — displayed alongside a read-only summary label so curators can see what they're editing

This avoids building a UI for every possible cocina variant in v1 while ensuring no data is lost or blocked.

## UI Layout

The editor is a single page with collapsible sections, mirroring the organization of the purl.stanford.edu public view:

```
┌──────────────────────────────────────────────────────┐
│  Edit Description — "Scientific American cyclopedia" │
├──────────────────────────────────────────────────────┤
│  ▼ TITLES                                            │
│    Scientific American cyclopedia...      [main]  ✕  │
│    Receipts, notes and queries            [alt]   ✕  │
│    [+ Add title]                                     │
│                                                      │
│  ▼ CONTRIBUTORS                                      │
│    Hopkins, Albert A. (1869-1939)  person  primary ✕ │
│    [+ Add contributor]                               │
│                                                      │
│  ▼ DATES & PUBLICATION                               │
│    Date: [1903]  Type: [publication ▼]               │
│    Publisher: [Munn]  Place: [New York]              │
│    Edition note: [22nd ed.]                          │
│    [+ Add event]                                     │
│                                                      │
│  ▼ SUBJECTS                                          │
│    Industrial arts — Dictionaries  [lcsh]         ✕  │
│    Workshop recipes  [lcsh]                       ✕  │
│    [+ Add subject]                                   │
│                                                      │
│  ▼ NOTES                                             │
│    [statement of responsibility ▼]                   │
│    [edited by Albert A. Hopkins.              ]   ✕  │
│    [+ Add note]                                      │
│                                                      │
│  ▼ LANGUAGE                                          │
│    [English (eng) ▼]                             ✕   │
│    [+ Add language]                                  │
│                                                      │
│  ▼ PHYSICAL LOCATION & ACCESS                        │
│    Shelf locator: [PC0139]                           │
│    Repository: [Stanford University Libraries...]    │
│                                                      │
│  ▼ RELATED RESOURCES                                 │
│    Finding Aid: [Stanford School of Eng...]       ✕  │
│    [+ Add related resource]                          │
│                                                      │
│  [Cancel]                    [Save description]      │
└──────────────────────────────────────────────────────┘
```

Sections absent from a given item type are hidden (e.g., "Related Resources" doesn't appear for a book).

## Technology

**Stimulus.js + server-rendered ERB.** No new dependencies — argo-b3 already uses Rails 8.1 with `stimulus-rails` and `turbo-rails`. The existing `cocina_model_show_controller.js` demonstrates the team is comfortable with this pattern.

- Rails renders the initial form HTML from the parsed `description` JSON
- A `description_editor_controller.js` Stimulus controller manages add/remove of array items by cloning HTML templates (`<template>` elements) and handles form serialization
- On save, the controller collects all form values, reconstructs the description JSON, and posts it to the server
- Server validates using the `cocina-models` gem's `Cocina::Models::Description`, returns validation errors that Turbo Streams inject back into the form inline

## Data Flow

```
GET  /items/:druid/description/edit
  ← fetch cocina JSON from SDR API
  ← parse description
  → render ERB form, each array item rendered as its own form group
  → Stimulus controller attaches

PATCH /items/:druid/description  (JSON body)
  ← Stimulus serializes form → description JSON
  ← sends current cocina `lock` header for optimistic concurrency
  → validate with Cocina::Models::Description
  → on 200: merge description into full cocina JSON, PATCH to SDR API, redirect
  → on 422: Turbo Stream injects field-level error messages into form
  → on 409 (lock conflict): show "item was modified, reload" message
```

The `lock` field from the full cocina object must be threaded through (stored in a hidden field) so the server can detect concurrent edits.

## Implementation Plan

**Phase 1 — Titles, Notes, Language** (~1 sprint)
- Rails routes and controller skeleton
- SDR API fetch/persist service (may already exist in argo-b3)
- `description_editor_controller.js` with add/remove logic and JSON serialization
- Form partials: titles (value + type), notes (value + type dropdown), language (code + label)
- Server-side validation and error display

**Phase 2 — Contributors and Subjects** (~1 sprint)
- Contributor form: name (simple value or structured name+life-dates), type dropdown, role field, primary toggle
- Subject form: flat `{value, type, source}` plus per-item raw JSON escape hatch for compound subjects
- This is where the polymorphism hits hardest — raw JSON fallback makes it shippable

**Phase 3 — Events, Form/Extent, Physical Access, Related Resources** (~1 sprint)
- Event/date form: date value + type, publisher name, place, edition note
- Extent free-text field (surfaced from `form` array)
- Physical location + repository contact (from `description.access`)
- Related resource: label, type, title, URL

## What's Explicitly Deferred

- `adminMetadata` — show read-only, don't edit
- `form` except `extent` — resource type and genre are controlled vocabularies that should come from the cataloging system
- `geographic` bounding box — geo items can continue to use the CSV workflow for now
- Identifier reconciliation with catalog systems (FOLIO/Symphony links)

## Open Questions

1. **Is there an existing SDR API client in argo-b3?** The bulk action views (`import_descriptive_metadata`, `export_descriptive_metadata`) likely already have service objects for reading/writing cocina JSON — the editor should reuse those rather than building a new API client.

2. **Validation granularity**: Does `cocina-models` return errors with JSON path pointers (e.g., `description.contributor[0].name`) or just top-level messages? Path-level errors would enable highlighting individual form fields; otherwise errors are shown as a list at the top.

3. **Who can edit?** Is this gated by the same role/permission system that controls the existing bulk actions, or does it need its own permission level?
