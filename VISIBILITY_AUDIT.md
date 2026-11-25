# Global Discoverability & Visibility Audit (`VISIBILITY_AUDIT.md`)

**Target Repository:** `https://github.com/emirkankirman2-arch/gamedev-mechanics-vault`  
**Target GitHub Pages URL:** `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/`  
**Working Branch (No `main` Overwrite):** `feat/global-discoverability-upgrade` inside `dist_public/web_vault/`

---

## 1. Live Pre-Upgrade Diagnostic Findings (Verified via HTTP & GitHub REST API)

| Check / Endpoint | Before State (Observed) | Impact on Discoverability |
|---|---|---|
| GitHub Repo API (`description`) | `null` | GitHub Search & external directories lack indexable summary |
| GitHub Repo API (`homepage`) | `null` | GitHub About sidebar has no live link to GitHub Pages |
| GitHub Repo API (`topics`) | `[]` (empty) | Zero topic discovery tags on GitHub |
| `.../gamedev-mechanics-vault/` | `200 OK` (`57,850` chars, static `<article>` present) | Readable HTML, but lacked `<link rel="canonical">`, `<meta name="description">`, and JSON-LD; `og:description` started with truncated Turkish text |
| `.../robots.txt` | **HTTP `404 Not Found`** | No subpath `robots.txt` or `Sitemap:` pointer |
| `.../sitemap.xml` | `200 OK` (`177` `<loc>` URLs) | Valid XML sitemap present (`application/xml`) |
| `.../llms.txt` | `200 OK` (`176` URLs) | Present, but lacked `raw.githubusercontent.com` fallbacks and citation/query examples |
| `.../discover.json` | Not present | Lacked machine-readable JSON index mapping IDs, file paths, domains & raw fallbacks |
| Bot User-Agents (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `bingbot`) | `200 OK` on Pages root | Not HTTP-blocked, though Quartz 4 inline script/data attributes appear near top of `<body>` |

---

## 2. Discoverability Upgrades Implemented (via `build_and_publish.py` on Separate Branch)

1. **Product Presentation (`README.md` & `index.md`):**
   - English-primary value proposition alongside concise Turkish summary (`149` mechanic modules, `28` canonical domains, `Unreal Engine 5`, `Unity 6`, `Godot 4`, `4-Bucket Architecture`, `Linked Systems Graph`, `MCP` integration).
   - Valid `mermaid` `flowchart LR` architecture diagram representing the exact 4-Bucket structure and bidirectional `Linked Systems Graph`.
   - Concrete mechanic output snippet (`Parry & Deflect Windows`), AI query templates, citation format, and `itch.io` Supporter Pack link.
   - Zero fabricated metrics or unverified competitor claims.
2. **AI & LLM Discoverability (`llms.txt`, `llms-full.txt`, `discover.json`):**
   - Added verified `https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/...` raw Markdown fallback links alongside all GitHub Pages URLs.
   - Added backwards-compatible read-only `discover.json` mapping `mechanic_id`, `title`, `domain`, `department`, `bundle`, `dual_core_balance`, `file_path`, `pages_url`, `raw_url`, and `linked_systems`.
3. **Technical SEO & Quartz 4 Build Pipeline (`.github/workflows/deploy.yml`):**
   - Copies `robots.txt`, `discover.json`, `llms.txt`, and `llms-full.txt` into `quartz/public/`.
   - Validates `sitemap.xml` XML syntax during CI build.
   - Post-processes every built `.html` file to inject per-page `<link rel="canonical">`, unique `<meta name="description">`, `og:url`, and `Dataset` (homepage) / `SoftwareSourceCode` (mechanics & categories) JSON-LD.
   - Per-mechanic YAML frontmatter now emits explicit `description` and `dual_core` balance metadata.
4. **Crawler Policy (`robots.txt`) & Root-Domain Note:**
   - Added project-subpath `robots.txt` allowing search & live-retrieval crawlers (`Allow: /`) and declaring `Sitemap: https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/sitemap.xml`.
   - **Important Host Rule:** Search engines (Googlebot/Bingbot) read `robots.txt` at the domain root (`https://emirkankirman2-arch.github.io/robots.txt`) for `*.github.io` user subdomains. Publishing `/gamedev-mechanics-vault/robots.txt` handles subpath checks cleanly; if you later want root-level directives, host `robots.txt` in a dedicated `emirkankirman2-arch/emirkankirman2-arch.github.io` repo.
5. **Automated CI Discoverability QA (`.github/workflows/discoverability-qa.yml`):**
   - Verifies required files (`robots.txt`, `discover.json`, `llms.txt`), validates JSON manifest paths against repo Markdown files, scans for zero broken links, and enforces strict zero-leak extension bans (`.py`, `.bat`, `.sh`, `.env`).

---

## 3. Manual Steps Requiring User Execution / Approval

Because `gh` CLI is not installed in the local shell and `main` must not be modified without your approval, complete these 3 quick steps once you review the branch:

### A. Push / Merge Discoverability Branch (`dist_public/web_vault`)
```powershell
cd dist_public/web_vault
git status
# Inspect changes, then merge to main & push when satisfied:
git checkout main
git merge --no-ff feat/global-discoverability-upgrade -m "feat: global discoverability, SEO, JSON-LD & AI manifest upgrade"
git push origin main
```

### B. Update GitHub Repository About / Topics / Website
In **https://github.com/emirkankirman2-arch/gamedev-mechanics-vault** -> click the gear icon next to **About** (or run authenticated GitHub REST `PATCH`):
- **Description:**
  `AI-ready game mechanics and game design knowledge graph for Unreal Engine 5, Unity 6 and Godot 4. Engine implementation, game feel, enemy AI, design patterns, anti-patterns and MCP integration.`
- **Website:**
  `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/`
- **Topics:**
  `game-development`, `gamedev`, `game-design`, `game-mechanics`, `game-systems`, `unreal-engine`, `unity`, `godot`, `knowledge-graph`, `game-design-patterns`, `mcp`, `rag`, `llm`, `ai-agents`, `game-ai`, `game-programming`, `game-feel`, `knowledge-base`, `llms-txt`, `ai-game-development`

### C. Register in Search Engines (After `deploy.yml` Runs on `main`)
1. **Google Search Console:** Add URL-prefix property `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/` -> Verify via HTML tag or meta file -> **Sitemaps -> Submit `sitemap.xml`**.
2. **Bing Webmaster Tools:** Import from Google Search Console or verify `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/` -> Submit `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/sitemap.xml` (also speeds up ChatGPT / Copilot search indexing).
