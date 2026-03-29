# Case Manager — Irish Solicitor's Practice

> A lightweight, self-contained browser-based case management tool for small Irish solicitor firms.

---

## What This Application Does

**Case Manager** is a zero-infrastructure, single-file web application designed to replace the chaos of Word documents, shared folders, and email threads in a small Irish law practice. It consolidates five core workflows into one tool that runs entirely in your browser — no installation, no server, no database required.

### Core Modules

| Module | Description |
|---|---|
| **Matters (Case Tracking)** | Create, update, and close legal matters with client name, case type, status, and assigned fee earner |
| **Document Management** | Attach file references, record document versions, and add notes against individual matters |
| **Time Tracking & Billing** | Log time entries and disbursements against matters; generate formatted billing summaries for client invoicing |
| **Client Communications** | Maintain a per-matter chronological log of calls, emails, letters, and meeting notes |
| **Court Dates & Deadlines** | Track upcoming hearings, filing deadlines, and statutory time limits in a clear list view |

The application uses **Irish legal terminology** throughout (matter, solicitor, counsel, court sitting, etc.) and reflects Irish workflow conventions.

All data is persisted to **browser localStorage**, meaning your data survives page reloads and browser restarts with no server-side component.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Browser** | Any modern evergreen browser: Chrome, Firefox, Safari, or Edge (latest two major versions) |
| **localStorage** | Must be enabled and not blocked by browser settings or private/incognito mode restrictions |
| **Server (optional)** | Any static file server, or simply open the file directly from your filesystem |

No Node.js, Python, Ruby, or any other runtime is required. No build tools. No package managers.

---

## Installation

There is no installation step. The deliverable is a single self-contained HTML file.

1. **Download** `case-manager.html` (or `index.html` from the `src/` directory).
2. That's it.

---

## How to Run the Application

### Option A — Open directly in your browser (simplest)

```
Double-click case-manager.html
```

or drag and drop the file onto an open browser window.

### Option B — Serve from a local static file server

If you prefer to serve the file over HTTP (e.g. to avoid any `file://` protocol restrictions in certain browsers):

```bash
# Python 3
python3 -m http.server 8080

# Then open:
# http://localhost:8080/case-manager.html
```

```bash
# Node.js (npx, no install required)
npx serve .

# Then open the URL shown in the terminal
```

### Option C — Deploy to any static hosting

Upload `case-manager.html` to any static hosting service (e.g. GitHub Pages, Netlify, an internal web server). The file works correctly when served from any sub-path URL — e.g.:

```
https://yourfirm.ie/tools/case-manager/index.html
```

No root-relative paths are used; no configuration is needed.

---

## Quick Start (5-Minute Guide)

1. **Open** the file in your browser.
2. Navigate to the **Matters** tab and click **New Matter** to create your first case.
3. Fill in the client name, case type, and assigned fee earner, then save.
4. Go to **Time & Billing**, select your new matter, and log a time entry.
5. Go to **Court Dates**, select the matter, and record an upcoming hearing.
6. Click the **Help / How to Use** tab at any time for embedded in-app guidance covering all five modules.

---

## How to Run the Tests

The test suite is a self-contained HTML test runner located in the `src/` directory.

### Run tests in a browser

```bash
# From the project root, serve the directory:
python3 -m http.server 8080

# Then open in your browser:
# http://localhost:8080/src/index.html
```

The test runner loads automatically and executes all test cases inline, reporting pass/fail results on screen.

### Test results

Pre-recorded test results from the most recent test run are stored in the `test-results/` directory for reference.

---

## Project Structure

```
.
├── case-manager.html        # Primary deliverable — open this in your browser
├── src/
│   └── index.html           # Latest build / development copy
├── artifacts/
│   ├── index.html           # Archived build artefact
│   ├── charter_v1.json      # Project charter (v1)
│   ├── charter_v2.json      # Project charter (v2)
│   ├── domain_context_v1.json
│   ├── prd_v1.json          # Product requirements document
│   ├── task_plan_v1.json    # Delivery task plan
│   ├── ux_spec_v1.json      # UX specification
│   └── ...
├── tests/                   # Test artefacts
├── test-results/            # Test run outputs
└── README.md                # This file
```

---

## Configuration Options

The application is intentionally configuration-free for end users. All settings are managed through the in-app interface. The following behaviours are worth noting:

### localStorage keys

All data is stored under the following `localStorage` keys (prefix: `caseManager_`):

| Key | Contents |
|---|---|
| `caseManager_matters` | Array of matter/case records |
| `caseManager_documents` | Document references per matter |
| `caseManager_timeEntries` | Time and disbursement entries |
| `caseManager_communications` | Client communication log entries |
| `caseManager_courtDates` | Court dates and deadline records |

You can inspect or back up your data at any time via your browser's Developer Tools → Application → Local Storage.

### Billing & Print

- Navigate to **Time & Billing**, select a matter, and click **Print Billing Summary**.
- The browser's native print dialog will open with a clean, client-ready layout.
- PDF generation is not included in this version; use your browser's "Save as PDF" print option if a PDF is required.

### Data Portability

- Use the **Export** button (where available in each module) to download a JSON snapshot of your data.
- To restore data, use the **Import** option and select a previously exported JSON file.
- To clear all data, use the **Clear All Data** option in the Settings panel (irreversible — back up first).

---

## Constraints & Scope

| In Scope | Out of Scope |
|---|---|
| Metadata, file names, dates, notes for documents | Actual binary file storage / upload |
| On-screen billing summary with print support | PDF generation |
| localStorage persistence | Server-side database or cloud sync |
| Single self-contained HTML file | Multi-file builds, CDN dependencies, backend APIs |
| Irish legal terminology and workflows | Multi-jurisdiction or international law workflows |

---

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Chromium (latest 2 versions) | Full support |
| Firefox (latest 2 versions) | Full support |
| Safari (latest 2 versions) | Full support |
| Edge (latest 2 versions) | Full support |
| Internet Explorer | Not supported |

> **Note:** Private/Incognito browsing modes may restrict localStorage. Data will not persist across sessions when using these modes.

---

## Licence & Usage

This application was built for use by small Irish solicitor practices. All data remains on your own device — nothing is transmitted to any external server.

---

*Built by the Hermes Org autonomous delivery system.*

---

*Built by [HermesOrg](https://hermesforge.dev/org) — an orchestration of distinct AI personas working in concert. Product Manager → Designer → Engineer → QA, each contributing expertise to build something real.*
