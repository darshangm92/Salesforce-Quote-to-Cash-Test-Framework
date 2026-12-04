# CLAUDE.md - Salesforce CPQ End-to-End Automation (Playwright + JavaScript)

> Master instruction set for Claude Code. This file lives at the repository root and is auto-loaded by Claude Code on every session. It is a living document: sections are numbered and modular so new CPQ scenarios and standards can be appended without rewriting existing content.

**Document version:** 1.20
**Stack:** Node.js 20+, Playwright Test (JavaScript, CommonJS), Salesforce CPQ (SBQQ managed package), Allure
**Owner:** Darshan
**Last reviewed:** 2026-12-05 — keep this current whenever a principle changes

**How to read this file.** It is long, and most of it is reference. Section 0 is the part that binds on every task: the rules, then **0.1** (what to do at the start of a task and which sections a given task needs), **0.2** (how to verify a change and which checks touch the org) and **0.3** (which document holds what). Sections 1-7 are looked up as needed. The changelog at the end is the measurement history: read the entry for whatever you are about to change, and never edit an existing one (rule 8).

---

## 0. Ground Rules for Claude Code

Read this section before touching any file. These are non-negotiable defaults for this repository.

**Always do:**
1. Follow the framework principles in Section 3. Every new test must respect the Page Object Pattern, external data, and API setup/teardown. No hardcoded credentials, record IDs, or selectors inside spec files.
2. Create records through the API layer (`src/api`) and tear them down in reverse creation order. UI is for validating behavior, not for building data.
3. **Act in the UI, assert in the API, spot-check the UI.** CPQ correctness lives in the data model, not in what Lightning renders. Drive the behavior through the real screens, then assert against the records those screens produced — via the read-only `sf` fixture (Section 3.15). Keep at most a light UI spot-check (a badge, a total, a status) to catch a rendering regression. This supersedes the older rule about asserting formatted totals from a data file: a formatted string tells you the DOM was updated, not that the quote is right.
   **Named exception — configurator constraint tests.** A constraint check asserts that *nothing persists*: a rejected Save writes no record, a refused deselect changes no field, a read-only quantity cell has no field to change. There is nothing to read, so the assertion is necessarily in the UI, and that is not a weaker test — the screen is where the outcome exists. This covers the rejection itself, its message text, and post-attempt selection/quantity state; it does not extend to anything the same test later commits. Every step whose outcome *does* persist still asserts on the record. `tests/config/solar-bundle-configuration.spec.js` is the worked example.
4. Reference CPQ managed-package fields by their real API names with the `SBQQ__` prefix (for example `SBQQ__Quote__c`, `SBQQ__QuoteLine__c`, `SBQQ__NetTotal__c`).
5. Tag every test from the taxonomy in Section 3.9 — at minimum one `@type:` and one `@domain:` — using Playwright's `tag` option, never a title suffix.
6. Keep selectors in page classes. If a selector is brittle, prefer role-based or stable-attribute locators over deep CSS or XPath. In the Quote Line Editor the stable attribute is `field` — its cells do not carry `data-field` (Section 3.1).
7. Wait for CPQ state explicitly. For UI readiness that means spinners and the "Calculating" indicator; for the org's asynchronous work (record-triggered Flows, queueable Apex) it means polling the API through `src/utils/waitForAsync.js`, never a fixed `waitForTimeout`.
8. **Respect the three comment tiers when editing existing files.** Comments in this repo are not uniform and must not be treated as such.
   - **Tier 1 — the orientation block.** The `WHAT THIS PROVES / WHY IT MATTERS / HOW IT WORKS / IF THIS FAILS, LOOK HERE FIRST` header at the top of every spec, written for someone who does not know CPQ. Plain English, no `SBQQ__` field name in the first sentence. Keep it accurate when behavior changes.
   - **Tier 2 — explanatory prose.** Everything else. Editable for clarity: split a sentence, fix a stale cross-reference. **Never shorten, summarize, or delete a passage explaining why the obvious alternative was rejected.** Those passages are the expensive part — each one is a wrong approach someone already paid for, and deleting one invites the next person to pay again.
   - **Tier 3 — the measurement record. Verbatim, punctuation included.** Any comment or `_`-prefixed JSON key containing `MEASURED`, `READ FROM THE ORG`, `CONFIRMED`, `VERIFIED`, or a date. These are observations of a real org on a real date, and they are the only reason numbers in this suite can be trusted. **A tier 3 passage is never edited, reworded, tightened, or "cleaned up" — including by an agent asked to improve the comments.** If a measurement is superseded, add the new one with its own date and leave the old one standing; the changelog is where corrections go. Rewriting one destroys evidence that cannot be recovered without re-running against the org.
9. **Before making any changes, create and checkout a feature branch named `feature-[brief-description]`.** Not before committing — before the first edit. `git checkout -b feature-<brief-description>` from an up-to-date `main`, one branch per unit of work, and the description is kebab-case and names the work rather than the file (`feature-block-pricing-spec`, not `feature-update-json`).
   Three reasons, in the order they bite. **`main` stays deployable and reviewable** — the merge gate in Section 3.14 runs on `pull_request`, so work committed straight to `main` is work the gate reviewed after the fact rather than before. **Undoing is cheap on a branch and expensive on `main`** — abandoning a branch is deleting it, while abandoning a `main` commit that has been pushed means rewriting published history and force-pushing. And **an org-touching suite makes a bad `main` costly in a second way**: a spec merged half-finished is a spec the nightly runs against a real org, seeding records the sweeper reclaims three days later at the earliest (Section 3.17).
   **This applies to CLAUDE.md, `data/`, and the workflow YAML exactly as it applies to `src/` and `tests/`** — a wrong `--grep` in `playwright.yml` or a wrong number in a data file fails green, which is the failure class this repository takes most seriously.
   **The one exception is amending or rewriting a commit that already exists on `main`.** A branch cannot help there: the commit is already on `main`, and rewriting it in place is the whole operation. Do it on `main`, push with `--force-with-lease` so a concurrent update aborts rather than being clobbered, and confirm with the owner first — that is a hard-to-reverse, outward-facing action.

**Never do:**
1. Never commit secrets. All credentials come from `.env` locally and from the CI secret store in pipelines. `.env`, `.auth/`, and `.certs/` (the JWT Bearer Flow key pair) are gitignored.
2. Never log in through the interactive UI in tests. Authenticate once through the API in global setup and reuse the session (Section 3.2).
3. Never treat a rendered string as proof of a CPQ outcome. Read the record.
4. Never widen `retries` to hide a real product defect. Retry is for infrastructure flakiness only (Section 3.6).
5. Never write through the `sf` fixture. It is read-only by contract; writes go through `cpqData` so they land in the run ledger and get torn down (Section 3.17).

**Definition of done for any new test:**
- Data seeded through the API and torn down automatically by the `cpqData` fixture.
- Page interactions live in a page class; multi-step business transitions live in a flow (Section 3.15).
- Driven by an external data file (JSON or Excel).
- Tagged from the Section 3.9 taxonomy via the `tag` option; `npm run lint:tags` passes.
- Assertions read the data model, not the DOM (rule 3 above). A step that asserts only on a displayed value is named as such in the spec header.
- Opens with the Tier 1 orientation block (rule 8), and its folder's `README.md` plus the spec table in `tests/README.md` list it.
- `npm run test:parallel -- --print-lanes` reports `RESULT: PASS`, so a lane actually runs it (Section 3.18).
- Passes on its own against the Developer org: `npx playwright test tests/<folder>/<name>.spec.js --workers=1`. Then its lane: `npm run test:parallel -- --lanes=<lane>`. Not `npm run test:dev` — that is the whole suite, journeys included, to check one file.
- Trace, video, and screenshot are configured to be retained on failure (already set in `playwright.config.js`).

### 0.1 Starting a task

Five steps, in this order, on every task that changes a file.

1. **Check where you are.** `git status` and `git branch --show-current`. If a tracked file is going to change, branch first (rule 9). Everything under `docs/` is gitignored, so a change there alone needs no branch (Section 0.3).
2. **Read the orientation before the code.** The Tier 1 header of the spec involved, then that folder's `README.md`. Each takes a minute and says what the file is for and where it breaks.
3. **Read the real signature before calling anything.** The code samples in Section 3 are abridged and show the pattern. The files are the source of truth, and page classes change more often than this document. `grep -nE '^  (async )?[a-zA-Z_]+\(' src/pages/<Class>.js` lists a class's methods in one call.
4. **Never invent a fact about the org.** A price, a selector, a field API name, a record Id, a timing: each one is either read from the org, already recorded in a data file or a dated comment, or written as an explicit `[SPECIFY]` placeholder. A plausible guess is the one thing this suite cannot detect.
5. **Verify with the ladder in 0.2 and say which rungs you ran.** "Syntax-checked and listed, not run against the org" is a complete and acceptable report. "Done" with nothing behind it is not.

**Which sections a task needs.** Read the listed sections, not the whole file.

| Task | Read first | Files that change | Minimum verification (0.2) |
|---|---|---|---|
| Add a spec to an existing folder | `tests/README.md` "Adding a test", the folder README, Sections 3.3, 3.9, 3.16 | `tests/<folder>/`, `data/`, the folder README, the `tests/README.md` table | rungs 1-4, then 5 |
| Add a spec in a new folder | The above, plus Section 3.18 (a new folder becomes its own lane) and 3.14 (does a merge-gate slice claim its `@domain:`?) | The above, plus a new folder `README.md` | rungs 1-4, then 5 |
| Add or fix a page-class method | Section 3.1 and the header comments of that class | `src/pages/` only. Never a selector in a spec | rungs 1 and 3, then 5 on a spec that calls it |
| Add a flow | Section 3.15 | `src/flows/<name>.js` and `src/flows/index.js` | rungs 1 and 3, then 5 |
| Change a data-file value | Section 3.3, rule 8 tier 3 | `data/*.json`. Add a new dated `_` note; leave the old one standing | rung 5 on the spec that reads it |
| Change tags or a CI slice | Sections 3.9 and 3.14 | the `tag` option, `scripts/lint-tags.js`, `.github/workflows/playwright.yml` | rung 2, which checks both directions |
| Touch the sweeper or the ledger | Section 3.17 and the 1.13 and 1.17 changelog entries | `scripts/cleanup-e2e-data.js`, `src/utils/ledger.js` | rung 1, then the dry run `npm run cleanup:e2e`. Never `--confirm` unasked |
| Touch the parallel runner | Section 3.18 and the 1.14 entry | `scripts/run-parallel.js` | rungs 1 and 4 |
| Explain or diagnose a failure | The spec header's `IF THIS FAILS`, Section 7, the changelog entry for that spec's folder | Nothing, until the cause is known | — |
| Write or update a walkthrough | Section 3.20 | `docs/walkthroughs/` | Re-check every quoted line number against the spec |
| Change this file | Section 8 | `CLAUDE.md`: bump the version, add a changelog entry | Grep with the path given explicitly (0.3) |

### 0.2 The verification ladder

Cheapest first. Rungs 1-4 are free, take seconds, need no credentials and never touch the org, so there is no reason to skip one that applies.

| Rung | Command | Touches the org | Catches |
|---|---|---|---|
| 1 | `node --check <file.js>` | No | A file that will not load |
| 2 | `npm run lint:tags` | No | A tag outside the taxonomy; a merge-gate slice matching zero tests; a gated test no slice claims |
| 3 | `npx playwright test --list` | No | A spec that throws at load; a change in the test count you did not intend |
| 4 | `npm run test:parallel -- --print-lanes` | No, and it does not authenticate | A spec no lane runs, or two lanes both run |
| 5 | `npx playwright test <spec> --workers=1` | **Yes** — seeds and tears down an Opportunity and Quote | Whether the change works |
| 6 | `npm run test:parallel -- --lanes=<lane>` | **Yes** | Whether a sibling spec broke |
| 7 | `npm run test:parallel` | **Yes** — about 19 minutes and every lane | Only when the owner asks for the full suite |

Three things to know about the free rungs. Rung 3 loads every spec, and every spec `require`s `.auth/sf-session.json` at load, so on a checkout that has never completed a run it fails with `Cannot find module '../../.auth/sf-session.json'`. That is a missing session, not a broken spec. The count rungs 2 and 3 report was **27 tests in 17 files** on 2026-11-15; a different number after your change needs explaining. And rung 2 reads `.github/workflows/playwright.yml`, so it must be re-run after a workflow edit even when no spec changed.

**Rungs 5-7 write to a real org** with a 5 MB storage limit and a daily API allowance (the 1.17 entry is what running out looks like). So: run rung 5 when the change alters what a test does and credentials are present; run rung 6 when a shared page class, flow or util changed; leave rung 7 for when it is asked for. `--workers=1` on rung 5 is deliberate: two Quote Line Editors cold-loading at once is what produces the 180s readiness timeouts recorded in 1.10.

**Never without the owner asking for it in this session:** `npm run cleanup:e2e -- --confirm` (it deletes org records and purges the Recycle Bin); any write to org *configuration* — products, price books, price rules, product options, Flows; widening `retries` or a timeout to turn a red test green (Never-do rule 4); `git push --force` in any form. The dry run `npm run cleanup:e2e` is always safe and is the right way to answer "what would the sweep remove?".

**When a run fails, the first question is which of three things failed**, because they are fixed in different places: the *org's configuration* moved (a `beforeAll` guard names the record and field), the *test's own action* did not land (a poll times out with the pre-edit value still on the record), or *CPQ priced it wrong* (the action landed and the number is wrong). Do not adjust an expectation to match what the org returned until you know which. Recording a broken rule as correct hides it permanently.

### 0.3 Where instructions live

| Document | Tracked in git | Written for | Holds |
|---|---|---|---|
| `README.md` | Yes | A person getting the suite running, writing a first test, or contributing | Setup, running, anatomy of a spec, troubleshooting, the contribution steps |
| `tests/README.md` and each `tests/<folder>/README.md` | Yes | Anyone working in the suite | The folder map, what every spec proves, the lane each belongs to |
| The Tier 1 header of each spec | Yes | Someone who does not know CPQ | What the spec proves, why, how, and where to look when it fails |
| `CLAUDE.md` (this file) | Yes | Claude Code | The rules, the reasoning behind them, and the measurement history |
| `AGENTS.md` | No — untracked, and not gitignored | Codex | A hand-made copy of this file with the tool names swapped. It was in step with 1.17; see the 1.18 entry |
| `docs/` | **No** — `.gitignore:34` | The owner, and whoever the owner hands a file to | `suite-review.md`, `framework-analysis.md`, and `walkthroughs/` (Section 3.20) |

Three consequences, each of which has already cost something once:

- **Ripgrep honours `.gitignore`.** A repo-wide `Grep` silently skips all of `docs/`. Pass the path explicitly whenever a search is meant to cover them.
- **`README.md` never links into `docs/` while `docs/` is ignored**, for the same reason. A walkthrough reaches a new team member by being handed over, or by the owner un-ignoring that folder.
- **`README.md` section numbers are cited from code and must not be renumbered.** `src/utils/pricingData.js`, `src/pages/OrderPage.js`, `src/pages/QuoteLineEditorPage.js`, `data/home-security.json`, `data/solar-bundle.json` and `tests/README.md` cite README Sections 5, 7.1, 8, 10 and 12. New README material goes in as a sub-section or a new section at the end.

---

## 1. Prerequisites and Tech Stack

| Component | Version / Notes |
|-----------|-----------------|
| Node.js | 20 LTS or newer |
| Playwright Test | latest (`@playwright/test`) |
| Browsers | Chromium (default for all suites), Firefox, WebKit (all three installed; selectable per run via the `BROWSER` variable) |
| Salesforce orgs | Developer Edition (primary), Sandbox, UAT |
| CPQ package | Salesforce CPQ (SBQQ) installed in each target org |
| Connected App | OAuth 2.0 enabled, consumer key and secret issued (used for API auth) |
| Reporting | Playwright HTML + Trace Viewer, Allure |

**Connected App setup (one time per org):** create a Connected App (or, on orgs where Connected App creation is admin-restricted, use the pre-provisioned External Client App) with OAuth scope `api` and **"Use digital signatures"** enabled. Generate the JWT Bearer Flow key pair locally with `npm run generate:jwt-cert` (writes `.certs/server.key` and `.certs/server.crt`, both gitignored) and upload `.certs/server.crt` to the app. Set the app's OAuth Policy **Permitted Users** to "Admin approved users are pre-authorized" and add the running user's profile or a permission set under **Manage Profiles**/**Manage Permission Sets**. Note the Consumer Key (used as the JWT `iss` claim).
>
> This repo intentionally does not use the OAuth 2.0 username-password flow. It's incompatible with MFA-enforced orgs (no field exists to answer a verification challenge) and is not supported at all on Salesforce's External Client App model — see the changelog entry for 1.3.

### 1.1 Project Initialization

Bootstrap the project once with the official Playwright initializer. This is the required way to install and scaffold this project. Answer the prompts as noted: this repo is JavaScript, tests live in `tests/`, and we want a GitHub Actions workflow.

**Interactive (recommended for the first run):**
```bash
npm init playwright@latest
```
Prompt answers:
- Language: **JavaScript**
- Where to put your tests: **tests**
- Add a GitHub Actions workflow: **Yes**
- Install Playwright browsers: **Yes** (this installs Chromium, Firefox, and WebKit)

**Non-interactive (same choices, scriptable for a clean machine or a bootstrap script):**
```bash
npm init playwright@latest -- --quiet --lang=js --browser=chromium --browser=firefox --browser=webkit --gha --install-deps
```
Flags: `--quiet` skips the prompts, `--lang=js` selects JavaScript, the three `--browser=` flags install Chromium, Firefox, and WebKit, `--gha` adds the GitHub Actions workflow, `--install-deps` pulls the browser OS dependencies (needed on Linux and CI runners).

**What the initializer scaffolds:**
- `package.json` with `@playwright/test` as a dev dependency
- `playwright.config.js`
- a `tests/` folder with an example spec, plus a `tests-examples/` folder
- `.github/workflows/playwright.yml`
- the Chromium, Firefox, and WebKit browser binaries

**Reconcile the scaffold with this framework (do this right after init):**
1. Replace the generated `playwright.config.js` with the version in Section 4 (adds per-org projects, Allure, global setup, retry, video, and trace).
2. Delete the generated `tests/example.spec.js` and the `tests-examples/` folder.
3. Replace the generated `.github/workflows/playwright.yml` with the CPQ pipeline in Section 3.14, or keep it and layer the suite matrix on top.
4. Add the `src/` structure from Section 2 (config, api, pages, fixtures, utils) and the `data/` files.
5. Add the extra dev dependencies this framework uses:
```bash
npm i -D allure-playwright allure-commandline cross-env xlsx dotenv jsonwebtoken node-forge
```

**Subsequent installs (after the project is committed, and in every CI run):** do not re-run the initializer. Use the reproducible install, which restores exactly what the lockfile pins:
```bash
npm ci
npx playwright install --with-deps
```
(`npx playwright install --with-deps` with no browser name installs all three: Chromium, Firefox, and WebKit.)
The initializer is a one-time bootstrap. `npm ci` is what teammates and pipelines use from then on. This is why the CI examples in Section 3.14 call `npm ci` and not `npm init`.

---

## 2. Project Structure

Claude Code must keep this layout. New files go in the matching folder. Checked against the working tree on 2026-11-15; when a file is added, moved or deleted, this tree changes in the same piece of work.

```
<repository root>/
├── .github/workflows/
│   ├── playwright.yml                    # Merge gate: tag-slice matrix, no journeys
│   └── nightly.yml                       # Full suite (test:parallel), the Pages
│                                         #   publish, and the scheduled sweeper
├── data/
│   ├── home-security.json                # Scenario data for the journeys (tests/journeys/)
│   ├── solar-bundle.json                 # Scenario data for the bundle-configurator suite
│   ├── smartwatch-bundle.json            # Scenario data for the configuration-attribute suite
│   ├── pricing-rules.json                # Scenario data for the price-rule suite
│   ├── pricing-methods.json              # Scenario data for the pricing-method suite
│   ├── optional-lines.json               # Scenario data for the optional-lines suite
│   ├── contract-<number>-extract.xlsx    # Org field reference — written by extract:contract
│   └── e2e-run-ledger.xlsx               # Merged run ledger — gitignored (Section 3.17)
├── docs/                                 # Gitignored — local only (Section 0.3)
│   ├── suite-review.md                   # Full-suite read: findings by class,
│   │                                     #   lane table, per-lane run summary
│   ├── framework-analysis.md             # Architecture review scored against a rubric
│   └── walkthroughs/                     # One explained spec per file (Section 3.20)
│       ├── cost-plus-markup-explained.md #   advanced: follows calls into page classes
│       └── percent-of-total-explained.md #   beginner: assumes little JS or Playwright
├── scripts/
│   ├── generate-jwt-cert.js              # One-time JWT Bearer Flow key pair
│   ├── lint-tags.js                      # Enforces the Section 3.9 taxonomy
│   ├── run-parallel.js                   # One process per lane, lanes derived (3.18)
│   ├── merge-ledger.js                   # Ledger shards -> data/e2e-run-ledger.xlsx
│   ├── extract-contract.js               # Read-only Contract + Subscription field dump
│   ├── prepare-allure.js                 # Refuses an empty result set, seeds trend history
│   └── cleanup-e2e-data.js               # Standalone scheduled data sweeper
├── src/
│   ├── config/env.js                     # Environment resolution and secrets
│   ├── api/
│   │   ├── SalesforceAuth.js             # OAuth 2.0 (JWT Bearer) token retrieval
│   │   ├── SalesforceRestClient.js       # Thin REST wrapper (create/query/delete)
│   │   └── CpqDataFactory.js             # CPQ setup, stamping, ledger, teardown
│   ├── pages/                            # One class per UI surface — clicks only
│   │   ├── BasePage.js                   # Lightning readiness helpers
│   │   ├── OpportunityPage.js
│   │   ├── QuotePage.js
│   │   ├── QuoteLineEditorPage.js        # The CPQ Quote Line Editor (QLE)
│   │   ├── ProductSelectionPage.js
│   │   ├── ProductConfigurationPage.js   # The CPQ bundle configurator
│   │   ├── OrderPage.js
│   │   ├── ContractPage.js
│   │   ├── ContractAmendmentPage.js      # CPQ's /apex/AmendContract screen
│   │   └── AccountPage.js
│   ├── flows/                            # Business transitions (Section 3.15)
│   │   ├── index.js
│   │   ├── createQuoteWithGroups.js
│   │   ├── createSimpleQuote.js          # Ungrouped quote against a looked-up Account
│   │   ├── quoteSimpleProducts.js        # Seed -> QLE -> add -> Quick Save -> the lines
│   │   ├── orderAndContract.js           # Order -> activate -> Contract, polled
│   │   ├── amendContract.js              # Amend through /apex/AmendContract
│   │   └── openFlatQuoteEditor.js        # Ungroups a CPQ-generated quote so its editor paints
│   ├── fixtures/cpqFixtures.js           # cpqData (write) + sf (read) + page fixtures
│   └── utils/
│       ├── excelReader.js                # Excel to JSON
│       ├── dataProvider.js               # Unified JSON/Excel loader
│       ├── waitForAsync.js               # API polling for CPQ's async work (3.16)
│       ├── runContext.js                 # runId, record stamping, journey state (3.17)
│       ├── ledger.js                     # Per-worker JSONL ledger shards (3.17)
│       ├── evidence.js                   # Run-evidence screenshots (Section 3.19)
│       ├── pricingConfig.js              # Org pricing-method config guards (read-only)
│       └── pricingData.js                # data-file guards + account resolution
├── tests/
│   ├── README.md                         # Folder map, spec table, tags, run
│   │                                     #   commands, the add-a-test recipe
│   ├── config/                           # Bundle configuration + configuration
│   │   ├── README.md                     #   attributes, @domain:config
│   │   ├── solar-bundle-configuration.spec.js
│   │   └── smartwatch-attributes.spec.js
│   ├── pricing/                          # Price RULES, named per SBQQ__PriceRule__c
│   │   ├── README.md                     #   seven specs, one per rule (table in 1.11)
│   │   └── expectations.js               # Shared assertion vocabulary — not a spec
│   ├── pricing-methods/                  # Pricing METHODS + account-scoped
│   │   ├── README.md                     #   pricing, @domain:pricing
│   │   ├── block-pricing.spec.js
│   │   ├── percent-of-total.spec.js
│   │   ├── bundle-option-pricing.spec.js
│   │   ├── cost-plus-markup.spec.js
│   │   └── contracted-pricing.spec.js
│   ├── quote/                            # What a total COUNTS and what syncs,
│   │   ├── README.md                     #   @domain:quote
│   │   └── optional-lines.spec.js
│   └── journeys/                         # Multi-stage flows, serial, @type:journey
│       ├── README.md
│       ├── subscription-stages.js        # Stage list + state key — not a spec
│       ├── subscription-lifecycle.spec.js  # Stages 1-4
│       └── subscription-renewal.spec.js    # Stages 5-7
├── artifacts/                            # Gitignored — ledger shards, journey state,
│                                         #   evidence screenshots (Section 3.19)
├── .auth/                                # Session artifacts (gitignored)
├── global-setup.js                       # Auth once, save session + storage state
├── global-teardown.js                    # Merges ledger shards, wipes CI session
├── playwright.config.js
├── .env.example
├── package.json
├── README.md                             # The tracked, human-facing guide (Section 0.3)
├── AGENTS.md                             # Untracked copy of this file for Codex (0.3)
└── CLAUDE.md                             # This file
```

There is no `ci/` directory. `ci/Jenkinsfile` and `ci/azure-pipelines.yml` appeared in this tree through 1.17 and are not in the repository and never were in its git history; the Jenkins and Azure DevOps listings in Section 3.14 are templates to copy from, not files to edit.

**Layering rule, one direction only:**

```
tests/  ->  src/flows/  ->  src/pages/  +  src/api/  +  src/utils/
```

Nothing in `src/pages/` may require anything from `src/flows/`. A page class knows how to click things on one screen and nothing about why.

---

## 3. Framework Principles

Each principle below states what it is, why it matters for CPQ specifically, where the code lives, and a working example.

### 3.1 Page Object Pattern - organize CPQ selectors into reusable page classes

**Why for CPQ:** CPQ screens (Quote record page, Quote Line Editor, product selection, approvals) are reused across quote, pricing, and approval suites. Centralizing selectors means a UI change in a managed-package release is fixed in one class, not across dozens of specs.

**Location:** `src/pages/`

**Base page (Lightning readiness):**
```javascript
// src/pages/BasePage.js
class BasePage {
  constructor(page) {
    this.page = page;
  }

  async waitForLightningReady() {
    await this.page.waitForLoadState('domcontentloaded');
    const spinner = this.page.locator('lightning-spinner, .slds-spinner');
    if (await spinner.count()) {
      await spinner.first().waitFor({ state: 'hidden', timeout: 30000 }).catch(() => {});
    }
  }

  async openRecord(instanceUrl, recordId) {
    await this.page.goto(`${instanceUrl}/lightning/r/${recordId}/view`);
    await this.waitForLightningReady();
  }
}

module.exports = { BasePage };
```

**Quote Line Editor page (the core CPQ surface).** The real class is about 1,800 lines. The excerpt below keeps the real signatures and abridges the bodies; `setQuantity`, `applyAdditionalDiscount`, `calculate` and `save` are as they stand in the file.

```javascript
// src/pages/QuoteLineEditorPage.js (abridged — read the file before calling anything)
class QuoteLineEditorPage extends BasePage {
  // Every per-line method takes the GROUP first and addresses the line by its
  // SBQQ__ProductCode__c, never by product name. Pass null for an ungrouped quote.
  async setQuantity(groupName, productCode, quantity) {
    await this.setLineFieldValue(groupName, productCode, LINE_QUANTITY_FIELD, quantity);
    await this.waitForCalculation(); // every quantity change re-prices the quote
  }

  async applyAdditionalDiscount(groupName, productCode, percent) {
    await this.setLineFieldValue(groupName, productCode, LINE_ADDITIONAL_DISCOUNT_FIELD, percent);
    await this.waitForCalculation();
  }

  async calculate() {
    await this.editor.getByRole('button', { name: CALCULATE_LABEL }).click();
    await this.waitForCalculation();
  }

  // Commits and STAYS in the editor.
  async quickSave() { /* click Quick Save, waitForCalculation(), wait for the repaint */ }

  // Commits and LEAVES for the quote's record page, so it is always the last
  // step of an editor session.
  async save() {
    await this.editor.getByRole('button', { name: SAVE_LABEL, exact: true }).first().click();
    await this.waitForCalculation();
    await this.waitForLightningReady();
  }
}
```

**What the class offers, by need.** Names only, so the right method gets found and then read; `(g, code, …)` stands for `(groupName, productCode, …)`.

| Need | Methods |
|---|---|
| Reach the editor | `open(instanceUrl, quoteId)`, `waitForEditorReady({ allowEmpty })` |
| Add products | `openAddProducts(g)`, then `ProductSelectionPage` |
| Edit a line | `setQuantity(g, code, n)`, `applyAdditionalDiscount(g, code, pct)`, `setLineFieldValue(g, code, apiName, value)`, `setLineCheckbox(g, code, label, checked)` |
| Read what the editor shows | `capturePrices(g)` returning `{ [productCode]: { listPrice, netPrice, netTotal } }` as displayed strings, `lineFieldValue(g, code, apiName)`, `quantityValue(g, code)`, `lineCount(g)` |
| The line drawer | `openLineDrawer`, `captureDrawerValues`, `setLineDrawerFieldValue`, `setMarkup(g, code, amount, type)` |
| Group headers | `setGroupField(g, apiName, value)`, `setGroupCheckbox(g, label, checked)` |
| Bundles | `reconfigureLine(g, code)`, then `ProductConfigurationPage` |
| Commit or leave | `calculate()`, `quickSave()`, `save()`, `cancel(instanceUrl, quoteId)` |
| Screenshot targets | `lineTable(g)`, `lineDrawerShot(g, code)` |

Three things about this class that an older version of this section got wrong, so they are stated outright. Its cells carry a `field` attribute, **not** `data-field` — a `data-field` selector matches nothing in this app. There is **no `netTotal()` method**: it was deleted in 1.15 as unverified, and a displayed total is read through `capturePrices()`. And `getByRole('button', { name: 'Save' })` needs `exact: true`, because the accessible-name match is a substring match and also finds "Quick Save".

> Confirm any new selector against the target org before relying on it, since CPQ managed-package markup differs by version. Keep every change inside the page class.

### 3.2 API Utilities - setup and teardown CPQ data via the Salesforce REST API

**Why for CPQ:** Building an Account, Opportunity, and Quote through the UI for every test is slow and flaky. Seed the data through REST, then let the UI test focus on the CPQ behavior (pricing, discounting, approval). Authenticating through the API also gives us a session we can reuse to bypass interactive login.

**Location:** `src/api/`

**OAuth 2.0 token (JWT Bearer flow):**
```javascript
// src/api/SalesforceAuth.js
const { request } = require('@playwright/test');
const jwt = require('jsonwebtoken');
const env = require('../config/env');

