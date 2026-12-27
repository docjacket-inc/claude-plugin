---
description: Brief me on what needs attention across all my active deals.
---

# Morning Briefing

Walk through every active transaction and surface what needs the user's attention today.

1. Call `get_next_required_actions` once, with `limit: 75` and `rollup: true`. It returns the org-wide ranked list of open tasks and key dates (overdue, then due within 72 hours, 2 weeks, 4 weeks), each row with its deal address, `transactionId`, `keyDateType` and `daysUntilDue`, and a `summary` that says whether `actions` holds fewer rows than exist (`truncated`). With `rollup: true` it also returns `deals`: one row per deal that has a next action or a missing required document, with its tier counts (`overdue`, `due72h`, `due2w`, `due4w`) and `missingRequiredDocuments`. That one call is the briefing's source for tasks, dates and documents.
   - If `summary.truncated` is true, the feed stopped before the end of the list (`summary.totalCount` rows qualify, `actions` holds `summary.returned`). Call `get_next_required_actions` once more with `limit: 100`, the tool's maximum, and `rollup: true`. It cannot be filtered to closing dates; its only other inputs are `transactionId` and `rollup`.
   - If it is still truncated, the feed may have stopped before this week's closings. Call `list_active_transactions` once with `include_key_dates: true` and `limit: 200`; each deal carries `closingDate` and `keyDates` with a `daysUntil`. Treat every deal with a closing date within 14 days as a closing for step 2, and say in the briefing that the task and date list covers only the most urgent `summary.returned` of `summary.totalCount` items (add "at least" when `summary.countsAreLowerBound` is true). This is the only case where `list_active_transactions` is part of the briefing.
   - `deals` is not cut by `limit`: it covers every qualifying row, up to 100 deals (`dealsTruncated` is true when more qualified; say so).
2. Missing documents come from `deals` in the same result. Report a deal's `missingRequiredDocuments` when it is above zero, and lead with deals whose closing date is within 14 days (a `ClosingDate` row in the feed with `daysUntilDue` of 14 or less, or a closing found through the truncated-feed step above). A deal with `documentsTracked: false` has no Documents Needed list: say its documents are not tracked, never that none are missing. Do not call `get_missing_documents` or fetch each deal's tasks or checklist separately: the result already carries both. Call `get_missing_documents` for one deal only when the person asks which documents that deal is missing.
3. Otherwise call `list_active_transactions` only if the person asks for the list of their deals; the briefing does not need it.
4. If the Gmail / Outlook / Calendar connectors are present:
   - Check the inbox for unread threads from any party on the active deals (use the `email-triage` skill recipe)
   - Check today + tomorrow's calendar for closings / inspections / walkthroughs

Present as a concise briefing:

```
🌅  Tuesday, May 19

📍 Today
  • 412 Oak St — closing 3pm at ABC Title — walkthrough complete, CD on file
  • 88 Maple — inspection 10am (Mike Park's notes: HVAC concern from last visit)

⏰ This week
  • Smith (412 Oak) — closing Friday
  • Johnson (88 Maple) — financing contingency expires Thursday EOD
  • Chen (17 Elm) — appraisal deadline Saturday

⚠️ Overdue (2)
  • Patel — property survey overdue 6 days — chase the title co?
  • Wong — HOA estoppel overdue 3 days — chase the management co?

📧 Needs response (3 unread from parties)
  • Mike Park (Smith, buyer agent) — "Inspection report"
  • ABC Title (Smith) — "Final HUD"
  • Casey Lender (Johnson) — "Loan #12345 conditions"

📁 Missing required documents (3 deals)
  • Smith — 1 missing
  • Johnson — 2 missing
  • Wong — 1 missing
```

Give a time only when it is in the data: a row's `appointmentTime` with its `timeZone` (the organization's zone), or a calendar event. When a row has `timeNote`, say that no time is set, or give the time as it was typed. Never work a time out.

Lead with the most urgent items. Don't list deals with nothing demanding attention.

Offer to name the missing documents for any deal (one `get_missing_documents` call for that deal), and to act:

> _"Want me to send chases for Patel's survey + Wong's estoppel? Both go via `send_document_request` — I'll show you each email in full first, and send it only when you say yes."_

Per `execution-workflow`, wait for explicit confirmation before calling any `send_*` / `create_*` / `update_*` tool.
