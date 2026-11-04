# 0066: An app item with an open window takes its tickets from its open windows

- Status: accepted
- Amendment: none
- Amends: —
- Answers: —
- Relates to: 0051, 0062
- Date: 2026-10-28

## Context

A window with no folder is a place of `app:<bundle id>` (decision 0051), and so is a span of a closed window with no
`project_path`. An IDE's app item therefore gathers windows that share nothing but the app: a project the
`ide_project` rules could not place, dialogs such as "Push Commits to …" or "Rename Branch …", and spans of a window
recorded before its project was resolved. The item's tickets came from all of their titles, and its Go target from its
open windows, so the navigator showed one window's ticket next to a workspace that held another.

## Decision

- An app item with at least one open window takes its tickets from the name, branches and titles of its **open**
  places only.
- An app item without an open window keeps the tickets of its closed places: they are all it has.
- Folder items are unchanged; their closed places share the folder.

## Consequences

- The ticket shown for an app item belongs to a window the Go target can open.
- `q` still matches the titles of all places, so a search for a ticket still finds the item.