function buildAssertion() {
  return jwt.sign({}, env.jwtPrivateKey, {
    algorithm: 'RS256',
    issuer: env.consumerKey,
    subject: env.username,
    audience: env.loginUrl,
    expiresIn: '3m',
  });
}

async function authenticate() {
  const context = await request.newContext();
  const response = await context.post(`${env.loginUrl}/services/oauth2/token`, {
    form: {
      grant_type: 'urn:ietf:params:oauth:grant-type:jwt-bearer',
      assertion: buildAssertion(),
    },
  });

  if (!response.ok()) {
    throw new Error(`Salesforce auth failed: ${response.status()} ${await response.text()}`);
  }

  const body = await response.json();
  await context.dispose();
  return { accessToken: body.access_token, instanceUrl: body.instance_url };
}

module.exports = { authenticate };
```
Generate the key pair once with `npm run generate:jwt-cert` (see `scripts/generate-jwt-cert.js`) and upload the resulting `.certs/server.crt` to the Connected App / External Client App's "Use digital signatures" setting (Section 1). `env.jwtPrivateKey` resolves from `.certs/server.key` locally, or from the `SF_JWT_PRIVATE_KEY` secret in CI.

**Thin REST client:**
```javascript
// src/api/SalesforceRestClient.js
const { request } = require('@playwright/test');
const fs = require('fs');
const path = require('path');
const env = require('../config/env');

function loadSession() {
  const file = path.join(__dirname, '..', '..', '.auth', 'sf-session.json');
  return JSON.parse(fs.readFileSync(file, 'utf-8'));
}

class SalesforceRestClient {
  constructor(session) {
    this.session = session || loadSession();
  }

  async ctx() {
    if (!this._ctx) {
      this._ctx = await request.newContext({
        baseURL: this.session.instanceUrl,
        extraHTTPHeaders: {
          Authorization: `Bearer ${this.session.accessToken}`,
          'Content-Type': 'application/json',
        },
      });
    }
    return this._ctx;
  }

  async create(sobject, payload) {
    const res = await (await this.ctx()).post(
      `/services/data/${env.apiVersion}/sobjects/${sobject}`,
      { data: payload }
    );
    if (!res.ok()) throw new Error(`Create ${sobject} failed: ${await res.text()}`);
    return (await res.json()).id;
  }

  async query(soql) {
    const res = await (await this.ctx()).get(
      `/services/data/${env.apiVersion}/query`,
      { params: { q: soql } }
    );
    return (await res.json()).records;
  }

  async remove(sobject, id) {
    await (await this.ctx()).delete(
      `/services/data/${env.apiVersion}/sobjects/${sobject}/${id}`
    );
  }

  async dispose() {
    if (this._ctx) await this._ctx.dispose();
  }
}

module.exports = { SalesforceRestClient };
```

**CPQ data factory (setup + ordered teardown):**
```javascript
// src/api/CpqDataFactory.js
const { SalesforceRestClient } = require('./SalesforceRestClient');

class CpqDataFactory {
  constructor() {
    this.client = new SalesforceRestClient();
    this.created = [];
  }

  async account(name, fields = {}) {
    const id = await this.client.create('Account', { Name: name, ...fields });
    this.created.push({ sobject: 'Account', id });
    return id;
  }

  async opportunity(accountId, { name, stage = 'Prospecting', closeDate }) {
    const id = await this.client.create('Opportunity', {
      Name: name, AccountId: accountId, StageName: stage, CloseDate: closeDate,
    });
    this.created.push({ sobject: 'Opportunity', id });
    return id;
  }

  async quote(opportunityId, accountId, fields = {}) {
    const id = await this.client.create('SBQQ__Quote__c', {
      SBQQ__Opportunity2__c: opportunityId,
      SBQQ__Account__c: accountId,
      // Deliberately false. Seeding a quote as primary pre-sets the exact
      // state a test that exercises "mark this quote primary" is supposed to
      // prove. Callers that need it as a precondition pass it explicitly.
      SBQQ__Primary__c: false,
      ...fields,
    });
    this.created.push({ sobject: 'SBQQ__Quote__c', id });
    return id;
  }

  // Delete in reverse order so child records go before parents.
  async cleanup() {
    for (const rec of [...this.created].reverse()) {
      try {
        await this.client.remove(rec.sobject, rec.id);
      } catch (e) {
        console.warn(`Cleanup failed for ${rec.sobject} ${rec.id}: ${e.message}`);
      }
    }
    this.created = [];
    await this.client.dispose();
  }
}

module.exports = { CpqDataFactory };
```

**Global setup (authenticate once, reuse everywhere):**
```javascript
// global-setup.js
const { chromium } = require('@playwright/test');
const fs = require('fs');
const path = require('path');
const { authenticate } = require('./src/api/SalesforceAuth');

const AUTH_DIR = path.join(__dirname, '.auth');
const STORAGE_STATE = path.join(AUTH_DIR, 'session.json');

module.exports = async () => {
  const { accessToken, instanceUrl } = await authenticate();

  fs.mkdirSync(AUTH_DIR, { recursive: true });
  fs.writeFileSync(
    path.join(AUTH_DIR, 'sf-session.json'),
    JSON.stringify({ accessToken, instanceUrl }, null, 2)
  );

  // frontdoor.jsp exchanges the API session for a logged-in browser session,
  // so tests never touch the interactive login page (and never trip MFA).
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(`${instanceUrl}/secur/frontdoor.jsp?sid=${accessToken}`);
  await page.waitForLoadState('networkidle');
  await page.context().storageState({ path: STORAGE_STATE });
  await browser.close();
};
```

### 3.3 External Test Data - drive CPQ tests from Excel and JSON

**Why for CPQ:** Pricing and quoting are inherently data-driven. Keeping accounts, products, quantities, discounts, and expected totals in data files lets non-developers add scenarios and keeps specs thin.

**Location:** `data/` and `src/utils/`

```javascript
// src/utils/excelReader.js
const XLSX = require('xlsx');

function readSheet(filePath, sheetName) {
  const workbook = XLSX.readFile(filePath);
  const sheet = workbook.Sheets[sheetName || workbook.SheetNames[0]];
  return XLSX.utils.sheet_to_json(sheet, { defval: '' });
}

module.exports = { readSheet };
```

```javascript
// src/utils/dataProvider.js
const fs = require('fs');
const path = require('path');
const { readSheet } = require('./excelReader');

const DATA_DIR = path.join(__dirname, '..', '..', 'data');

function loadJson(fileName) {
  return JSON.parse(fs.readFileSync(path.join(DATA_DIR, fileName), 'utf-8'));
}

function loadExcel(fileName, sheet) {
  return readSheet(path.join(DATA_DIR, fileName), sheet);
}

module.exports = { loadJson, loadExcel };
```

Scenario files pair each scenario's inputs with the API-level outcome they should produce, in the same object, so an assertion can never drift away from the data that produced it. Expected values are record-field values, not formatted strings (Section 0, rule 3):

```json
// data/home-security.json (shape — populated per suite)
{
  "scenarios": {
    "items": [
      {
        "name": "single product standard price",
        "account": "PLACEHOLDER - existing Account name",
        "opportunity": "PLACEHOLDER - opportunity name",
        "product": "PLACEHOLDER - product name",
        "quantity": 10,
        "additionalDiscount": 0,
        "expect": { "SBQQ__NetTotal__c": "PLACEHOLDER - confirm from org pricing" }
      }
    ]
  }
}
```

Values you don't know yet stay explicit placeholders. A guessed number that looks plausible is worse than an obvious placeholder, because it hides that the scenario was never validated.

### 3.4 Parameterized Tests - run one CPQ flow across many accounts and products

**Why for CPQ:** The same quote flow should be validated across accounts, products, quantities, and discount tiers. Generate one test per row so each scenario reports independently.

**Location:** `tests/`

```javascript
// tests/<domain>/<name>.spec.js — the shape. The smallest complete real example is
// tests/pricing/educational-netbook-list-price.spec.js.
const { test } = require('../../src/fixtures/cpqFixtures');
const { loadJson } = require('../../src/utils/dataProvider');
const { quoteSimpleProducts } = require('../../src/flows');
const { product, requireNumber } = require('../../src/utils/pricingData');
const { expectMoney, expectDisplayed } = require('../pricing/expectations');
const { runId } = require('../../src/utils/runContext');
const { escapeSoql } = require('../../src/utils/waitForAsync');
const session = require('../../.auth/sf-session.json');

const SOURCE = 'data/<file>.json';
const data = loadJson('<file>.json');
const NO_GROUP = null; // an ungrouped quote — every per-line editor method takes the group first

for (const s of data.scenarios.items) {
  test(
    `CPQ quote: ${s.name}`,
    { tag: ['@type:regression', '@domain:quote'] },
    async ({ cpqData, sf, quotePage, quoteLineEditor, productSelection }) => {
      const item = product(data, s.productKey, SOURCE);

      // Seed through the API, reach the editor the way a user does, add the
      // product, Quick Save, and poll until the line exists.
      const { quoteId, displayedPrices } = await quoteSimpleProducts(
        { cpqData, sf, quotePage, quoteLineEditor, productSelection },
        {
          instanceUrl: session.instanceUrl,
          account: data.accounts[s.accountKey],
          accountKey: s.accountKey,
          opportunityName: `${s.opportunity} ${runId()}`,
          products: [item],
        }
      );

      // Act in the UI.
      await quoteLineEditor.setQuantity(NO_GROUP, item.productCode, s.quantity);
      await quoteLineEditor.calculate();
      await quoteLineEditor.quickSave();

      // Wait on the CONDITION — the new quantity is in the WHERE clause, because
      // the line already existed at quantity 1 and a poll for "the line exists"
      // is satisfied by that pre-edit row. Then assert on the record.
      const [line] = await sf.pollForRecords(
        'SELECT Id, SBQQ__NetTotal__c FROM SBQQ__QuoteLine__c ' +
          `WHERE SBQQ__Quote__c = '${escapeSoql(quoteId)}' ` +
          `AND SBQQ__ProductCode__c = '${escapeSoql(item.productCode)}' ` +
          `AND SBQQ__Quantity__c = ${s.quantity}`,
        { label: `${item.productCode} at quantity ${s.quantity}` }
      );
      expectMoney(
        line.SBQQ__NetTotal__c,
        requireNumber(s.expect.SBQQ__NetTotal__c, `scenarios.items "${s.name}" expect.SBQQ__NetTotal__c`, SOURCE),
        `${item.productCode} SBQQ__NetTotal__c`
      );

      // Spot-check the UI, so a rendering regression still gets caught.
      expectDisplayed(displayedPrices, item.productCode);
    }
  );
}
```

The signatures above were checked against the files on 2026-11-15. Through 1.17 this example called `quoteLineEditor.setQuantity(s.product, s.quantity)` and `quoteLineEditor.netTotal()`: the first is missing the group argument and addresses the line by name, and the second no longer exists. A spec copied from it would have failed at its first editor call.

### 3.5 Project Configurations - separate Playwright projects for Sandbox, UAT, and Developer Org

**Why for CPQ:** Each org has different data, endpoints, and sometimes different CPQ package versions. Playwright projects let one command target one org, and the environment drives which login URL and API version global setup uses.

**Location:** `src/config/env.js` and `playwright.config.js`

```javascript
// src/config/env.js
require('dotenv').config();

const ENVIRONMENTS = {
  developer: { loginUrl: 'https://login.salesforce.com', apiVersion: 'v61.0' },
  sandbox:   { loginUrl: 'https://test.salesforce.com',  apiVersion: 'v61.0' },
  uat:       { loginUrl: 'https://test.salesforce.com',  apiVersion: 'v61.0' },
};

const target = process.env.SF_ENV || 'developer';

module.exports = {
  target,
  ...ENVIRONMENTS[target],
  username: process.env.SF_USERNAME,
  consumerKey: process.env.SF_CONSUMER_KEY,
  jwtPrivateKey: resolveJwtPrivateKey(), // .certs/server.key locally, SF_JWT_PRIVATE_KEY in CI — see Section 3.2
};
```

The `SF_ENV` variable selects the org for both auth (global setup) and the matching Playwright project. Run with `--project=<env>` and set `SF_ENV` to the same value (the npm scripts in Section 3.13 pair them for you).

**The pairing is enforced by the config, not left to discipline.** `playwright.config.js` emits exactly one project, named for `SF_ENV`. Two failures made that necessary, and both were silent:

- Global setup authenticates against `SF_ENV` and writes one session. With all three projects defined, a bare `playwright test` ran every selected test **three times** — once per org project — against that single authenticated org. `test:pr`, `test:smoke`, `test:regression`, `test:serial` and `test:journey` all pass no `--project`, so all of them tripled their work and their org writes. A journey ran start to finish three times over.
- `--project=uat` with `SF_ENV` unset reported results under the name "uat" while actually driving the Developer org.

With one project emitted, a mismatch now fails immediately with `Project(s) "uat" not found. Available projects: "developer"`, which names the fix. Set `SF_ENV` and `--project` together, or set only `SF_ENV` and omit `--project` entirely.

**Browser selection is a second, independent dimension.** The `--project` flag is already the org selector, so the browser is chosen with a `BROWSER` environment variable that the config reads (see Section 4). All three browsers are installed. Chromium is the default for every suite and every CI run, and a user can override it per run for individual tests:

- Default (Chromium): `npx playwright test --project=sandbox`
- Firefox: `BROWSER=firefox npx playwright test --project=sandbox`
- WebKit: `BROWSER=webkit npx playwright test --project=sandbox`

Design note: browser is a variable rather than its own project so that `--project` stays reserved for the org. If you would rather select the browser with `--project=firefox` in the idiomatic Playwright style, the alternative is a cross-product of org-and-browser projects (`sandbox-chromium`, `sandbox-firefox`, and so on). That is more explicit but produces nine projects and pushes org back onto `SF_ENV` anyway, so this repo keeps the variable approach.

### 3.6 Test Retry - re-run flaky CPQ tests without failing the build

**Why for CPQ:** Lightning and the Visualforce QLE occasionally throw transient render or timing hiccups. Retry absorbs genuine infrastructure flakiness. It must not be used to paper over real pricing or approval defects, so keep the count low and investigate any test that only passes on retry.

**Location:** `playwright.config.js`
```javascript
retries: process.env.CI ? 2 : 1,
```

Combine with trace on first retry so you capture the failing run:
```javascript
use: { trace: 'on-first-retry' } // or 'retain-on-failure', see Section 3.11
```

**Journeys opt out: `retries: 0`.** A retry of a serial describe restarts the group at stage 1, and stage 1 resumes nothing — it seeds a fresh Opportunity and Quote and drives the whole editor again. So every mid-journey failure leaves a complete duplicate record tree in the org and spends another five minutes before it even reaches the stage that failed, twice over at the CI setting of 2. Genuine org slowness is already absorbed by the poll timeouts in each stage (Section 3.16), so a retry here buys duplicated data rather than a truer result. Set it on the describe, never by lowering the project-wide value:

```javascript
test.describe.configure({ mode: 'serial', retries: 0 });
```

### 3.7 Video Recording - capture browser video of CPQ failures

**Why for CPQ:** A recording of the QLE at the moment pricing goes wrong is often faster to diagnose than a stack trace. Retain video only on failure to keep artifacts small.

**Location:** `playwright.config.js`
```javascript
use: { video: 'retain-on-failure' }
```
Videos land in `test-results/` next to the failing test and are attached to the HTML and Allure reports automatically.

### 3.8 Parallel Test Runs - run quote, pricing, and approval suites simultaneously

**Why for CPQ:** The three suites are independent, so run them across workers to cut wall-clock time. Playwright collects tests from all selected projects and suites, then distributes them across the worker pool.

**Location:** `playwright.config.js`
```javascript
fullyParallel: true,
workers: process.env.CI ? 2 : 4,
```

Guardrails for CPQ data isolation:
- Each test seeds and tears down its own records through `CpqDataFactory`, so parallel workers never share state.
- If a scenario mutates shared org configuration (a Price Rule, an approval setting), mark it serial:
```javascript
test.describe.configure({ mode: 'serial' });
```

### 3.9 Tag Taxonomy - namespaced tags as the only way to slice the suite

**Why for CPQ:** A CPQ suite grows along several independent axes at once — what kind of test it is, which part of the product it covers, where in the quote-to-renewal lifecycle it sits, and how expensive it is to run. Flat tags (`@quote`, `@smoke`) collapse those axes into one namespace and stop composing the moment the suite grows past a handful of specs. Namespaced tags let CI select on one axis without knowing anything about the others.

**This taxonomy is an allowlist. `scripts/lint-tags.js` fails the build on anything outside it**, and runs in the same CI job as any other lint step. That matters more than it looks: a typo'd tag doesn't error, it just makes `--grep` match nothing, and the run goes green having tested nothing at all.

```
@type:smoke @type:regression @type:e2e @type:api @type:negative @type:journey
@domain:quote @domain:config @domain:pricing @domain:approvals
@domain:orders @domain:contracts @domain:amend @domain:renewal @domain:assets
@stage:quote @stage:order @stage:contract @stage:asset
@stage:renewal-forecast @stage:amendment @stage:renewal-quote @stage:renewal
@journey:subscription @journey:asset @journey:bundle
@risk:high @risk:medium @risk:low
@speed:fast @speed:slow
@persona:<name>
@serial @quota:heavy @flaky @wip @skip-de
@jira:<KEY-NNN>
```

**Rules:**

1. **Use Playwright's `tag` option, never a title suffix.** Title tags leak into reported test names, Allure history and trend charts, so a retag rewrites the test's identity and orphans its history.
2. Every test carries **at minimum one `@type:` and one `@domain:`**.
3. Journey stages additionally carry a **`@stage:`**.
4. `@skip-de` replaces the ad hoc `test.skip(process.env.SF_ENV === 'developer', ...)` pattern. **Filter it at the runner, not inside the test body** — `--grep-invert "@skip-de"` means the runner never loads the test, rather than loading it, spinning up fixtures and then skipping.

```javascript
// Correct: tags in the tag option, never in the title.
test('quote line group totals roll up to the quote',
  { tag: ['@type:regression', '@domain:quote', '@risk:high'] },
  async ({ cpqData, sf }) => { /* ... */ });

// A journey stage: type + domain + stage, plus the journey it belongs to.
test('activate the order',
  { tag: ['@type:journey', '@domain:orders', '@stage:order', '@journey:subscription', '@serial'] },
  async ({ cpqData, sf }) => { /* ... */ });

// Org-capability differences are a tag, not a runtime branch.
test('advanced approvals routing',
  { tag: ['@type:regression', '@domain:approvals', '@skip-de'] },
  async () => { /* ... */ });

// Describe-level tags apply to every test inside.
test.describe('Pricing rules', { tag: ['@domain:pricing'] }, () => { /* ... */ });

// Park a known-flaky test against a ticket.
test.fixme('discount schedule recalculation',
  { tag: ['@type:regression', '@domain:pricing', '@wip', '@jira:CPQ-142'] },
  async () => { /* ... */ });
```

**What the operational tags mean:** `@serial` — mutates shared org configuration, must not run concurrently. `@quota:heavy` — burns enough API calls or org resources to be excluded from the merge gate. `@flaky` — known-unstable, tracked, not yet fixed. `@wip` — incomplete, excluded from every scheduled run. `@skip-de` — depends on a feature the Developer org doesn't have.

Verify with `npm run lint:tags`.

### 3.10 CLI Arguments - run targeted CPQ tests without code changes

**Why for CPQ:** Engineers and pipelines need to run a slice on demand without editing config.

```bash
# One environment (project)
npx playwright test --project=sandbox

# One domain by tag
npx playwright test --grep "@domain:pricing"

# Everything except the expensive and unfinished
npx playwright test --grep-invert "@speed:slow|@quota:heavy|@wip"

# Compose axes with a lookahead — a second --grep REPLACES the first, it does
# not AND with it, which is the single easiest way to run the wrong slice.
npx playwright test --grep "(?=.*@domain:approvals)(?=.*@risk:high)"

# Combine env and domain
SF_ENV=uat npx playwright test --project=uat --grep "@domain:approvals"

# A single spec file
npx playwright test tests/journeys/subscription.spec.js

# By title substring
npx playwright test -g "volume discount"

# Headed and step-debug
npx playwright test --headed --debug

# Override worker count
npx playwright test --workers=6

# Default browser is Chromium. Select another browser per run:
BROWSER=firefox npx playwright test --grep "@domain:pricing" --project=sandbox
BROWSER=webkit  npx playwright test --grep "@type:smoke" --project=uat

# On Windows use cross-env for the inline variable:
npx cross-env BROWSER=firefox playwright test --grep "@type:smoke" --project=sandbox
```

### 3.11 HTML Report and Trace Viewer - built-in deep-dive debugging

**Why for CPQ:** The Trace Viewer replays the QLE action by action with DOM snapshots, network, and console, which is the fastest way to see why a calculate or save step failed.

**Location:** `playwright.config.js`
```javascript
reporter: [['html', { outputFolder: 'playwright-report', open: 'never' }]],
use: {
  trace: 'retain-on-failure',
  screenshot: 'only-on-failure',
},
```

```bash
# Open the last HTML report
npx playwright show-report

# Open a specific trace
npx playwright show-trace test-results/<path>/trace.zip
```

### 3.12 Allure Reporting - dashboards with history and trends

**Why for CPQ:** Allure adds trend charts, flaky-test tracking, severity, and rich step and attachment views across runs, which is useful for a suite that grows over releases.

**Location:** `playwright.config.js` reporter list, plus optional per-test metadata.

Install:
```bash
npm i -D allure-playwright allure-commandline
```

Reporter:
```javascript
reporter: [
  ['list'],
  ['html', { outputFolder: 'playwright-report', open: 'never' }],
  ['allure-playwright', { resultsDir: 'allure-results' }],
],
```

Add CPQ context to a test:
```javascript
const { allure } = require('allure-playwright');

