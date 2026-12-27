# Optional connectors that pair well with DocJacket

The DocJacket plugin works **standalone**: sign in to DocJacket in your browser and the tools work. If you already use any of the Claude connectors below, the skills can work with them too. None are required, and the plugin never adds one for you.

| Connector | What it unlocks for DocJacket | How |
|---|---|---|
| **Gmail** | Match incoming agent / lender / title-company emails to DocJacket transactions | Skills like `daily-triage` can pivot from "your inbox" → "what does each email mean for which deal?" |
| **Google Calendar** | See closings + inspections + signings alongside Calendar events | Cross-reference `get_upcoming_key_dates` with Calendar entries |
| **Google Drive** | Point at the Drive folder where a missing document lives when chasing it | `get_missing_documents`, then `send_document_request` can mention the Drive folder path (the email is previewed and sent only on your yes) |
| **Slack** | Tell a TC team channel what is waiting for review or due soon | When you ask for it, a summary from `list_held_emails` and `get_next_required_actions` can be posted to the channel you name |

The DocJacket plugin **does NOT re-implement** any of these. We rely on Claude's connectors for Gmail / Calendar / Drive / Slack and DocJacket exposes only the DocJacket-specific tools. That's the divide-and-conquer pattern: each side owns what only it can do.
