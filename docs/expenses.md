# Classifying outflows (guide for LLM clients)

How to find out, together with the user, what the transfers out of their
accounts were. An outflow is a ledger event where assets left an account and
none came back. **Unclassified outflows count towards burn**, so one left
unsorted makes spending look higher than it is.

Reading needs no flag. Writing requires the server to run with
`ENABLE_MUTATIONS=true`.

## Ground rules

1. **Never guess.** An address and an amount do not say what the money was for.
   Show the outflow to the user, ask, and record the answer. Leave out what they
   are unsure of.
2. **Never write silently.** Every write is two calls: `dry_run=true` (the
   default) → show the plan → explicit confirmation → the same call with
   `dry_run=false`.
3. **An outflow in the list is not proof of spending.** Two kinds of own money
   look the same as spending:
   - *Exchange deposits.* The backend does not know the deposit addresses of the
     user's exchange accounts.
   - *Transfers between the user's own accounts.* The backend leaves these out by
     comparing the counterparty with the user's addresses. A transfer recorded
     before the backend kept counterparties has none until
     `BackfillCounterparties` has run on that instance, and until then it is
     listed. That is a backend RPC of a release after v0.34.0.
     `counterparty_note` counts such rows on the page. `warnings` says when an
     account could not be read, which hides its addresses too.

   Both are `own_transfer`, never spending.
4. **A page is not the whole list.** There can be well over a thousand outflows,
   mostly from old wallets, and the backend returns no total. Report `page_note`.

## Workflow

### 1. Narrow the list

`eye_list_unclassified_outflows` returns the oldest outflows first. Ask the user
which period and which account matter, and pass `executed_from`, `executed_to`
and `account_id`. There is no filter by asset or counterparty. Page with
`page_token` while `next_page_token` is non-empty; the token stays valid while
rows are being classified.

Each row of `outflows_human` has:

| field | notes |
|---|---|
| `event_id` | what `eye_classify_outflows` takes |
| `executed_at` | when the money left, UTC |
| `account`, `account_id` | the account it left |
| `legs` | asset, amount in asset units, chain; `role` `fee` is a charge, not the payment |
| `counterparty` | the address it went to; absent when unknown |
| `tx_hash` | the transaction, for a synced wallet |
| `external_ref` | the source's own id, when it is not a transaction hash |

### 2. Ask the user

Show the rows as a short table. Rows that share a counterparty are usually one
question, but confirm that instead of assuming it. Offer the categories from
`eye_list_expense_categories`; if none fits and the user wants a new one, use
`eye_create_expense_category`. Its plan lists the names already at that level.

### 3. Classify

`eye_classify_outflows` takes up to 500 items per call:

| `kind` | meaning | `category_id` |
|---|---|---|
| `spend` | ordinary spending | required |
| `one_off` | spending that must not shape the monthly average | required |
| `own_transfer` | moved to another account of the user, an exchange deposit included | refused |
| `duplicate` | the same transfer is already recorded by another event | refused |

The plan names each item by event id only, so show it next to the date, account,
asset and amount from the list. `classify_note` says how many items change, which
failed, and which the backend turned into `own_transfer` because the address is
the user's own. A failed item does not stop the others.

Repeating a committed call changes nothing. Classifying an event again
overwrites its classification, and it cannot be made unclassified again.

### 4. Record an outflow no sync can see

`eye_import_outflow` writes one withdrawal to a **manual** account, classified in
the same write. Use it for withdrawals from an exchange or from a chain the
backend does not read. Do not use it for a transfer a synced wallet already has:
that would count the money twice. If a manual row and a synced one do describe the
same transfer, classify the manual one as `duplicate`.

- `amount` is a plain decimal string in asset units: no exponent, leading `+`,
  spaces or thousands separators, at most 50 integer and 36 fraction digits.
  `decimals` defaults to 8 and is at most 36. These are the limits of
  [importing.md](importing.md), rule 3.
- `symbol` finds an existing cryptocurrency; pass `asset_id` for anything else.
- `txid` is the dedup key. **Without it every commit writes a new event**: commit
  once, and after an unclear failure look with `eye_list_ledger` first.
- It changes no holding.

### 5. Verify

`eye_list_ledger` with the `account_id` returns the events with their
classification: `expense_kind`, `category_id` (set for `SPEND` and `ONE_OFF`) and
`counterparty` (the other side's address of a one-way wallet transfer). An event
without `expense_kind` was not classified by anyone, which is also how a transfer
to a known own address looks; `eye_list_unclassified_outflows` is what says which
outflows still need an answer.

## Failure modes

| symptom | meaning |
|---|---|
| `failed_precondition: ... cannot be read, so the own-address rule cannot be applied` | one of the user's accounts is unreadable; plans still work, commits wait until it is repaired |
| `failed_precondition: ... a manual outflow goes into a manual account` | the target account has a sync that writes its ledger |
| item error `event is not an outflow candidate` | the event has an incoming leg or is income |
| item error `a spend needs a category` | pass `category_id`, after asking the user |
| item error `expense category not found` | the id is wrong or is not the user's |
| item error `event classified twice in one request` | the same event is in the batch twice |
| `invalid amount ...: not a plain decimal of at most 50 integer and 36 fraction digits` | rewrite the amount; never round it without asking |
| `outflow_note` starts with `Skipped` | this account already has an outflow with this `txid` |
