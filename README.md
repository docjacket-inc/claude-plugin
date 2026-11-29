# DocJacket — Transaction Coordination plugin for Claude

Claude plugin · version 0.10.1 · MIT license

Connect DocJacket transactions, tasks, deadlines, contacts, and document checklists to Claude. Triage your pipeline, draft and send follow-up emails from your connected Gmail/Outlook, classify inbound attachments against the right deal — all from inside Claude.

**Works with:** Claude.ai (sidebar) · Cowork · Claude Code · Claude Desktop

## What you get

- **Full read + send tool suite** via the DocJacket MCP server at `https://mcp.docjacket.com/mcp`. Call `mcp_catalog` after install for the live inventory + per-tool gotchas and example calls.
- **Where data goes:** the plugin talks only to `https://mcp.docjacket.com/mcp`, except that the `contract-intake` skill can upload a PDF directly to DocJacket's Cloudflare R2 storage through a presigned `*.r2.cloudflarestorage.com` URL issued by DocJacket.
- **`mcp_health_check`** — first call when integrating; verifies auth, scopes, and DB reachability before you start a workflow.
- **14 skills** ship with this plugin: `closing-prep`, `compliance-filing`, `contact-management`, `contract-intake`, `daily-triage`, `deal-updates`, `document-filing`, `email-intake`, `email-triage`, `execution-workflow`, `follow-up-drafting`, `playbook-builder`, `tc-context`, `workspace-setup`. Each is an Agent Skill under `skills/<name>/SKILL.md`; the agent picks them automatically based on what you ask.
- **10 slash commands** (Cowork + Claude Code): `/docjacket:daily-triage`, `/docjacket:morning-briefing`, `/docjacket:whats-next`, `/docjacket:email-triage`, `/docjacket:doc-check`, `/docjacket:weekly-report`, `/docjacket:share-portal`, `/docjacket:intake-contract`, `/docjacket:send-template`, `/docjacket:check-submissions`. See [Slash Commands reference](https://help.docjacket.com/docs/ai-access/slash-commands) for what each one does.
- **Status Reporter** sub-agent (Cowork) — weekly status briefing across every active deal. This agent only reports; it does not create, update, or send. Other skills and tools in this plugin can write and send.

Three scope tiers — Read (search, summarize), Draft (compose without sending), Actions (send emails, create tasks, update dates). You authorize once at OAuth consent; the chat is the per-call approval gate. Two optional toolsets, **Disclosure packages** and **Offers**, are listed only when you tick them on the DocJacket consent screen; reconnect DocJacket to add one.

## What this plugin can change

The DocJacket MCP server can create and update deals, contacts, tasks, and documents; upload documents; and send emails or messages on your behalf. Emails and messages are shown in full and go out only after you confirm, or they wait in a DocJacket review queue if your organization reviews assistant-written email. Other record changes (tasks, dates, contacts, documents, and similar) run when those tools are called, within the access level you granted on the DocJacket consent screen.

## Tool catalog

Selected highlights below. For the **live and complete** list with per-tool gotchas, pairing hints, and example calls, run `mcp_catalog` after install — the server returns its own enumeration so this README never drifts. `get_procedure` returns the step-by-step procedures behind the skills.

| Tool | Purpose |
|---|---|
| `mcp_health_check` | Verify auth, scopes, and DB reachability. Run this first when integrating. |
| `mcp_catalog` | Enriched list of every tool you can call — gotchas, pairings, examples. |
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

## Install

**Sign in with your browser. No manual config.** Paste the server URL, click Allow on the consent screen, you're done. OAuth 2.1 + Dynamic Client Registration end-to-end.

### Prerequisites

A DocJacket account on any plan. MCP access (AI Access) is included with every DocJacket plan. On Free it is limited to 50 MCP calls per month, with limited data extractions.

### Claude.ai (web sidebar)

1. **Settings** → **Connectors** → **+ Add custom connector**
2. Paste: `https://mcp.docjacket.com/mcp`
3. Click **Continue**, then **Allow** on the DocJacket consent screen

The tool list loads. Run `mcp_health_check` once to confirm scopes; then `mcp_catalog` for the full inventory.

### Claude Desktop

Same flow as Claude.ai:

1. **Settings** → **Connectors** → **+ Add custom connector**
2. Paste: `https://mcp.docjacket.com/mcp`
3. Complete the OAuth consent screen

### Claude Code / Cowork (plugin)

```bash
/plugin marketplace add docjacket-inc/claude-plugin
/plugin install docjacket@docjacket
```

On first tool call, your browser opens to the DocJacket sign-in and consent screen. Claude keeps you signed in after that; there is nothing to copy into a config file.

### Claude Desktop (manual config, advanced)

If you prefer editing `~/Library/Application Support/Claude/claude_desktop_config.json` directly:

```jsonc
{
  "mcpServers": {
    "docjacket": {
      "type": "http",
      "url": "https://mcp.docjacket.com/mcp"
    }
  }
}
```

Restart Claude Desktop. The entry is only the server type and URL, with nothing else to add. The first tool call opens the DocJacket sign-in in your browser.

## Try it

Once installed, try:

- *"What needs my attention today?"* → fires the Daily Triage skill
- *"Find the deal at 1234 Main St"* → calls `find_transaction_by_property`
- *"What contingencies are open on the Johnson deal?"* → `list_open_contingencies`
- *"What documents are still missing on this transaction?"* → `get_missing_documents`
- `@status-reporter brief me on this week` (Cowork) → weekly briefing across active deals

## How attribution + revocation work

The plugin sends no custom headers. The DocJacket audit log labels each call from the OAuth client name the Claude app registers with: Claude, Claude.ai and Claude Code show as `claude`, Claude Desktop as `claude-desktop`, and Cowork as `cowork`. No plugin version is recorded. Audit them in [Activity Log](https://app.docjacket.com/settings/ai-access/activity) — filter by source, drill into per-OAuth-client activity. To disconnect an assistant, open **Settings › AI Access** in DocJacket and disconnect it there; other AI assistants (Codex, ChatGPT, etc.) stay connected.

## Optional connectors

The plugin composes with Claude's Gmail, Google Calendar, Google Drive, and Slack connectors — see [`CONNECTORS.md`](CONNECTORS.md).

## Compliance + disclaimer

This plugin does NOT provide legal advice. See [`DISCLAIMER.md`](DISCLAIMER.md) for the full scope, per-state coverage notes, and liability framing.

## Version

`0.10.1` (2026-11-29) — Describes write and send tools accurately for the Claude directory policy. The README, disclaimer, daily-triage skill, and Status Reporter agent now state that the DocJacket MCP server can create and update deals, contacts, tasks, and documents, upload documents, and send emails or messages on your behalf, with confirmation where those tools require it.

`0.10.0` (2026-11-28) — New `email-intake` skill: start a deal by emailing the contract PDF to your organization's new-deal intake address from your own mailbox, then follow it until DocJacket shows the deal. `contract-intake` follows the current intake status steps. `closing-prep` looks at closing readiness only. `daily-triage` handles a cut-off next-actions list so this week's closings are not skipped. `tc-context` gains a tool-choice reference, and `workspace-setup` a configuration-packages reference. `execution-workflow`, `deal-updates` and `playbook-builder` now match what the tools do today, including undo for deleted tasks and the optional Playbook-builder toolset. The `intake-contract` and `morning-briefing` commands are corrected to match the tools, and the morning briefing makes one call for the whole day. 14 skills ship.

`0.9.3` (2026-11-15) — Clears the two directory policy holds left on 0.9.2. The listing icon now sits in the plugin's manifest folder as a plain PNG with its metadata chunks removed, the `icon` field is gone from `plugin.json`, and the separate logo and screenshot files are removed along with every README mention of them. The `dj-cli` skill is no longer part of the Claude package (the Codex package still carries it): it needs a separate command-line install and local setup, and the DocJacket connector covers the same reads with browser sign-in, so 13 skills ship. The manifest descriptions, install notes and disclaimer describe browser sign-in and disconnecting an assistant in Settings › AI Access in plain words. The Status Reporter agent's frontmatter keeps only `name` and `description`; its display name, version, scopes and tool list move into the comment under it.

`0.9.2` (2026-11-15) — Clears the remaining directory holds for organizations that are not Anthropic-Verified. The MCP server entry in `.claude-plugin/plugin.json` is now just `type` and `url`: the `X-DocJacket-Source-App` and `X-DocJacket-Plugin-Version` headers are gone, sign-in stays OAuth, and the audit log labels calls from the OAuth client name the Claude app registers with (Claude, Claude.ai and Claude Code as `claude`, Claude Desktop as `claude-desktop`, Cowork as `cowork`), with no plugin version. The README no longer embeds images, and the Status Reporter agent's `connector` field moves from its frontmatter into a comment under it.

`0.9.1` (2026-11-15) — Meets Anthropic's directory file and field rules for organizations that are not Anthropic-Verified. The MCP server entry moves from `.mcp.json` into `.claude-plugin/plugin.json` (`mcpServers`, same URL and headers); `LICENSE` is now `LICENSE.txt`; the vector logo is removed; skill and agent frontmatter is plain `key: value` lines (skill metadata moves to a comment under the frontmatter); the stray `categories` field is gone; README badges no longer load remote images; `dj-cli` no longer shows a download-and-run install command, and `contract-intake` describes the sandbox upload without a shell upload command and points to the upload link first. Skills also follow the current tool names: `get_open_tasks` (read its `summary` for the task counts) and `search_contacts` with `contactId` for one contact in full, instead of two names `tools/list` now hides.

`0.9.0` (2026-11-15) — Catches up with the current DocJacket MCP server: four new skills (`deal-updates`, `playbook-builder`, `workspace-setup`, `compliance-filing`) cover changing live deals, building Playbooks, organization setup and compliance filing; `contract-intake` adds the upload-link path (`create_upload_link`); skills use the current tool names (`review_deal_health`, `prepare_compliance_handoff`, `get_transaction_context`); stale "no upload tool" and connector text fixed.

`0.8.1` (2026-11-14) — Listing fixes: display name "DocJacket"; documentation, support, privacy and terms links for the directory listing; repository URL points at docjacket-inc; MCP access is included with every DocJacket plan (Free: 100 MCP calls per month).

`0.8.0` (2026-11-14) — Claude plugin layout (`.claude-plugin/plugin.json`, `skills/<name>/SKILL.md`, `.mcp.json`); all ten skills (adds `contract-intake` and `dj-cli`) as valid Agent Skills; browser sign-in only, nothing to paste. Every email is shown to you and goes out only after you say yes, or waits for a team member's approval in DocJacket if your organization reviews emails.

`0.6.1` (2026-05-20) — Adds three new slash commands: `/docjacket:whats-next` (ranked task + key-date feed), `/docjacket:send-template` (pick template → render → send via connected Gmail/Outlook), `/docjacket:check-submissions` (review new intake-form submissions). Tracks DocJacket MCP server PR #563.

`0.6.0` (2026-05-19) — Catches up to the v0.6 internal source: 8 skills (was 1), 6 commands (was 1), inbox-workflow tool set including Draft + Actions scopes. New diagnostic tools `mcp_health_check` and `mcp_catalog`. Every tool response now includes `structuredContent` + opt-in `breadcrumbs` per MCP spec 2025-06-18 §Tool Result. Tracks DocJacket MCP server PRs #549–#551.

`0.3.0` (2026-05-18) — OAuth 2.1 + Dynamic Client Registration. Paste-URL-and-go install — nothing to paste but the URL, no manual config. Tracks DocJacket MCP server PR #494 (HTTP 401 + WWW-Authenticate + `initialize` handshake).

`0.2.0` (2026-05-18) — Daily Triage collapsed to one call (`get_next_required_actions`); 10 read tools live. Tracks DocJacket MCP server v0.9 + Plugin Cycle 3.

`0.1.0` (2026-05-17) — Initial release: 5 read tools, Daily Triage skill.

## Read more on help.docjacket.com

- **[Connect Claude](https://help.docjacket.com/docs/ai-access/claude)** — install walkthrough for Claude.ai / Cowork / Claude Code / Claude Desktop
- **[Contract Intake](https://help.docjacket.com/docs/ai-access/contract-intake)** — drop a PDF in chat, get a fully-set-up transaction back
- **[Slash Commands](https://help.docjacket.com/docs/ai-access/slash-commands)** — full reference for the 10 `/docjacket:` commands
- **[Tool Catalog (`mcp_catalog`)](https://help.docjacket.com/docs/ai-access/tool-catalog)** — what `mcp_catalog` returns + how to read it
- **[AI Access overview](https://help.docjacket.com/docs/ai-access)** — the umbrella feature, OAuth model, scope tiers, audit

## Support

- Issues: <https://github.com/docjacket-inc/claude-plugin/issues>
- Email: support@docjacket.com
