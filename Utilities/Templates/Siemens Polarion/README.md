# DIN DKE SPEC 99200 – Polarion project template

Polarion project template for working with **digital standards** that follow the ReqIF interpretation of **DIN DKE SPEC 99200**. It contains the data model (work item types, custom fields, enumerations, link roles), the ReqIF import mapping, ready-made LiveDocs and pages, and the tooling to compare **editions of a standard** and trace changes between them.

| | |
|---|---|
| Template file | `DINDKE99200_20261130-1617_0ad08c71-d217-4b67-bf76-e8bbb4845ffe.zip` (version 1.1, build 20261130-1617) |
| Requires | Polarion 2410 or newer (including Polarion X); the scheduled script for edition tracing needs **Polarion 2506 or newer** |
| Developed and tested with | Polarion 2606 |
| Language | English (pages, scripts, messages) |
| Older versions | folder `Archive` |

## What the template gives you

**Data model**
- Work item types `document` (placeholder/title page of a LiveDoc), `provision` and `heading`, and the document type `digitalStandardsDocument`.
- Custom fields derived from the ReqIF attributes of the specification. The field ID is the ReqIF attribute name with `.` replaced by `_` (for example `bib.rz.replaces` becomes `bib_rz_replaces`). Enumerations are included, for instance for the language and the element name.
- Fields for edition tracing: `ids_tracing` (hash of a provision or heading text), `came_in_with_spec`, `deleted_with_spec`, and on the document item `bib_rz_replaces` / `bib_rx_replaced-by` (ID of the replaced / replacing edition).
- Link roles `duplicates` (new item to old item with the same hash), `replaces` (document item of the new edition to the document item of the old edition) and `parent`.

**ReqIF import**
- Import mapping `DINDKE_SPEC_99200_compliant` (ReqIF attributes to Polarion fields, including the value mappings for enumerations).
- The data model was compared with reference files of DIN EN ISO 1463 (two editions) and DIN VDE 0132 (two editions). `ReqIF.ChapterName` is mapped to the work item title; formatting of the chapter name is lost because Polarion titles are plain text.

**LiveDocs, pages and widgets**
- Template documents with rendering layouts under `Standards/…` (for example `Standards/DIN DKE SPEC 99200`).
- **Document actions** (see below) to take over a template document's work item layout and to trace a new edition against the old one.
- Work item form section **Tracing analysis** on `document`, `provision` and `heading`: chain of editions, the corresponding items of the other editions with arrows, current item framed. Green = *came in with* the new edition, red = *deleted with* the new edition. A hint is shown if the analysis is possible but has not run yet.
- Page `Reports/SideBySide-View`: two LiveDocs side by side with arrows for a chosen link role, and a link to Polarion's visual document comparison.
- Page `Documentation/Traceable Documents`: all documents that name a predecessor, split into *Analysis done* (a `replaces` link exists) and *Analysis pending*. The result of finished analyses links to the SideBySide-View for the two editions.
- Page `Documentation/Scheduled Scripts Log`: work items changed by the analysis script, with the admin guide for the global script.

## Installation

1. **Upload the template** (Polarion administration, project templates; this usually requires a global administrator) and **create a project from it**.
2. **Check that the save hook is active** (*Administration → Scripting → Save Hooks → `DocActionHook`*). It is delivered active. With the hook, taking over a template document's layout is visible right after *Save*. If you switch it off, use the workflow action *Update from template document* instead.
3. **Once per Polarion server, a global administrator sets up the scheduled script** `DINDKE99200_updateDocumentLinks` (requires Polarion 2506 or newer). It is needed only for the edition tracing, not for the import or the layouts. Scheduled scripts exist only globally in Polarion, so they cannot be part of a project template. The guide and the script are in [`Scheduled Scripts/`](Scheduled%20Scripts/README.md); the same guide is on the page `Documentation/Scheduled Scripts Log` of every project created from the template.
4. **Project name.** When you create a project with the wizard, the project name is set to the project ID.

It is good practice to keep the digital standards in **one dedicated Polarion project** and let your product projects link to its provisions (link role `relates_to` works across projects). Several standards projects are possible.

## Document actions

A user chooses an action in the document field **Request Document Process** (`requestDocumentProcess`) and saves the document. The fields **Document Process State** and **Document Process Result** show what happened.

| Action | What it does | Done by |
|---|---|---|
| `updateViewFromTemplateDocument` | Takes over the work item layouts of the document chosen in the field *Template document*. Visible directly after saving. | save hook (workflow action as fallback) |
| `traceStandardEdition` | Connects the new edition with its predecessor: `duplicates` links for identical hashes, `came_in_with_spec` / `deleted_with_spec`, and a `replaces` link between the two document items. | scheduled script |
| `traceStandardEditionAndSuspect` | As above, and additionally flags links from dependent work items to withdrawn items as **suspect**. | scheduled script |

State values: `queued` (accepted, waiting), `partial n/m` (running, resumes with the next run), `done`, `done with errors`, `error: …`.

## Typical use

1. Import the ReqIF files of the old and the new edition (the import mapping is selectable in the ReqIF import dialog).
2. On the document item of the new edition, `bib_rz_replaces` must contain the `ids_document` of the old edition. It is filled by the import if the ReqIF contains it, otherwise enter it manually.
3. At the new document, apply a template document if needed (`updateViewFromTemplateDocument`), then request `traceStandardEdition` (or `…AndSuspect`).
4. Check the result in the form section *Tracing analysis*, on the page *Traceable documents* and in the *SideBySide-View*.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.1 | 2026-11-30 (build 20261130-1617) | • Introduced standards edition tracing functions, based on the fields `ids.tracing` and `bib.rz.replaces`<br>• Usage of save hooks and scheduled scripts for the tracing analysis (rather than the document workflow)<br>• Minor additions to the data model and the ReqIF import mapping |
| 1.0 | 2025-05-23 (build 20250523-1356; ZIP of 2025-06-10) | Initial version (folder `Archive`). |

## Contributing and contact

This template belongs to the working group of DIN DKE SPEC 99200. Information: https://www.din-dke-spec-99200.de, contact: consortium@din-dke-spec-99200.de.
