# BackToLife Docs

Centralised documentation hub for the **Back To Life** platform. This repository uses MkDocs with the Multirepo plugin to pull documentation from three private repositories into a single, searchable, bilingual site.

---

## Architecture

This is a **master docs repository**. It does not contain the source documentation itself — it imports it from each service's own repo at build time.

```
Docs/ (this repo)
├── mkdocs.yml          ← master config: theme, plugins, nav
├── requirements.txt    ← Python dependencies
├── docs/               ← content that lives here (guidelines, landing page)
│   ├── index.md
│   └── guidelines/
└── .github/
    └── workflows/
        └── deploy.yml  ← builds and deploys to GitHub Pages on push to main
```

At build time, the `multirepo` plugin clones each private repository and imports its `docs/` folder, making all content available under a unified nav:

```
multirepo pulls:
  app/docs/*      → served under /app/
  parent/docs/*   → served under /parent/
  backend/docs/*  → served under /backend/
  website/docs/*  → served under /website/
```

---

## Imported Repositories

| Repository | What it contains |
|------------|-----------------|
| `github.com/backtolife/app` | Flutter child app — setup, architecture, features, API, security |
| `github.com/backtolife/parent` | Flutter parent app — setup, features, API, data models, security |
| `github.com/backtolife/backend` | Laravel API — setup, configuration, authentication, endpoints |
| `github.com/backtolife/website` | The static public site: pages and addresses, deploy and operations, channel links |

All four are private. The deploy workflow uses a `GH_TOKEN` secret with `repo` read access to clone them. Add it at **Settings → Secrets and variables → Actions → New repository secret**.

---

## Local Development

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Serve locally

```bash
mkdocs serve
```

The site will be available at `http://127.0.0.1:8000`. The multirepo plugin will clone the three private repos on first run — make sure your local machine has SSH or HTTPS access to them.

### 3. Build (optional)

```bash
mkdocs build --strict
```

Output is written to `site/`. The `--strict` flag treats warnings as errors, matching the CI behaviour.

---

## Contributing to This Repo

Content that lives here (guidelines, landing page) follows the same standards as the imported repos. See the guidelines section of the built site or the files in `docs/guidelines/` directly.

### Bilingual Policy

**Every page must have an English version and a Spanish translation.**

- English file: `page.md`
- Spanish file: `page.es.md`

Write the English version first, then translate. The `i18n` plugin serves the correct version based on the user's selected language. Never create a page in one language without the other.

### 20-Label Standard

Every GitHub issue must have **one label from each of these five groups** before leaving Triage:

| Group | Labels |
|-------|--------|
| **Platform** | `backend` · `parent app` · `user app` |
| **OS** | `android` · `iOS` · `both iOS and android` |
| **Priority** | `critical` · `high` · `medium` · `low` |
| **Sizing** | `S` · `M` · `L` · `XL` |
| **Task Type** | `bug` · `feature` · `enhancement` · `refactor` · `documentation` · `good first issue` |

Full label definitions and the issue template are in `docs/guidelines/issues.md` and `.github/ISSUE_TEMPLATE/standard_task.md`.
