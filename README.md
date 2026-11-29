# Dormathon Banjir Productivity

AI month-end close for Malaysian SMEs. Drop in a month of supplier invoices, receipts and purchase orders, type
"Close out September", and get back a checked ledger, a list of problems with a reason for each, follow-up tasks,
draft chase emails to suppliers, and a CSV ready to import into **AutoCount**.

It does not replace accounting software. AutoCount (or similar) keeps the books, posts the double entries, files SST
and issues e-invoices; this project does the slow part before that: reading the paperwork, catching mistakes, and
chasing suppliers.

## What it does

Three agents run in sequence:

1. **Secretary** reads the goal and writes a plan.
2. **Logistics** reads every document (scans, photos, PDFs, Gmail attachments) into a structured record. It records
   what is printed and flags what is unclear; it **never computes a total**.
3. **Financial** builds the ledger and runs the checks: arithmetic, SST rates, duplicates, invoice vs. PO
   (quantity and price), payment matching, overdue invoices, confidence, traceability, e-invoice.
4. **Secretary** turns the exceptions into tasks and chase emails and writes the report.

Every figure in the ledger and the report traces back to a line on a source document.

On the 36 test documents: 63 ledger rows, 77 exceptions (8 critical), 20 tasks, 3 patterns across the document set,
2 chase emails, and **RM 1,315.00 at risk** (a duplicate invoice plus two totals that don't add up).

## Malaysian compliance

| Area | Covered | Not yet |
|------|---------|---------|
| **SST** | Rates checked against 0% / sales tax 5%, 10% / service tax 6%, 8%; tax amount vs. printed rate; SST registration number format | Telling goods from services per line, so 10% on a service still passes |
| **E-invoice (LHDN MyInvois)** | Supplier TIN, SSM number and e-invoice UUID extracted; invoices without a UUID flagged (info); foreign-currency purchases flagged as needing a self-billed e-invoice | Verifying UUIDs against the MyInvois API (needs each customer's API credentials) |
| **AutoCount** | AP invoice import CSV: tax code per SST rate, supplier TIN and UUID columns, duplicates and foreign-currency documents left out | Tested on a real AutoCount company; tax code map is placeholders; `CreditorCode` is blank |
| **Records and PDPA** | Every row traces to its source document | Retention policy (7 years), transfer impact assessment for sending documents to Gemini, privacy notice, Gmail consent |

Bookkeeping, financial statements (MPERS), SST-02 returns and issuing e-invoices are left to AutoCount.

## Running it

```
pip install -r requirements.txt
```

### Command line

```
python run_pipeline.py --goal "Close out September"
```

Runs Logistics → Financial → Secretary on `test-documents/`. `python run_pipeline.py --help` lists the options.

### Web app

```
python app.py
```

Open **http://127.0.0.1:5000**. `app.py` serves the page and the API from one origin, so opening `index.html`
directly won't work.

- Type a goal in the bottom bar and click **Run**. `POST /api/run/stream` runs the agents and streams each one's
  progress, then fills:
  - **Plan**: the Secretary's phases and which parts ran on Gemini vs. rules (`sources`).
  - **AI Summary**: RM at risk, exceptions grouped by type (critical first), and the top 3 actions.
  - **Checklist**: one item per task. A problem that hits 5+ documents (no due date, no PO on file, no e-invoice
    UUID) is one line (`SYSTEMIC_TYPES` in `agents/orchestrator.py`); the Exceptions tab still lists every one.
  - **Results**: Report · Exceptions · Tasks · Chase emails · Ledger, with a link to each source document.
  - **Export CSV | AutoCount**: the ledger in AutoCount's AP invoice import layout, built in the browser.
- **Per-customer setup:** set the customer's AutoCount tax codes in `AUTOCOUNT_TAX_CODES` at the top of
  `frontend/web-office/app.js` (set them up in AutoCount as non-claimable: SST paid on purchases is a cost). Map
  `CreditorCode` and `AccNo` (our category code) to the customer's codes in AutoCount's import wizard.
- **Gemini:** put `LLM_API_URL=https://generativelanguage.googleapis.com/v1beta/openai`, `LLM_API_KEY=<your key>`
  and `LLM_MODEL=gemini-3.1-flash-lite` in a repo-root `.env` (gitignored). Without it the plan and report fall
  back to rules. Check with `python agents/orchestrator.py --llm-status`.
- **Live extraction** (toggle above the cards, off by default): Logistics reads every scan with Gemini instead of
  loading the hand-checked `agents/logistics/output.json`, then checks itself against it field by field. Last run
  matched 337/339 fields (before the e-invoice fields were added).
- **Rate limit:** 6 runs per 10 minutes and 2 live-extraction runs per hour per IP (`RATE_LIMIT_RUNS`,
  `RATE_LIMIT_LIVE_RUNS`), then 429. In memory, so each Vercel instance counts separately.
- `POST /api/run` returns the same result as one JSON response, for scripts. Neither endpoint modifies repo files.

### Deployment (Vercel)

**https://dormathon-banjir-productivity.vercel.app** runs the same `app.py`. Set `LLM_API_URL`, `LLM_API_KEY`,
`LLM_MODEL`, `LLM_VISION_MODEL` and `LLM_TIMEOUT=20` as Vercel environment variables (`LLM_CONCURRENCY` optional,
default 4). `.vercelignore` keeps `.env`, Gmail credentials, 3D assets and tests out of the upload. Gmail isn't
available there.

Redeploy with `npx vercel deploy --prod`. Redeploy after changing an environment variable.

### Gmail (optional)

Each run can also pull invoice, receipt and PO emails and read their attachments.

1. Put a Google OAuth `credentials.json` in `agents/secretary/` (see
   `agents/secretary/schemas/prompts/gmail_setup_guide.md`) and `pip install -r agents/secretary/requirements.txt`.
2. Log in once: `cd agents/secretary` then `python -m src.cli --gmail` (saves `token.json`).
3. Run as usual. Gmail documents have `source_ref` `gmail:<message_id>/<file>`.

Needs Gemini (`.env`) to read attachments. Tested with simulated attachments only.

### 3D office in Godot (optional)

1. `python frontend/godot-office/bridge/server.py --port 8765`
2. In Godot 4.x, import `frontend/godot-office/project.godot` and run it (F5).
3. Click "Connect bridge", then "Run repo test".

### Tests

```
cd agents/financial && python -m pytest -q
cd agents/logistics && python -m pytest -q
cd agents/secretary && python -m pytest -q
python agents/financial/test/test_engine.py
```

## Roadmap

- [ ] Import the CSV into a real AutoCount company; fix columns, tax codes and `CreditorCode` from what it rejects
- [ ] Run live extraction on real supplier invoices to check the TIN, SSM number and UUID fields
- [ ] Sales documents: income rows are all `MISC` today, and cash in is RM 0 on the test set
- [ ] Period handling: `TODAY` is hard-coded in `agents/financial/engine.py` and records aren't filtered by month
- [ ] Per-company settings (tax codes, business name) instead of constants
- [ ] Verify e-invoice UUIDs against the MyInvois API
- [ ] PDPA: transfer impact assessment for Gemini, privacy notice, data protection officer, breach process
- [ ] Approval endpoints (`/api/tasks/<id>/approve`, `/api/emails/<id>/approve|reject`) are placeholders
- [ ] Login and user accounts
- [ ] `.gitignore` ignores `*.html`, which blocks new HTML files

## Project structure

```
.
├── agents/
│   ├── logistics/          # Document extraction (records what is printed, never computes totals)
│   ├── financial/          # Ledger, checks, exceptions (engine.py)
│   ├── secretary/          # Plan, tasks, chase emails, report, Gmail
│   └── orchestrator.py     # Runs the three agents; used by app.py and run_pipeline.py
├── frontend/
│   ├── web-office/         # Web app (three.js office, results, AutoCount export)
│   └── godot-office/       # Godot office + Python bridge
├── rules/rules.md          # Shared rules: duplicates, tolerances, SST, categories, escalation
├── test-documents/         # Test invoices, receipts, orders, bad documents
├── docs/                   # Architecture
├── office-3d/              # Blender models and renders
├── app.py                  # Flask server (page + API)
└── run_pipeline.py         # Command-line pipeline
```

## Credits

Started at the Dormathon hackathon (October 2026) by Colt Tan (Logistics agent, orchestrator, API), Chew Zu Yenn
(Financial agent), TAO (Secretary agent) and Xuanyu (3D office). Now developed by Colt Tan.
