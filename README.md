# Relievo for Tekla

**An AI agent that works inside Tekla Structures.** It audits and numbers the model, places members from your Excel
sheet, works on drawings, and moves models in and out (IFC, STAAD) — always previewing first, and every run can be
taken back whole.

Tekla Structures (tried live on 2025 SP10) &nbsp;|&nbsp; **beta** 0.5.0 &nbsp;|&nbsp;
[download](https://relievo-site.relievo.workers.dev/) &nbsp;|&nbsp; closed source

<!-- HERO GIF: place_members preview → refused rows explained → placed → remove_placed takes it all back, 15 s -->

---

## A real job, start to finish

Members from a spreadsheet into the model:

| Step | What the agent does | Tools it reaches for |
|---|---|---|
| 1 | reads the grid and the catalogue the model already uses | `list_grid_lines`, `check_catalog` |
| 2 | **previews** the placement and shows every row it refuses, with the nearest Tekla profile name | `place_members` (preview) |
| 3 | learns the mapping you confirm, for next time | `add_mapping` |
| 4 | places the members in one commit, one Ctrl+Z | `place_members` |
| 5 | numbers the model and checks the result | `number_model`, `numbering_status`, `model_audit` |
| 6 | if anything is wrong, takes the whole run back | `remove_placed` |

Also asked for in the field: a STAAD model or an IFC into Tekla, the orient mark switched on in a drawing and saved as a
macro, a member exported to Revit with a chosen base point.

## What's inside (230 tools)

| Area | Examples |
|---|---|
| Model | model info, list and select objects by filter, part properties, quantities, model audit, phases, materials, profiles |
| Placement | templates, mappings, member placement with preview, run history, take a run back |
| Parts | modify parts in groups (preview, checkpoint, every old value recorded, read back), copy parts, export the parts table |
| Numbering | numbering status, number / unnumber, numbering series and their restore |
| Drawings | list drawings, dimension grids, orient marks, print, drawing selection, macros |
| Exchange | IFC export and compare, NC export, reports |
| Grids and checks | grids, clash check, doctor, connections |
| Agent, safety and memory | checkpoints, change log, lessons, wishes, saved-tool library, C# with a compile check first |

<details>
<summary><b>Built to be trusted on a live model</b></summary>

- **Preview first.** Placement and part changes list what would happen before anything does.
- **Every run can be taken back.** One commit per run; `remove_placed` and `restore_modified` put back exactly what one run changed.
- **Every change is read back** from the model after the commit.
- **It knows who changed what.** `get_changes` separates what a Relievo run did from what happened in Tekla by hand.
- **Your safety switches win.** Paused, read-only, ask-before-delete: if a switch refuses a call, the agent stops and tells you.
</details>

<details>
<summary><b>Releases</b></summary>

| Version | Date | What changed |
|---|---|---|
| 0.5.0 beta | 2026-10-21 | parts table to Excel / CSV; group part changes with preview, checkpoint and read-back; restore what a run changed; steadier connection |
</details>

## Part of Relievo

Relievo also runs inside [Revit](https://github.com/arjun558064-cpu/relievo-revit),
[AutoCAD](https://github.com/arjun558064-cpu/relievo-autocad) and [Rhino](https://github.com/arjun558064-cpu/relievo-rhino),
on one shared platform, and can be followed from a phone with [Relievo Remote](https://github.com/arjun558064-cpu/relievo-remote-app).

---

© 2026 T.D. Arjun. All rights reserved. This repository holds documentation only; the source is private.
Built by [T.D. Arjun](https://github.com/arjun558064-cpu).
