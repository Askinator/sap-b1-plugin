---
name: sap-b1-activities
description: "Logs and reads Activities in SAP Business One via the Service Layer MCP — phone calls, meetings, notes, and follow-up tasks recorded against a business partner, its contact person, and the document they concern. Use whenever the user wants to log a call or meeting, note what a customer or vendor said or agreed, record a promise to pay, a complaint, or a decision, set a follow-up or reminder, close a follow-up, or see the activity history for a partner or document — and offer it when other SAP B1 work turns up such an outcome. Also triggers on Danish requests: opret aktivitet, log aktivitet, aktivitet, telefonopkald, ringede til, møde, notat, opgave, opfølgning, genkontakt, betalingsløfte, aftale med kunden, aktivitetshistorik. Resolves the partner, contact, linked document, and activity type/subject live for the connected company database."
---

# SAP B1 — activities

Record customer and vendor interactions as `Activities`: what happened, what was agreed, and what
happens next. An activity is worth logging when it holds something the documents don't — a
promise, a decision, a reason, a follow-up. Resolve the partner, contact, document, and
type/subject **live** for the connected DB.

<!-- core-rules: identical in every SAP B1 skill; scripts/check.sh enforces it -->
## Core rules

- **Load the tools before judging what's there.** If the `sap_b1_*` tools are listed by name only,
  load them all with one `ToolSearch` (`query: "sap_b1"`, not a `select:` list of the ones you
  expect to need) — never tell the user a capability is missing before that. Once loaded, a missing tool is real gating: fall back (`sap_b1_sl_query` when
  `sap_b1_sql_query` is absent; read what you can't write) and tell the user what to enable.
- **Resolve every tenant code live.** Each company DB has its own chart of accounts, VAT groups,
  items, partners, and users. Look codes up against the connected DB — G/L accounts in
  `ChartOfAccounts` (field `Name`; SQL table `OACT`), tax groups via
  `sap_b1_discover action="search" query="Tax"` — never from memory or another company. If a code
  won't resolve, stop and ask; if a name matches several records, show them and ask which one.
- **Resolve once, in one round trip.** Reuse codes and entity descriptions already resolved this
  session. Run `describe` only when unsure of a field or after a call failed. Issue independent
  lookups as parallel calls, or as one `sap_b1_sql_query` when SQL is enabled.
- **Confirm before anything financial posts.** For invoices, credit memos, payments, journal
  entries, and sales/purchasing documents, show a confirmation receipt and post only after the
  user says yes. The receipt shows the amounts that will post — each line's quantity, unit price,
  and total (from the base document, the user, or the partner's price list: `ITM1.Price` where
  `PriceList` is the partner's `OCRD.ListNum`) and the document total; for a journal entry or
  payment, each account or invoice with its amount — not "set by SAP". Other writes follow this
  skill's own steps. Use `sap_b1_create_draft` only when the user wants a draft left in SAP;
  then either they approve it in SAP, or you post the real document and remove the draft with
  `sap_b1_sl_write method="DELETE" path="Drafts(<DraftEntry>)"` — never leave a draft beside the
  posted document. A draft skips mandatory-field checks, so give it every field the real document
  needs.
- **Settle attachment intent up front.** If a file (PDF, receipt, email, image) is in the
  conversation and you will create or find a record, ask with `AskUserQuestion` whether to attach
  it — in the same turn as the receipt, not after the record exists. If the user already said,
  don't ask again. With no file in the conversation, don't raise attachments at all.
- **Render chat output as widgets** — in scheduled and test runs too. Call
  `mcp__visualize__read_me` once, then `mcp__visualize__show_widget`: a confirmation receipt or a
  single balance/status as a data-record card, a set of options as a card grid. Multi-row lists
  stay markdown tables. Only if `show_widget` is absent, fall back to prose without mentioning it.
- **Every amount carries its currency code.** Balances are in the company's local currency —
  resolve its code live (`OADM.MainCurncy` via `sap_b1_sql_query`); without SQL, say the amount
  is in local currency rather than guess a code. Read the partner's `Currency` before the receipt
  (`##` means any currency: use the local one unless the user names another). When it is foreign,
  the receipt shows the lines in that currency, SAP's rate for the document date (`ORTT` via
  `sap_b1_sql_query`; without SQL, say SAP applies its rate on posting), and the local total with
  its code, marked as an estimate at that rate. After posting, report the totals SAP returned.
<!-- /core-rules -->

## When to offer one

Besides explicit requests ("log that I called…"), offer an activity when the conversation shows an
outcome tied to a partner: a promise to pay or deliver, an agreed price or date, a complaint or
escalation, or a follow-up someone has to do. Offer it once, as a proposal at the end of the turn
that revealed it — don't interrupt the task in hand, and don't offer again if the user declines.
Don't log what SAP already records (document creation, status changes, postings) or an interaction
with no outcome. Where the organization's own instructions say what may or may not be logged, they
take precedence.

## Steps

1. **Resolve the partner and contact.** `BusinessPartners` for `CardCode` (filter on `CardName`);
   the contact person is an entry in the partner's `ContactEmployees` — its `InternalCode` is the
   activity's `ContactPersonCode` (SQL `OCPR.CntctCode`). Several matching names → ask.
2. **Resolve the linked document**, if the interaction concerns one. `DocType` is the object type
   as a string and `DocEntry` the document's key as a string — resolve `DocEntry` from the number
   the user gives (`DocNum`). Object types: `13` AR invoice, `14` AR credit memo, `15` delivery,
   `17` sales order, `23` sales quotation, `18` AP invoice, `19` AP credit memo, `20` goods receipt
   PO, `22` purchase order, `24` incoming payment, `46` outgoing payment.
3. **Resolve type and subject live.** `ActivityTypes` (`Code`, `Name`) and `ActivitySubjects`
   (`Code`, `Description`, `ActivityType`, `IsActive`; SQL `OCLT`, `OCLS`). Many companies have
   few or none set up — `-1` is the system general type in every company; use it when nothing fits
   and leave `Subject` unset rather than invent a code.
4. **Split into records.** What happened → one closed activity (`cn_Conversation` for a call,
   `cn_Meeting`, or `cn_Note`) with `ActivityDate`, `StartDate`, and `EndDueDate` all set to the
   day it happened — SAP's calendar places an activity by `StartDate`, so don't leave it to
   SAP's default when logging after the fact. What must happen next → a separate open
   `cn_Task` with all three dates set to its due date. One activity per interaction or
   decision. `HandledBy` is the responsible user's `InternalKey` from `Users` — resolve it if the
   user names someone, otherwise leave it to SAP's default (the connected user).
5. **Write the text.** `Details` is a one-line outcome — the column holds 100 characters, so keep
   it short. `Notes` holds the fuller account. Write in the language the user writes in.
6. **Show, then post or ask.** Show the activities as a card: kind, date, partner, contact, linked
   document, `Details`, `Notes`, open/closed. When the user asked to log it and nothing is
   ambiguous, post straight away and show what was created; when you offered it yourself, post
   only after the user says yes.

## Payload shape (create)

```
sap_b1_sl_write
  method: "POST"
  path: "Activities"
  responseMode: "full"
  body: {
    "Activity": "cn_Conversation",
    "ActivityType": <resolved, or -1>,
    "CardCode": "<resolved CardCode>",
    "ContactPersonCode": <resolved, optional>,
    "ActivityDate": "<YYYY-MM-DD>",
    "StartDate": "<same date>",
    "EndDueDate": "<same date>",
    "Details": "<one-line outcome, ≤100 characters>",
    "Notes": "<fuller account>",
    "DocType": "<object type, optional>",
    "DocEntry": "<DocEntry, optional>",
    "Closed": "tYES"
  }
```

A follow-up task uses `"Activity": "cn_Task"`, all three dates set to the due date, and
`"Closed": "tNO"`. Other kinds: `cn_Meeting`, `cn_Note`, `cn_Other` (`cn_Campaign` rows
come from campaigns — don't create them by hand). SQL `OCLG` maps `ActivityDate` → `CntctDate`,
`StartDate` → `Recontact`, `EndDueDate` → `endDate`, `Activity` → `Action` (`C`, `M`, `T`, `N`,
`O`, `P`). Report the `ActivityCode` from the response: `responseMode: "full"` is what returns
it — the default compact reply gives `DocEntry: null` and no key for an activity.

## Read and close

- **History for a partner:** `sap_b1_sl_query entity="Activities"`
  `filter="CardCode eq '<CardCode>'" orderby="ActivityDate desc"`.
- **History for a document:** `filter="DocType eq '<type>' and DocEntry eq '<DocEntry>'"`.
- **Open follow-ups:** `filter="Activity eq 'cn_Task' and Closed eq 'tNO'"`, plus `HandledBy` or
  `CardCode` to narrow it.
- **Close a follow-up** once done: `sap_b1_sl_write method="PATCH" path="Activities(<code>)"`
  `body={ "Closed": "tYES" }` — and log the outcome as its own closed activity if there is one.

## Notes

- Work done on a service call is linked from the call's side (`ServiceCallActivities`); use
  `sap-b1-service-calls` for that.
- If write tools are not exposed, you can still read activities with `sap_b1_sl_query`; explain
  that logging needs a write-capable capability set.
- For a worklist of open follow-ups, or a page to log and close them from, use
  `sap-b1-live-artifacts`.
