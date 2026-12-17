---
name: sap-b1-returns
description: "Handles physical goods returns and return requests in SAP Business One via the Service Layer MCP — customer return requests (ReturnRequest) and returns (Returns), vendor goods return requests (GoodsReturnRequest) and goods returns (PurchaseReturns), copied from the delivery, goods receipt PO, invoice, or request, and the credit memo that settles returned invoiced goods. Use when a customer sends items back, goods go back to a supplier, the user wants a return authorization (RMA), or only part of a delivery or goods receipt PO is being returned. Covers invoiced goods, standalone returns, and processing an existing request or return. A request that only cancels, reverses, or credits an invoice belongs to sap-b1-credit-memos, even when returned goods are the reason. Also triggers on Danish requests: returnering, retursag, varer retur, returvarer, returvare, returanmodning, returner til leverandør, returnér varer. Resolves the business partner, items, warehouse, and return reasons live for the connected company database."
---

# SAP B1 — customer and vendor returns

Determine what has already happened to **each quantity** before choosing a document. Agreeing
to a return, moving stock and crediting an invoice are separate decisions.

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

## Choose the next document

| Intent | Customer (AR) | Vendor (AP) |
| --- | --- | --- |
| Authorize only, no stock or credit yet | `ReturnRequest` (234000031, `oReturnRequest`) | `GoodsReturnRequest` (234000032, `oGoodsReturnRequest`) |
| Move uninvoiced goods | `Returns` (16, `oReturns`) | `PurchaseReturns` (21, `oPurchaseReturns`) |
| Credit invoiced goods | `CreditNotes` (14, `oCreditNotes`) | `PurchaseCreditNotes` (19, `oPurchaseCreditNotes`) |

- **Authorization only** — create an item request from a delivery (`DeliveryNotes`, 15) or goods
  receipt PO (`PurchaseDeliveryNotes`, 20), or from one AR invoice (`Invoices`, 13) or AP invoice
  (`PurchaseInvoices`, 18). Set `DocDueDate` to the agreed return date; if the user gave none,
  ask rather than default it. Stop after the request; the base stays open for invoicing.
- **Uninvoiced** — copy the delivery or goods receipt PO to a return. For stock items this
  receives goods from the customer or issues them to the vendor. No automatic credit memo.
- **Invoiced** — copy the invoice to a credit memo. For stock items the memo can also move
  stock. Never add a separate return for that same movement. If stock was already returned
  in SAP or the correction is price-only, verify a credit is still due and use
  `WithoutInventoryMovement: "tYES"` on eligible item credit lines. If unsupported, stop.
- **Existing return, not yet credited** — an open `Returns` or `PurchaseReturns` document has
  already moved the stock. If those goods were never invoiced, no credit is due. If they were,
  prefer copying the invoice with `WithoutInventoryMovement: "tYES"` as above, so the credit
  closes the invoice. Copying the open return itself to the credit memo (`BaseType` 16 or 21)
  moves no stock either, but the credit is not linked to the invoice, so tell the user it must
  be reconciled against it. Offer both and let the user choose when it isn't clear.
- **Existing request** — trace its source and check its open lines and quantity-posting setting.
  Copy from the request itself to the eligible target above. A without-quantity line can only
  go to a credit memo without stock movement. Keep separate requests in separate credits.
  If the requested movement conflicts with the request, stop and explain.
- **Standalone** — when there genuinely is no base, establish whether stock or credit is
  still due. Resolve `BusinessPartners.CardCode`, `Items.ItemCode`, warehouse, quantity, unit
  and price live or from the user's terms. Verify all codes live. Use item lines without
  base fields. Never switch to standalone to work around an inaccessible or closed base.

## Steps

1. **Find the source.** Use `sap_b1_sl_query` on the relevant entity filtered by the quoted
   `DocNum`. Read `DocEntry`, `CardCode`, currency, status, cancellation flag and
   `DocumentLines` (select the collection, don't expand it — it returns every line field, so
   query one document at a time). Confirm the partner and ask which row if the same item
   occurs more than once and the intended row is unclear.
2. **Trace the quantities.** An open base row with `RemainingOpenQuantity` equal to its
   `Quantity` has nothing copied from it yet; anything less needs tracing. Match downstream
   lines by `BaseType`, `BaseEntry` and `BaseLine`, following intermediate requests too.
   OData can't filter on line fields, so when SQL is enabled trace with one read-only
   `sap_b1_sql_query` over the line tables — AR: `INV1` invoice, `RRR1` return request,
   `RDN1` return, `RIN1` credit memo; AP: `PCH1`, `PRR1`, `RPD1`, `RPC1` — joined to their
   headers for `CANCELED`. Without SQL, page through the partner's downstream documents.
   Check `LineStatus`, prior movements and credits. A closed delivery may have been
   invoiced. Split mixed lines by invoiced and uninvoiced quantities, never infer the split
   from header status. If the split or requested subset is unclear, ask. If a required
   field is masked, a read is denied or the chain is incomplete, identify the missing
   evidence and stop before writing. Never guess or bypass connector restrictions.
