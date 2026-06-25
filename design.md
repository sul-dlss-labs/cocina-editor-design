# cocina-editor: Description Metadata Editor — Design

## Scope

The MVP edits only `description` — the top-level property of the Cocina JSON containing
title, contributors, dates/events, subjects, notes, language, form/genre, and related
resources. All other top-level cocina properties (access, structural, identification,
administrative) are out of scope.

## Field Inventory

Across the 10 sample types, the `description` properties break down as:

| Field | Present in | MVP? | Notes |
|---|---|---|---|
| `title` | all | **yes** | required; 1–2 titles; simple or alternative |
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

Nearly every field is an array of objects that can take different shapes. For example, a
contributor name can be either a simple value:

```json
{"value": "Hopkins, Albert A."}
```

or a structured value:

```json
{"structuredValue": [
  {"value": "Hopkins, Albert A. (Albert Allis)", "type": "name"},
  {"value": "1869-1939", "type": "life dates"}
]}
```

And a subject can be a flat `{value, type}` or a compound LCSH heading as `structuredValue`.

**The MVP handles this with a two-tier approach:**

1. **Curated form fields** for the common/simple variants (flat `value`, structured names
   with a "name" + "life dates" pair)
2. **Per-item raw JSON textarea** as an escape hatch for any array item that doesn't fit
   the common pattern — displayed alongside a read-only summary label so curators can see
   what they're editing

This avoids building a UI for every possible cocina variant in v1 while ensuring no data
is lost or blocked.

## UI Layout

The editor sections mirror the `cocina_display` gem's concern groupings, which in turn
reflect the purl.stanford.edu public view. The gem's `DisplayData` pattern gives us the
natural section names and sub-groupings to use as labels in the editor.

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

Sections absent from a given item type are hidden. Sections whose content doesn't match
any curated form pattern fall back to the raw JSON textarea per item.

## Technology

**Stimulus.js + server-rendered ERB.** No new dependencies — argo-b3 already uses Rails
8.1 with `stimulus-rails` and `turbo-rails`, and has existing Stimulus controllers
(including `cocina_model_show_controller.js`) as precedent.

- Rails renders the initial form HTML from the parsed `description` JSON
- A `description_editor_controller.js` Stimulus controller manages add/remove of array
  items by cloning `<template>` elements, and serializes the form to JSON on submit
- Server validates using `Cocina::Models.build()` — errors include dot-notation field
  paths (e.g. `title.1.structuredValue.2`) enabling inline field-level error display via
  Turbo Streams

## Data Flow

```
GET  /items/:druid/description/edit
  ← Sdr::Repository fetches DROWithMetadata via Dor::Services::Client.object(druid).find
  ← extract description + lock (ETag) from response
  → render ERB form with description fields populated
  → lock stored in hidden field for submission

POST /items/:druid/description
  ← Stimulus serializes form → description JSON
  ← lock value included in request
  → CocinaSupport.validate(cocina_object) — same pre-check as ImportDescriptiveMetadataJob
  → Dor::Services::Client.objects.indexable(druid:, cocina:) — verify Solr indexability
  → open version if needed (same pattern as bulk import job)
  → Sdr::Repository.update(cocina_object:, user_name:, description: "Descriptive metadata edited via web form")
  → close version if needed
  → on success: redirect to item show page
  → on 422 (UnprocessableContentError): Turbo Stream injects errors into form at field level
  → on 412 (PreconditionFailedResponse): show "item was modified elsewhere, please reload"
```

The version open/close pattern is already established in `ImportDescriptiveMetadataJob`
and should be reused directly.

## Reusing Existing Infrastructure

Three pieces of existing code should be used directly rather than rebuilt:

**`Sdr::Repository`** (`app/services/sdr/repository.rb`) — already wraps
`Dor::Services::Client` for fetch and update. The editor controller calls this service
the same way the bulk import job does.

**`ImportDescriptiveMetadataJob` validation pattern** — the job's sequence of
`CocinaSupport.validate` → `indexable` pre-check → version open → update → version close
is the correct workflow for any description change. The editor's controller action should
follow this same sequence.

**`cocina_display` gem** — its concern groupings (Titles, Contributors, Notes, Forms,
Subjects, Events, Languages, Access, RelatedResources) define the natural section
structure for the editor. The gem's `DisplayData` label logic also informs what labels to
show for note types, contributor roles, and related resource types.

## Authorization

argo-b3 uses ActionPolicy. Currently `ObjectPolicy#edit?` returns `false`. The editor
requires:

1. A new `edit_description?` policy method on `ObjectPolicy`
2. Initially gated to the `sdr:administrator-role` group (consistent with other admin
   actions), with the expectation of expanding to curator roles in a follow-on

```ruby
# ObjectPolicy
def edit_description?
  admin?  # expand to curator roles later
end
```

## Validation and Error Display

`Cocina::Models::ValidationError` returns errors with dot-notation paths matching the
format used by the descriptive spreadsheets (e.g. `title.1.value`,
`contributor.2.name.1.structuredValue.1`). The editor maps these paths back to form field
`data-path` attributes so Turbo Streams can inject error messages directly adjacent to
the offending field rather than at the top of the page.

## Implementation Plan

**Phase 1 — Titles, Notes, Language** (~1 sprint)
- Rails route + controller (`GET/POST /items/:druid/description`)
- `edit_description?` policy method
- `description_editor_controller.js` with add/remove template cloning and JSON serialization
- Form partials: titles (value + type dropdown), notes (value + type dropdown), language
- Server validation, version open/close, Turbo Stream error injection

