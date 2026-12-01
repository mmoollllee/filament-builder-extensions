# Changelog

## 0.3.1 — 2026-12-01

- Title input: no `Cannot read properties of undefined (reading 'value')` any more when Filament 5.12 re-renders a title before its input is back — the width is measured once the input is there again.

## 0.3.0 — 2026-11-14

- Paste: a block the builder does not offer is no longer *Nothing to paste here*. A warning names it and says where it goes, as far as the form shows a builder that has it — a page's text pasted beside its sections: *“Text” cannot be pasted here — Paste it inside “Section”.*; a section pasted among a section's blocks: *Paste it outside “Section”.*; a block the builder holds as often as it allows: *No more of them are allowed here.* Only a builder that would take the block now is named as the place for it — not a hidden one, nor one holding as many as it may. The failure notice (`->failureNotificationTitle()`) is left to a paste that finds nothing to add. New translation keys: `paste.refused`, `paste.refused_unnamed`, `paste.inside`, `paste.outside`, `paste.no_more`, `paste.quoted`, `paste.or`.

## 0.2.0 — 2026-10-25

- Transfer: a relationship's record dragged into another list of its group keeps its row. Saving puts it under its new parent instead of deleting it in the list it left and creating it anew in the other, so it keeps its id and the columns its item has no field for, and its own relationships save with it — whichever of the two lists saves first, and also into a parent added before saving. Clones and pastes are still created as new rows. See [Relationship repeaters](README.md#relationship-repeaters) for how, and what stays as Filament saves it.
- `->transferGroup()` now sets `saveRelationshipsBeforeChildrenUsing()` on a Repeater. A callback of your own set after it replaces the package's.
- Workbench: positions between sections also as a document's rows, saved to the database ("Repeater: positions as rows").

## 0.1.0 — 2026-10-25

First release, replacing `mmoollllee/filament-builder-title`: editable titles in item headers (`->title()`), dragging items between lists (`->transferGroup()`), copy and paste (`CopyItemAction`, `PasteItemAction`), ⌘C / ⌘V on a selected item (`->clipboardShortcuts()`), and adding items from outside the field (`Items::add()`, `Items::beside()`).