3. **Build only the selected lines.** Use the immediate base's object type, `DocEntry` and
   zero-based `LineNum`. Use a positive `Quantity` in the base line's own unit of measure
   (`UoMCode`, e.g. boxes), not the stock unit (`InventoryQuantity`), within the remaining
   eligible amount. Exclude canceled documents and closed base rows. Preserve
   pricing, discounts and tax from the base. The warehouse is inherited from the base line;
   set `WarehouseCode` only when the user names another. For a vendor return, check the
   item is on hand in that warehouse (`OITW` via SQL, or the item's warehouse info). Add any
   required batch, serial or bin allocations. Set `ReturnReason` / `ReturnAction` only when
   the user gives a reason or action and it matches one defined in this DB (reasons: SQL
   table `ORER`); otherwise leave them out. Let SAP derive `VatGroup` unless a specific
   treatment or missing default requires a live lookup. `DocDate` is the return's posting date.
4. **Confirm each document separately.** Include source and row, return date, warehouse,
   quantities, prices, net, VAT and gross totals with currency, stock direction, credit effect,
   and what stays open on the base row after a partial return in the receipt.
   After approval use `sap_b1_sl_write` with `POST` to the chosen entity. For a requested
   draft use the table's `DocObjectCode` with `sap_b1_create_draft`. Report the resulting
   document number and totals. If writes are missing or denied, stay read-only and explain
   which permission is needed. Check for an uncertain post before any retry.

## Example — partial customer return against an uninvoiced delivery

```
sap_b1_sl_write
  method: "POST"
  path: "Returns"
  body: {
    "CardCode": "<delivery CardCode>",
    "DocDate": "<posting date, YYYY-MM-DD>",
    "DocumentLines": [
      { "BaseType": 15, "BaseEntry": <delivery DocEntry>, "BaseLine": 0, "Quantity": 1 }
    ]
  }
```

For the same return through an approved customer request, use `BaseType: 234000031` and
the **request's** entry and line number.

<!-- attach-files: identical in every SAP B1 skill that attaches files; scripts/check.sh enforces it -->
## Attaching a file

When the user said to attach, do it right after the record exists:

1. `sap_b1_prepare_upload` with `targetEntity` (the entity set, e.g. `PurchaseInvoices`) and
   `targetKey` (the record's key — a number for `DocEntry`-style keys, a string for `CardCode`)
   → `{ token, uploadUrl }`. The target is bound into the token.
2. Upload the file as an HTTP `POST` to `uploadUrl` with `multipart/form-data`: header
   `x-upload-token: <token>` and **only** the form field `file` (the file, with its MIME type).
   Any other field (`entity`, `key`, `fileName`, …) is rejected with 400. The token is single-use
   and spent by any attempt, so every retry starts again at step 1.
3. A 200 returns `attachmentEntry`; the file joins the record's existing attachment entry, if it
   has one. If `renamedFrom` is present, the name was taken in SAP's attachment folder and the
   file was stored as `uploadedFile.fileName` — tell the user the stored name.

Errors answer `{ error, detail }`: 400 bad input, 401 token missing/used/expired, 409 name clash
(rename the file, new token), 422 SAP rejected it, 503 SAP unreachable. Show `detail` to the user;
never report a failed upload as attached. If a response has `attachmentEntry` with
`"attached": false`, don't re-upload — link it:
`sap_b1_sl_write method="PATCH" path="<EntitySet>(<key>)" body={ "AttachmentEntry": <n> }`.

`sap_b1_attach_file` (same `targetEntity`/`targetKey`) takes a file without the upload step:
`mode="base64"` with `base64Content` + `fileNameWithExtension`, or `mode="server_path"` with
`sourcePath` (a folder the SAP server reads), `fileName` (no extension), `fileExtension` (no dot).
Its `multipart` mode reads a path on the MCP host, which can't see chat uploads. If the file already
sits in such a folder — e.g. an earlier attempt stored it in SAP's attachment folder — attach it
with `server_path` instead of uploading again (from that folder, the records share one physical
file). Report the record and the attachment together ("invoice posted, `bilag.pdf` attached").
<!-- /attach-files -->