**Phase 2 — Contributors and Subjects** (~1 sprint)
- Contributor form: name (simple value or structured name + life dates sub-fields), type
  dropdown, role field, primary toggle
- Subject form: flat `{value, type, source}` plus per-item raw JSON escape hatch for
  compound subjects — the polymorphism is deepest here
- Wire up field-path error display for both sections

**Phase 3 — Events, Form/Extent, Physical Access, Related Resources** (~1 sprint)
- Event/date form: date value + type, publisher name, place, edition note
- Extent free-text field (surfaced from the `form` array)
- Physical location + repository contact (from `description.access`)
- Related resource: display label, type, title, URL

## What's Explicitly Deferred

- `adminMetadata` — display read-only, never editable via this UI
- `form` except `extent` — resource type and genre are controlled vocabularies owned by
  the cataloging system
- `geographic` bounding box — geo items continue to use the CSV workflow
- Expanding edit permissions beyond `sdr:administrator-role` — separate policy change

## Proposal: Keeping Controlled Vocabularies in Sync with cocina-models

> **Status: proposed, not yet implemented.** This section describes a problem with
> the current MVP and a plan to address it. None of the phases below exist in the
> codebase yet; the dropdowns remain hardcoded as described. It is recorded here
> to guide future work.

The editor renders dropdowns of controlled-vocabulary values — subject types,
contributor types, event types, title types, and so on. In the MVP these option
lists are **hardcoded** in the view partials (`app/views/descriptions/*`) and in
the inline `<template>` blocks in `edit.html.erb` that the Stimulus controller
clones when adding new items.

cocina-models owns the canonical vocabulary and validates against it strictly:
`Cocina::Models.build` runs `DescriptionTypesVisitorValidator`, which raises
`ValidationError: Unrecognized types in description` for any type not present in
its `description_types.yml`. Because the editor's lists are a hand-maintained
copy, they drift from the canonical vocabulary as cocina-models evolves. The
drift appears two ways:

- **Invalid options** — a value the editor offers that no longer validates. The
  editor offered a subject type of `temporal`, but the canonical value is `time`;
  selecting it failed validation on save (since corrected).
- **Missing options** — valid values the editor never offers (e.g. title type
  `transliterated`, contributor types `event`/`family`, and roughly a dozen
  additional event types), needlessly limiting curators.

**What cocina-models exposes today.** There is no public API for the description
vocabulary; each validator reads a YAML file directly via a private
`YAML.load_file(...)` memoized into a class variable. Those YAML files ship with
the gem, so they are readable on disk at the gem root at runtime (via
`Gem.loaded_specs['cocina-models'].gem_dir`). The file the editor most cares
about is `description_types.yml`, keyed by `title`, `title.structuredValue`,
`contributor`, `subject`, `subject.structuredValue`, `event`, `note`, and `form`.
Source codes live in sibling files (`name_source_codes.yml`,
`name_title_source_codes.yml`, `location_source_codes.yml`,
`resource_type_values.yml`, etc.).

**Strongest single safeguard (proposed first step, independent of sourcing).** Add
a round-trip validation spec: enumerate every value the editor offers and assert
that `Cocina::Models::Description` validates with each one in its field. This
would directly prevent the `temporal` class of bug — an offered value that fails
`DescriptionTypesVisitorValidator` — regardless of how the dropdowns are
produced, and would fail loudly in CI whenever cocina-models changes the
vocabulary.

**Phase 1 — Drift canary.** The round-trip spec above, plus a simpler
"offered ⊆ canonical" assertion that reads `description_types.yml` from the gem
directory and checks each editor list is a subset. This would protect against
drift while the dropdowns remain hardcoded.

**Phase 2 — Single source in the app.** Introduce a `DescriptionTypes` reader
service that loads `description_types.yml` from the gem directory (memoized, as
the validators do), exposing `DescriptionTypes.for('subject') => [{ value:, label: }]`
keyed to match the yaml. Every dropdown would render from it — replacing the
hardcoded `<option>` lists in `_subject_fields`, `_contributor_fields`,
`_event_fields`, and `_title_fields`, and the inline `<template>` blocks in
`edit.html.erb` so cloned items can't drift either. The existing
`'selected' if stored == value` logic becomes a loop over the options.

**Phase 3 — Upstream a public API.** Submit a cocina-models PR exposing a public
reader (e.g. `Cocina::Models::DescriptionTypes.values_for('subject')`),
refactoring the duplicated vocabulary loading the validators already do. The
app's `DescriptionTypes` service would then consume that instead of the gem's
internal file path, removing the private coupling.

**Design decisions to resolve before implementing.**

- *Curation vs. full list.* Some vocabularies are large (`event` ~24,
  `subject.structuredValue` ~40+). The service would need a per-field allow/deny
  config so a curated subset can be shown while still validating against the full
  canonical set. Default to the full list; curate where it matters.
- *Labels.* The yaml provides a `value` and a long `description`, not a UI label.
  Today's labels are just the capitalized value (`time` → "Temporal" is the lone
  exception). The service would humanize the value by default, with a small
  override map for familiar cataloger wording.
- *Caching.* Memoize at boot (class variable, as the validators do); a deploy
  with a new gem picks up changes. No runtime invalidation needed.

**Risks.** The Phase 2 file-path coupling would be private to cocina-models —
isolate it in one service with a spec asserting the file exists and a known key
resolves, so a restructure fails fast; Phase 3 removes the coupling entirely.
Source codes (name, title, location, resource type) follow the same pattern, so
the same service could later expose them, enabling a proper source picker instead
of the free-text `lcsh`/`lcgft` inputs.
