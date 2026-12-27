# DocJacket — Transaction Coordination plugin for Claude

Claude plugin · version 0.10.3 · MIT license

Connect DocJacket transactions, tasks, deadlines, contacts, and document checklists to Claude. Triage your pipeline, draft and send follow-up emails from your connected Gmail/Outlook, classify inbound attachments against the right deal — all from inside Claude.

**Works with:** Claude.ai (sidebar) · Cowork · Claude Code · Claude Desktop

## What you get

- **Full read + send tool suite** via the DocJacket MCP server at `https://mcp.docjacket.com/mcp`. `mcp_catalog` lists the tools your connection can call.
- **Where data goes:** the plugin talks only to `https://mcp.docjacket.com/mcp`. A contract PDF that is not in DocJacket yet goes in through DocJacket itself: you drop it on an upload link in your browser, or it is emailed to your new-deal address, by you or from your own mailbox after you say yes.
- **`mcp_health_check`** — first call when integrating; verifies auth, scopes, and DB reachability before you start a workflow.
- **14 skills** ship with this plugin: `closing-prep`, `compliance-filing`, `contact-management`, `contract-intake`, `daily-triage`, `deal-updates`, `document-filing`, `email-intake`, `email-triage`, `execution-workflow`, `follow-up-drafting`, `playbook-builder`, `tc-context`, `workspace-setup`. Claude picks them automatically based on what you ask.
- **10 slash commands** (Cowork + Claude Code): `/docjacket:daily-triage`, `/docjacket:morning-briefing`, `/docjacket:whats-next`, `/docjacket:email-triage`, `/docjacket:doc-check`, `/docjacket:weekly-report`, `/docjacket:share-portal`, `/docjacket:intake-contract`, `/docjacket:send-template`, `/docjacket:check-submissions`. See [Slash Commands reference](https://help.docjacket.com/docs/ai-access/slash-commands) for what each one does.
- **Status Reporter** agent (Cowork) — weekly status briefing across every active deal. This agent only reports; it does not create, update, or send. Other skills and tools in this plugin can write and send.

Three scope tiers — Read (search, summarize), Draft (compose without sending), Actions (send emails, create tasks, update dates). You authorize once at OAuth consent; the chat is the per-call approval gate. Optional toolsets, such as **Disclosure packages**, **Offers**, **Forms** and **Playbook builder**, are listed only when you tick them on the DocJacket consent screen; reconnect DocJacket to add one.

## What this plugin can change

The DocJacket MCP server can create and update deals, contacts, tasks, and documents; upload documents; and send emails or messages on your behalf. Emails and messages are shown in full and go out only after you confirm, or they wait in a DocJacket review queue if your organization reviews assistant-written email. Other record changes (tasks, dates, contacts, documents, and similar) run when those tools are called, within the access level you granted on the DocJacket consent screen.

## Tool catalog

Selected highlights below. `mcp_catalog` gives the full, current list for your connection. The step-by-step procedures are the skills in this package.

| Tool | Purpose |
|---|---|
| `mcp_health_check` | Verify auth, scopes, and DB reachability. Run this first when integrating. |
| `mcp_catalog` | List of every tool your connection can call, with examples. |
| `search_transactions` | Search by address or party name; status is the organization's own status name |
| `get_transaction` | Full state of one deal including joined key dates + parties |
| `get_key_dates` | Key Dates for one transaction |
| `get_upcoming_key_dates` | Org-wide upcoming deadlines, default 14-day horizon |
| `get_next_required_actions` | **Bundled judgment** — overdue + upcoming, pre-ranked with rationales |
| `get_missing_documents` | Universal-baseline missing-doc detection for purchase deals |
| `find_transaction_by_property` | Fuzzy address-to-deal matching with confidence scores |
| `list_active_transactions` | Inbox-workflow shortcut — every active deal, optional party / key-date expansion |
| `search_contacts` | Contact lookup by name/email/phone/company, or one contact in full by `contactId` |
| `list_email_templates` / `get_email_template` / `render_email_template` | Templated email composition |
| `send_client_update` / `send_agent_followup` / `send_document_request` / `send_email_to_agent` | Preview an email; it goes out from your connected Gmail/Outlook only after your yes (`confirm_email_send`), or waits for a team member's approval |
| `create_tasks` / `update_key_date` / `complete_task` / `save_status_summary` | Direct execution against DocJacket |
| `create_upload_link` / `get_upload_link_status` | Get a contract into DocJacket from any client: you drop the PDF on a link |
| `review_deal_health` / `get_transaction_context` / `get_deal_section` | What is wrong with a deal, its full context, and its notes, email and change log |
| `update_deal` / `manage_key_date` / `set_key_date_outcome` / `set_task_outcome` / `manage_note` | Change the deal record, key dates, task outcomes and team notes (several with a 7-day undo) |
| `start_playbook_draft` … `commit_playbook_draft` | Build or change a Playbook through a reviewed draft |
| `get_setup_status` / `set_agent_defaults` / `save_email_template` / `create_form_template` (Forms toolset) | Organization setup: agents, fees, templates, forms |
| `get_compliance_system` / `prepare_compliance_handoff` / `review_signatures` / `send_compliance_documents` | File a deal in Dotloop, SkySlope or KW Command and check signatures |
| `get_plan` / `get_checkout_link` | Plan, limits and an upgrade link for an owner or admin |

## Connect

You need a DocJacket account on any plan. AI Access is included with every plan; Free is limited to 50 MCP calls per month, with limited data extractions.

Add the DocJacket plugin in Claude. The first time it is used, your browser opens the DocJacket sign-in and consent screen: choose the access you want and click **Allow**. Claude keeps you signed in after that, and there is nothing to copy or configure.

Steps for each Claude app are on the help site: [Connect Claude](https://help.docjacket.com/docs/ai-access/claude).

## Try it

Once DocJacket is connected, try:

- *"What needs my attention today?"* → fires the Daily Triage skill
- *"Find the deal at 1234 Main St"* → calls `find_transaction_by_property`
- *"What contingencies are open on the Johnson deal?"* → `list_open_contingencies`
- *"What documents are still missing on this transaction?"* → `get_missing_documents`
- *"Ask the Status Reporter to brief me on this week"* (Cowork) → weekly briefing across active deals

## How attribution + revocation work

The plugin sends no custom headers. The DocJacket audit log labels each call from the OAuth client name the Claude app registers with: Claude, Claude.ai and Claude Code show as `claude`, Claude Desktop as `claude-desktop`, and Cowork as `cowork`. No plugin version is recorded. Audit them in [Activity Log](https://app.docjacket.com/settings/ai-access/activity) — filter by source, drill into per-OAuth-client activity. To disconnect an assistant, open **Settings › AI Access** in DocJacket and disconnect it there; other AI assistants (Codex, ChatGPT, etc.) stay connected.

## Optional connectors

If you already use Claude's Gmail, Google Calendar, Google Drive or Slack connectors, the skills can work with them — see [`CONNECTORS.md`](CONNECTORS.md).

## Compliance + disclaimer

This plugin does NOT provide legal advice. See [`DISCLAIMER.md`](DISCLAIMER.md) for the full scope, per-state coverage notes, and liability framing.

## Version

`0.10.3` (2026-12-27) — Wording only: this README, the plugin description and three skill and command lines are shorter and plainer. Notes for older versions are no longer kept here. The skills, commands and tools work as they did in 0.10.2.

## Read more on help.docjacket.com

- **[Connect Claude](https://help.docjacket.com/docs/ai-access/claude)** — how to connect Claude.ai / Cowork / Claude Code / Claude Desktop
- **[Contract Intake](https://help.docjacket.com/docs/ai-access/contract-intake)** — drop a PDF in chat, get a fully-set-up transaction back
- **[Slash Commands](https://help.docjacket.com/docs/ai-access/slash-commands)** — full reference for the 10 `/docjacket:` commands
- **[Tool Catalog (`mcp_catalog`)](https://help.docjacket.com/docs/ai-access/tool-catalog)** — what `mcp_catalog` returns + how to read it
- **[AI Access overview](https://help.docjacket.com/docs/ai-access)** — the umbrella feature, OAuth model, scope tiers, audit

## Support

- Issues: [claude-plugin on GitHub](https://github.com/docjacket-inc/claude-plugin/issues)
- Email: support@docjacket.com
