---
name: release-notes
description: Write or update customer-facing release notes and feature highlights for DeskDirector PSA or Tokity. Use when drafting, improving, organizing, or publishing release notes.
---

# Release notes

## Before writing

- Identify the platform (PSA or Tokity), product, version, and actual release date and time for each release. Ask for any that are unclear or missing; do not assume the release date is the date the notes are written.
- Ask for clarification if a change is unclear, potentially misleading, or lacks enough context to describe accurately. Do not invent capabilities, reasons, or benefits.
- Preserve existing Markdown code formatting for property and method names, such as `deletedAt`.

## Writing the notes

Write a Markdown bullet list with a bold change state at the start of each item, followed by a clear, customer-friendly description. Common states include `**ADDED**`, `**IMPROVED**`, `**FIXED**`, `**REMOVED**`, and `**DEPRECATED**`.

Group or order changes to make them easy to read. A common order is added, improved, fixed, then removed, but it is not mandatory. Include deprecated changes in the list; a deprecation quote may also appear before the list when appropriate.

For an ordinary request to improve supplied release notes, return only the improved notes in a Markdown code block after obtaining any needed clarification. Do not add a highlight unless specifically requested. Create or modify files as the user requests, following the applicable file structure below.

## Product locations

PSA is a single-tenant integration with ConnectWise or Autotask. Its release notes are under `docs/_release/`:

- `admin/`: administrator portal.
- `portal/`: client portal for ITSM customers.
- `tech/`: TECH portal for ITSM agents.

Tokity is a self-contained ticketing system. Its release notes are under `Toki_Iti/releases/`:

- `admin/`, `portal/`, and `tech/`: the corresponding admin, client, and TECH portals.
- `desktop/`: desktop client.
- `server/`: Tokity server.

## Formatting and files

- Only for release notes under `Toki_Iti`, place `{.release-note-list}` immediately before **each** release-note list. Markdig's generic attribute attaches a CSS class that renders the bold change states as badges. PSA does not support that rendering, so do not add the attribute there.
- Each product's `readme.md` or `README.md` contains recent release notes. Use `###` headings for releases and `######` headings for sub-releases. Releases are newest first: prepend a new release, and place a sub-release in its appropriate release section.
- When updating admin, client portal, or TECH portal release files on either platform, include the notes in both the README and the individual version file unless the user specifies otherwise. In the README, link the release heading to that file using the existing extensionless link style. The individual file does not need a link back.
- Use a `#` title in individual version files, even if an older file uses a different heading level. Preserve the existing style for sub-release headings.
- Version files generally group releases by major and minor version: for example, link `[4.7.1](v4.7)` to `v4.7.md`. PSA admin is the exception: its files use the patch version, such as `[4.7.1](v4.7.1)` for `v4.7.1.md`.
- Tokity desktop and server use only their README; do not create individual version files for them.

For example, a Tokity release-note list looks like:

```markdown
{.release-note-list}
- **ADDED** Customers can now filter tickets by status.
- **FIXED** Ticket filters now remain selected after refreshing the page.
```

## Highlights

When specifically requested for a significant UI feature release, put the highlight in the individual version file, not the README. Highlights can include images. Tokity desktop and server do not have highlights.

Identify the important change, explain why it was made with technical context where useful, and describe how it improves customers' everyday experience. Write as both a technical and marketing writer: be accurate, engaging, and enthusiastic without inventing details.
