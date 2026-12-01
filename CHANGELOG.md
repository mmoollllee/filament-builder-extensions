# Changelog

## 0.3.2 — 2026-12-01

- Transfer: on Filament 5.12.1 and later, a relationship's record dragged into another list saves its own relationships with it again — a relationship repeater in its item updates the record's rows instead of creating them anew beside the old ones. Filament now saves an item's relationships through the items it read with the form's state, built before the list took the record; a list that takes a record saves through its items' new build instead, none of their components let save more than the items Filament read were. So a new item beside the record does not save what its form left out (a section disabled until it is saved), nor does the record's item save a field shown only with a record, which its new list had shown without — not saved, as Filament keeps out any field the submission left out. Filament 5.12.0 and earlier save as before.
- Transfer: a record leaves only a list that may delete it and that saves in this submission, as the drop already demanded. Crafted state no longer moves a record out of a list that is not deletable, disabled or hidden, changed along the way: that list keeps it, and its key in another list is a copy there, created as a new row, as Filament saves it.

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
