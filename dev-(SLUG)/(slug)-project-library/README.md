# {project-name} — Project Library

The project library of {project-name} (`{slug}`): every document, decision and PDLF record for all of the business's apps. It is the business's GBrain source `{slug}-project-library`. It holds no application code; the code is in the app folders beside it.

The repository is public. No secret, key or client data is ever committed to it.

## Folders

| Folder | What it holds |
|---|---|
| `pre-project\` | The three pre-project files David fills in for a new application with no context. |
| `docs-local\` | The business's own working documents: the glossary, the design folder of every run, strategy, releases and the schema migration log. |
| `features\` | The project's own features and its adaptations of shared features, one folder each, as `docstd-feature-organisation` in `project-library-global` sets out. |
| `docs-standard-local\` | The standard documents every Mybizz project keeps, modelled on `project-library-global\docs-standard-global\`. |
| `adr-local\` | Decisions about this business as a whole. A decision about one feature is in that feature's folder. |
| `planned-work\` | The project's planned work, one file per task, each stating why it waits and what releases it. A finished task's file is deleted. |
| `policy-local\` | Policies that belong to this business only. |
| `specifications-local\` | Specifications that belong to this business only and span several of its features. |
| `standard-operating-procedures-local\` | Procedures that belong to this business only. |
| `guides-local\` | The client-facing guides and the video scripts. |
| `legal-local\` | The default clauses the clause builder offers the client, and Mybizz's agreements with the client. |
| `assets-local\` | The source files of the brand: logos, images and fonts. |
| `prompts-local\` | Prompts that belong to this business only. |
| `templates-local\` | Templates that belong to this business only. |
| `docs\` | Folders owned by skills: `docs\agents\` for the Matt Pocock skills. |
| `pdlf-tickets\` | The build tickets, one markdown file each, each naming its feature number. |
| `pdlf-outputs\` | One folder per PDLF step (`a01` to `f46`): the Step Receipt, the test evidence and a copy of every output. |
| `reports-local\` | Reports from skills run outside a PDLF step. |
| `reference-platform-local\` | A reference platform's source and research material. Never committed and never indexed by GBrain. |
| `.out-of-scope\` | Ideas the triage skill set aside as out of scope. |
| `V2\` | What has been deferred to version 2. |
| `wip\` | The project's to-do list and work not yet in its permanent place. |

## Files at the root

| File | What it is |
|---|---|
| `AGENTS.md` | The rules every agent follows in this library. |
| `opencode.json` | OpenCode's permissions for this library. |
| `docs-local\DESIGN.md` | The application's design system, written at Step 20 by GStack `/design-consultation`: choices only, every value in `m3-custom-theme`. Not present until then. |

## How this library is worked on

Agents follow `AGENTS.md`. PDLF runs from `C:\pdlf` and writes here only what belongs to this business. Only David commits, with `commit-all`.
