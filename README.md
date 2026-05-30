# Generic business

A starter project for a small business. Six lanes covering the typical functions every business needs to keep on top of: accounts payable, accounts receivable, R&D, operations, website, marketing.

## What's in this template

| Directory | What lives here | Agent role |
|---|---|---|
| `accounts-payable/` | Supplier invoices, payment runs, expense receipts | AP clerk |
| `accounts-receivable/` | Customer invoices, payment chasing, debtor management | AR clerk |
| `rd/` | Product / service development, experiments, prototypes, research notes | R&D lead |
| `operations/` | Day-to-day delivery, SOPs, supplier relationships, fulfilment | Operations manager |
| `website/` | Public site content, copy, landing pages, SEO | Web editor |
| `marketing/` | Campaigns, social, email, content calendar, analytics | Marketing lead |

## Tier-based provisioning

- **Tier 1:** all 6 agents auto-start at provision time.
- **Basic:** you pick 2 at create time (recommended for most: `accounts-receivable` + one other depending on your business stage — `marketing` if you're growing, `operations` if you're scaling delivery, `accounts-payable` if your cash-out is the painful side).

## Suggested first steps

1. **Tell `operations/` what your business actually does.** Until that agent has a one-paragraph description of what you sell, to whom, and how delivery happens, none of the others can be very specific.
2. **Hand `accounts-payable/` your supplier list.** Even just names + payment terms + how invoices arrive.
3. **Hand `accounts-receivable/` your customer list + terms.** Then you can ask "who owes me money?" and get a real answer.
4. **Spawn `marketing/` next** if you want sustained inbound; spawn `rd/` if you want a focused experiment log.
5. `website/` is best spawned once you've got marketing momentum to feed it.

## Privacy

This repo is private to your `2hives-ai` org account but is still version-controlled — anything you commit stays in history.

- **Do** store SOPs, supplier names, customer names (where they've consented), campaign drafts, product notes.
- **Don't** store actual credit card numbers, bank login credentials, employee tax numbers, full passport details. Reference your password manager.
- For sensitive customer data, prefer to keep it in your CRM / accounting system; let the agent reference it ("Acme's payment terms are in Xero, Net30") rather than copy it into the repo.

## Customising

- Delete lanes you don't need (a service business might not need much of a `website/` or `marketing/` lane initially).
- Add lanes for your specifics: `hr/`, `sales-pipeline/`, `customer-support/`, `inventory/`, `legal/`, `partnerships/`.
- Rewrite each agent's `README.md` to fit your business — that file is what the agent reads on startup.