test('volume discount tier', { tag: ['@type:regression', '@domain:pricing'] }, async ({ quoteLineEditor }) => {
  await allure.epic('CPQ');
  await allure.feature('Pricing');
  await allure.severity('critical');
  await allure.step('Calculate quote', async () => {
    await quoteLineEditor.calculate();
  });
});
```

Generate and view:
```bash
npx allure generate allure-results --clean -o allure-report
npx allure open allure-report
# or, for a quick local server:
npx allure serve allure-results
```

To keep history and trends across CI runs, restore the previous report's `history/` folder into `allure-results/history/` before generating (the CI examples in Section 3.14 upload `allure-results` as an artifact you can feed back in).

### 3.13 Custom package.json Scripts - one command per CPQ scenario

**Why for CPQ:** Short, memorable commands reduce mistakes and standardize how everyone and every pipeline runs the suites. `cross-env` keeps the env-var syntax working on Windows and Unix.

```bash
npm i -D cross-env
```

```json
{
  "scripts": {
    "test": "playwright test",
    "test:dev": "cross-env SF_ENV=developer playwright test --project=developer",
    "test:sandbox": "cross-env SF_ENV=sandbox playwright test --project=sandbox",
    "test:uat": "cross-env SF_ENV=uat playwright test --project=uat",

    "test:pr": "playwright test --grep-invert \"@type:journey|@quota:heavy|@wip|@skip-de\"",
    "test:smoke": "playwright test --grep \"@type:smoke\" --grep-invert \"@wip|@skip-de\"",
    "test:regression": "playwright test --grep \"@type:regression\" --grep-invert \"@quota:heavy|@wip|@skip-de\"",
    "test:journey": "playwright test tests/journeys --workers=1",
    "test:parallel": "node scripts/run-parallel.js",
    "test:serial": "playwright test --grep \"@serial\" --workers=1",
    "test:keep-data": "cross-env CPQ_SKIP_CLEANUP=1 playwright test",

    "lint:tags": "node scripts/lint-tags.js",
    "ledger:merge": "node scripts/merge-ledger.js",
    "cleanup:e2e": "node scripts/cleanup-e2e-data.js",
    "extract:contract": "node scripts/extract-contract.js",

    "test:chromium": "cross-env BROWSER=chromium playwright test",
    "test:firefox": "cross-env BROWSER=firefox playwright test",
    "test:webkit": "cross-env BROWSER=webkit playwright test",

    "test:headed": "playwright test --headed",
    "test:debug": "playwright test --debug",

    "report": "playwright show-report",
    "trace": "playwright show-trace",

    "allure:generate": "allure generate allure-results --clean -o allure-report",
    "allure:ci": "node scripts/prepare-allure.js && allure generate allure-results --clean -o allure-report",
    "allure:open": "allure open allure-report",
    "allure:serve": "allure serve allure-results",

    "generate:jwt-cert": "node scripts/generate-jwt-cert.js"
  }
}
```

Notes on the non-obvious ones:

- **`test:pr`** is the merge gate: everything except journeys, quota-heavy tests, work in progress, and tests that need features the Developer org lacks.
- **`test:journey`** pins `--workers=1`. That is not a performance setting — a journey's stages hand state to each other through `artifacts/state/` and must run in order, in one worker.
- **`test:parallel`** runs the **whole suite** concurrently as **one Playwright process per lane**, and finishes in the time of the slowest lane rather than the sum. Lanes are **derived from the `tests/` tree** — one per immediate subdirectory, with two documented overrides — so a spec added to an existing folder joins that lane automatically and a new folder becomes its own lane. A coverage guard aborts the run naming any spec no lane claims. Deliberately not a single `playwright test --workers=N`: the two journey specs are not independent (stages 5-7 read the state file stages 1-4 write, and share a `STATE_KEY`), Playwright's serial mode only orders tests *within* a file, and nothing can pin two files to one worker in order — so a free worker would start the renewal spec before the lifecycle spec had written its state. Lanes are selected by path, not by tag, because no tag expression names the lanes this suite actually has. `--lanes=smartwatch,solar` narrows the run to the two configurator lanes for a ~10-minute loop; `--print-lanes` shows the mapping without authenticating; `--max-concurrent=<n>` caps how many lanes run at once (default 3). An unknown lane name fails loudly rather than running nothing. See Section 3.18.
- **`test:keep-data`** sets `CPQ_SKIP_CLEANUP=1`, which turns `CpqDataFactory.cleanup()` into a report of what it *would* have deleted. Use it when a quote prices wrong and the records that produced it need to survive long enough to open in the org. The scheduled sweeper reclaims them later.
- **`cleanup:e2e`** is dry-run by default. Deleting requires `npm run cleanup:e2e -- --confirm`.
- **`extract:contract`** is a read-only reference tool, not part of any run: `npm run extract:contract -- 00000100` writes `data/contract-00000100-extract.xlsx` holding every Contract and `SBQQ__Subscription__c` field with its describe metadata (type, createable, updateable, required-on-create, picklist values) beside the live value. It exists because seeding a contract through the API means knowing which of ~160 fields CPQ actually populates and which the API will accept, and a page layout shows neither. It authenticates on its own rather than reading `.auth/sf-session.json`, so it works without a preceding test run. `--out=<file>` and `--subscriptions-only` are the only flags.

- **`allure:ci`** is what the nightly `publish` job runs, and the one to use locally when the report has to match the published one. `scripts/prepare-allure.js` runs first and does two things `allure generate` will not: it exits non-zero when `allure-results/` holds no `*-result.json`, because generating from an empty result set produces a valid report with zero tests in it and deploys that over the last good one; and it seeds `allure-results/history/` from `.allure-history/` so the trend carries forward.
- **`generate:jwt-cert`** is the one-time key-pair bootstrap from Section 1. It is not part of any run.

`test`, `test:pr`, and the suite scripts all run on Chromium (the default). The browser scripts layer on top of any filter through npm's `--` passthrough, for example `npm run test:firefox -- --grep "@type:smoke" --project=sandbox`.

### 3.14 CI/CD Integration - Jenkins, Azure, GitHub Actions

**Why for CPQ:** The suite should run on every merge and on demand against a chosen org, with reports published and secrets injected from the platform vault, never from the repo.

Common rules across all three:
- Secrets (`SF_USERNAME`, `SF_CONSUMER_KEY`, `SF_JWT_PRIVATE_KEY`) come from the platform secret store. `SF_JWT_PRIVATE_KEY` holds the PEM content of `.certs/server.key` (Section 3.2) — never the file itself.
- `SF_ENV` is a pipeline parameter. Both GitHub workflows default it to `developer`, because the Developer org is the only one with a Connected App wired up. The Jenkins and Azure templates below default to `sandbox`; set it to an org that exists when copying one.
- **`npm run lint:tags` gates the test jobs.** A typo'd tag makes a `--grep` slice match zero tests and pass green, so it has to fail before anything else runs.
- **Slices are tag selectors, not folders.** The merge gate runs a matrix over `@domain:` groupings, so a test moves between slices by changing its tags rather than by being moved on disk.
- **Journeys never run on the PR trigger.** Every PR slice carries `--grep-invert "@type:journey|@quota:heavy|@wip|@skip-de"`. Journeys run in the nightly full suite, as the `journeys` lane of `npm run test:parallel`, which the runner pins to one worker (Section 3.18).
- **The sweeper is its own scheduled job, never chained to a test job.** Data gets left behind exactly when a run crashes, so a cleanup step that only runs after a passing test job is a cleanup step that never runs when it is needed. See Section 3.17.
- Browser defaults to Chromium (`BROWSER` is unset). For cross-browser coverage, add `BROWSER` to the matrix (`[chromium, firefox, webkit]`) and pass it to the test step; keep it Chromium-only for the fast merge gate and run the full matrix on a schedule.
- HTML report, traces, videos, `allure-results`, and `artifacts/ledger/` are published as artifacts.

**GitHub Actions:**
```yaml
# .github/workflows/playwright.yml (comments stripped — the file explains each choice)
name: CPQ E2E Tests
on:
  push:
    branches: [ main ]
  pull_request:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [developer, sandbox, uat]
        default: developer

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint:tags

  cpq:
    needs: lint
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - slice: smoke
            select: '--grep "@type:smoke"'
          - slice: quote-config
            select: '--grep "@domain:quote|@domain:config"'
          - slice: pricing-approvals
            select: '--grep "@domain:pricing|@domain:approvals"'
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Run ${{ matrix.slice }} slice
        env:
          SF_ENV: ${{ github.event.inputs.environment || 'developer' }}
          SF_USERNAME: ${{ secrets.SF_USERNAME }}
          SF_CONSUMER_KEY: ${{ secrets.SF_CONSUMER_KEY }}
          SF_JWT_PRIVATE_KEY: ${{ secrets.SF_JWT_PRIVATE_KEY }}
        run: npx playwright test ${{ matrix.select }} --grep-invert "@type:journey|@quota:heavy|@wip|@skip-de"
      - uses: actions/upload-artifact@v7
        if: ${{ !cancelled() }}
        with:
          name: report-${{ matrix.slice }}
          path: |
            playwright-report/
            allure-results/
            artifacts/ledger/
          retention-days: 14
```

**The matrix has three slices, and the two that are missing are missing on purpose.** `order-contract` and `amend-renewal-assets` were deleted in 1.15: their domains exist only on journey stages, every PR slice inverts `@type:journey`, so they matched zero tests and failed every pull request. Do not add them back until a non-journey test carries one of those domains. `npm run lint:tags` parses this matrix out of the YAML and fails if any slice matches nothing or any gated test is claimed by none, so run it after every edit to this file.

**GitHub Actions — nightly (`.github/workflows/nightly.yml`):** three jobs. `suite` runs `npm run test:parallel` — every lane, not only the journeys — on the 23:00 UTC schedule. `publish` needs `suite`, runs whether or not it passed, and deploys the Allure report to GitHub Pages through `npm run allure:ci`; it touches no org and holds no Salesforce secret. `sweep` runs `npm run cleanup:e2e -- --confirm` on a separate 01:00 UTC schedule and does not depend on `suite`. The gap keeps the sweep from racing a suite that is still writing records, and the independence is what makes the sweep useful — it must run whether or not the suite passed. A manual dispatch runs `suite` and `publish`, and runs `sweep` only when its `run_sweep` input is ticked.

**Jenkins (a template — there is no `ci/Jenkinsfile` in this repository):**
```groovy
// ci/Jenkinsfile
pipeline {
  agent any
  parameters {
    choice(name: 'SF_ENV', choices: ['sandbox', 'uat', 'developer'], description: 'Target org')
    choice(name: 'SLICE', choices: ['pr', 'smoke', 'regression', 'journey'], description: 'Which slice to run')
  }
  options { timeout(time: 120, unit: 'MINUTES') }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install') {
      steps {
        sh 'npm ci'
        sh 'npx playwright install --with-deps chromium'
      }
    }
    // Fails fast on a tag outside the Section 3.9 taxonomy, before any org
    // time is spent on a slice that might silently match nothing.
    stage('Lint tags') { steps { sh 'npm run lint:tags' } }
    stage('Test') {
      steps {
        withCredentials([
          string(credentialsId: 'sf-username',         variable: 'SF_USERNAME'),
          string(credentialsId: 'sf-consumer-key',     variable: 'SF_CONSUMER_KEY'),
          string(credentialsId: 'sf-jwt-private-key',  variable: 'SF_JWT_PRIVATE_KEY')
        ]) {
          // The npm scripts own the tag selectors, so the pipeline never
          // hand-rolls a --grep that could drift from package.json.
          sh '''
            export SF_ENV=$SF_ENV
            npm run test:$SLICE -- --project=$SF_ENV
          '''
        }
      }
    }
  }
  post {
    always {
      publishHTML(target: [
        reportDir: 'playwright-report', reportFiles: 'index.html',
        reportName: 'Playwright Report', keepAll: true, allowMissing: true
      ])
      allure includeProperties: false, results: [[path: 'allure-results']]
      archiveArtifacts artifacts: 'test-results/**', allowEmptyArchive: true
    }
  }
}
```
(The `allure` step needs the Allure Jenkins plugin. The `publishHTML` step needs the HTML Publisher plugin.)

**Azure DevOps (a template — there is no `ci/azure-pipelines.yml` in this repository):**
```yaml
# ci/azure-pipelines.yml
trigger:
  branches: { include: [ main ] }

parameters:
  - name: environment
    type: string
    default: sandbox
    values: [developer, sandbox, uat]

pool:
  vmImage: ubuntu-latest

strategy:
  matrix:
    smoke:                { SELECT: '@type:smoke' }
    quote-config:         { SELECT: '@domain:quote|@domain:config' }
    pricing-approvals:    { SELECT: '@domain:pricing|@domain:approvals' }

steps:
  - task: NodeTool@0
    inputs: { versionSpec: '20.x' }
  - script: npm ci
    displayName: Install dependencies
  - script: npm run lint:tags
    displayName: Lint tags
  - script: npx playwright install --with-deps chromium
    displayName: Install browsers
  - script: npx playwright test --grep "$(SELECT)" --grep-invert "@type:journey|@quota:heavy|@wip|@skip-de"
    displayName: Run $(SELECT) slice
    env:
      SF_ENV: ${{ parameters.environment }}
      SF_USERNAME: $(SF_USERNAME)
      SF_CONSUMER_KEY: $(SF_CONSUMER_KEY)
      SF_JWT_PRIVATE_KEY: $(SF_JWT_PRIVATE_KEY)
  - task: PublishPipelineArtifact@1
    condition: always()
    inputs:
      targetPath: playwright-report
      artifact: report-$(Agent.JobName)
  - task: PublishPipelineArtifact@1
    condition: always()
    inputs:
      targetPath: allure-results
      artifact: allure-$(Agent.JobName)
```
(Store the `SF_*` secrets as secret pipeline variables or in a linked variable group, not in the YAML.)

### 3.15 Flows Layer - business transitions above the page objects

**Why for CPQ:** CPQ's real behavior lives in transitions, not screens. "Quote becomes an Order", "Order becomes a Contract", "Contract renews" each span several screens, wait on asynchronous platform work, and are only actually complete once the resulting records exist. A page object cannot express that — it knows one screen. Put it in a spec and every spec that needs the same transition reimplements the same waits.

A **flow** is a business transition: several page objects, plus polling for the org's async work, plus an API assertion that the transition landed.

**Location:** `src/flows/`, re-exported from `src/flows/index.js`.

**Layering, one direction only:**

```
tests/  ->  src/flows/  ->  src/pages/  +  src/api/  +  src/utils/
```

**Nothing in `src/pages/` may require anything from `src/flows/`.** A page class knows how to click things on one screen and nothing about why.

```javascript
// src/flows/createQuoteWithGroups.js (abridged — see the file for the real thing)
const { pollForRecords, escapeSoql } = require('../utils/waitForAsync');

async function createQuoteWithGroups({ cpqData, sf }, { accountName, opportunityName, closeDate }) {
  // Accounts are looked up, never created: this suite quotes against the org's
  // pre-existing sample accounts, and the sweeper may not touch Accounts at all.
  const [account] = await sf.query(
    `SELECT Id, Name FROM Account WHERE Name = '${escapeSoql(accountName)}' LIMIT 1`
  );
  cpqData.registerExisting('Account', account.Id, { name: account.Name });

  const opportunityId = await cpqData.opportunity(account.Id, { name: opportunityName, closeDate });
  const quoteId = await cpqData.quote(opportunityId, account.Id, {
    SBQQ__LineItemsGrouped__c: true,
    SBQQ__Primary__c: false,
  });

  // The groups do not exist when the Quote insert returns — a record-triggered
  // Flow creates them. Anything that navigates straight to the QLE here is
  // racing the platform.
  const groups = await pollForRecords(sf, `... WHERE SBQQ__Quote__c = '${quoteId}'`, { expect: 2 });
  for (const group of groups) {
    cpqData.track('SBQQ__QuoteLineGroup__c', group.Id, { name: group.Name, parentId: quoteId });
  }
  return { quoteId, groups };
}
```

**Flows arrive with the scenarios that need them.** Do not scaffold empty `quoteToOrder.js` / `orderToContract.js` files ahead of time — an empty flow is a promise the framework can't keep.

### 3.16 Waiting on Async Work and the `sf` Fixture - assert against the data model

**Why for CPQ:** Most of what CPQ does after a click happens off the request thread — record-triggered Flows, queueable Apex, CPQ's own calculation jobs. The DOM settles long before the data does. Two pieces of the framework exist for this.

**`src/utils/waitForAsync.js` — poll the API, never the UI.**

```javascript
const { pollForRecords, pollForRecord, pollForFieldValue } = require('../src/utils/waitForAsync');

// Wait for a Flow to create records.
const groups = await sf.pollForRecords(soql, { expect: 2, timeout: 120_000 });

// Wait for a flag to flip.
await sf.pollForFieldValue('SBQQ__Quote__c', quoteId, 'SBQQ__Primary__c', true);
```

Three deliberate choices, each earned from a class of failure that is otherwise unreadable:

1. **Every iteration logs elapsed milliseconds.** A degrading org then shows up as a visible climb in the run output rather than surfacing weeks later as an "intermittent" timeout nobody can reproduce.
2. **On timeout, `AsyncApexJob` is queried for `Status IN ('Failed','Aborted')` and `ExtendedStatus` is included in the thrown error.** A real Apex exception beats a generic timeout every time.
3. **The error message includes the full SOQL.** A mistyped field name returns zero rows and is otherwise indistinguishable from a slow job.

**The `sf` fixture — read-only API access, worker-scoped.**

`sf` exposes `query(soql)`, `record(sobject, id, fields)`, and the three polling helpers bound to a client. It is **read-only by contract**: no `create`, no `update`, no `remove`. Writes go through `cpqData` so they land in the ledger and get torn down.

It is worker-scoped, not test-scoped, because a serial journey walks several stages through one worker and rebuilding the HTTP request context per stage burns API calls for nothing.

### 3.17 Run Ledger, Record Stamping, and the Data Sweeper

**Why for CPQ:** Per-test cleanup handles the normal case and misses the case that matters. Teardown gets skipped exactly when a run crashes, and a crashed run is exactly when data gets left behind. In an org that also holds real configuration, that residue accumulates until someone deletes it by hand — and deleting CPQ records by hand is how price rules go missing.

Three pieces, in order.

**1. Stamping (`src/utils/runContext.js`).** Every run gets a `runId` — `E2E-<yyyymmdd>-<hhmmss>-<4 random chars>` — and every record created with a Description field is stamped:

```
E2E | run=<runId> | env=<SF_ENV> | spec=<file> | test=<title> | created=<ISO8601>
```

Truncated to 255 characters, because `Order.Description` and several others are 255-char text areas rather than long text areas.

`CpqDataFactory` maintains an **explicit map** of which sObjects have a Description field (`Account`, `Opportunity`, `Order`, `Asset`, `Contract`). Never guess a field name here: an unknown field does not degrade gracefully, it makes the whole create fail with `INVALID_FIELD`. `SBQQ__Quote__c`, `SBQQ__QuoteLine__c`, `SBQQ__QuoteLineGroup__c` and `SBQQ__Subscription__c` have no standard Description, so they are found through the ledger and, failing that, by **descending** from a marked record (Section 3.17's third candidate source).

`runContext.js` also carries journey continuity: `saveState(key, obj)` / `loadState(key)` write `artifacts/state/<key>.json`, and `resumeGuard(stage, orderedStages)` returns true for stages before `RESUME_FROM`, for use in `test.skip()`.

**2. The ledger (`src/utils/ledger.js` + `scripts/merge-ledger.js`), two-phase because of concurrency.** Several workers appending to one `.xlsx` will corrupt it — a workbook is a zip container that has to be rewritten wholesale.

- **At runtime**, each worker appends JSONL to `artifacts/ledger/<runId>-<workerIndex>.jsonl`. Single-line appends are safe across processes.
- **At teardown**, `scripts/merge-ledger.js` merges every shard into `data/e2e-run-ledger.xlsx` and deletes the shards it consumed. Also available as `npm run ledger:merge`.

The workbook is **gitignored**. It is a binary that changes on every run, so tracking it would mean a merge conflict on every branch. Nothing depends on its history: the sweeper reads the current workbook plus any unmerged shards, and falls back to the SOQL marker net for records older than that. On CI it is published as a build artifact instead.

Columns: `runId`, `runStartedAt`, `env`, `specFile`, `testTitle`, `stage`, `sobject`, `recordId`, `recordName`, `parentId`, `createdAt`, `sweepEligible`. A second `Notes` sheet documents them for anyone opening the file in Excel; `loadExcel()` reads the first sheet, so a trailing Notes sheet is invisible to readers.

**`sweepEligible` is the safety switch.** True only for records the suite created. False for anything resolved by lookup (`cpqData.registerExisting()`), so the sweeper can never touch a record the suite did not make.

**3. The sweeper (`scripts/cleanup-e2e-data.js`) — standalone and scheduled. Never called from `afterAll` or `globalTeardown`.** That is the entire point: a cleanup that only runs when the suite exits cleanly cleans up only the data that was already cleaned up.

- **Retention** is `RETENTION_DAYS`, default **3**. Journey stages retain their records past teardown (they hand them to the next stage), so the sweeper is what eventually reclaims them.
- **Allowlist, exhaustive:** `OpportunityLineItem`, `Asset`, `Contract`, `OrderItem`, `Order`, `SBQQ__QuoteLine__c`, `SBQQ__QuoteLineGroup__c`, `SBQQ__Quote__c`, `SBQQ__Subscription__c`, `Opportunity`. That list is also the deletion order — children strictly before parents, **except `SBQQ__Subscription__c`, which sits after the quotes rather than where parentage would put it.** An amendment or renewal quote line points back at the subscription it revises, so a subscription deleted first is refused with "associated with the following quote lines". Measured 2026-08-28, 1.17.
- **Denylist, never touched:** `Product2`, `PricebookEntry`, `Pricebook2`, the `SBQQ__PriceRule__c` / `SBQQ__PriceAction__c` / `SBQQ__PriceCondition__c` / `SBQQ__ProductRule__c` / `SBQQ__ErrorCondition__c` / `SBQQ__ProductAction__c` / `SBQQ__ConfigurationAttribute__c` / `SBQQ__ProductOption__c` / `SBQQ__DiscountSchedule__c` configuration objects, `Flow`/`FlowDefinition`, and **all `Account` records**. The script throws at startup if the two lists ever overlap.
- **Selection: three independent sources**, none of which gets in on provenance alone — every candidate is re-verified against the org (its own marker, or a marked ancestor) before it can be deleted.
  1. **Ledger** — rows that are `sweepEligible` and past retention.
  2. **SOQL net** — records of a *stampable* type carrying the `E2E-` marker in Description, for rows lost when a run crashed before merge.
  3. **Ancestry** — allowlisted children of a record either of the above found, reached by descending the lookup map in `CHILD_LOOKUP` (`Opportunity` → `SBQQ__Quote__c` / `OpportunityLineItem`, `Contract` → `SBQQ__Subscription__c`, `Order` → `OrderItem`, `SBQQ__Quote__c` → its lines and groups).

  **The third source is what makes a scheduled CI sweep work at all, and it is not a redundancy.** A marker lives in a Description field, so the SOQL net can only ever find the five stampable objects; `SBQQ__Quote__c` and `SBQQ__Subscription__c` have no Description *and* are not master-detail children of anything stampable, so they were previously reachable **only** through a ledger row. A CI sweep never has one — `data/e2e-run-ledger.xlsx` is gitignored, and the job that writes it is a different job on a different checkout from the job that sweeps, so `Read 0 ledger row(s)` is the permanent steady state there, not a symptom. Measured on the Developer org 2026-08-03: with the ledger hidden, the plan went from 14 top-level records to the same 25 the ledger-backed run produces, the 11 additions being 7 subscriptions and 4 quotes, which in turn bring 21 quote lines and 2 groups by cascade.

  Descending was chosen over shipping the ledger artifact between the two nightly jobs because it keeps them independent — which is the whole reason the sweep is a separate job (see the top of `nightly.yml`) — and does not depend on artifact retention.

  **Two safety rules the descent has to respect.** Its targets are checked against the allowlist and denylist at startup (`assertDescentIsAllowlisted`), because a typo in the lookup map widens what the sweeper can *reach* without touching either list, and would otherwise surface as a deletion. And a descent-sourced candidate whose walk back up cannot confirm a marker is **rejected**, never admitted: it has no ledger row behind it, so a failed ancestor query must not be allowed to widen the sweep.
- **Dry-run by default.** Deleting requires an explicit `--confirm`. A sweeper that deletes on its first accidental run is a bad day.

**A DELETE IS A SOFT DELETE, AND A SOFT-DELETED RECORD STILL COSTS STORAGE.** Salesforce's REST `DELETE` moves the record to the Recycle Bin, where it sits for 15 days still counted against the org's data storage. So `--confirm` also **purges the bin**, through SOAP `emptyRecycleBin` — REST has no equivalent, and Bulk API hard delete needs a profile permission this org's integration user lacks. Allowlist-only, `--no-purge` opts out.

Without that pass the sweep frees no storage at all, and neither does a green run: per-test `CpqDataFactory.cleanup()` fills the bin on **every** passing test.

**The purge does NOT inherit `--retention-days`.** Retention protects *live* records from early reclamation; a record already in the bin has passed that gate, so re-applying the same age test downstream of a decision already made frees nothing and excludes precisely the recent bulk filling the bin. Purge age is its own axis, defaulting to **0** — every soft-deleted allowlisted record — with `--purge-retention-days=N` for an org that wants an undo window.

**And a fourth pass, `HOUSEKEEPING`, for records the PACKAGE writes rather than the suite.** Currently one object: `SBQQ__RecordJob__c`, CPQ's async-job receipt, one row per queued calculation or contracting job, written by CPQ and never removed. On this org it was **the single largest consumer of storage** — bigger than everything the suite creates, several times over (see 1.17).

It is deliberately **not** an eleventh entry in the allowlist. Every allowlisted object is verified by marker or ancestry before deletion because the suite created it; this one fails all of those tests — the package creates it, so there is no Description to stamp, no ledger row, and no lookup back to a marked record. Folding it in would mean weakening `verifyCandidates` for one object and quietly weakening it for the other ten. Its own list, its own age gate (`--retention-days`, and here the age gate is the *only* protection), its own reporting, `--no-housekeeping` to skip.

**Four platform traps it handles, which are otherwise a pile of unactionable `DELETE_FAILED` responses:**

1. **A primary, synced quote cannot be deleted.** Set `SBQQ__Primary__c = false` on the quote and clear `Opportunity.SyncedQuoteId` first.
2. **Activated Orders and Contracts cannot be deleted** — and an activated Order's OrderItems cannot be touched either. Revert `Status` to `Draft` before any delete in that tree.
3. **A CONTRACTED Order cannot be reverted to `Draft` AT ALL while its Contract exists** ("Contracted order or order products cannot be deactivated"), so trap 2 is unreachable for it in a single pre-delete pass. Failed deletes get a **second pass** that re-unblocks after the plan has drained — by which point `Contract` has already been deleted and the revert succeeds. A retry rather than a re-ordering, because the dependency resolves as the plan drains and nobody has to enumerate which blocker clears which.
4. **Children before parents,** matching the reverse-order principle in `CpqDataFactory.cleanup()` — but the **purge walks the same list backwards**, parents first, because purging a parent from the bin takes its cascade-deleted children with it.

```bash
npm run cleanup:e2e                          # dry run — plan + purge count, changes nothing
npm run cleanup:e2e -- --confirm             # execute, including the Recycle Bin purge
npm run cleanup:e2e -- --confirm --no-purge  # delete, but leave the bin alone
npm run cleanup:e2e -- --confirm --retention-days=3
```

### 3.18 Lane Parallelism - the whole suite, one process per lane

**What it is:** `npm run test:parallel` (`scripts/run-parallel.js`) runs the **entire** suite as one Playwright process per lane, at most `--max-concurrent` at a time, and reports in the time of the slowest schedule rather than the sum.

**Why for CPQ:** these scenarios are long — the solar configurator takes 8.1 minutes, the smartwatch configurator 3.8, the subscription journey considerably more — and they are genuinely independent, because each seeds its own records and every assertion is scoped by the Id of something it created. Running them one after another spends the sum for no reason.

#### Lanes are derived, not listed

Every immediate subdirectory of `tests/` becomes a lane. `LANE_OVERRIDES` in `scripts/run-parallel.js` is the only exception, and each entry states its reason:

```js
const LANE_OVERRIDES = {
  // SPLIT: two independent scenarios that happen to share a folder. One lane
  // would serialise ~16 minutes that has no reason to be sequential.
  config: [
    { name: 'smartwatch', paths: ['tests/config/smartwatch-attributes.spec.js'], estimateMin: 8 },
    { name: 'solar',      paths: ['tests/config/solar-bundle-configuration.spec.js'], estimateMin: 8 },
  ],
  // NOT SPLIT, and pinned to one worker: these two files are the SAME scenario.
  journeys: [{ name: 'journeys', paths: ['tests/journeys'], workers: 1, estimateMin: 20 }],
};
```

**Derivation replaced a hand-written list, and the reason is a defect that had already happened.** The previous version named three scenarios explicitly, covering 4 spec files. `tests/pricing/` (7 files), `tests/pricing-methods/` (5) and `tests/quote/` (1) were added in 1.10 through 1.12 and never added to the list — so `npm run test:parallel` ran **4 of 17 spec files and exited 0**. Nothing reported the gap, and the command got *faster* as coverage dropped, which reads like good news. A hand-maintained list of what to run is a list that eventually disagrees with what exists, and it fails GREEN.

`estimateMin` orders the start queue longest-first and is used for **nothing else** — never assert on it. A wrong estimate costs wall clock, never a wrong result. Lanes without one get a rough per-spec figure.

#### The coverage guard

Every spec `listSpecs()` finds must be claimed by **exactly one** lane. A spec no lane claims aborts the run naming the file; so does a spec two lanes claim, which would otherwise run twice against one org.

`listSpecs()` is **imported from `scripts/lint-tags.js`**, not reimplemented. Two walkers would be two definitions of "what counts as a spec", and the first time they disagreed the result would be a spec the lint checked but no lane ran — silently, which is the whole failure class this section exists to close.

The guard runs against the **full** lane table even under `--lanes`, because a coverage hole is a property of the repo rather than of one invocation. `--print-lanes` prints the resolved table, each lane's files and the coverage result, then exits **without authenticating** — that is how the mapping gets reviewed without paying for a run or touching the org.

#### Concurrency is capped

`--max-concurrent=<n>`, default **3**. Lanes beyond the cap queue, longest first.

The cap exists because the scarce resource is the **org**, not the machine. Every lane is another browser driving another Quote Line Editor against one Developer org and one API limit, and 1.10 measured two concurrent QLE cold loads already timing out at 180s and passing on retry. Launching six lanes at once would make that the normal case and spend the retry budget on self-inflicted contention — exactly what Section 3.6 says retries are NOT for. Each lane also defaults to `--workers=1` for the same reason, so total concurrent browsers is one number to reason about rather than a product of two.

#### Why it is not just `playwright test --workers=N`

That is the obvious approach and it is silently wrong. Playwright's `--workers` distributes *tests*, and `test.describe.configure({ mode: 'serial' })` only orders tests **within one file** — there is no way to pin two files to one worker in a given order. But `tests/journeys/subscription-renewal.spec.js` (stages 5-7) reads the `artifacts/state/` file that `subscription-lifecycle.spec.js` (stages 1-4) writes, the two share a `STATE_KEY`, and renewal's freshness guard rejects state from a different run. With several spec files and several workers, a free worker starts renewal while lifecycle is still running and stage 5 fails on a state file that does not exist yet.

So the unit of parallelism is the **lane**, not the file, and each gets its own process. The journeys lane runs the whole folder with `--workers=1` internally, exactly as `test:journey` does, which is what keeps stages 1-7 ordered.

**Lanes are selected by path, not by tag.** `tests/config/` and `tests/pricing/` are both `@type:regression` and the journeys are `@type:journey`, so no tag expression names the lanes this suite actually has — and a `--grep` that later matched a new spec would silently change what runs concurrently.

**Three things must be serialised, and each was a real hazard rather than a precaution:**

1. **Authentication.** Every Playwright invocation runs `globalSetup`, which writes `.auth/sf-session.json` and `.auth/session.json`. Three processes rewriting those while their siblings read them is a torn-JSON race that fails a whole lane for a reason unrelated to the test. The runner authenticates **once** up front; children skip it via `CPQ_REUSE_SESSION=1`, and only when both files are actually present, so the flag can never leave a run without a session.
2. **The ledger merge.** `mergeLedger()` reads **every** shard in `artifacts/ledger/` — not just its own run's — and deletes the ones it consumes. The first lane to finish would therefore fold the other lanes' in-progress rows into the workbook and delete their shards out from under them. Children skip it via `CPQ_SKIP_LEDGER_MERGE=1` and the runner merges once, after the last lane exits. This is what keeps Section 3.17's "exactly one writer" guarantee true once there is more than one process.
3. **Output directories.** The HTML reporter and the per-test artifact folder are single paths in `playwright.config.js`, so each lane is given its own (`playwright-report/<lane>`, `test-results/<lane>`). `allure-results/` is deliberately **not** split: `allure-playwright` writes one uniquely-named file per test, so concurrent writes are safe and keeping them together is what lets one `npm run allure:generate` cover the whole run.

   **The JSON reporter joins this list, through the same mechanism.** `playwright.config.js` reads its path from `process.env.CPQ_JSON_REPORT` (defaulting to `artifacts/last-run.json`), and the runner sets `CPQ_JSON_REPORT=artifacts/last-run-<lane>.json` per child. The env indirection is not stylistic: a hardcoded path would make every concurrent lane write one file, and the last finisher would be the only survivor — the identical race the two directories above already close. The runner reads those files back to print each lane's passed/failed/flaky/skipped counts, but the **exit code** is what decides pass or fail, so a lane that died before writing a report still reports correctly and merely says less.

**Each lane gets its own run id, assigned by the parent.** Shards are named `<runId>-<workerIndex>.jsonl`, so a shared id would point every lane at one filename and have them append concurrently — hence distinct ids, and the ledger shows the command as one run per lane, which is what it is. They are assigned by the runner rather than minted by each child so the runner **knows which shards are its own**: `mergeLedger()` otherwise consumes and deletes every shard in `artifacts/ledger/` regardless of who wrote it, so an unscoped merge here would swallow the in-progress rows of any other Playwright run happening at the same time — the parent-side twin of hazard 2. Scoping also makes the merge a natural no-op for invocations that ran no tests (`--list`), which previously still triggered a full unscoped merge, and it leaves anything a crashed run left behind for `npm run ledger:merge`, whose job that actually is. `readShards({ runIds })` and `mergeLedger({ runIds })` take the filter; omitting it keeps the original take-everything behaviour that globalTeardown and the standalone script rely on.

**Selecting lanes.** `--lanes` restricts the run; omitting it runs all of them. The journeys lane is the long pole and cannot be made faster — it is one record lineage, strictly sequential, and stages 1 and 6 alone are 71% of its time — so *selection* is the lever that buys a fast loop without touching a passing journey.

An unknown lane name is a **hard error**, and so is `--lanes` with no value. A selector that matches nothing and exits 0 is the same silent-green failure Section 3.9 describes for a mistyped tag: the run reports success having tested nothing. The error names the bad input and lists the valid lanes, and it fires *before* the runner authenticates, so a typo never costs a round trip to Salesforce. Lane order and duplicates are normalised to the declaration order, so `--lanes solar,smartwatch` and `--lanes smartwatch,solar,solar` produce identical, comparable runs.

```bash
npm run test:parallel                                # the WHOLE suite, 3 lanes at a time
npm run test:parallel -- --print-lanes               # the mapping + coverage check, no run, no auth
npm run test:parallel -- --lanes=smartwatch,solar    # just the configurators — ~10m fast loop
npm run test:parallel -- --lanes=journeys            # one lane
npm run test:parallel -- --max-concurrent=2          # gentler on the org
SF_ENV=sandbox npm run test:parallel                 # the lanes follow SF_ENV and pass --project themselves
npm run test:parallel -- --lanes=solar --headed      # other arguments are forwarded to every lane
```

The runner exits non-zero if **any** lane failed, and prints a per-lane pass/fail summary with each lane's duration, its test counts, and the wall clock.

### 3.19 Run Evidence - a screenshot per documented validation point

**Why for CPQ:** A pricing suite is often run to produce something a human has to review — a badge submission, a UAT sign-off, a "show me the rule fired" from an admin. The record assertions are what prove correctness, but they leave nothing anyone can look at. Evidence screenshots close that gap without weakening the assertions, because they are never asserted on.

**Location:** `src/utils/evidence.js`, `artifacts/evidence/` (gitignored).

```javascript
const { captureEvidence } = require('../../src/utils/evidence');

