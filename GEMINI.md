# Daylytix

The `daylytix` MCP server reads the user's own Daylytix account: SEO and GEO audits, project memory, Prompt Tracker runs and saved keywords. With a Google account connected in Daylytix it also reads Search Console and Google Analytics. With the user's own DataForSEO login it researches competitors and keywords.

The first tool call opens a Daylytix sign-in in the browser. To start audits or save notes, the user must allow actions on that page.

How to work with it:

- Start with `list_audits` to find the site's newest audit, then `get_audit_summary` and `get_audit_findings`.
- Read `get_project_memory` for the site before you give advice: it holds the business, goals and key pages the owner saved.
- `start_audit` without `confirm` only shows what the audit would do. Start it only after the user says yes, then follow it with `get_audit_status`.
- Tools that use DataForSEO spend the user's own DataForSEO credit. Say so before you call them more than a few times.
- Quote numbers as Daylytix returns them, with the date of the audit or the date range of the data.

More: https://daylytix.com/kb/integrations-mcp
