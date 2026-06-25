# cocina-editor: Implementation Summary

This document records what was built, key decisions made during implementation, and
where the final result diverged from the original `design.md`.

## What Was Implemented

All three phases from the design plan were completed:

- **Titles** — simple value + type, and structured titles (main title, subtitle, part
  number, part name) each with an editable type select per part
- **Notes** — value + type dropdown
- **Language** — code + label
- **Contributors** — simple name or structured name + life dates, type, primary toggle,
  role field
- **Subjects** — flat `{value, type, source}` and flat LCSH compound headings
  (`structuredValue` with editable part types)
- **Events** — date, event type, publisher, place
- **Form** — fully implemented (not just extent as originally scoped); value + type +
  source
- **Access** — physical location and access contact
- **Related resources** — title, relationship type, URL

The route is `GET/PATCH /objects/:object_druid/description` (nested under the existing
`:objects` resource using its `param: :druid` convention, not `/items` as sketched in
the design).

## Key Decisions

### Two-tier curated/JSON pattern — confirmed and extended

The design's core approach (curated form for common shapes, raw JSON textarea escape
hatch for everything else) proved sound and was applied consistently across all six field
types that have polymorphic shapes. The boundary condition — "flat `structuredValue` →
curated, nested `structuredValue` → JSON" — held up against all 11 sample objects.

The JSON escape hatch was further improved with:
- **Server-side pretty-printing** via `JSON.pretty_generate` so complex JSON is readable
  at a glance
- **Info callouts** explaining specifically why a given item fell back to JSON (e.g.
  "This event contains a structured or parallel date range and must be edited as JSON"),
  computed from the same conditions that triggered the fallback
- **Auto-formatting** on blur via a `json_formatter` Stimulus controller that re-indents
  valid JSON and flags invalid JSON with Bootstrap's `is-invalid` style
- **"Show JSON" toggle** on curated items so editors can inspect the underlying data
  without switching to raw editing

### `_original` hidden field for round-trip safety

For fields where the form only exposes a subset of properties (events, contributors,
structured titles), the full original JSON is stored in a `_original` hidden field and
used as the base when rebuilding the object on save. This preserves fields not yet
surfaced by the editor (MARC country codes, date encoding attributes, role URIs, etc.)
without the editor needing to know about them.

### `build_*` methods in the controller

Rather than relying on Stimulus to serialize the form to JSON (as the design sketched),
the controller rebuilds each section from standard Rails form params via a set of
`build_title`, `build_contributor`, `build_subject`, `build_event`, `build_form`, and
`build_related_resource` methods. These merge submitted fields back into the existing
description, preserving any fields not exposed by the editor.

### Event type resolution

In real SDR data, the event `type` is often stored on `date[0].type` rather than on the
event itself. The display resolved this with:

```ruby
event_type = event[:type].presence || event.dig(:date, 0, :type)
```

This matches the logic in the `cocina_display` gem's `event.rb`.

### Multiple location entries

Publication events frequently carry two location entries — a human-readable place name
and a MARC country code:

```json
"location": [{"value": "New York"}, {"code": "nyu"}]
```

The original implementation replaced all locations with a single entry. The fix
identifies the value-bearing entry by index and updates only that one, leaving the code
entry untouched.

### Publisher contributor in events

Publisher names in events follow the pattern:
```json
{"contributor": [{"name": [{"value": "Munn & Co."}], "type": "organization",
                  "role": [{"value": "publisher", ...}]}]}
```
This is common enough that it was promoted to a curated `publisher` field in the event
form rather than left to the JSON escape hatch.

### structuredValue for titles and subjects

The design anticipated raw JSON for structured values. In practice, all `structuredValue`
arrays in the sample data are flat (depth 1), so a curated form was built for both:

- **Titles**: each `structuredValue` part rendered as a value input + type select
  (main title, subtitle, part number, part name, nonsorting characters), with a
  separate title-level type select (alternative, uniform, translated, etc.)
- **Subjects**: flat LCSH compound headings rendered as a list of value + type select
  rows, preserving the full original via `_struct_original`

Deeply nested `structuredValue` (depth > 1) still falls through to the JSON textarea.

## Divergences from the Design

| Design | Actual |
|---|---|
| Field-level error injection via Turbo Streams | Flash warnings at page level; Turbo Stream error injection deferred |
| ETag / lock field for concurrent edit protection | Not implemented; deferred |
| Stimulus serializes form to JSON on submit | Standard Rails form params; controller rebuilds description |
| `form` scoped to extent only | Full form field implemented (all types) |
| Route `/items/:druid/description` | `/objects/:object_druid/description` (matches existing resource) |
| Inline error paths from `Cocina::Models::ValidationError` | `CocinaSupport.validate` returns a `Dry::Monads::Failure` string; shown as flash |

## Entry Points

- **Controller**: `app/controllers/descriptions_controller.rb`
- **Edit view**: `app/views/descriptions/edit.html.erb`
- **Field partials**: `app/views/descriptions/_*_fields.html.erb`
- **JSON toggle partial**: `app/views/descriptions/_json_toggle.html.erb`
- **Stimulus controllers**: `description_editor_controller.js`, `json_formatter_controller.js`
- **Request spec**: `spec/requests/descriptions_spec.rb`
- **Route**: `config/routes.rb` — `resource :description` nested under `resources :objects`
- **Policy**: `app/policies/object_policy.rb` — `edit_description?`
