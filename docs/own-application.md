# Transactofix — own application plan

Goal: grow Transactofix from a comparison page into Ilyas's own
application, in phases that are each legal and useful on their own.

## Phase 1 — Comparison + matcher (live, being developed now)

- Top 10 money-transfer apps ranked by amount received after fees
  (Wise comparison feed + Scopex/Aspora published rates checked 3x/day).
- Mid-market reference rate, difference versus best, swap currencies,
  shareable comparison links, on-device rate alert.
- Free bank-to-ledger transaction matcher (CSV, in-browser, private).
- Referral links where a provider offers them (Scopex today), clearly
  labelled as referral links.

This phase needs no licence: Transactofix informs and links out; the
provider sends the money.

## Phase 2 — Accounts, email alerts, waitlist

Needs a small backend. Options, in order of simplicity:

1. Cloudflare Pages Functions + D1/KV (same account as hosting, no new
   vendor): store email, currency pair, target rate; a scheduled job
   checks rates and emails when the target is reached.
2. ERPNext (Phase 3) as the system of record, with Pages Functions only
   as a thin, authenticated proxy. The ERPNext API key lives as a hidden
   Cloudflare secret — never in this repo or in browser code.

Collect only what is needed (email + alert settings), with a privacy
notice and one-click unsubscribe. Do not collect bank details, ID
documents or recipient details in this phase.

## Phase 3 — ERPNext backend

ERPNext is Ilyas's hands-on platform, so it is the natural back office:

- Leads / waitlist and rate-alert subscribers (CRM).
- Referral tracking: which provider, which corridor, click and signup
  outcome, commission owed versus received (accounting).
- Matcher Pro: saved reconciliations for SME clients, bank/ledger import
  templates per bank and per accounting package, many-to-one matching
  (one bank line = several ledger lines), Excel (.xlsx) import.
- Content and rate history reporting: best-provider-by-corridor over
  time from `rates/history.csv`.

Hosting: a small VPS or Frappe Cloud. Decide before building; the choice
sets backup, update and cost responsibilities.

## Phase 4 — Sending money (only with a regulated partner)

Actually accepting customer money in Ireland/EU and paying out in India
is a regulated activity. Do not launch this on ERPNext alone. It needs:

- A licensed payment/e-money partner in the EEA (or Ilyas's own licence),
  with safeguarding of customer funds.
- KYC/AML, sanctions screening, transaction monitoring and reporting.
- An India payout partner with the required RBI approvals.
- Clear customer terms, fees, refund and complaint routes.

Until a partner is signed, the site must keep saying Transactofix
compares providers and does not send money itself.

## Security rules for every phase

- Invite collaborators to GitHub, Cloudflare and GoDaddy; never share
  passwords. Two-factor sign-in on all three.
- No secrets in this repo, in documents, or in chat. Backend keys go in
  Cloudflare secrets / the server's secret store.
- Push to `main` = live. Develop on a branch, review, then merge.
