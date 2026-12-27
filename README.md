# DocJacket for Claude

Version 0.10.4 · MIT license

DocJacket is transaction coordination software for real estate. This plugin lets Claude work with your DocJacket deals, tasks, key dates, contacts and document checklists.

You need a DocJacket account on any plan. The Free plan includes 50 calls a month. How to connect, for each Claude app, is on the help site: [Connect Claude](https://help.docjacket.com/docs/ai-access/claude).

## What it helps with

- Seeing what needs attention today, ranked, with the reason for each item
- Bringing a contract in and building the deal from it
- Matching inbox messages and attachments to the right deal
- Finding missing documents before closing
- Drafting follow-up emails and weekly updates
- Building Playbooks, and keeping agents, fees, templates and forms up to date
- Filing a finished deal in the brokerage's compliance system

It has 14 skills, ten commands and one reporting agent. Claude picks a skill from what you ask. The [command reference](https://help.docjacket.com/docs/ai-access/slash-commands) and the [tool catalog](https://help.docjacket.com/docs/ai-access/tool-catalog) list everything.

## Things to ask

- "What needs my attention today?"
- "Find the deal at 1234 Main St."
- "What contingencies are open on the Johnson deal?"
- "What documents are still missing on this transaction?"

## What this plugin can change

The DocJacket MCP server can create and update deals, contacts, tasks, and documents; upload documents; and send emails or messages on your behalf. Emails and messages are shown in full and go out only after you confirm, or they wait in a DocJacket review queue if your organization reviews assistant-written email. Other record changes (tasks, dates, contacts, documents, and similar) run when those tools are called, within the access level you granted on the DocJacket consent screen: Read, Draft or Actions. Many changes can be undone for 7 days.

The Status Reporter agent only reports; it does not create, update, or send.

Some groups of tools are listed only when you tick them on the consent screen. Reconnect DocJacket to add one.

## Where data goes

The plugin talks only to the DocJacket server at `https://mcp.docjacket.com/mcp`. You sign in to DocJacket in your browser. A contract PDF that is not in DocJacket yet goes in through DocJacket itself: you drop it on an upload link, or it is emailed to your new-deal address.

DocJacket records each call in its [Activity Log](https://app.docjacket.com/settings/ai-access/activity). You can disconnect Claude there at any time, under **Settings › AI Access**.

## More

- [Optional connectors](CONNECTORS.md) that work well with DocJacket
- [Disclaimer](DISCLAIMER.md): this plugin does not provide legal advice
- [AI Access overview](https://help.docjacket.com/docs/ai-access)
- Support: support@docjacket.com, or [report an issue](https://github.com/docjacket-inc/claude-plugin/issues)