// Element-scoped: a full-page shot of the QLE is mostly Lightning chrome and
// the price columns come out unreadable.
await captureEvidence(quoteLineEditor.lineTable(null), testInfo, '03-netbook-list-price-400');

// A Page works too, for surfaces with no single meaningful element.
await captureEvidence(page, testInfo, '01-selection-NETBOOK');
```

Five rules, each earned from a way this goes wrong:

1. **These are evidence artifacts, not visual baselines.** Never `toHaveScreenshot()`, never a comparison. A pixel diff on a Lightning page fails on font rendering and says nothing about pricing.
2. **The folder comes from the spec file's basename, never the test title.** A title is prose and gets reworded; deriving the folder from one would orphan the old directory on every rename and leave two half-populated trees that look like two runs.
3. **Names are a zero-padded ordinal plus a step slug, unique within the spec.** Deterministic names mean a rerun overwrites in place. Two tests in one spec share a folder, so the ordinals run continuously across the file rather than restarting per test — otherwise two tests adding the same control product collide on one filename and the second silently wins.
4. **A capture failure never fails a test.** Every path is wrapped: a missing element falls back to a page shot, and anything else logs and continues. A suite whose pricing assertions are hostage to its own bookkeeping has its priorities inverted.
5. **The tree is cleared exactly once per run, by the parent.** `global-setup.js` calls `clearEvidence()` guarded by `CPQ_REUSE_SESSION`, and `scripts/run-parallel.js` clears explicitly before it spawns. That flag marks a *child*, and a child that cleared would delete its siblings' screenshots mid-run.

Each capture is also `testInfo.attach()`ed, so it reaches the HTML report and Allure without anyone opening `artifacts/` by hand.

### 3.20 Walkthroughs - one explained spec per file

**What it is:** a prose tour of a single spec, written for a named reader, that explains what the spec proves and what each part of the file does. A spec's Tier 1 header orients someone in a minute; a walkthrough is what they read when a minute is not enough.

**Why for CPQ:** these specs encode two things a newcomer has to learn at once — a pricing mechanism and the framework's way of testing it. A percent-of-total price, a block tier or a compound markup control is hard to follow from code alone, because the arithmetic that makes an assertion meaningful lives in the org and in the data file, not in the spec. A worked example with real numbers is the shortest route to it.

**Location:** `docs/walkthroughs/<spec-basename>-explained.md`. `docs/` is gitignored (Section 0.3), so a walkthrough is a local document that is handed over, not cloned, and no tracked file links to one.

| Walkthrough | Written for | Depth |
|---|---|---|
| `percent-of-total-explained.md` | A QA who knows CPQ, is new to automation, and has a little JavaScript and Playwright | Four parts: the scenario mapped from CPQ terms to API names and from a manual test to the code, with a primer on the JavaScript and Playwright the file uses; the spec top to bottom; a debugging method and a table of failure messages; and a recipe, skeleton and toolbox for writing a similar spec. Names what each helper does and returns without walking its body. |
| `cost-plus-markup-explained.md` | An engineer learning the framework's internals | Follows each call one level into the flows, page classes and utils, and ends with a conformance check against this file. |

Six rules:

1. **Name the reader in the first paragraph and write for that one reader.** The two files above cover similar ground and are not interchangeable. A beginner walkthrough that drops into shadow-DOM detail has lost its reader; an advanced one that explains `await` has wasted its reader's time.
2. **Every statement about the code is read from the code.** Quote line numbers together with the date they were checked and tell the reader to search for the quoted text if they have drifted. Do not describe a helper from its name.
3. **Label every number as measured, derived or illustrative.** Measured means a dated note in a spec, a data file or this changelog says the org produced it. Derived means it follows arithmetically from catalogue values recorded in a data file. Illustrative means it was made up to show the arithmetic. An illustrative figure presented as org behaviour is a guessed number with a tutorial wrapped around it.
4. **A walkthrough explains; it is never the only place a fact lives.** Rules stay in this file and the tracked READMEs, measurements stay beside the code. If writing one turns up something new about the suite, record it where it belongs and then refer to it.
5. **When the spec changes, the walkthrough changes in the same piece of work**, or gets a dated line at the top saying which part is stale. A confident tour of code that has since moved is worse than no tour.
6. **Give the reader something to do.** Commands that run the one spec with `--workers=1`, what the output looks like, where the evidence lands, a table from failure message to likely cause, and for a beginner audience a few exercises with answers.

---

## 4. Reference: Full playwright.config.js

```javascript
// playwright.config.js
const { defineConfig, devices } = require('@playwright/test');

// Browser dimension. Chromium is the default for all suites and CI.
// Override per run with BROWSER=firefox or BROWSER=webkit (see Section 3.5).
const BROWSER = (process.env.BROWSER || 'chromium').toLowerCase();
const BROWSER_DEVICE = {
  chromium: devices['Desktop Chrome'],
  firefox: devices['Desktop Firefox'],
  webkit: devices['Desktop Safari'],
}[BROWSER];

if (!BROWSER_DEVICE) {
  throw new Error(`Unsupported BROWSER "${BROWSER}". Use chromium, firefox, or webkit.`);
}

// Org dimension. SF_ENV selects the org global setup authenticates against,
// which makes it the only project that can meaningfully run. Emitting only the
// matching project makes the SF_ENV/--project pairing structural, and stops
// every script that passes no --project from running the suite once per org
// against the single org that was actually authenticated.
const ORGS = ['developer', 'sandbox', 'uat'];
const SF_ENV = process.env.SF_ENV || 'developer';

if (!ORGS.includes(SF_ENV)) {
  throw new Error(`Unsupported SF_ENV "${SF_ENV}". Use ${ORGS.join(', ')}.`);
}

module.exports = defineConfig({
  testDir: './tests',
  timeout: 120_000,
  expect: { timeout: 30_000 },

  fullyParallel: true,
  workers: process.env.CI ? 2 : 4,
  retries: process.env.CI ? 2 : 1,
  forbidOnly: !!process.env.CI,

  globalSetup: require.resolve('./global-setup'),
  globalTeardown: require.resolve('./global-teardown'),

  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['allure-playwright', { resultsDir: 'allure-results' }],
  ],

  use: {
    headless: !!process.env.CI,
    storageState: '.auth/session.json',
    trace: 'retain-on-failure',
    video: 'retain-on-failure',
    screenshot: 'only-on-failure',
    actionTimeout: 30_000,
    navigationTimeout: 60_000,
  },

  // Exactly one project, named for the org SF_ENV selected. The browser comes
  // from BROWSER (default Chromium), so the project runs on the chosen browser.
  projects: [
    { name: SF_ENV, use: { ...BROWSER_DEVICE }, metadata: { env: SF_ENV, browser: BROWSER } },
  ],
});
```

## 5. Reference: Custom Fixtures

```javascript
// src/fixtures/cpqFixtures.js (abridged)
const base = require('@playwright/test');
const path = require('path');
const { CpqDataFactory } = require('../api/CpqDataFactory');
const { SalesforceRestClient } = require('../api/SalesforceRestClient');
const { pollForRecords, pollForRecord, pollForFieldValue } = require('../utils/waitForAsync');
const { QuoteLineEditorPage } = require('../pages/QuoteLineEditorPage');

const test = base.test.extend({
  // Read-only API access, for assertions. Worker-scoped: a serial journey
  // shares one worker, and rebuilding the request context per stage wastes
  // API calls. Read-only by contract — no create/update/remove. Writes go
  // through cpqData so they land in the ledger and get torn down.
  sf: [
    async ({}, use) => {
      const client = new SalesforceRestClient();
      await use({
        query: (soql) => client.query(soql),
        record: async (sobject, id, fields = ['Id']) =>
          (await client.query(`SELECT ${fields.join(', ')} FROM ${sobject} WHERE Id = '${id}'`))[0],
        pollForRecords: (soql, opts) => pollForRecords(client, soql, opts),
        pollForRecord: (soql, opts) => pollForRecord(client, soql, opts),
        pollForFieldValue: (sobject, id, field, expected, opts) =>
          pollForFieldValue(client, sobject, id, field, expected, opts),
      });
      await client.dispose();
    },
    { scope: 'worker' },
  ],

  // Seeds and tears down CPQ data per test. testInfo supplies the spec path
  // and test title that get stamped onto records and written to the ledger.
  cpqData: async ({}, use, testInfo) => {
    const factory = new CpqDataFactory({
      specFile: path.relative(process.cwd(), testInfo.file).replace(/\\/g, '/'),
      testTitle: testInfo.title,
    });
    await use(factory);
    await factory.cleanup();
  },

  quoteLineEditor: async ({ page }, use) => {
    await use(new QuoteLineEditorPage(page));
  },
});

module.exports = { test, expect: base.expect };
```

## 6. Reference: global-teardown, .env.example, .gitignore

```javascript
// global-teardown.js (abridged — the file carries the full reasoning for both guards)
const fs = require('fs');
const path = require('path');
const { mergeLedger } = require('./scripts/merge-ledger');

