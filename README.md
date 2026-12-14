# Transactofix

Transactofix (transactofix.com) helps people sending money — especially to
India — know their best exchange rate before they send, and gives small
businesses a free bank-to-ledger transaction matcher.

**Transactofix does not send money itself yet.** It compares providers and
links out to them. Taking customer money, holding it, or paying it out in
India needs a regulated payment partner or a licence, KYC/AML checks and
safeguarding. See `docs/own-application.md` for the phased plan.

## What is live

- `index.html` — rate comparison in a small collapsed 2×2 box at the
  top-right of an otherwise blank page; click it to expand. Pick an amount and currency pair
  (default EUR 1,000 to INR) and see the mid-market rate plus the top 10
  apps ranked by **amount received after fees**, with the difference versus
  the best result, a swap button, a shareable link
  (`?amount=1000&from=EUR&to=INR`), and a rate alert stored on the visitor's
  own device.
- `app.html` — free transaction matcher. Compare a bank statement CSV with
  a ledger CSV and see matched pairs, items only in the bank, items only in
  the ledger, possible duplicates, a match percentage and a searchable
  results table. Runs entirely in the browser; no data is uploaded.
- `styles.css` — styles for the matcher page (the homepage keeps its own
  inline styles).
- `rates/partners.json` — latest Scopex and Aspora rates read from their
  public websites; used by the homepage. Readings older than 36 hours are
  not shown.
- `rates/history.csv` — every rate reading, kept as a record.
- `scripts/check_rates.py` — the rate check. Reads Scopex and Aspora pages
  with a headless browser, sanity-checks each reading against the
  mid-market rate, then updates the two files above.
- `.github/workflows/rate-check.yml` — runs the rate check three times a
  day (07:38, 12:38, 18:38 UTC) and commits the result. GitHub may start
  scheduled runs late or skip them, so check the Actions tab if the rates
  look stale.

## Data sources and their limits

- Provider quotes come from Wise's public comparison service
  (`api.wise.com/v4/comparisons/`). Banks are filtered out; apps and
  transfer services only. Remitly is always shown, even outside the top 10.
- Scopex and Aspora are not in that feed, so their published website rates
  are read by the scheduled check. Aspora states it matches the Google
  (mid-market) rate exactly, so the Google rate on its page is used as its
  rate. A published website rate can lag the rate in the app — the homepage
  shows how long ago each such rate was checked.
- The mid-market fallback and currency list come from ExchangeRate-API
  (`open.er-api.com`), no key needed.
- No API keys or secrets are needed for anything currently live, and none
  must ever be committed to this repository.

## Hosting and deploying

Static site, no build step. Deployed on Cloudflare Pages:

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `/`

Anything pushed to the `main` branch goes live automatically within about
a minute. Develop on a branch, test locally, and merge to `main` only when
the change is approved.

Run locally with any static server, for example:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

Note the homepage fetches live quotes, so it needs internet access even
when run locally.

## Access (invite, never share passwords)

- **GitHub** (this repo): Settings → Collaborators → Add people, Write.
- **Cloudflare** (Pages hosting and DNS for transactofix.com):
  Manage account → Members → Invite, smallest role that does the job.
- **GoDaddy** (domain registration): Account settings → Delegate access.
  Rarely needed, since DNS is managed in Cloudflare.

Turn on two-factor sign-in for all three accounts. Never store a password
in a document, in this repo, or in chat.

## Roadmap

See `docs/own-application.md`: Phase 1 comparison + matcher (live),
Phase 2 accounts and email rate alerts, Phase 3 ERPNext backend for leads,
referrals and reconciliation, Phase 4 actual transfers through a regulated
partner.
