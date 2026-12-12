# Troubleshooting — MLBB Database

Every problem hit while building or running MLBB Database, with cause and the fix that shipped. Read this before debugging — most traps are environment-specific and repeat.

## 1. Setup & environment

### 1.1 Windows contributors hit line-ending churn in generated Markdown/JSON
- **Problem:** Problem: hero Markdown regenerated on Windows flipped line endings, producing whole-file diffs.
- **Cause:** Cause: CRLF working-tree defaults vs LF-committed generated files.
- **Fix:** Fix: pinned LF via `.gitattributes` (commit `fix: pin LF line endings via .gitattributes`); regenerate on any OS and diffs stay content-only.

### 1.2 Portable script paths on Windows
- **Problem:** Problem: generation/validation scripts assumed POSIX paths.
- **Cause:** Cause: scripts were authored on Linux first.
- **Fix:** Fix: made script paths portable (commit `fix: portable script paths, untrack VitePress cache, CI builds docs`) and verified `npm ci && npm run parse && npm test && npm run docs:build` from a clean clone.

## 3. Build & typecheck

### 3.1 Populate template emitted a blank line in frontmatter
- **Problem:** Problem: `scripts/populate-all-heroes.mjs` generated frontmatter with a stray blank line that broke downstream parsing expectations.
- **Cause:** Cause: template string emitted an empty line inside the frontmatter block.
- **Fix:** Fix: corrected the template emission (commit `fix: populate template emits frontmatter blank line`); CI (`build-and-validate.yml`) regenerates and validates on every push.

### 3.2 VitePress cache committed to git
- **Problem:** Problem: `docs/.vitepress/cache` (and dist output) were tracked, causing churn and stale artifacts.
- **Cause:** Cause: cache directory not ignored when the docs site was added.
- **Fix:** Fix: untracked the cache and ignored `docs/.vitepress/cache/` and `docs/.vitepress/dist/` while keeping config/components tracked.

## 7. Publishing & repo

### 7.3 Manual `workflow_dispatch` Pages deploy failed once while push deploys succeeded (2026-12-10)
- **Problem:** Problem: run `48606326606` (Deploy VitePress to GitHub Pages, dispatch) failed; the same-day push-triggered deploy (`48600862331`) succeeded.
- **Cause:** Cause: GitHub Pages deployment is known to fail transiently on artifact availability (see also pri-scraper troubleshoot 4.4 for the same-day outage signature); the site content itself validated and built fine.
- **Fix:** Fix: re-run the deploy workflow; if failures repeat, check <https://www.githubstatus.com/> before debugging content. The thin `lint.yml` added today gates `npm ci`, `npm run parse` and `npm test` independently of Pages deployment.

### 7.4 App manifest could be published to npm by accident
- **Problem:** Problem: `package.json` had no `private` guard although this is a VitePress docs app, not an npm library.
- **Cause:** Cause: manifest grew from scaffolding defaults.
- **Fix:** Fix: set `"private": true` deliberately (2026-12-12); `engines.node >=18` and the lockfile remain the install contract via `npm ci`.

---
*Last updated 2026-12-12 alongside the githubfixer repair pass. Add an entry whenever a problem costs more than 15 minutes to diagnose.*