module.exports = async () => {
  // Fold the per-worker ledger shards into data/e2e-run-ledger.xlsx. This is
  // the only place the workbook is written, and it runs after every worker
  // has exited, so there is exactly one writer (Section 3.17). A bookkeeping
  // failure must never turn a green run red — the shards survive on disk for
  // `npm run ledger:merge`.
  //
  // A lane child of scripts/run-parallel.js skips this: mergeLedger() consumes
  // EVERY shard on disk, so the first lane to finish would eat its siblings'
  // rows. The parent merges once, after the last lane exits (Section 3.18).
  if (process.env.CPQ_SKIP_LEDGER_MERGE !== '1') {
    try {
      mergeLedger();
    } catch (e) {
      console.warn(`Ledger merge failed (shards kept for \`npm run ledger:merge\`): ${e.message}`);
    }
  }

  // The same rule for the session directory, added in 1.17: .auth/ is shared
  // by every lane, so a child cleans up nothing shared.
  if (process.env.CPQ_REUSE_SESSION === '1') return;

  // Session files are left in place for local re-runs and wiped on CI.
  const authDir = path.join(__dirname, '.auth');
  if (process.env.CI && fs.existsSync(authDir)) {
    fs.rmSync(authDir, { recursive: true, force: true });
  }
};
```

```bash
# .env.example  (copy to .env locally; never commit .env)
SF_ENV=developer
SF_USERNAME=you@example.com
SF_CONSUMER_KEY=connectedAppConsumerKey
# JWT Bearer Flow private key — leave unset locally (read from .certs/server.key,
# generated by `npm run generate:jwt-cert`); set as a secret in CI only.
# SF_JWT_PRIVATE_KEY=
```

```gitignore
# .gitignore (abridged — the file states the reason for each entry)
node_modules/
.env
.auth/
.certs/
playwright-report/
allure-report/
allure-results/
test-results/
# Trend files fetched for the Pages publish.
.allure-history/
# Ledger shards, journey state, evidence screenshots.
artifacts/
# The merged ledger — local only (Section 3.17).
data/e2e-run-ledger.xlsx
# Excel lock files.
~$*
# Reviews and walkthroughs — kept local.
docs/
```

---

## 7. CPQ-Specific Notes and Gotchas

Keep these in mind when writing or debugging CPQ tests.

1. **Quote Line Editor is a Visualforce iframe.** In Lightning, the classic QLE loads inside an iframe. Interact with it through `page.frameLocator(...)`, not `page` directly. Confirm the iframe name or title in your org.
2. **Wait for calculation, not for time.** After Calculate, CPQ shows a calculating state before totals settle. Wait for that indicator to disappear rather than a fixed delay. For work the platform does off the request thread (record-triggered Flows, queueable Apex), the spinner tells you nothing — poll the API through `src/utils/waitForAsync.js` (Section 3.16).
3. **Managed-package field names.** CPQ fields carry the `SBQQ__` namespace (`SBQQ__Quantity__c`, `SBQQ__NetTotal__c`, `SBQQ__AdditionalDiscount__c`). Use the exact API names.
4. **frontdoor.jsp login avoids MFA.** Authenticating through the API and exchanging the session via `frontdoor.jsp` keeps tests off the interactive login page. This is the reliable pattern for CI.
5. **API version.** Pin `apiVersion` in `env.js` and bump it deliberately when the org upgrades, so REST payloads stay compatible.
6. **Data isolation.** Every test owns its data. Do not rely on records created by another test. Serialize only the tests that mutate shared org configuration (tag them `@serial`).
7. **Expected outcomes are record values, not rendered strings.** Assert `SBQQ__NetTotal__c` on the quote, not the formatted total in the DOM (Section 0, rule 3). Keep the expectation in the same data-file object that seeded the scenario so the two can't drift apart. A rendered `12,000.00` proves the DOM updated; it does not prove the quote is right.
8. **Accounts are looked up, never created or deleted.** This suite quotes against the org's pre-existing sample accounts. `Account` is on the sweeper's denylist, and lookups are recorded with `sweepEligible = false` (Section 3.17).
9. **Never guess a Description field.** An unknown field name fails the whole create with `INVALID_FIELD`. The stampable-object map in `CpqDataFactory` is explicit for that reason.
10. **Chromium is the reference browser; Firefox and WebKit are for spot-checks.** The suites and the merge gate run on Chromium. Use `BROWSER=firefox` and `BROWSER=webkit` for compatibility passes on individual flows. Expect timing to differ across engines, so keep the explicit waits from item 2 rather than tightening timeouts to a single browser. If a selector in the QLE iframe behaves differently across browsers, fix it in the page class, not the spec.

---

## 8. How to Extend This Document

This is a living master set. When adding a capability:
1. Add a numbered subsection under Section 3 in the same shape: what, why for CPQ, location, example.
2. If it introduces a new tag, record it in Section 3.9.
3. If it introduces a new npm script, add it in Section 3.13.
4. If it adds, moves or deletes a file, update the tree in Section 2; if it changes how a task is done or verified, update the table in Section 0.1 or the ladder in 0.2.
5. If a person working in the repository needs to know it, it also goes in `README.md` or the relevant `tests/` README — this file is written for Claude Code, not for them (Section 0.3). State the rule there in full.
6. Bump the document version at the top and note the change in the changelog below. Existing changelog entries are tier 3 and are never edited; a correction to one is a sentence in the new entry.
7. `AGENTS.md` is a separate copy of this file for Codex. Carry the change across, or say in the changelog entry that it was not carried.

### Changelog
- **1.20** - `CLAUDE.md` is now tracked in git. Its entry is removed from `.gitignore`, and the lines in Section 0.1, 0.3, 2, 6 and 8 that described this file as ignored are corrected, including the 0.3 rule that tracked files must not cite it. `docs/` stays ignored. Documentation only; nothing was run against the org for this change. Earlier entries that call this file gitignored describe the repository as it was on their dates and are left standing. The repository is public, so this file is too. Some entries describe work (1.17) that was still on an unmerged branch when this file was first committed. `AGENTS.md` was not updated.
- **1.19** - `docs/walkthroughs/percent-of-total-explained.md` rewritten for a different reader, and the Section 3.20 table row updated to match. Documentation only: no spec, page class, flow, fixture, data value, tag or workflow changed, and nothing was run against the org.

  **The reader changed, which is why it is a rewrite and not an edit.** 1.18 wrote it for a QA with no CPQ. The reader is now a QA who knows CPQ and is new to automation, and the document has two stated outcomes it did not have before: debug this spec, and write a similar one. So the CPQ explanations are gone and replaced by a mapping (Product2 setting to API name to value in this org, and manual test step to spec line), and two parts are new: Part C (a five-step debugging method built on the three-way question in Section 0.2, plus a table of failure messages quoted from the code that throws them) and Part D (seven habits, a recipe, a spec skeleton, a toolbox of helper signatures, and a table of first-spec mistakes).

  **Checked 2026-11-15:** every quoted line number against the 595-line spec; every helper signature and message text against `src/flows/quoteSimpleProducts.js`, `src/flows/createSimpleQuote.js`, `src/utils/pricingData.js`, `src/utils/pricingConfig.js`, `src/utils/waitForAsync.js`, `src/utils/evidence.js`, `tests/pricing/expectations.js`, `src/fixtures/cpqFixtures.js` and the Calculate/Save methods of `QuoteLineEditorPage`.

  **Three things in it that are not read from the repository, each flagged where it appears.** The "usual label" column for the Percent Of Total settings is CPQ's standard labelling from memory, not read from this org's layout; the API names beside it are from the data file. The skeleton's second Percent Of Total product is illustrative and every value in it is a `[SPECIFY]`, because nothing here records that such a product exists. And the document points at README Sections 7.2, 7.3 and 16, which exist on `feature-onboarding-docs-walkthrough` and were not yet on `main` when this was written.

  **One thing reading the data file turned up.** `scenarios.percentOfTotal.expect.derivation.products` and `discountStep.commit` are not read by the spec: the product list and the Quick Save are written in the spec itself. Editing either key changes nothing. The walkthrough tells the reader to search the spec for a key before relying on it; the keys were left alone.

  **Exercises 7-9 are designed to fail before anything is created in the org** (a guard mismatch, a placeholder, a mistyped product key), so a newcomer can practise reading failures without writing records. Reasoned from the order of the calls in the spec, not run.

  `AGENTS.md` was not updated and is now two versions behind.
- **1.18** - Instructions and orientation. New **Sections 0.1-0.3** (starting a task, the verification ladder, where instructions live) and **3.20** (walkthroughs). The definition of done names the commands that actually check one spec. Section 2's tree, the Section 3.1 and 3.4 samples, 3.13, 3.14 and Section 6 are brought back in line with the repository. `README.md` gains a start-here block, a setup check (2.3), an anatomy of a spec (7.2), a definition of done (7.3), a troubleshooting table (11.1) and a contribution section (16), with no existing section renumbered. New `docs/walkthroughs/percent-of-total-explained.md`. No spec, page class, flow, fixture, data value, tag or workflow changed.

  **Checked 2026-11-15, without touching the org:** `npm run lint:tags` reports 27 tests in 17 files and 18 gated tests across 3 slices (2 / 1 / 17); `npm run test:parallel -- --print-lanes` passes 17/17; `npx playwright test --list` lists the same 27. Nothing was run against the org for this entry, because nothing executable changed.

  **Why 0.1-0.3 exist.** This file had reached about 1,900 lines in which Section 0 was binding and nearly everything else was reference or history, and nothing said which was which or which sections a given task needs. The rules were all present; finding the three that applied to "add a page-class method" meant reading past seventeen that did not. 0.1 is a routing table, 0.2 puts the checks in cost order and marks which ones write to the org, and 0.3 says which document holds what and who can see it.

  **Three positions in 0.2 are this revision's proposals, not rules the owner had already stated.** They are flagged so they can be struck or changed rather than inherited: (1) the default org-touching check is the one spec at `--workers=1`; (2) the full suite is run when asked for; (3) `cleanup:e2e -- --confirm`, any write to org configuration, and any force-push need the owner's request in the current session. The reasoning for each is beside it in 0.2.

  **THE DRIFT.** Every item below was checked against the working tree on 2026-11-15 rather than assumed, and each had been wrong in this file for at least one version.

  1. **The two samples a new spec gets copied from did not match the page class.** Sections 3.1 and 3.4 called `quoteLineEditor.netTotal()`, which 1.15 deleted; called `setQuantity(productName, quantity)` where the method is `setQuantity(groupName, productCode, quantity)`; and built selectors on `data-field`, which 1.12 already recorded this app does not use. Section 0 rule 6 recommended `data-field` by name. This one fails loudly — a spec written from the old sample dies at its first editor call — which is why it survived: nobody had written a spec from the sample since the class changed. Both samples now carry the real signatures, 3.1 gains an index of the class's methods by need, and 3.4 is built on `quoteSimpleProducts`, which is how the nine pricing specs actually reach the editor.
  2. **Section 2 listed a `ci/` directory that does not exist.** No `ci/Jenkinsfile`, no `ci/azure-pipelines.yml`, and `git log --all -- ci` is empty, so they were never committed. The Section 3.14 listings are kept as templates and say so. The tree was also missing three of the six flows, `scripts/prepare-allure.js`, both journey specs, `subscription-stages.js`, both config specs and `docs/framework-analysis.md`.
  3. **Section 3.14 described a merge gate and a nightly that were both two versions old.** The GitHub listing still had five slices, two of which 1.15 deleted; `actions/*@v4`, which 1.13 bumped to v7; and a default org of `sandbox` where both workflows say `developer`. The nightly paragraph described a `journeys` job running `test:journey` at 02:00 UTC and a sweep at 04:00; the workflow has `suite` running `test:parallel` at 23:00, a `publish` job, and the sweep at 01:00. **The Azure template still carried the two unsatisfiable slices**, so copying it would have recreated the three-permanently-red-jobs failure 1.15 exists to record. That is the one item here that fails in the expensive direction.
  4. **Section 6's `.gitignore` listing said the ledger workbook is "(committed)"**, contradicting Section 3.17 and the file itself, and omitted `CLAUDE.md` and `docs/`. Its `global-teardown.js` listing had neither child-process guard, including the one 1.17 was written about.
  5. **The definition of done said "passes with `npm run test:dev`"**, which is the entire suite. It now names the single-spec command and the lane command.

  The pattern across all five: **the changelog was kept current and the reference sections it describes were not.** Each of 1.12, 1.13, 1.15 and 1.17 recorded its change accurately in its own entry and left the Section 3 listing showing the old state. Section 8 now says a change that moves a file or changes a listing updates that listing in the same piece of work.

  **`AGENTS.md` WAS NOT UPDATED AND IS NOW ONE VERSION BEHIND.** It is an untracked copy of this file for Codex. Diffed against this file at 1.17 on 2026-11-15: ten differing lines, every one a tool-name substitution, so it was in step. It was left alone because the request named this file and the README, and Section 8 step 7 now makes the choice explicit for next time. One thing about it is worth acting on: **it is untracked but not gitignored**, so it shows in `git status` and a `git add .` would commit an instruction set that `.gitignore:34` says is kept local.

  **The walkthrough, and the rule about numbers it produced.** `percent-of-total-explained.md` is written for a QA with little JavaScript or Playwright and no CPQ, which makes it a different document from `cost-plus-markup-explained.md` and not a sibling in the same style: it opens on the business idea with worked numbers, carries a primer on only the language features this one spec uses, stays in the spec instead of following calls into page classes, and ends with a failure table, a question list and exercises with answers. Its numbers come from three different places and Section 3.20 rule 3 exists because they are easy to blur. FIREWALL netting 2100 is **measured** (the 1.12 entry). The Test 2 ladder — 2800 giving 280, 4100 giving 410, 7100 and 8400 both capped at 500 — is **derived** from catalogue prices in `data/pricing-methods.json`'s `_arithmetic` note. The after-discount figures in Test 1, 3150 giving 315, are **illustrative**: nothing in the repository records what a Cost-priced line nets at quantity 2 with a 25% discount, and the walkthrough says so beside the figure.

  **One thing writing it turned up, recorded and deliberately not changed.** The evidence ordinal is a module-level counter (`let evidenceOrdinal = 0` in the spec), and Playwright loads a spec once per worker. So Section 3.19 rule 3's "ordinals run continuously across the file" holds when one worker runs both tests, which is how the `pricing-methods` lane runs them, and not otherwise: a bare `npx playwright test tests/pricing-methods/percent-of-total.spec.js` uses the config's `fullyParallel` with four local workers, each test gets its own worker, and both would start numbering at 01. The same applies to a retry, which starts a fresh worker. Nothing is overwritten in this spec because the two tests' slugs differ, so the cost is a confusing sequence and not lost evidence. **Reasoned from Playwright's worker model, not observed in a run** — confirm with a two-worker run before relying on it either way. Every spec that uses the same counter pattern shares it.

  **Two things about where the walkthrough lives.** The request named `docs/walkthrough/`; the existing folder is `docs/walkthroughs/`, already holding the cost-plus-markup file, so the new one went beside it instead of starting a second folder one letter different. And `docs/` is gitignored, so the document a new QA is meant to read does not reach them by cloning. It is handed over, or the owner un-ignores `docs/walkthroughs/`; until then `README.md` does not link to it (Section 0.3), and its Section 7.2 carries a condensed anatomy of the same spec in tracked form.

  **The README was branched for and this file was not.** `README.md` is the only tracked file in this change, on `feature-onboarding-docs-walkthrough`, cut from `main` per rule 9. This file and `docs/` are gitignored and are the same on every branch — which has a consequence worth knowing: this file describes 1.17's sweeper and teardown changes as done, and they are done on `feature-sweeper-recycle-bin-purge`, which had not been merged to `main` when this entry was written. On a branch cut from `main`, `global-teardown.js` does not yet have the `CPQ_REUSE_SESSION` guard Section 6 shows, and the sweeper does not yet purge the Recycle Bin. The README's troubleshooting table therefore tells a person to empty the bin by hand rather than promising that the sweep does it.
- **1.17** - The nightly went red and stayed red. Three faults, one of which was the cause and two of which were feeding it: the sweeper now **purges the Recycle Bin**, its delete order is corrected in two places, and a lane child no longer wipes the shared session out from under its siblings. `scripts/cleanup-e2e-data.js`, `global-teardown.js`, `scripts/run-parallel.js`. No spec, tag, fixture, flow or data value changed — `lint:tags` still reports 27 tests in 17 files and the lane coverage guard still passes 17/17.

  **THE ROOT CAUSE: THE ORG RAN OUT OF DATA STORAGE, AND NOTHING SAID SO.** MEASURED 2026-08-29: 5 MB max, **0 MB remaining**, against roughly 1,500 live records. Every write failed `STORAGE_LIMIT_EXCEEDED` — 35 occurrences in the 2026-08-29 nightly alone. The failures that reached the report named none of it: journey stage 6 died on `locator.waitFor: Timeout 30000ms exceeded` waiting for an Edit modal to close, and `contracted-pricing` died on a 60s locator timeout. A Lightning modal that will not close **is** what a rejected save looks like, which is the same signature 1.8 note 10 records for a missing primary quote — so the symptom pointed at the UI and the cause was in the org's storage meter.

  **A REST `DELETE` IS A SOFT DELETE.** The record moves to the Recycle Bin and keeps consuming storage for 15 days. Nothing in this framework ever emptied it. That is not primarily the sweeper's own output either — **per-test `CpqDataFactory.cleanup()` fills the bin on every GREEN run**, so the exhaust of every successful nightly was billed against a 5 MB org for a fortnight. The suite was accumulating faster than the platform could drain, and the sweep that was supposed to reclaim storage had never reclaimed any.

  Purging needs **SOAP**: `emptyRecycleBin()` exists only there, and Bulk API 2.0's `hardDelete` needs the "Bulk API Hard Delete" profile permission this org's integration user does not have. One envelope against the partner endpoint, reusing the access token as a session id, 200 Ids per call. Running it freed the org — **1629 records purged, and a create that had been rejected succeeded immediately afterwards**.

  **COUNTING THE BACKLOG WAS WRONG THE FIRST TIME, AND THE MISTAKE IS WORTH KEEPING.** `queryAll ... WHERE IsDeleted = true` returned **4758** rows, which reads like 4758 records in the bin. It is not: that query answers the 15-day **delete-tracking window**, which a record stays in whether or not it is still in the bin. Only **1629** of the 4758 actually held a bin entry — the rest were cascade-deleted children, which never get one, or entries the platform had already evicted. The first run therefore reported **2878 "failures"** that were all `no recycle bin entry found`, i.e. records already costing nothing. That message is now classified as benign and counted separately, and the purge walks **parents first** (the reverse of the delete order) so a parent's cascade covers its children instead of the pass burning a call per child. There is no query for bin membership, so the wider scan stays and `emptyRecycleBin` sorts them out.

  **AND `DataStorageMB` IN `/limits` IS RECALCULATED PERIODICALLY, NOT LIVE.** It still read `Remaining: 0` immediately after the purge that fixed the org. Do not use it to check whether a purge worked — **attempt a create instead**, which is how this was actually confirmed.

  **Two delete-order faults, both visible as the sweep's eight recurring failures every night.** Neither was new; both had been quietly leaving residue since the journeys started producing contracts.

  1. **`SBQQ__Subscription__c` was deleted before the quote lines that reference it.** An amendment or renewal quote line points BACK at the subscription it revises, so four of seven came back `Your attempt to delete SUB-0000251 could not be completed because it is associated with the following quote lines.: QL-0005393`. It moves after `SBQQ__Quote__c` — which is not where parentage would put it, and the allowlist now says why.
  2. **A CONTRACTED Order cannot be deactivated while its Contract exists.** `unblock()` runs before ANY delete, which is right for the quote-primary flags and impossible for this: `Status -> Draft` was refused with "Contracted order or order products cannot be deactivated", and the delete then failed with "Cannot delete an order with active products". Both are true only while the Contract is alive — and `DELETE_ORDER` removes Contracts before it reaches Orders. So failed deletes now get a **second pass** that re-unblocks and retries, by which point the blocker has removed itself. A retry rather than a re-ordering, deliberately: the dependency is emergent, and a retry handles it without anyone enumerating which blocker clears which other blocker.

  **THE `.auth` RACE — THE LEDGER-MERGE HAZARD, IN A PLACE NOBODY CHECKED FOR IT.** `global-teardown.js` wiped `.auth/` whenever `CI` was set. But **every lane `scripts/run-parallel.js` spawns runs globalTeardown**, and `.auth/` is shared, so the first lane to finish deleted the session out from under the lanes still going. The victims reported `Cannot find module '../../.auth/sf-session.json'` and `ENOENT: .auth/session.json` — errors naming a missing file rather than the sibling process that removed it, in lanes with nothing wrong with them. Seven occurrences in the 2026-08-29 run, across pricing-methods, solar and quote.

  This is **exactly** the hazard Section 3.18 already documents for the ledger merge, and the fix is the one already proven there: the child defers on `CPQ_REUSE_SESSION`, the parent does it once after the last lane exits. Worth noting that the flag was already sitting in the child's environment and the ledger branch beside it was already reading it — the wipe simply predated the rule and nobody revisited it when lanes arrived. **When a shared resource gets a parent-owned cleanup, every other cleanup touching that resource needs the same audit**; there were two here and only one had been done.

  **Verified 2026-08-29:** sweeper dry run and confirmed run both clean (0 delete failures, 0 real purge failures), `npm run lint:tags` green, lane coverage 17/17, and the smoke suite **2 passed** against the Developer org — the first successful org writes since the storage limit was hit.
  **THE FIRST FIX WAS NECESSARY AND NOT SUFFICIENT, AND THAT IS THE MOST USEFUL THING IN THIS ENTRY.** Purging the suite's own bin backlog freed 1629 records — and the very next full-suite run hit `STORAGE_LIMIT_EXCEEDED` **26 times**. Two things were still wrong, and the second one was the actual cause.

  **`--retention-days` WAS BEING APPLIED TWICE, AND THE SECOND APPLICATION WAS WRONG.** Retention protects LIVE records from being reclaimed early. A record in the bin has already passed that gate — this sweep just deleted it under retention, or a test's own cleanup deleted it deliberately — so re-applying the same age test downstream of a decision already made freed nothing and excluded precisely the recent bulk that was filling the bin. MEASURED: the bin held 5182 records against 781 live ones across the same ten objects, and the 3-day `CreatedDate` cutoff was skipping the newest of them. Purge age is now its own axis defaulting to 0.

  **THE LARGEST CONSUMER OF THIS ORG'S STORAGE WAS NEVER THE SUITE'S DATA.** Found with `/limits/recordCount`, which is the tool worth remembering here — there is no REST endpoint for per-object *storage*, but record counts across every object get you there in one call. **`SBQQ__RecordJob__c` held 1585 rows dating back to 2025-01-14** — roughly 3.1 MB of a 5 MB org, against **781** live records across all ten allowlisted objects combined. It is CPQ's async-job receipt: one row per queued calculation or contracting job, carrying `SBQQ__JobId__c`, `SBQQ__JobStatus__c` and `SBQQ__Stacktrace__c`. The package writes them and never removes them, and nothing reads them back.

  So the suite had been blamed for an org it was only a minority tenant of. **Deleting 1528 of them (99 left inside retention) took `/limits` from `Max 5 / Remaining 0` to `Max 5 / Remaining 3`** — and that, not the bin purge, is what actually fixed the nightly.

  **THE HOUSEKEEPING PASS IS SEPARATE FROM THE ALLOWLIST ON PURPOSE.** Every allowlisted object is verified by marker or ancestry before deletion, because the suite created it and can prove ownership. `SBQQ__RecordJob__c` fails all of those tests — the PACKAGE creates it, so there is no Description to stamp, no ledger row, and no lookup path back to a marked record. Making it an eleventh entry would have meant weakening `verifyCandidates` for one object and quietly weakening it for the other ten. Separate list, separate age gate, separate reporting. **The age gate is the only protection that pass has**, which is exactly why it does not get to borrow the allowlist's reputation.

  **TWO BUGS THE DRY RUN CAUGHT BEFORE THEY SHIPPED, both of the fail-quietly kind this repo cares most about:**

  1. **The housekeeping scan used `queryAll()`, which INCLUDES soft-deleted rows.** The dry run immediately after the first sweep cheerfully offered the same 1528 records it had just deleted. Left in, every nightly sweep would have spent 1528 pointless DELETE calls forever, reporting success. Now `queryPaged()` — paged, because the plain `query()` returns only the first 2000 and a housekeeping scan runs past that.
  2. **The first purge run reported 2878 "failures" that were not failures.** `no recycle bin entry found` means the record is already out of the bin — a cascade-deleted child never gets an entry of its own, and the bin evicts its oldest entries above a capacity cap. Counted separately now. Related: **`queryAll ... WHERE IsDeleted = true` answers the 15-day DELETE-TRACKING window, not bin membership** — it returned 4758 where only 1629 were really in the bin. There is no query for bin membership, so the wider scan stays and `emptyRecycleBin` sorts them out.

  **`removeMany()` via sObject Collections, 200 Ids per call**, for the housekeeping pass only. 1528 individual deletes took minutes and spent a percentage point of the org's 15,000-per-day API allowance; the same work is 8 calls. The suite's own records still go one at a time — each needs its own outcome reported against a plan a human is reading, and several depend on a per-record unblock.

  **`DataStorageMB` in `/limits` IS RECALCULATED PERIODICALLY, NOT LIVE.** It still read `Remaining: 0` immediately after the purge that freed 1629 records, which is how the first fix came to look like it had done nothing. Do not use it to judge a purge you have just run — **attempt a create instead**. It does catch up.

  **VERIFIED END TO END 2026-08-29.** The full nightly re-run on the fix branch: **27 passed, 0 failed, 0 flaky, 0 skipped** across all six lanes, wall clock **960s**, ledger merged **206 rows from 6 shards** — and **0 storage errors, 0 session-file errors, 0 login pages**, against 26 / 0 / 0 on the run immediately before. The merge gate is green on all four checks including the 17-test `pricing-approvals` slice, which had been failing. `publish` fails on a feature branch and always will: the `github-pages` environment permits deployments from `main` only.
- **1.16** - Branch before editing. New **Section 0, "Always do" rule 9**: create and checkout `feature-<brief-description>` before the first change, not before the commit. Documentation only — no spec, fixture, flow, data value or workflow changed, so the suite still reports 27 tests in 17 files and `npm run lint:tags` is unaffected.

  **Written because the repository had already worked the other way and it cost a force-push.** Every commit on `main` to date was made on `main` — `76f6c46` (initial), `292fcd8` (MIT license), `b20ca61` (the Allure Pages publish). Removing the `Co-Authored-By` trailer from `b20ca61` on 2026-08-13 therefore had to be an amend of a **pushed** commit plus `git push --force-with-lease`, rewriting published history, rather than the branch delete it would have been otherwise. The trailing tip is `3288c66`, identical in tree (`git diff b20ca61 3288c66 --stat` is empty) and differing only in message.

  **The rule carries its own exception for exactly that case**, because a branch cannot help when the commit being rewritten is already on `main`. `--force-with-lease` rather than `--force` is the part worth keeping: it aborts if the remote moved since the check instead of discarding whatever landed.

  **Numbering was checked rather than assumed.** 1.14 recorded that it deliberately did NOT number the comment-tiers rule 9, to avoid making a `data/smartwatch-bundle.json` citation resolve to the wrong rule. Grepped 2026-08-13: **that citation is no longer in the file** — `data/smartwatch-bundle.json` contains no `CLAUDE.md` reference at all, and no tracked file cites "rule 9". The two live Section 0 citations are `tests/config/solar-bundle-configuration.spec.js:627` and `tests/config/smartwatch-attributes.spec.js:449`, both to rule 3, both unaffected. So 9 is free and creates no mis-resolution. (1.14's account is left standing per rule 8; it is corrected here, not there.)

  **One thing this exercise turned up, and it changes who the rule is for: `CLAUDE.md` is gitignored** — `.gitignore:34`, "Claude Code's instruction set — kept local." So this file is not on a branch, not in a PR, and not on `main`; the version bump and this entry are a local edit and nothing more. Two consequences. A `feature-` branch buys nothing for a CLAUDE.md-only change, since there is nothing to commit. And **ripgrep honours `.gitignore`, so a repo-wide `Grep` silently excludes this file** — every search meant to cover the instruction set needs its path passed explicitly, which is how the numbering check above was actually done.

  **No mirrored "Never do" entry was added, deliberately.** "Never commit directly to `main`" would be a second statement of one rule, and this document's own history is that two copies of a rule eventually disagree — the reasoning 1.15 applied to the merge-gate slice table, which is parsed from `playwright.yml` rather than restated.
- **1.15** - The merge gate. `scripts/lint-tags.js` gains a slice-coverage check, three of the five merge-gate slices are gone or repaired, the suite gains its first `@type:smoke` tests, and the dead approvals scaffolding is deleted. No assertion, fixture, flow or data value changed — the full suite reports the same 27 tests in 17 files before and after.

  **THE BUG: THREE OF THE MERGE GATE'S FIVE SLICES MATCHED ZERO TESTS, AND HAD BEEN FAILING ON EVERY PULL REQUEST.** Measured 2026-08-03 by running each slice's exact selector, grep-invert included: `smoke` 0, `quote-config` 1, `pricing-approvals` 17, `order-contract` 0, `amend-renewal-assets` 0. Playwright exits 1 on `No tests found`, and `fail-fast: false` kept the other jobs running, so the gate had three permanently red jobs beside two green ones.

  Two different causes, which is why the fix is two different things:

  - **`smoke` selected `@type:smoke`, which NO TEST CARRIED.** The taxonomy has had the tag since 1.4 and nothing was ever tagged with it.
  - **`order-contract` and `amend-renewal-assets` were UNSATISFIABLE BY CONSTRUCTION.** Their five domains — `@domain:orders`, `@domain:contracts`, `@domain:amend`, `@domain:renewal`, `@domain:assets` — exist ONLY on journey stages, and every PR slice carries `--grep-invert "@type:journey|..."` by design. No tagging could have fixed them; the selector and the invert cancelled out. They are deleted rather than repaired, and those domains are covered by `npm run test:journey` in `nightly.yml`, which is where a journey-length flow belongs.

  **This is 3.9's silent-selector failure, one level up, and 3.9 did not catch it.** `lint:tags` exists because "a typo'd tag makes a `--grep` slice match zero tests" — but it only ever validated that tags were SPELLED correctly. Every tag in the repo was valid the whole time. Nothing checked whether the selectors in the workflow YAML matched anything, and the tags being correct is exactly what made the gap invisible.

  **The lint now checks BOTH DIRECTIONS, because each catches a different bug.** (1) No slice may match zero tests. (2) Every test the gate would run must be claimed by at least one slice — otherwise a test is committed, tagged correctly, linted clean, and never run by CI, which fails GREEN. Direction 2 is also what makes deleting the two slices safe: add a non-journey `@domain:orders` test later and the lint fails naming the test, rather than the test quietly going unrun.

  **The slice table is PARSED from `playwright.yml`, never restated in the lint.** A second copy would be a second definition of what CI runs, and 1.14 already paid for that lesson — its coverage guard passed while the runner resolved something different, and a guard that models something other than what executes proves nothing about what executes. `readWorkflowSlices()` THROWS if it cannot find the matrix or the grep-invert, rather than returning an empty list: a guard that silently disables itself when the file it reads is restructured is worse than no guard, because the run still goes green.

  **THE GUARD WAS PROVED IN BOTH DIRECTIONS, NOT ASSUMED.** A `probe-empty` slice selecting `@type:api` was added to the matrix — the lint failed naming it and exited 1. A `tests/quote/probe-unclaimed.spec.js` tagged `@domain:orders` was added — the lint failed naming the file and line and exited 1. Both probes were removed and the lint reconfirmed green. **And the model was cross-checked against the thing it models:** the lint's per-slice counts are 2 / 1 / 17, and `playwright test --grep <selector> --grep-invert <invert> --list` reports 2 / 1 / 17 for the same three slices. A guard that has never failed is a guard nobody has tested, and one that has never been compared against reality is a guard nobody has calibrated.

  **The suite's first two `@type:smoke` tests**, chosen as a pair rather than a doubling-up. `educational-netbook-list-price` is the pricing half — MEASURED 59.7s, the fastest test in the suite, and fast for the right reason rather than by being shallow, since it still walks JWT auth, API seed, account lookup, a cold Quote Line Editor, a selection round, CPQ calculation, Quick Save and a record assertion. `optional-lines` is the quote half, and is there because it is the only NON-journey test carrying `@domain:quote`: without it a smoke run would prove the pricing path works and say nothing about quote structure, grouping, or what a total counts.

  **DEAD SCAFFOLDING DELETED, and the criterion was "unused AND known-wrong", not merely "unused".** `src/pages/ApprovalPage.js` (62 lines, every selector an unverified placeholder), its `approvalPage` fixture (requested by no test), `QuotePage`'s `statusField`/`status`/`submitForApprovalButton`/`submitForApproval`, and `QuoteLineEditorPage.netTotal()`. What links them is not that they were unused — plenty of verified page methods are — but that **all three surviving `data-field` selectors in `src/` were among them**, and 1.12 already recorded that this app's cells carry `field`, not `data-field`. So none of them would have worked if anything had called them. `netTotal()` had carried a note saying exactly that for two versions. Section 3.15's rule about not scaffolding flows ahead of the scenarios that need them applies here unchanged: the approvals suite will read its selectors from the org, and nothing deleted would have survived that reading. `data/products.json` (every code a `PLACEHOLDER-`) and `data/accounts.json` (never loaded, and seed data for the create-an-Account pattern Section 7 note 8 abandoned) went with them.

  **`CpqDataFactory.account()` was KEPT and documented rather than deleted, and the hazard is worth knowing.** It is uncalled, which is the architecture rather than an oversight. But an Account created through it is stamped `sweepEligible = true` by `_create()`, while `Account` is on the SWEEPER'S DENYLIST — unconditionally, every record. The two disagree by design and the consequence is one-directional: per-test `cleanup()` deletes it normally, but a run that CRASHES before teardown leaves an account the scheduled sweep can never reclaim, permanently, to be deleted by hand. That is the exact residue Section 3.17 exists to prevent.

  **FULL SUITE RUN AGAINST THE DEVELOPER ORG ON 2026-08-03, before the changes and unaffected by them: 27 tests, 27 passed, 0 failed, 0 FLAKY, 0 skipped.** Wall clock **19.1 minutes** against a lane-duration sum of 51.9 (a 2.7x saving). Per lane: pricing 11.1m / journeys 11.3m / pricing-methods 16.6m / smartwatch 2.2m / solar 7.8m / quote 2.9m. The ledger merged **206 rows from 6 shards, one per lane** — the same single-writer result 1.14 measured, and the second consecutive clean full run at `--max-concurrent=3`, which is worth one more data point against that cap but still not a claim about every org.

  **One duplication was found and deliberately NOT fixed.** `relatedListRowCount()` is byte-for-byte identical in `ContractPage`, `OpportunityPage` and `OrderPage`, differing only by each file's module-level `SOBJECT` — an obvious lift into `BasePage`. It is left alone because it is *working, exercised* code (the journey calls two of its wrappers), so the refactor's cost is a 20-minute journey re-run to prove a 20-line saving, and this tranche has no measurement covering it. Recorded here so the next person does not have to re-find it. `docs/suite-review.md` set the precedent: a review that also rewrites what it reviews leaves nobody able to check it.

  Twelve other methods are unused but VERIFIED, and none were touched — `clearGlobalAttribute()` carries the measured fact that CPQ withholds `--None--` from a required attribute that already holds a value, and deleting that kind of method destroys org knowledge that cost a run to obtain. Four are three-line related-list wrappers whose siblings are called. Unused is not the same as wrong.
- **1.14** - `npm run test:parallel` becomes the FULL-SUITE command. Lanes are derived from the `tests/` tree instead of being listed by hand, a coverage guard makes an unrun spec impossible, concurrency is capped, and the suite gains an orientation layer: a plain-English header on every spec, `tests/README.md`, five folder READMEs, and `docs/suite-review.md`. New **Section 0 rule 8** (the comment tiers), rewritten **Section 3.18**, corrected **3.13**, and `docs/` plus the six READMEs in **Section 2**. No test was added, deleted, retitled, retagged or re-timed — `--list` reports the same 27 tests in 17 files before and after.

  **THE BUG: `test:parallel` RAN 4 OF 17 SPEC FILES AND EXITED 0.** `ALL_LANES` named three scenarios by hand — smartwatch, solar, journeys — covering 4 spec files. `tests/pricing/` (7 files), `tests/pricing-methods/` (5) and `tests/quote/` (1) arrived in 1.10 through 1.12 and were never added to it. So the command whose name says "run everything in parallel" ran 24% of the suite, reported a green run over that 24%, and **got faster as coverage dropped**, which reads like good news. Nothing anywhere said otherwise.

  This is 3.9's silent-green failure reached by a different route. A mistyped tag makes `--grep` match nothing; a hand-maintained list of what to run makes the runner miss whatever was added after it was last edited. Both fail GREEN, and that is the only failure mode this repo treats as worse than a red build.

  **Lanes are now DERIVED: one per immediate subdirectory of `tests/`.** `LANE_OVERRIDES` holds the only two exceptions and each states its reason. `config/` is SPLIT into `smartwatch` and `solar` because its two specs are independent scenarios and one lane would serialise ~16 minutes for nothing. `journeys/` is NOT split and is pinned to `--workers=1`, the opposite case: its two files are the *same* scenario, stages 5-7 read the state file stages 1-4 write, and one worker is what keeps them ordered. Derivation means a spec added to an existing folder joins that lane automatically and a new folder becomes its own lane — there is nothing to remember to update, which is the entire point.

  **The coverage guard is what makes derivation trustworthy.** Every spec must be claimed by exactly one lane; unclaimed aborts the run naming the file, doubly-claimed aborts too (it would run twice against one org). It runs against the full lane table even under `--lanes`, because a coverage hole is a property of the repo rather than of one invocation — otherwise a narrowed run would be the one place someone could keep working while a spec silently went unrun.

  **`listSpecs()` is IMPORTED from `scripts/lint-tags.js`, not reimplemented.** Two walkers would be two definitions of "what counts as a spec", and the first time they disagreed the result would be a spec the lint checked but no lane ran — silently, which is the exact class of bug this entry is about. The export is the only change to that file.

  **A LANE IS HANDED ITS SPEC FILES, NEVER ITS DIRECTORY — AND THAT IS A FIXED BUG, NOT A PREFERENCE.** Playwright treats a positional argument as a REGULAR EXPRESSION matched against the test file path. So `tests/pricing` also matches `tests/pricing-methods/block-pricing.spec.js`, because one string is a prefix of the other.

  MEASURED on 2026-08-03, from the first full run's own JSON report: the `pricing` lane ran **12 spec files instead of 7**, and all five of `tests/pricing-methods/` ran **TWICE — once in their own lane and once inside `pricing`, concurrently, against one org**. The run exited 0. Both flaky tests in it were 180s Quote Line Editor readiness timeouts, which is exactly what two lanes driving the same editor at overlapping times produces — so the bug did not merely duplicate work, it manufactured the contention that was about to be written up as evidence about the concurrency cap.

  **The coverage guard did NOT catch it, and that is the part to remember.** The guard used correct path-prefix semantics and reported 17 specs each claimed exactly once. That was true about the guard's model and false about the run: it had moved the disagreement from "the hand-written list versus the tree" up one level, to "the guard versus the runner". A guard that models something different from what actually executes proves nothing about what actually executes. Each lane now carries the explicit file list resolved through the SAME `lanesClaiming()` the guard uses, regex-escaped because every path ends in `.spec.js` and an unescaped `.` is a wildcard — runner and guard are one list by construction. Verified by asking Playwright what it resolves for each lane's arguments: 7/2/5/1/1/1, exactly the claims.

  **THE GUARD WAS PROVED, NOT ASSUMED.** An empty `tests/orphan-guard-probe.spec.js` was created at a path no lane can claim. Both `--print-lanes` and a real `--lanes=quote` run aborted, named the file, and exited 1 *before authenticating*; the probe was deleted and coverage reconfirmed at 17/17. A guard that has never failed is a guard nobody has tested.

  **Concurrency is capped at 3 by default (`--max-concurrent`), and each lane defaults to one worker.** The scarce resource is the ORG, not the machine: every lane is another browser driving another Quote Line Editor against one Developer org and one API limit, and 1.10 measured two concurrent QLE cold loads already timing out at 180s and passing on retry. Six lanes at once would make that the normal case and spend the retry budget on self-inflicted contention — precisely what 3.6 says retries are NOT for. One number governs total concurrent browsers rather than a product of two.

  **THE CAP OF 3 IS MEASURED, NOT CHOSEN — AND THE ROUTE TO THAT NUMBER IS THE INTERESTING PART.** The first full run appeared to confirm the worry exactly: two flaky tests, both 180s QLE readiness timeouts, the precise 1.10 signature. Written up naively that would have become "measured evidence that three lanes is too many", and it would have been WRONG — the cause was the substring bug above, which had `tests/pricing-methods/` executing twice concurrently. The contention was manufactured by the change under test. **A measurement taken while a known-good assumption is quietly false measures the falsehood, and it looks exactly like a real result.**

  MEASURED on the Developer org, 2026-08-03, after the fix, cap unchanged at 3, retries left at the project default: **27 tests, 27 passed, 0 failed, 0 FLAKY, 0 skipped**, wall clock **18.9 minutes** against a lane-duration sum of 49.6 (a 2.6x saving, and the first time that figure covers the whole suite rather than 4 of 17 files). Per lane: pricing 9.6m / journeys 11.2m / pricing-methods 16.2m / smartwatch 2.4m / solar 7.7m / quote 2.5m. **No spec is slower than its recorded single-lane time** — solar 7.6m against 7.9m, smartwatch 2.3m against 3.8m, and `block-pricing` at **exactly** its recorded 2.4m while sharing the org with two other lanes. The ledger merged **206 rows from 6 shards, one per lane**, which is the single-writer guarantee holding under six concurrent processes.

  Caveat stated rather than buried: that is ONE clean run on ONE Developer org at a quiet hour. Enough to retire the specific worry, not enough to call 3 safe on every org forever. `--max-concurrent=2` is there for a loaded org or a shared sandbox.

  **`--print-lanes` prints the resolved table, each lane's files and the coverage result, then exits WITHOUT authenticating.** It is how the mapping gets reviewed without paying for a run or touching the org.

  **A JSON reporter joins the per-lane output split.** `playwright.config.js` reads its path from `CPQ_JSON_REPORT`, and the runner sets `artifacts/last-run-<lane>.json` per child. The indirection is not stylistic: a hardcoded path would make every concurrent lane write one file and leave only the last finisher — the identical race that already gives each lane its own `playwright-report/<lane>` and `test-results/<lane>`. The runner reads them back for per-lane passed/failed/flaky/skipped counts, but the **exit code** still decides pass or fail, so a lane that dies before writing a report reports correctly and merely says less.

  **The three serialisation hazards in 3.18 are unchanged and still load-bearing** — one authentication up front, one ledger merge by the parent after the last lane exits, one evidence clear before spawning, plus one run id per lane assigned by the parent. Nothing about them was relaxed to add lanes; the JSON reporter was added to hazard 3's list because it is the same hazard.

  **THE ORIENTATION LAYER, AND THE RULE THAT PROTECTS WHAT WAS ALREADY THERE.** Every spec now opens with `WHAT THIS PROVES / WHY IT MATTERS / HOW IT WORKS / IF THIS FAILS, LOOK HERE FIRST`, in plain English, above the existing header rather than instead of it. The headers in this repo are excellent and were left alone — but every one of them opens on the mechanism (`BLOCK PRICING — Product2.SBQQ__PricingMethod__c = 'Block'`), which orients someone who already knows CPQ and strands someone who does not.

  New **Section 0 rule 8** names three comment tiers so a future agent cannot erode them. Tier 3 is the one that matters: any comment or `_`-prefixed JSON key containing `MEASURED`, `READ FROM THE ORG`, `CONFIRMED`, `VERIFIED` or a date is **verbatim, punctuation included** — never reworded, tightened or "cleaned up", including by an agent asked to improve the comments. Those passages are observations of a real org on a real date and are the only reason the numbers in this suite can be trusted; rewriting one destroys evidence that cannot be recovered without re-running. Superseded measurements get a new dated entry beside the old one, and corrections go in the changelog. **Measured across `tests/`, `src/` and `data/` before and after this tranche: `MEASURED` 51 → 51, `READ FROM THE ORG` 84 → 84, `CONFIRMED` 59 → 59.**

  **`docs/suite-review.md` is new** and records the whole exercise: the Phase 1 baseline, the resolved lane table, the guard proof, the per-lane run summary, and eleven findings classified Broken / Drift / Gap / Readability with file and line range. **Only two classes were fixed in place** — stale cross-references in comments, and anything `lint:tags` rejects. Everything else stops at a proposal, deliberately: a review that also rewrites what it reviews leaves nobody able to check it.

  Two findings worth carrying here. **`CLAUDE.md Section 1.2` does not exist** and was cited three times for the displayed-value assertion cadence (twice in `percent-of-total.spec.js`, once in `cost-plus-markup.spec.js`); Section 1 has only 1.1, and the cadence lives in the 1.12 entry. Corrected to `CLAUDE.md 1.12`. And **the 1.12 entry's claim that source scenario 8 "is NOT BUILT and ships as a `test.fixme` tagged `@wip`" is no longer true** — `contracted-pricing.spec.js` now runs it as a live test tagged `@risk:high`, after two records were hand-staged on 2026-08-02. The consequence is worth knowing rather than just the correction: `@wip` is grep-inverted out of the merge gate, so **that test now runs on every PR and depends on hand-staged org data no automation maintains**. The 1.12 entry is left standing — it contains dated measurements — and is corrected here instead.

  **A dangling reference was deliberately NOT made to resolve.** `data/smartwatch-bundle.json` cites "CLAUDE.md Section 0, rule 9"; Section 0 has seven "Always do" rules and five "Never do" rules, and never had a rule 9. The obvious move was to number the new rule 9 so the citation resolved — that was rejected. It would point that sentence at a rule about comment tiers, which is not what it is citing, and a link resolving to the wrong thing is worse than one resolving to nothing. The new rule is **8**, the next actual number.
- **1.13** - Ancestry discovery in the sweeper, and the GitHub Actions runtime bump. `scripts/cleanup-e2e-data.js` gains a third candidate source; Section 3.17's Selection bullet is rewritten around it. No new tag, no new script, no new npm command — `npm run cleanup:e2e` is unchanged in usage and still dry-run by default.

  **The bug was a doc claim that was never true in code.** Section 3.17 said objects with no Description field "are found through the ledger **and through parent-record traversal**". Traversal existed only inside `verifyCandidates` — it *confirms* a candidate, it never *produces* one. Discovery was two sources, and one of them cannot run in CI.

  **Found from a nightly log line that looks like nothing: `Read 0 ledger row(s)`.** That is the permanent steady state for the scheduled sweep, not an occasional miss. `data/e2e-run-ledger.xlsx` is gitignored (1.4's reasoning: a binary that changes every run means a merge conflict on every branch), the `journeys` job merges into it and uploads it as an artifact, and the `sweep` job is a **separate job on a fresh checkout** that never downloads it. Nothing in that job can put a row there.

  So in CI the only source was the SOQL net, which by construction reaches only the five stampable objects — a marker lives in a Description field and nothing else has one. `SBQQ__Quote__c` and `SBQQ__Subscription__c` have no Description **and** are not master-detail children of anything stampable, so they could never become candidates at all. Measured on the Developer org 2026-08-03, with the ledger hidden to reproduce CI exactly: **14 top-level records before, 25 after** — the 11 additions being 7 subscriptions and 4 quotes, which bring 21 quote lines and 2 groups with them by cascade. Those 25 records per journey run were accumulating with no upper bound and no way for the nightly to reclaim them.

  **Descending, rather than shipping the artifact between jobs.** The two nightly jobs are deliberately independent — `nightly.yml` says so at the top, and the reason is that data is left behind exactly when a run crashes, so a sweep that depends on the test job is a sweep that is missing when it is needed. Passing the ledger between them would recouple them and add a dependency on artifact retention. Descending from a marked ancestor needs neither, and it makes the documentation's existing claim true rather than inventing a new mechanism.

  Four things worth knowing before touching it:

  1. **`OrderItem` has no `Name` field** — it is `OrderItemNumber`, the same trap `NAME_FIELD` already documents for `Contract.ContractNumber`. Every lookup field and name field in `CHILD_LOOKUP` / `NAME_FIELD` was read from the org's **describe** on 2026-08-03 rather than assumed, because a wrong name fails the entire query rather than returning a blank column.
  2. **A descent-sourced candidate that cannot confirm a marked ancestor is REJECTED.** `ancestorIsMarked` returns null when the chain runs out *or when a query along it fails*, and `verifyCandidates` previously read null as "trust the ledger row". A descent-sourced record has no ledger row — the only reason it is a candidate is that a walk down from a marker reached it — so admitting it on null would let a failed query widen the sweep, the one direction a failure must never move it. It is now an explicit rejection with its own reason string.
  3. **The descent map is checked against both lists at startup** (`assertDescentIsAllowlisted`), alongside the existing disjointness assertion. A typo in `CHILD_LOOKUP` widens what the sweeper can *reach* without touching the allowlist or the denylist, so it needs its own guard or it surfaces as a deletion, once.
  4. **Roots are seeded before verification, deliberately.** An unmarked root is harmless: its descendants are verified by walking back up to that same root, and are rejected when the marker is missing. Pre-filtering would only save queries, at the cost of a second marker check living somewhere other than `verifyCandidates`.

  **Verified both ways on the Developer org, dry-run, 2026-08-03.** With the ledger present the top-level plan is byte-for-byte what it was (25 records), so this is additive — ancestry contributed only cascade-covered children the ledger had lost, which cost no extra DELETE calls. With the ledger hidden the plan is identical to the ledger-backed one, and **0 of 74 candidates failed verification**.

  **Also bumped `actions/checkout`, `actions/setup-node` and `actions/upload-artifact` from v4 to v7** across both workflows. These were running on the Node 20 action runtime, which GitHub already force-migrates to Node 24 and will eventually stop shimming. Each major's breaking change was checked against this repo and none applies: checkout v5's minimum runner is 2.327.1 and the runners report 2.336.0; checkout v7 blocks fork checkout only on `pull_request_target`/`workflow_run` and both workflows use plain `pull_request`; setup-node v5's automatic caching triggers on a `packageManager` field in `package.json`, which this repo does not have, and both workflows pass `cache: npm` explicitly anyway; upload-artifact v7's direct upload is opt-in via `archive: false`. **`node-version: 20` is a separate axis and was NOT changed** — that is the Node the suite executes on, it is unaffected by the action runtime, and moving it is a real decision that needs the suite re-verified against the new runtime and Section 1 updated.
- **1.12** *(continued — the rest of the pricing-method set)* - Four more specs and a second new folder. `tests/pricing-methods/` gains `percent-of-total`, `bundle-option-pricing`, `cost-plus-markup` and `contracted-pricing`; new `tests/quote/` holds `optional-lines.spec.js`. New `data/optional-lines.json`. `src/utils/pricingConfig.js` grows five more guards. `QuoteLineEditorPage` gains the quote line drawer, the compound Markup control, Polymer checkboxes and group-level setters. No new tag — every one comes from the Section 3.9 allowlist.

  **Two folders, two naming axes.** 1.11's convention — one spec per `SBQQ__PriceRule__c`, named for the record an admin would open — is **scoped to `tests/pricing/` only**. Nothing in this set is a price rule: the subjects are `Product2.SBQQ__PricingMethod__c`, `SBQQ__BlockPrice__c`, `SBQQ__ProductOption__c`, `SBQQ__Cost__c` and `SBQQ__ContractedPrice__c`. `tests/pricing-methods/` is named for the mechanism. `tests/quote/` is for behaviour that changes **which lines a total counts and which lines sync onward** rather than how a price is derived — which is why optional lines are `@domain:quote` and join a different CI slice.

  **The assertion cadence, and what it trades away.** Commit points assert on records; intermediate quantity steps assert on **displayed values** and capture evidence. A validation point after every Calculate would cost a save-and-poll per step. Each spec's header names which steps are displayed-only and states plainly that a displayed value proves the editor RESOLVED the price, not that the record holds it. **No step was downgraded to an evidence capture with no assertion** — an uncommitted step still asserts, just against a string, through the new `expectDisplayedMoney()`. This is NOT a new Section 0 exception: the outcome does persist, the suite is choosing not to read it every time.

  **Configuration is read-only, and guarded before the browser opens.** Six guards in `pricingConfig.js`, each running in `beforeAll` requesting only the worker-scoped `sf` fixture. Every message names the object, the record Id and the field. Nothing writes: mutating shared config would force the set serial and make a failure ambiguous between "the setup is wrong" and "CPQ priced it wrong".

  **The quote line drawer cost three runs to anchor, and the lesson is the general one.** It was reasoned from the bundle configurator's option drawer on the assumption that CPQ renders the two alike. IT DOES NOT:

  1. **The toggle is the chevron at the ROW'S TRAILING EDGE** (`>` collapsed, `v` expanded), after the Net Total column — not the configurator's `#drawerIcon`, which a QLE row does not have at all.
  2. **The drawer's POSITION was right** — a following sibling of the row, not a child. It is identified by a label only it carries ("Pricing Method"), because a collapsed row's next sibling is the NEXT LINE ROW, so "sibling exists" and "sibling is visible" are both true either way and prove nothing.
  3. **`drawer.innerText()` returns EMPTY.** The drawer is a shadow HOST and innerText walks the light DOM only — the trap this file documents at the top, hit anyway. Reads go per label through Playwright's text engine, which does pierce; that is also how `setMarkup()` reaches its input.
  4. **`boundingBox()` times out on the same host**, so drawer evidence fell back to full-page shots. `lineDrawerShot()` frames the ROW plus its drawer instead, which has a real box and is what a reviewer wants anyway.

  **The Markup control is compound AND click-to-edit, which is three mistakes in one field.** The input and the `%`/`USD` selector **do not exist** until the empty area BELOW the label is clicked; the cell is reached by label text stepped up to its container (the `class*="Editable"` filter found nothing); and the type decides which field receives the value. MEASURED: unit cost 2100 with **10 %** gives `SBQQ__MarkupRate__c = 10` and a special price of **2310**, with `SBQQ__MarkupAmount__c` null; −10 % gives 1890. `SBQQ__RegularPrice__c` and `SBQQ__CustomerPrice__c` track the special price. **The percentage formula is `cost × (1 + rate/100)`, not `cost + markup`** — the USD formula expects 2110 and fails against a correct org, which is exactly how it was found. `setLineDrawerFieldValue()` refuses the Markup label by name so the compound control cannot be half-written.

  Findings from the runs, each of which corrected a spec rather than an org:

  - **`SBQQ__SpecialPrice__c` is populated on EVERY line**, defaulted to the list price. A helper that treated "no contracted price" as "special price is null" failed both contracted-pricing tests on a ROUTER line reading List=100/Original=100/Special=100 — behaving perfectly. The test is now relational in both halves: the list price has not moved off the price book value, and the special price is not BELOW it.
  - **An uncommitted step must not read the record.** Percent-of-total's control-raise step has no commit, and reading `SBQQ__NetTotal__c` there returned the PRE-EDIT value, reporting a landed edit as a failed one. Uncommitted steps now compute the base from displayed net totals, with the contributing product codes resolved once from the committed baseline — which also picks up any bundle option line carrying the category, something a data-file list of codes would have missed.
  - **A Cost-method product contributes its UNIT COST to a percent-of-total base**, not its list price: FIREWALL with no markup contributed 2100, not 2400. That was an open question and it is now measured.
  - **Category membership comes from `Product2`, never from the quote line.** `SBQQ__QuoteLine__c.SBQQ__SubscriptionCategory__c` offers only `[Hardware|Software]` in this org while `Product2`'s offers `[Hardware|Software|Insurance|Warranty]`, so reading the LINE field to decide who contributes would find 'Insurance' missing and conclude nothing does.
  - **The literal gate works.** Percent-of-total's guard reports each contributor's pricing method; with FIREWALL on Cost it SKIPPED the source document's literal and logged why, rather than reporting a catalogue fact as a pricing defect.

  **`createSimpleQuote` gained an `expectGroups` opt-in.** It refuses a Retail account by default — every other caller wants a flat quote — but optional lines needs precisely that account, because the two quote line groups come from a record-triggered Flow keyed on Industry. The opt-in also refuses a NON-Retail account, so asking for groups and silently getting none is unreachable, and it stops forcing `SBQQ__LineItemsGrouped__c` so the grouping stays the org's rather than the test's.

  **THIS APP HAS THREE KINDS OF CHECKBOX AND NO SINGLE READ WORKS ON ALL OF THEM.** Two runs were spent discovering that, so it is worth stating plainly:

  1. **Polymer custom elements** — `<paper-checkbox>` / `<paper-radio-button>` in the configurator. `isChecked()` THROWS; state is `aria-checked` (1.7 note 9).
  2. **Real `<input type="checkbox">`** — where `aria-checked` is absent and `isChecked()` is correct.
  3. **DIV-BUILT controls** — which is what the QUOTE LINE GROUP HEADER uses, and what defeated every selector until its markup was read directly:

  ```html
  <div id="item" class="label sf-tooltip" tooltip="Optional">Optional</div>
  <div id="checkboxContainer"><div id="checkbox" class="">
    <div id="checkmark" class="hidden"></div>
  </div></div>
  ```

  No input, no role, no aria — so there is nothing for any of the usual lookups to match. Two consequences are load-bearing. The label is found by its **`tooltip` attribute** rather than its text, which is exact and unaffected by the CSS that uppercases labels elsewhere. And **state is the `hidden` class on `#checkmark`** — the element exists in BOTH states, so a presence check reports every checkbox as ticked. `readCustomCheckbox()` exists for exactly this and `setGroupCheckbox()` verifies the state took, because a click absorbed by the surrounding cell leaves the flag untouched and fails downstream on a quote total that did not move.

  The header renders **one per group**, so every lookup is scoped to a group section; an editor-wide one resolves two and flags whichever came first.

  **`SBQQ__Bundled__c` does NOT zero `SBQQ__ListPrice__c`.** MEASURED: `RAM8GB list=50 net=0 netTotal=0 customer=0 regular=0`, `OPTICALDRIVE list=45 net=0 netTotal=0 customer=0 regular=0`. So a Bundled option zeroes everything BELOW the list price, and the list price survives — which is consistent with the UI rendering "Included" in that cell rather than in tension with it: the cell shows a word precisely because the underlying number must not read as a charge. `SBQQ__NetTotal__c` is the field that matters, being the final price. The assertion was narrowed to NetTotal alone first and widened to the other three ONLY after the run printed them; the spec still logs the whole waterfall so nothing has to be guessed.

  **The bundle's quantity step is NOT PERFORMABLE and was removed rather than forced.** Both Bundled options fix `SBQQ__Quantity__c = 1` on their product option records, and by 1.7 note 10 a bundle option's quantity is editable only when that field is NULL — so the cell has no edit to make. A guard throws if the step is ever repopulated without checking. Equally, **CPU34GHZI7 and CPU28GHZI7 share the mutually exclusive "Processor" feature**: selecting the override and then CPU28GHZI7 silently discarded the override, so the Bundled options are drawn from other features.

  **Source scenario 8 (contracted price expiration) is NOT BUILT** and ships as a `test.fixme` tagged `@wip`. MEASURED: GenePoint's three contracted prices expire on 2026-12-31 (future) or never, so **no expired record exists**. Automating it needs an expired record AND a quote line created before that expiry — neither manufacturable at run time, and creating the record from a test would violate the read-only policy. `@wip` is already grep-inverted from the merge gate, so the gap costs nothing in CI and stays visible in the report.
- **1.12** - Pricing methods. New `tests/pricing-methods/` holding `block-pricing.spec.js`, which drives a block-priced product's quantity tiers and overage rate end to end in ONE Quote Line Editor session. New `data/pricing-methods.json`, new `src/utils/pricingConfig.js`. `src/utils/pricingData.js` gains an optional `source` argument on `requireNumber`/`requireString`/`product` so a placeholder failure names the file it came from; every existing call site passes nothing and is unchanged. `tests/pricing/expectations.js` gains `expectDisplayedMoney()`. No new tag, no new flow, no new page-class method, and no CI workflow change — the spec joins the existing `pricing-approvals` slice through `@domain:pricing`.

  **Why a second folder rather than a seventh file in `tests/pricing/`.** 1.11 made that folder's naming convention "one file per `SBQQ__PriceRule__c`, named for the record an admin would open". A pricing method is not a rule and has no such record: a rule OVERWRITES a price after CPQ has resolved one, `Product2.SBQQ__PricingMethod__c` decides how CPQ resolves it in the first place. Filing block pricing under `tests/pricing/` would have meant a folder whose convention no longer described half its contents — the exact failure 1.11 fixed. **The convention here:** the filename is the pricing method kebab-cased, the `describe` title is the method, and the test title states what prices the line.

  **The Section 0 rule 3 departure, and it is a departure rather than an exception.** 1.7 added a NAMED exception for configurator constraint tests, and its justification was that nothing persists — there is literally no record to read. That does not apply here: every quantity in this sweep would persist if it were saved. This spec asserts on the record at **three** points (the tier boundary at 21, the last tiered quantity at 50, and the overage arithmetic at 52 after a full Save) and on **displayed values** at the other eight, because eleven save-and-poll cycles would put one test past forty minutes to read one field eleven times.

  What that gives up is stated in the spec header rather than left implicit: at the eight intermediate quantities it proves the editor DISPLAYED the right price, not that CPQ would have written it. The three commits cover both quantity tiers and the overage tier, so the surviving failure mode is narrow and named. **The intermediate steps stay assertions.** Downgrading them to evidence screenshots would leave eight steps of a boundary sweep testing nothing, which is strictly worse than a displayed-value assertion — and `expectDisplayedMoney()` parses and compares numerically for the same reason, since the existing `expectDisplayed()` containment check would pass `"$135.00"` for an expected 35. It throws on a value it cannot parse rather than coercing: `Number('')` is 0, so an empty cell would otherwise read as a price of zero.

  **New `src/utils/pricingConfig.js` — `assertBlockPricingConfig()`, which reads and never writes.** It runs in `beforeAll` requesting only the worker-scoped `sf` fixture, so it fails **before a browser is launched**. Three `SBQQ__BlockPrice__c` rows the suite does not create are what make "quantity 21 prices at 35" true; if an admin moves a bound the sweep otherwise fails fifteen minutes in with `expected 35, got 25`, which reads like a calculator defect and sends the next person to debug CPQ instead of the data. Every message names the object, the record Id and the field, and says what the scenario needed. This is `data/pricing-rules.json`'s `_rulesAsConfigured` taken one step further: a recorded fact drifts silently, a checked one does not.

  Read out of the Developer org on 2026-08-02 and now in the data file with provenance on every value:

  1. **The custom overage rate field is `OverageRate__c`** on `SBQQ__BlockPrice__c`, alongside the managed `SBQQ__LowerBound__c` / `SBQQ__UpperBound__c` / `SBQQ__Price__c`. Custom, so it cannot be guessed — the guard selects it **by name** precisely so a wrong name returns `INVALID_FIELD` naming the field, rather than an `undefined` that reads like an unpopulated rate.
  2. **`TONERRECYCLE` ("Toner Recycling", `01tbm00000A9phWAAR`) is the block-priced product**, and its `PricebookEntry.UnitPrice` on the standard book is **0**. That zero is asserted as an API fact, not read off a rendering: a block-priced product whose entry read 25 would price at 25 for a reason nobody could distinguish from the tier, and every other assertion would still pass. Tiers are 1–21 @ 25, 21–51 @ 35, and 51+ @ 45 with a rate of 1. The org's other block-priced product (`MOBILECONTROLCENTER`) has no overage row and cannot exercise the overage half.
  3. **`SBQQ__UpperBound__c` is EXCLUSIVE and the next tier's lower bound is the same number.** That adjacency is what leaves no quantity gap, and it is tested rather than assumed — 20 and 21 are consecutive steps in the sweep, as are 50 and 51. The top tier's null upper bound is a MEANINGFUL value rather than a missing one (it is what makes the overage rate reachable), so the guard compares it as null instead of skipping it.
  4. **The overage rate is asserted absent on the bounded tiers as well as present on the open one.** A rate on a bounded tier would move prices inside the tiered range, which is the leak the sweep's return to quantity 50 exists to rule out — and the sharpest step in the scenario, since it is the one that distinguishes "resolved from the quantity" from "accumulated across edits".
  5. **`TONERRECYCLE` cannot be touched by any active price rule.** All eight active `SBQQ__PriceRule__c` records condition on a Quote Line product code — `NETBOOK`, `MARKETINGPLATFORMLICENSE`, `SDCARD*`, `SMARTBLINDS`, `LAPTOP1*`, `SSD*`, `*WEBCAM*` — or on the netbook lookup, and it matches none. So every number in the sweep comes unambiguously from a tier, which is what a pricing-method test needs and what a rule firing underneath it would destroy.

  **The `Account.Industry` question is settled and was already documented.** Quote line groups are created by a record-triggered Flow whose entry condition is `Industry = 'Retail'`, confirmed 2026-07-30 and enforced by name in `src/flows/createSimpleQuote.js`. So the predicate needs only `Industry != 'Retail'`, and **The Fernando Estate (`001bm00000hd6hiAAA`) is Retail and therefore unusable** for any ungrouped-quote scenario. The account is pinned to Burlington Textiles Corp of America, the same "nothing can fire" record the price-rule negative control uses.

  Four decisions in the spec worth knowing before touching it:

  - **No flow, and that is a judgement against Section 3.15 rather than an omission.** The quantity sweep is a loop over existing `QuoteLineEditorPage` methods: it spans no second page object and completes nothing in the data model, so it is not a business transition. If a second and third pricing-method spec repeat the loop, extract it then.
  - **No new `QuoteLineEditorPage` method either.** `setQuantity`, `calculate`, `capturePrices`, `quickSave`, `save` and `lineTable` already cover it. `netTotal()` is deliberately NOT called — it is unverified and built on a `data-field` attribute this app does not use (its cells carry `field`); displayed totals are read through `capturePrices(null)` instead.
  - **The poll is on the CONDITION, never on the row.** The line already exists before the sweep starts — the flow's own Quick Save created it — so polling for "one line on this quote" is satisfied instantly by the pre-edit state and would report a save that has not landed as a price that is merely wrong. The expected list price and quantity go in the `WHERE` clause (the trap 1.6 note 3 records, hit again here).
  - **The commit-point poll names its own likely cause on failure.** `quoteSimpleProducts` carries an open `[VERIFY]` that Quick Save persists the CALCULATOR's output rather than only the line, and this spec depends on it at quantity 21. On a timeout it re-reads the line unfiltered and says so explicitly: if `SBQQ__ListPrice__c` is null or still the pre-edit value, the fix is a full `save()` at that checkpoint, not a longer poll.

  **RUN AGAINST THE DEVELOPER ORG ON 2026-08-02, green on the first attempt.** One test, **3.7 minutes** (4.3 wall clock including global setup) at `--workers=1`, thirteen contiguous evidence PNGs, and a ledger holding the Opportunity, Quote and Quote Line stamped and sweep-eligible with the looked-up Account at `sweepEligible = false`. Every price landed as the tiers predict across the eleven quantities that run walked: 1/4/20 → 25, 21/30/50 → 35, 10.25 → 25, 51 → 45, 52 → 46, 53 → 47, and 50 revisited → 35. Three things the run settled:

  - **Quick Save DOES persist the calculator's output**, which closes the open `[VERIFY]` in `src/flows/quoteSimpleProducts.js`. A full `save()` is not needed at those checkpoints. *(That flow's own `[VERIFY]` comment is untouched — modifying it was outside this tranche's scope — so it is worth a one-line follow-up.)*
  - **It is not always synchronous, though, which is what makes the poll load-bearing.** Across three runs almost every commit was satisfied on attempt 1 at 0ms — and once, quantity **54 in the second run, the query came back 0/1 and needed a second attempt at 5376ms**. Intermittent, not deterministic: the same quantity was instant in the run before and the run after. A single query in place of the poll would therefore pass repeatedly and fail occasionally, reporting a wrong price rather than a read that arrived early — the worst shape a flake can take, because it sends the reader to the calculator instead of to the timing. What makes even the instant satisfactions meaningful is the `WHERE` clause: it names the new quantity AND the new list price together, so a pre-edit row cannot match it. A poll on "one line on this quote" would have matched the pre-edit row just as fast and proved nothing.
  - **The runtime estimate was about four times too pessimistic** (twelve to fifteen minutes, reasoned from the configurator suite's 7.9). Re-entering the editor is what costs a minute, and this flow enters it once. The budget in `data/pricing-methods.json` stays at 20 minutes rather than being tightened onto a fast run on a quiet org — sizing a timeout to the best case converts org latency into a red build — and its note now records the measured figure alongside the reasoning that missed.

  **10.25 reads back from the editor as `"10.25"`**, so the fractional quantity is not re-formatted or truncated. Logged rather than asserted, since that formatting is an observation of this org and not a contract.

  **THEN TRIMMED TO SIX QUANTITIES — 20, 21, 50, 54, 51, 50 — on request, to cut the runtime.** Quantity 1 is still read on top of these, because it comes from the capture `quoteSimpleProducts` already takes before its own Quick Save and so costs no editor interaction. 54 is new; it replaces 52 and 53 as the only quantity strictly inside the overage range. The trailing 50 was dropped by the first trim and **added back immediately**, for about fifteen seconds — it is the only step that can catch an overage rate leaking downward into the tiered range, and that is not redundant with anything else in the sweep.

  **The commit points moved with it: 21, 54, 51, and the trailing 50.** The old set (21, 50, 52) does not survive, because 52 is gone and the first 50 is no longer where anything interesting happens. All four claims land on a record: the tier boundary at 21 (where `SBQQ__NetTotal__c = 35` also proves block rather than per-unit pricing, since a per-unit reading would total 735); the overage rate at 54 → 48 and 51 → 45, the pair that fixes it at (48 − 45) / (54 − 51) = 1, which no single overage quantity could do; and the no-leak check at the trailing 50 → 35 on **both** list and net price, since a residue could plausibly sit in either. 20 and the first 50 are displayed-only, and that 50 carries the explicit "not 1750" check which 21 gets for free from its record assertion.

  **The full `save()` has to be the LAST step**, because it navigates back to the quote's record page and nothing can follow it in the editor. So adding a trailing 50 moved the Save onto it and demoted 51 from `save` to `quickSave` rather than costing 51 its commit — which is what makes the leak check a record assertion instead of a displayed one.

  **The trailing 50's evidence slug deliberately differs from the first one's** (`quantity-50-back-to-tier-2-35` against `quantity-50-tier-2-35`). Section 3.19 rule 3 requires names unique within a spec for exactly this case: two captures under one filename overwrite silently, and here the second is the one that matters.

  **What the trim still gives up, named rather than quietly dropped** (also in the data file under `_whatTheTrimGivesUp`, which is where someone restoring the coverage will look):

  1. **The fractional quantity.** 10.25 tested that a quantity between the integers resolves to the tier containing it rather than falling through a gap — the one failure a bounds check written against integers alone would miss. Nothing in the sweep covers it, and it is the first thing to restore.
  2. **A third overage point**, which would have distinguished a linear rate from a curve.

  The interior quantities that also went — 4, 30, 52, 53 — were redundant with a boundary that survived and cost no coverage.

  **Three green runs on 2026-08-02, and the timings are the useful part:** eleven quantities / three commits took **3.7 minutes**, five / three took **2.6**, and the final six / four took **2.4** with eight contiguous evidence PNGs. The last two are the point — *adding* a step and a commit came in **faster** than the shorter sweep, so run-to-run variance on this org exceeds the cost of a quantity edit. Fixed costs dominate: one editor cold load and one selection round are most of the run. **Trim this suite for coverage reasons, not for time** — there is essentially nothing left to win, and the next thing to go would be a claim.
- **1.11** - Pricing spec naming. `tests/pricing/` is now named for the `SBQQ__PriceRule__c` under test, not for the CPQ price-action mechanism, and no test title carries a source-document ordinal. Seven files, one per rule, and the same nine tests — no assertion, tag, fixture or data change, so `npm run lint:tags` and the `pricing-approvals` CI slice are untouched.

  **The convention, for any pricing spec added from here:** filename is the rule's org name kebab-cased; the `describe` title is that org name *verbatim*, so it matches the `_rulesAsConfigured` key in `data/pricing-rules.json` and the record an admin would open; the test title states the condition and the priced outcome and contains no ordinal. Source-document traceability lives in the data file's `_scenario` keys and in the spec header, which is where it was already more accurate than the titles were.

  | was | is | rule under test |
  |---|---|---|
  | `static-list-price` (3 tests) | `educational-netbook-list-price` (1), `referral-list-price` (2) | `Educational Netbook List Price`, `Referral List Price` |
  | `formula-list-price` | `new-customer-sd-card-list-price` | `New Customer SD Card List Price` |
  | `special-price` | `small-business-ssd-special-price` | `Small Business SSD Special Price` |
  | `summary-variable` | `repeated-laptop-list-price` | `Repeated Laptop List Price` |
  | `lookup-price` | `lookup-netbook-price` | `Lookup Netbook Price` |
  | `negative-control` | `no-rule-fires` | none, by design |

  Four things were wrong with the old scheme, and the third is the one that made this worth doing rather than a matter of taste:

  1. **The titles led with an ordinal that points outside the repo** — `scenario 3 —`, `scenario 4 step 12 —`. It looked like the journey convention (`stage 5 —`) but is not: there the ordinal is a real repo artifact, `tests/journeys/subscription-stages.js`, and `resumeGuard()` compares a stage against its POSITION in it. Pricing's ordinals were load-bearing for nothing, and a report line or Allure trend chart could not be read without the badge document open beside it.
  2. **They were already wrong.** `staticListPrice.educationNetbook._scenario` records `"Scenario 1 + Scenario 2 step 2"` while the test was titled `scenario 1`; the negative control covers six source scenarios and named none. The title was duplicating the data file's traceability and losing accuracy doing it.
  3. **A failure named the mechanism, not the rule.** When `Repeated Laptop List Price` turned out to be misconfigured (1.10's `SBQQ__FilterField__c` finding), the finding was recorded against the RULE — but the file was called `summary-variable.spec.js`, which does not tell you which of the org's eight rule records to open. Naming the file and the describe after the rule makes the report line the diagnosis.
  4. **The filenames mixed three axes** — four named the price-action mechanism, `summary-variable` named a rule *input* (its action is still a static list price), `negative-control` named a test role — so nothing said where a seventh spec goes. And `static-list-price.spec.js` held two unrelated rules grouped only by sharing an action type, which the data file had already split into `educationNetbook` / `referralTradeshow` / `referralCapitalised`.

  Two consequences worth knowing. **Evidence ordinals restart per file**: Section 3.19 rule 2 derives the folder from the spec basename, so splitting the static-list-price spec split its `artifacts/evidence/` tree, and the referral captures were renumbered 04-08 → 01-05 to stay contiguous within their own folder. And **Allure history resets for these nine tests** — renaming a file or a title changes a test's identity, which is exactly the cost Section 3.9 rule 1 describes for title tags. Paid deliberately now, at one run of history, rather than later at more.
- **1.10** - The price rule suite. New `tests/pricing/` holding six specs that drive the badge's price-rule scenarios end to end: `static-list-price` (Scenario 1's Education netbook rule and Scenarios 14/15's referral code, three quotes), `formula-list-price` (3), `special-price` (4 and its step-12 negative, through the LAPTOP15 bundle), `summary-variable` (5), `lookup-price` (6) and `negative-control` (2, 3, 5, 7's zero-row case and 15's negative on one quote). No new tag — every one comes from the Section 3.9 allowlist, and these join the existing `pricing-approvals` CI slice through `@domain:pricing` with no workflow change.

  **New Section 3.19, run evidence**: `src/utils/evidence.js` writes a PNG per documented validation point to gitignored `artifacts/evidence/<spec>/<ordinal>-<slug>.png` and attaches it to the HTML report and Allure. Element-scoped by default with a page fallback, never compared, and never able to fail a test. Cleared once per run by `global-setup.js` (guarded by `CPQ_REUSE_SESSION`, which marks a *child*) and explicitly by `scripts/run-parallel.js` before it spawns.

  **New `src/flows/quoteSimpleProducts.js`**, the seven-step transition every pricing spec runs — resolve the account, seed an ungrouped quote, reach the editor through the record page, add every product in one selection round, read what the editor priced, Quick Save, poll for the lines. A flow rather than a test helper because it spans several page objects, polls for the org's async work, and is only complete once the records exist (Section 3.15). It deliberately does NOT call `addProducts()`: that method returns to the editor, and by then the selection grid — the only place a product's pre-rule price book price is visible — is gone, so the round is driven with the same public methods and pauses after each selection to read the row.

  **New `src/utils/pricingData.js`** for reading `data/pricing-rules.json` safely, and **new `tests/pricing/expectations.js`** for the shared assertion vocabulary. The split is on the `expect` import: a util under `src/` is required by page classes and flows, which have no business depending on the test framework, so an assertion helper belongs on the `tests/` side of that line.

  `createSimpleQuote` gains an `opportunityFields` passthrough (Scenario 3's rule keys off `Opportunity.Type`, which nothing defaults on a REST-created record). `QuotePage` gains `setField()`, `calculate()` and `hasCalculateButton()`; `ProductSelectionPage` gains `rowText()`; `QuoteLineEditorPage` gains `lineTable()` as a screenshot target, because an evidence screenshot is still a locator and locators do not belong in specs.

  Five decisions worth knowing before touching any of it:

  1. **Accounts resolve two ways, and the distinction is not cosmetic.** Where a scenario NAMES an account (Kevco, GenePoint, Milwaukee Distributed Health) the rule under test is keyed to that record and the name is a literal. Where it only DESCRIBES one ("fewer than 50 employees"), the data file carries a SOQL predicate and an explicit placeholder name, and `resolveAccount()` logs whichever record it chose so it can be pinned afterwards. It NEVER falls back: a predicate matching nothing throws, naming the predicate and what the scenario needed. Quoting against an arbitrary account instead produces a green run that proved nothing.
  2. **The negative control's fourth condition is deliberately unenforced.** It needs an account whose Industry has no `IndustryPrice__c` row, and that is not expressible in SOQL — a semi-join compares Ids, not picklist values. Half-enforcing it was rejected in favour of failing loudly: if the resolved account's Industry does have a row, the lookup rule fires and the netbook assertion fails naming the price. A silent pass is not reachable from there.
  3. **Every scenario asserts a literal AND a relationship.** The literal catches a rule that stopped firing; the relationship (`ListPrice === OriginalPrice - 25`, `SpecialPrice === ListPrice * 0.8`) catches a rule computing from the wrong base, which a literal alone misses the moment the price book changes. Scenario 6 adds a third: two products on one account must land on DIFFERENT prices, which is the only assertion that can distinguish a per-product lookup from a constant.
  4. **Scenario 16 asserts which outcome occurred rather than requiring one.** If the price moves on save alone, `ReferralCode__c` is in the Calculating Fields field set; if it only moves after an explicit Calculate, it is not. Both are legitimate configuration, so the spec reports the finding and asserts the price is right either way — the failure it can still produce is "the price never changed at all", which is a defect in the rule rather than in the field set. The no-Calculate read is a SHORT bounded poll, not a single query: a single read cannot tell a field absent from the field set apart from one present and merely slow, so it would report a race as a configuration finding and flip between runs.
  **RUN AGAINST THE DEVELOPER ORG ON 2026-08-01.** Three specs were removed on request after the first full run — the Scenario 15 non-matching-referral negative, Scenario 9 (`calculation-triggers`) and Scenario 16 (`referral-recalculation`) — taking the suite from 13 tests to **9 across 6 files**. 22.5 minutes at `--workers=1`; per test 50s–2.9m, so every `test.setTimeout` in the suite has roughly 3x headroom. Under `--workers=2` two tests failed their first attempt on a 180s Quote Line Editor readiness timeout and passed on retry — two concurrent QLE cold loads is more than this org absorbs comfortably, which is what `retries` is for (Section 3.6). The whole rule configuration was read out of the org first (`SBQQ__PriceRule__c` / `PriceCondition` / `PriceAction` / `SummaryVariable` / `LookupQuery`) and is recorded in `data/pricing-rules.json` under `_rulesAsConfigured`, because a price like 400 is not assertable until you know which action wrote it.

  **The two open findings. Neither expectation was adjusted to match observed behaviour** — doing that would record a broken rule as correct and permanently hide it (Section 0, rule 4):

  - **`Repeated Laptop List Price` did not fire — root-caused to a one-field misconfiguration, FIXED in the org, and now green.** LAPTOP13 was coming back at its price book price of 1300 instead of 1200. Summary Variable `Laptop Asset Sum` (`a11bm000003vNivAAE`) had `SBQQ__FilterField__c = 'Product Code'` — a field that **does not exist on its target object**. The picklist mixes labels with API names: `Product Code`, `Product Family`, `ProductCode`, `SBQQ__ProductName__c`. `Product Code` is the *label* of `SBQQ__ProductCode__c`, which exists on Quote Line and Product Option but **not on Asset** — Asset's field is the standard `ProductCode` (no space), the separate entry. The filter matched no assets, the sum was 0, `>= 10` was never met. Setting Filter Field to `ProductCode` fixed it. The field describes map every variable in the org exactly, including why `Suite Subscription Sum` had to use the API-name entry — which is *why* the picklist carries both styles. **`SBQQ__Scope__c` was also changed from `Quote` to `Assets` during the investigation and that alone did NOT fix it** (measured: price stayed 1300) — it was an incorrect first diagnosis, is not recorded as the fix, and whether `Assets` is additionally required remains unproven. This is easy to get wrong because `SBQQ__FilterField__c` and `SBQQ__AggregateField__c` are not dependent picklists on the target object, so the UI offers all four filter fields whatever the target is — including one that reads like the obvious choice and silently matches nothing.
  - **A rule-written `SBQQ__ListPrice__c` is not re-derived when its condition goes away** — measured, then the spec that measured it was removed on request, so the suite no longer guards this. Recorded because the behaviour is real: clearing `ReferralCode__c` left SMARTBLINDS at 125 against an `SBQQ__OriginalPrice__c` of 150, across three runs, with a genuine recalculation each time (the Lightning quote record page in this org carries no Calculate action, so the test opened the Quote Line Editor and clicked **its** Calculate — which does exist — before Quick Saving; an earlier attempt that only Quick Saved was not a recalculation and its result was discarded). Setting the code worked correctly, and `ReferralCode__c` **is** in this org's Calculating Fields field set — saving it re-priced the quote in ~11s with no explicit Calculate. Whether a rule-written list price is meant to be sticky once no rule overwrites it is the open question.

  Four things the run corrected in the code, each of which had looked right on paper:

  - **LAPTOP13 is a bundle**, exactly like LAPTOP15 (`SBQQ__ConfigurationType__c = 'Allowed'`, `SBQQ__ConfigurationEvent__c = 'Always'`). `addProducts()` cannot add it. `quoteSimpleProducts` grew a `bundles` option that gives each configurable product its own Add Products round through the configurator, and `special-price.spec.js` was refactored onto it so there is one bundle path rather than two.
  - **Product names are not their codes.** SMARTBLINDS is `Smart Blinds`, SSD512 is `SSD Hard Drive 512GB`, LAPTOP13 is `13" Laptop`, and Kevco is `Kevco Inc.`. The selection screen searches by NAME, so every one of these was a silent miss.
  - **The selection-grid spot-check broke on thousands separators.** The row renders `$1,100.00`, so `toContain('1100')` failed for every four-figure product and passed for every one below — the separators are now stripped from the row rather than added to the expectation, which needs no assumption about locale.
  - **`AccountIndustry__c` and `AccountSLA__c` are confirmed formulas**, so they populate themselves on a REST-seeded quote. But requiring both everywhere was wrong: Kevco's `Account.SLA__c` is EMPTY, and that emptiness is what stops the lookup rule colliding with the Education rule. The check now takes the fields the scenario's own rule reads.

  Also resolved by measurement: CPQ's price-condition text comparison is **case-insensitive** (`'Tradeshow'` matches a rule spelled `'tradeshow'`), and `ReferralCode__c` **is** in this org's Calculating Fields field set (saving it re-priced the quote in ~11s with no explicit Calculate).

  5. **Unresolved values ship as `[SPECIFY]` placeholders that fail by name.** `requireNumber()`/`requireString()` throw naming the exact dotted path in `data/pricing-rules.json`, so an unconfirmed value cannot pass as a green test. Every one was ultimately resolved from the org: the control product (ROUTER, checked against every active rule so nothing can move its price), the laptop cart (LAPTOPCART), NetbookPro's code, Smartblinds' price book price, the SSD512 option's feature (`Storage`, min 1 / max 1, no tabs) and Scenario 15 step 7's case-sensitivity outcome.
- **1.9** - `scripts/extract-contract.js` and `npm run extract:contract`, groundwork for the amendment scenarios. Read-only: it dumps every Contract field and every related `SBQQ__Subscription__c` field for a given Contract Number into `data/contract-<number>-extract.xlsx`, pairing each field's describe metadata with its live value. Five sheets — Summary, Contract, Subscriptions (fields as rows, one column per record), Subscriptions (flat) (record per row, populated fields only — the shape an API payload takes), and Createable Fields (both objects filtered to what an insert accepts). No new Section 3 subsection and no new tag: a standalone reference tool is not a framework capability, the same reasoning 1.8 applied to page class methods. Section 2's tree and Section 3.13 gain the script.

  Four things measured against contract 00000100 in the Developer org on 2026-07-31, all of which shape how the amendment seeds get built:

  1. **Only two fields are genuinely required on insert** across both objects — `Contract.AccountId` and `SBQQ__Subscription__c.SBQQ__Quantity__c`. Everything else is optional or defaulted. `Required on create` is computed as `!nillable && createable && !defaultedOnCreate`, because `nillable = false` alone over-reports badly: it flags every field that merely cannot END UP null, including the ones the platform fills in for you.
  2. **`SBQQ__StartDate__c` and `SBQQ__EndDate__c` are NOT createable.** They are derived, so a seed sets `SBQQ__SubscriptionStartDate__c` / `SBQQ__SubscriptionEndDate__c` and lets the contract dates drive the rest. Writing the derived pair fails, and the failure names a field that is plainly visible on the record — which is exactly the kind of thing the Createable column exists to answer before a run rather than after one.
  3. **The amendment lineage fields are all createable and all null on a first-generation subscription** — `SBQQ__RevisedSubscription__c`, `SBQQ__RequiredById__c`, `SBQQ__RequiredByProduct__c`, `SBQQ__ProductOption__c`. They are what a real amendment populates, so they are the levers for seeding bundle and option structure directly. Whether CPQ's Amend button tolerates subscriptions with no originating quote line is UNVERIFIED and worth establishing before committing to a seeding strategy: the real ones here point at QL-0000109/QL-0000110 through both `SBQQ__QuoteLine__c` and `SBQQ__OriginalQuoteLine__c`.
  4. **`ContractLineItem` is not a CPQ contract's lines and gets no sheet.** It is a child of `ServiceContract` and carries no `ContractId` field at all, so every query against it fails with a MALFORMED_QUERY that reads like a permissions problem. A CPQ contract's lines are its subscriptions. The first version of the script queried it and produced 27 lines of noise for zero rows.

  Two structural notes on the script itself. The field sweep chunks at 100 and falls back to one field at a time on failure, so a single field the running user cannot see costs one field rather than the whole extraction. And every populated single-target lookup is resolved to a name in an adjacent column — polymorphic lookups are skipped, since an Id alone cannot say which object to query.
- **1.9** - Scenario-level parallelism. New **Section 3.18** and `scripts/run-parallel.js` (`npm run test:parallel`): the smartwatch configurator, the solar configurator and the subscription journey run concurrently as one Playwright process each, finishing in the slowest lane's time rather than the sum. Deliberately NOT a single `playwright test --workers=3` — `--workers` distributes tests and serial mode orders only *within* a file, so with four spec files a free worker starts `subscription-renewal.spec.js` before `subscription-lifecycle.spec.js` has written the `artifacts/state/` file it reads, and stage 5 fails on state that does not exist yet. One process per SCENARIO makes the unit of parallelism the thing that is actually independent; the journeys lane keeps `--workers=1` internally. Lanes are selected by path because no tag expression names these three and only these three, and `--lanes=smartwatch,solar` narrows the run to the two configurator lanes (~10m) when the journey's ~12-25m is not wanted — the journey is one strictly sequential record lineage and cannot be compressed, so selection is the only real lever. An unknown lane name, or `--lanes` with no value, is a hard error raised before the runner authenticates: a selector matching nothing must fail rather than pass green, the same reasoning Section 3.9 applies to mistyped tags.

  Three shared-resource races had to be closed, each real rather than precautionary: **auth** (every `globalSetup` rewrites `.auth/*.json` while siblings read them — the runner authenticates once and children skip it via `CPQ_REUSE_SESSION`), **the ledger merge** (`mergeLedger()` consumes and deletes EVERY shard in `artifacts/ledger/`, not just its own run's, so the first lane to finish would eat the others' in-progress rows — children defer via `CPQ_SKIP_LEDGER_MERGE` and the runner merges once at the end, preserving Section 3.17's single-writer guarantee), and **output directories** (`playwright-report/<lane>` and `test-results/<lane>` per lane; `allure-results/` stays shared because `allure-playwright` writes one uniquely-named file per test). Each lane gets its OWN run id — shards are named `<runId>-<workerIndex>.jsonl`, so a shared id would point all lanes at one filename — **assigned by the parent** so the runner knows which shards are its own and can scope its merge to them (`readShards({ runIds })` / `mergeLedger({ runIds })`, both additive and defaulting to the previous take-everything behaviour). Without that scoping the parent's merge consumed every shard on disk regardless of owner, which would swallow a concurrent run's in-progress rows and fired even for `--list` invocations that ran no tests; `generateRunId` is now exported from `runContext.js` because `runId()` validates `CPQ_RUN_ID` against `RUN_ID_PATTERN` and silently discards anything hand-rolled. Journey tags are unchanged: they stay `@type:journey` and out of `test:regression`.
- **1.8** - Configuration attributes. New `tests/config/smartwatch-attributes.spec.js` drives the `Smartwatch` bundle's attributes end to end in two configurator sessions — bundle-level (`Size`, `Accent`), a feature-scoped one with a hidden picklist value (`Outlet Standard`), a text attribute defaulted from the quote's Primary Contact (`Engraving`), the global attributes in both watch bands' Product Option Drawers (`Material`, `Color`, `Accent`) — then their propagation onto Quote Lines and onto Order Products through twin fields. New `data/smartwatch-bundle.json`. `ProductConfigurationPage` gains text-attribute accessors, feature-scoped attribute accessors, drawer READS, and an `occurrence` parameter threaded through every row-derived accessor. No new flow, no new tag, no new Section 3 subsection: page class methods are not a framework capability.

  Everything below was measured against the Developer org on 2026-07-31, and each item cost a run to find. Worth knowing before touching any of it:

  1. **A bundle can offer the same product twice, and then the product name identifies nothing.** The `Watch Bands` feature holds two `SBQQ__ProductOption__c` records (PO-000076 Required, PO-000077 optional) both pointing at Product2 `Smartwatch Band`. They render as two `sb-table-row[name="Smartwatch Band"]` and two `sb-option-drawer[name="Smartwatch Band"]`, and the drawer carries no distinguishing attribute of its own — its complete attribute list is `id="drawerRow"`, `name`, `class`. So the frame-level name lookup 1.7 documented is AMBIGUOUS here, and `.first()` reads the wrong band while passing, because both drawers carry the same three labels and differ only in their values. Hence `occurrence`, defaulted to 0 so 1.7's callers are untouched, plus `optionRowCount()` so a spec can anchor the ordinal to a checked fact before using it.
  2. **The drawer is not inside its row — it is the row's next SIBLING**, which corrects 1.7's stated reason (it blamed a shadow boundary). `row.locator('sb-option-drawer')` returns 0 because the drawer is appended to the option table's body after the row, wrapped in a plain `<div>`. `DRAWER_ROW_SELECTOR` takes the relative-XPath step to that wrapper and matches the drawer by CSS from there, which gives each row its OWN drawer with no ordinal alignment to maintain. Verified per row: row 0 → Material `Silicone`, row 1 → Material `Leather`, matching the two Product Options. Note `following-sibling::sb-option-drawer` matches zero — XPath does not resolve the custom-element name here — so the step is deliberately untyped.
  3. **Chained `.locator()` DOES cross a shadow boundary; `closest()` does not.** `featureSection('Charging Options').locator('sb-attribute-item[label="Outlet Standard"]')` returns 1 while `featureSection('Watch Bands')` returns 0 and `Size` inside Charging Options returns 0 — so the containment probe 1.7's note anticipated was not needed. `closest('sb-product-feature')` returns null from inside the shadow root and is not used.
  4. **A text attribute is an `<input id="myinput">`, not a `<select>` — and that id collides with the floating quantity cell editor.** `textAttributeInput()` therefore always anchors beneath its own `sb-attribute-item`. `fill()` is unusable for the reason `setQuantity()` documents, and `clearTextAttribute()` is a real select-all-and-delete rather than `setTextAttribute('')`, because `pressSequentially('')` types nothing and the model never sees an edit.
  5. **A picklist's displayed LABEL is not its stored value.** `Outlet Standard` offers `Type C (Europe)` and stores `TypeC`. `setGlobalAttribute()` selects by label, `globalAttributeValue()` returns the value, and the data file records both — passing the stored value to a label-based select fails with an opaque "did not find some options" timeout.
  6. **Drawer picklists are DEPENDENT.** `Color` is driven by `Material`: eleven values offered under `Silicone`, three under `Leather`. `drawerAttributeOptions()` exists so a spec can prove its replacement value is on offer before selecting it.
  7. **`SBQQ__ApplyToProductOptions__c` is the whole difference, and its reach is wider than the feature it is scoped to.** Measured on the saved lines: `Size` (true) landed on all four, `Outlet Standard` (true, scoped to `Charging Options`) also landed on all four INCLUDING the band in a different feature, and `Accent` (false) landed on the parent only — the band carried its own drawer value instead. The nulls are asserted as carefully as the values, because they are what tells the two settings apart.
  8. **Three source-scenario steps are NOT PERFORMABLE against this org, and the spec says so rather than faking them.** All three required attributes arrive already populated from their picklists' own defaults (`40mm`, `Light Gray`, `TypeA`), and CPQ withholds `--None--` from a required attribute that already holds a value — measured by reading each `<select>`'s option list on first entry. So none can ever be emptied, "clear it and Save, expect a rejection" has no reachable precondition, and this bundle has no reachable Save rejection at all. The steps instead prove the invariant those steps existed to establish: the value cannot be removed. This is the same behaviour 1.6's `_requiredAttributeOrdering` records for solar, but harsher — there `System Voltage` started empty, so the empty-blocks-Save half was reachable once.
  9. **`EngravingDefault__c` joins the contact's names with an EMPTY string, not a space.** The formula is `SBQQ__PrimaryContact__r.FirstName + "" + SBQQ__PrimaryContact__r.LastName`, so a Primary Contact of `Leah Jackson` yields `LeahJackson` on the quote, in the configurator, and on the saved line. The separator lives in the data file and the expectation is built from the Contact record, so correcting the formula is a one-field change rather than an edit buried in the spec.
  10. **Ordering requires a primary quote.** With `SBQQ__Primary__c` false the record edit modal refuses to close and reports `Opportunity must have a primary quote in order to create an order.` — `SBQQ__Ordered__c` stays false and no Order appears. A record-triggered Flow now sets Primary on quote insert, so the spec reads it as a precondition and asserts it, and a change to that Flow fails by name instead of as a stuck modal.
  11. **This bundle renders NO tab strip.** Both features leave `SBQQ__Category__c` null, so there are zero `paper-tab` elements and one unnamed `sb-product-feature-list` holding both sections. The spec never calls `openTab()`, and asserts the empty tab strip so that adding categories later fails here rather than somewhere less obvious.
- **1.7** - The bundle configurator. New `tests/config/` directory holding `solar-bundle-configuration.spec.js`, which drives the `Solar Controller Hub` bundle end to end in one continuous session: default auto-configuration, per-option and per-feature constraints, tab and feature grouping, global and option-level configuration attributes, and the `Enforce Microinverter Quantity` product rule in both its triggering and its non-triggering condition. New `ProductConfigurationPage`, new `createSimpleQuote` flow (ungrouped quote against a looked-up Account), new `data/solar-bundle.json`, new `productConfiguration` fixture. **Section 0 rule 3 gains a named exception** for configurator constraint tests, where the assertion is that nothing persists and there is therefore no record to read. Section 2's tree gains the four new paths. `ProductSelectionPage.selectBundle()` treats the selection screen vanishing as success rather than failure — the opposite of what `waitForReady()` assumes, which is left untouched for the simple-product callers that depend on its bundle-shaped error message. `QuoteLineEditorPage` exports `EDITOR_FRAME_SELECTOR` (the configurator is behind the same iframe and must not redefine it), gains `waitForEditorReady({ allowEmpty })` and gains `reconfigureLine()`.

  Everything below was measured against the Developer org on 2026-07-30/31, and every item cost a failed run to find. The suite passes end to end in **7.9 minutes**; the test budget is 30. Worth knowing before touching any of it:

  0. **What decides a configurator session — and therefore most of the runtime.** Only a SUCCESSFUL Save exits the configurator; a rejected one stays put. So the cost is not one session per scenario, it is **one re-entry per accepted Save**. That is why steps 4-20 are free: six Saves, five rejected, all sharing one session. The 31 steps map onto **three** sessions — constraints (3-21), a batch of independent edits (22-30), and the product rule's non-triggering case (31, which keeps a Save to itself because the Save succeeding IS the assertion). An earlier version spent five sessions by giving steps 24, 27 and 30 a Save each; step 27's committed nothing, since `System_Voltage__c` was already on all eleven lines from the Quick Save after step 21. Batching cost no coverage — every edit is still asserted against the record, and nested `test.step()` keeps the per-step reporting. But note it bought only ~30s: re-entry was never the bottleneck. **The probe budget below was**, at roughly ten times the saving.

  1. **A required configuration attribute short-circuits every other validation, and cannot be cleared once set.** Two findings that together move what the scenario's "clear it and Save" step can assert. (a) `System Voltage` is `SBQQ__Required__c = true`, and with it empty CPQ rejects a Save with only `Please review required configuration attributes` — the minimum-quantity, feature-minimum and product-rule messages never surface. (b) Once the value is saved, CPQ **removes `--None--` from the picklist entirely**: first entry offers `--None--/120V/240V`, re-entry offers `120V/240V`. So the required-attribute behaviour is asserted in the three places it is actually observable — empty blocks Save (asserted right after the defaults are read, the only point it is reachable), set cannot be cleared (the original step's position), and set saves cleanly. Nothing was dropped to make it pass. `clearGlobalAttribute()` is guarded so this reports itself by name instead of as an opaque `did not find some options` timeout.

  2. **A rejected Save's error toasts persist until the NEXT Save, and auto-dismiss on a timer.** Editing the configuration to fix the problem does not clear them. So `saveErrors()` read at any point other than immediately after a Save returns the PREVIOUS failure, decaying with elapsed time — an "errors are empty" assertion outside a Save passes or fails on how long the preceding steps happened to take. `save()` therefore dismisses the region before clicking, so every reading is attributable, and the spec makes no error-region assertion except straight after a Save.

  3. **`save()` waits on the OUTCOME, never on the spinner.** A Save has exactly two endings — CPQ posts messages and keeps you there, or it accepts and returns to the editor — and `waitForSaveOutcome()` waits for one of them to be true. Waiting on the busy indicator instead is a leaky proxy: it returned while the overlay was still up and the toasts had not been posted, so a constraint CPQ had correctly enforced read as an empty error region and looked like a configurator defect.

  4. **The busy signal is matched by VISIBILITY, never by presence.** `show="true"` is effectively sticky on `<sf-loading-spinner id="spinner">` — it is set even when the configurator is idle and interactive. An existence test against the attribute therefore reports "busy" forever, every wait burns its whole budget, and the run dies of timeouts rather than of anything real: that mistake turned a 10-minute spec into a 45-minute failure at step 4. The `#spinner` id qualifier matters as much, since the app nests a spinner inside nearly every component. `waitForNotBusy()` also defaults to 60s rather than the load-path budget, and warns when it expires, because a stuck busy signal is otherwise completely invisible.

  5. **A poll must wait on the CONDITION, not on a row that already exists** — the same trap 1.6 records for amendments, re-hit here twice. Swapping `Microinverter` for `Inverter` leaves the line COUNT at 11, and setting a drawer attribute does not change it either, so polling for "11 lines" is satisfied instantly by the pre-save state and reports a change that has not landed as a missing product. The polls count only lines whose product code is in `expectedFinalLines`, and wait for `Hardware_Color__c` to be populated. Both then genuinely wait ~5s on every run: `10/11 -> 11/11`, `0/2 -> 2/2`.
  6. **The configurator's Save does not write to the database.** It commits to the Quote Line Editor; the editor's own Quick Save is what creates the lines. Measured: zero `SBQQ__QuoteLine__c` rows immediately after a successful configurator Save, eleven after Quick Save. Every API assertion in the spec is preceded by a Quick Save for that reason — polling instead would poll forever against rows that were never written. A successful Save also exits the configurator; a rejected one stays put.
  7. **An empty ungrouped quote paints neither `div.group` nor `sf-le-table-header`,** so `waitForEditorReady()` burned its full 180s budget on the one state this suite starts in. Hence `allowEmpty`, which additionally accepts the editor toolbar. It is opt-in rather than folded into the painted selector because the toolbar paints well before the groups do, and accepting it unconditionally would let a grouped quote report ready mid-render — the exact race the journey's wait exists to prevent.
  8. **A single CSS descendant selector does not cross a shadow boundary, but chained `.locator()` calls do.** `optionRow(...).locator('sb-option-drawer')` returns zero matches even though the drawer is plainly inside the row, because the drawer lives in the row element's shadow root. The drawer is anchored at the frame by its own `name` attribute instead. The same trap explains why the QLE's `Reconfigure Line` button — two shadow roots deep, and carrying no accessible name, so `getByRole` never finds it — is reached by chained steps with a guarded editor-wide fallback that refuses when a quote holds more than one bundle.
  9. **A feature with `SBQQ__MaxOptionCount__c = 1` renders radio buttons, not checkboxes.** `Inverters` does, so a locator matching only `role=checkbox` finds nothing there. The selection control matches `paper-checkbox` and `paper-radio-button` together and reads `aria-checked`/`aria-disabled`; `isChecked()` is unusable because these are Polymer custom elements rather than real inputs and it throws.
  10. **Quantity editability is not `SBQQ__QuantityEditable__c`.** That field is false on all twelve options, which would predict that nothing in the bundle is editable — and the org contradicts it. The real rule: a quantity is editable if and only if the option is selected and its `SBQQ__ProductOption__c.SBQQ__Quantity__c` is null. `isQuantityEditable()` therefore probes behaviourally, and retries: the first click after a re-render is swallowed often enough that a single attempt reports an editable cell as read-only, which is a false pass for exactly the steps that assert a locked quantity.

      **This probe dominated the runtime, and the fix was to trim the waiting rather than the retries.** Proving a quantity read-only requires EXHAUSTING every attempt — an editable cell answers on the first attempt that lands, a read-only one can only be identified by all of them failing — and the bundle has nine read-only quantities at rest. What defeats the swallowed click is the NUMBER OF CLICKS, not the wait between them, and an editable cell materialises its input in well under a second, so most of a 5s per-attempt budget was dead time. `BULK_PROBE` keeps all three attempts and cuts the per-attempt wait to 1.5s, taking a read-only probe from ~19s to ~7s and **2.1 minutes off the suite**. It is used ONLY by `readConfiguration()`, which reads the untouched defaults with no mutation between probes and therefore has no re-render to race; every probe that follows a selection, a quantity edit or a Save keeps the full budget.
  11. **`SBQQ__ApplyToProductOptions__c` widens where an attribute lands.** `System Voltage` has it set, so the chosen value is stamped onto every line in the bundle — parent and all ten options — not just the parent. The assertion counts all eleven.
  12. **The inactive tab's features stay in the DOM while hidden, and the unselected tab's are absent entirely.** `iron-pages` renders one page at a time, so a feature on an unopened tab cannot be found at all, while the previously open tab's features linger invisibly. Every locator in the page class filters on visibility and every read is preceded by `openTab()`.
- **1.6** - Subscription lifecycle stages 5-7 (renewal forecast, two contract amendments, renewal quote) in `tests/journeys/subscription-renewal.spec.js`, against the Contract stages 1-4 leave behind. **Two new `@stage:` tags** in Section 3.9 and `scripts/lint-tags.js`: `@stage:renewal-forecast` and `@stage:renewal-quote`. The stage list and state key moved to `tests/journeys/subscription-stages.js`, shared by both journey specs — `resumeGuard()` compares a stage against its POSITION in that array, so two files each declaring their own copy would disagree about what `RESUME_FROM` means and stages would silently run or silently skip rather than erroring. **New freshness guard** at module scope in the new spec: stages 5-7 seed nothing and can only ever consume state from disk, so a run whose `runId` does not match the state file's fails immediately instead of amending a previous run's contract with every assertion still passing. `RESUME_FROM` is the deliberate escape hatch. **`QuoteLineEditorPage` group scoping is now optional** — `scope(groupName)` returns a group section when given a name and the editor frame when given null, because an amendment quote is ungrouped and has no `div.group` anywhere on the page; the grouped path stage 1 depends on is unchanged. Per-line cell and row locators gained a visibility filter, which the ungrouped scope needs to exclude the CSS-hidden mobile copy of the UI and which is a no-op under a group section. New `ContractAmendmentPage` for CPQ's Visualforce `/apex/AmendContract` confirmation screen, new `amendContract`, `orderAndContract` and `openFlatQuoteEditor` flows, edit-modal and Amend surfaces on `ContractPage`, edit-modal and related-list surfaces on `OpportunityPage`.

  Four things were found by running this against the org, and are worth knowing before touching any of it:

  1. **A CPQ-generated quote hangs its own editor in this org.** Amendment and renewal quotes inherit `SBQQ__LineItemsGrouped__c = true`, this org's record-triggered Flow gives them quote line groups on insert, but CPQ creates their lines with `SBQQ__Group__c = null`. The editor then sits in grouped mode with every line belonging to no group and spins forever — no line table, nothing in the DOM or console saying why. Unchecking Group Line Items makes the same quote paint in about ten seconds. That is what `openFlatQuoteEditor` exists for, and why it is a flow rather than a step inside `amendContract`: renewal quotes need it too.
  2. **`pollForFieldValue()` cannot be used on a Date or DateTime field.** It renders the expected value through `formatSoqlValue()`, which quotes strings, and SOQL rejects a quoted date outright (`must be of type date and should not be enclosed in quotes [INVALID_FIELD]`). Poll with `pollForRecords()` and interpolate the date unquoted. Noted at both functions.
  3. **A poll must wait on the CONDITION, not on a row that already exists.** An amendment quote is born carrying a line for every subscription on the contract, so polling for that line by product code returns the pre-edit row instantly and reports a save that has not landed as a wrong value. The quantity belongs in the `WHERE` clause.
  4. **`Contract.SBQQ__Order__c` is not a stable "the Order that created me" pointer.** CPQ repoints it to the most recent Order contracted into the contract — measured 2026-07-28, contract 00000110 was created at 15:04:43 from the original Ongoing Services order and by 15:10:19 its lookup had moved to amendment order 00000126. So the obvious way to assert "the amendment did not spawn a contract" — no Contract points at the amendment Order — passes only in the window before CPQ repoints, which makes it flaky and, when green, evidence of nothing. The spec counts the contracts reachable from every quote and order the journey created instead, and asserts exactly one; counting is immune to the repointing.
  5. **`globalSetup` does not inherit `use.navigationTimeout`.** It runs outside any project, so the frontdoor.jsp navigation was the one navigation in the suite still on Playwright's 30s default — badly out of step with the 180s editor budget and the 180-300s polls around it. On a slow network it fired before a single test had started and named frontdoor.jsp rather than the network underneath. Now an explicit 120s.
  6. **`global-setup.js` now calls `runId()`**, pinning `CPQ_RUN_ID` in the runner before any worker is forked. Nothing else runs in the runner, so without it every worker minted its own id — and since Playwright starts a replacement worker after a worker-level failure, one invocation could write its ledger rows under two different run ids. `runContext.js` had always claimed the runner pinned the value; now something actually does.
- **1.5** - Two silent-execution fixes. **`playwright.config.js` now emits exactly one project**, named for `SF_ENV`, instead of all three orgs (Sections 3.5 and 4). Global setup authenticates one org and writes one session, so three defined projects meant every script passing no `--project` — `test:pr`, `test:smoke`, `test:regression`, `test:serial`, `test:journey` — ran its whole selection three times against that one org, and `--project=uat` without `SF_ENV` reported Developer-org results under the UAT name. A mismatch now fails immediately with `Project(s) "uat" not found. Available projects: "developer"`. **Journeys now set `retries: 0`** on their serial describe (Section 3.6): a serial retry restarts at stage 1, which seeds a new Opportunity and Quote rather than resuming, so each retry left a duplicate record tree behind and re-ran the editor before reaching the failing stage. The project-wide retry budget is unchanged for ordinary specs. Subscription lifecycle stages 2-4 (order, contract, asset) added to `tests/journeys/subscription-lifecycle.spec.js`, with `OrderPage`, `ContractPage` and `AccountPage`, `CpqDataFactory.stampExisting()` and `SalesforceRestClient.patch()`.
- **1.4** - Framework groundwork for the lifecycle suites. **Tag taxonomy replaced entirely** (Section 3.9): the flat `@quote`/`@pricing`/`@approval` + `@smoke`/`@regression` scheme is retired in favour of a namespaced allowlist (`@type:`, `@domain:`, `@stage:`, `@journey:`, `@risk:`, `@speed:`, `@persona:`, plus operational tags), enforced by `scripts/lint-tags.js` (`npm run lint:tags`) in CI. Tags now use Playwright's `tag` option, never title suffixes. `@skip-de` replaces the ad hoc `test.skip(process.env.SF_ENV === 'developer', …)` pattern and is filtered at the runner. **New flows layer** at `src/flows/` (Section 3.15) for business transitions, sitting above `src/pages/` and below `tests/`, one-directional. **New assertion policy** promoted to Section 0 rule 3: act in the UI, assert in the API, spot-check the UI — supersedes the old rule about asserting formatted totals from a data file. **New read-only worker-scoped `sf` fixture** and `src/utils/waitForAsync.js` (Section 3.16) for polling the API rather than the UI, with `AsyncApexJob` diagnostics and full SOQL in timeout errors. **New two-phase run ledger** (`src/utils/runContext.js`, `src/utils/ledger.js`, `scripts/merge-ledger.js`) and **standalone scheduled sweeper** `scripts/cleanup-e2e-data.js` (Section 3.17), dry-run by default, with an exhaustive deletable allowlist asserted disjoint from a protected denylist that includes all Accounts and all CPQ configuration. `CpqDataFactory.quote()` no longer forces `SBQQ__Primary__c: true`. Deleted the `tests/quote`, `tests/pricing` and `tests/approval` specs and `data/cpq-quotes.json` / `data/cpq-pricing.xlsx`; CI now runs a tag-slice matrix on PRs and a separate nightly workflow for journeys and the sweep.
- **1.3** - Replaced the OAuth 2.0 username-password flow with the JWT Bearer flow in `SalesforceAuth.js`, `env.js`, `.env.example`, and every CI example (GitHub Actions, Jenkins, Azure DevOps). Cause: this org (and Salesforce orgs generally, going forward) rejects the username-password flow outright — it can't satisfy MFA/identity-verification challenges, and it's unsupported entirely on the newer External Client App model, independent of the org-wide "Allow OAuth Username-Password Flows" toggle. Added `scripts/generate-jwt-cert.js` (`npm run generate:jwt-cert`) to generate the RSA key pair + self-signed cert into gitignored `.certs/`; `server.crt` is uploaded to the Connected App / External Client App's "Use digital signatures" setting, `server.key` (or `SF_JWT_PRIVATE_KEY` in CI) signs the JWT assertion. `SF_PASSWORD`, `SF_SECURITY_TOKEN`, and `SF_CONSUMER_SECRET` are no longer used anywhere in the framework.
- **1.2** - Install all three browsers (Chromium, Firefox, WebKit). Chromium is the default for every suite and CI run; browser is selected per run with a `BROWSER` variable that `playwright.config.js` reads. Added per-browser npm scripts, CLI examples, a CI note on optional cross-browser matrices, and a gotcha on Chromium as the reference browser.
- **1.1** - Added Section 1.1 Project Initialization: `npm init playwright@latest` is now the required bootstrap (interactive and scriptable forms), with steps to reconcile the scaffold with the CPQ framework and a note on why CI uses `npm ci` instead.
- **1.0** - Initial master set: 14 framework principles, full config, fixtures, CI examples for GitHub Actions, Jenkins, and Azure DevOps.
