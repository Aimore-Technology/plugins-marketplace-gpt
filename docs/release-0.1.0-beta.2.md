# Release 0.1.0-beta.2: 8Degrees Workbench plugin (2026-12-02)

`eightdegrees-workbench` 0.1.0-beta.2 follows the workbench deployment of 2026-12-02, which added four knowledge tools to the business MCP server (65 tools, up from 61). The MCP address, the permissions and the internal `eightdegrees-automation-admin` plugin (still 0.1.0-beta.1) are unchanged. See [release-0.1.0-beta.1.md](release-0.1.0-beta.1.md) for the first release.

## Changes

- `references/tools.md` lists the four new tools: `platform_list_knowledge_changes`, `platform_decide_knowledge_change`, `platform_get_knowledge_auto_import` and `platform_configure_knowledge_auto_import`. It also gives the new descriptions of `platform_get_knowledge_dropbox` and `platform_import_knowledge_from_dropbox`.
- The skill says that an import now suggests amending or retiring knowledge taken from a changed or removed file and that a person decides each suggestion. It also says the automatic import stays off until an operator asks for it.

## Verification

The marketplace check passed in this repository. The four new tools were deployed to the Demo on 2026-12-02. No real assistant had called them through this plugin when this record was written.
