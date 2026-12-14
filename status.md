# Jekyll → Hugo Migration Status

## Session
- Date: 2026-12-14
- Repo: `C:\Users\admin\Documents\GitHub\site`
- Branch: `main`
- Remote: `https://github.com/tecqmate/site.git`
- Request: Migrate the site from Jekyll to Hugo in place, preserving URLs, content, assets, generated files, and site behaviour. Keep all migration state in this file.

## Result
Migration is complete and the site builds cleanly with Hugo. The Jekyll source files have been removed. No commit or push has been made; every change is visible in `git status`.

- Static generator: **Hugo 0.172.0** (`hugo.toml`).
- Source content: `content/` (132 posts + root pages + 6 topic pages).
- Templates: `layouts/` (Go templates; Liquid fully removed).
- Data: `data/` (`links.yml`, `services.yml`, `sponsored.json`, `topics.yml`).
- Assets served as-is: `static/` (`assets/css`, `assets/js`, `assets/images`, `favicon.ico`, `404.html`, `405.html`).
- Tailwind source remains in `assets/css/input.css`; build writes to `static/assets/css/tailwind.css`.
- Deployment: added `.github/workflows/hugo.yml` (GitHub Pages via Actions).

## Preserved URLs / behaviour
- `baseURL = "https://tecqmate.github.io/site/"`; all internal links use `/site/...`.
- Posts: `/:year/:month/:day/:slug/` (Hugo `url:` set explicitly on all 132 posts).
- Category post keeps `/api-security/business-automation/messaging/architecture/2026/11/06/enterprise-webhook-architecture-and-reliable-delivery-pipelines/`.
- Pretty URLs for pages; `archive.html` stays file-style.
- `buildFuture = false` (matches Jekyll `future: false`);
  published posts through **2026-12-14** (80), future posts excluded (52).
- `disableKinds = ["taxonomy", "term", "section", "404"]` so Hugo does not create `/tags/<tag>/` or `/posts/` pages that Jekyll never had.
- `404.html` and `405.html` are plain static redirects in `static/`.
- Generated files still produced at the same paths: `feed.xml`, `sitemap.xml`, `search.json`, `robots.txt`, `llms.txt`.

## Front matter / template compatibility
- `layout:` front matter is ignored safely by Hugo (pages are routed by section/type).
- `seo.type` (tool pages) is honoured for JSON-LD (`WebPage`).
- Post `date:` values use ISO dates; non-ISO values were normalised.
- Front-matter `scripts`, `styles`, `modules`, `inline_scripts` are emitted by `layouts/partials/footer.html`, matching Jekyll's header/footer behaviour (verified on `disc-test`, `qrcode`, `sms-count`, `tiny`, etc.).
- Shortcodes: `editorial-note`, `fashluxee-sponsored`, `topics-list`, `disc-sponsor-link`.
- Root listing pages (`_index`, `archive`, `blog`, `tags`, `sitemap`) hold front matter only; Hugo layouts render the bodies.

## Verification performed
- `hugo --minify` builds: **110 pages, 21 static files, 0 errors**.
- Sitemap parity: all **83** URLs in the live Jekyll sitemap are present; **22** extra URLs are posts dated 2026-12-04…2026-12-14 that the stale live deployment has not published yet. Only difference is timezone notation on 20 `lastmod` values (`+00:00` vs `+05:30`, same instant).
- Tag counts: recomputed independently and matched Hugo output exactly at the 2026-12-14 cutoff (136 unique tags) and at the live 2026-12-03 cutoff (99 tags, 58 guides).
- `search.json`: all **67/67** live entries are value-identical (title, type, tags, topic, series, keywords, url, snippet), plus 22 newer posts. Keyword transliteration matches Jekyll `slugify: "latin"` (e.g. `Hermès` → `hermes`, `T&M` → `t m`, `Buyer's` → `buyer s`).
- `llms.txt`: identical structure/section order and blank lines; all **33** entries that overlap the live file are byte-identical; the 13 live-only entries were pushed out by the section size caps after newer posts were added.
- `feed.xml`: valid Atom XML, 10 newest posts, same entry shape as jekyll-feed (title, link, published, updated, id, CDATA content, author, categories, CDATA summary, `media:thumbnail`/`media:content`).
- `robots.txt`: byte-identical to live.
- `sitemap.xml`, `search.json`, `feed.xml` parse successfully; no U+FFFD anywhere.
- Rendered-text diffs for home/about/archive/blog/tags/sitemap/topics were only newer posts or HTML-entity extraction artefacts.
- Internal-link audit (non-minified build): 0 wrong-prefix links; 12 unresolved targets, all of which are either future-dated posts (2026-12-15…2027-01-13) or `/topics/tools/` and `/topics/fmcg/`. These 404 on the live Jekyll site too; they resolve when the future posts publish.

## Accepted / cosmetic differences
- `hugo --minify` produces minified HTML/XML/JSON; behaviour is unchanged.
- HTML entities differ cosmetically in meta output (`&#43;` for `+` in `article:published_time`, `&#39;` for `'`). Both decode to the intended characters.
- JSON object key order in `search.json` is alphabetical (Hugo) rather than the Jekyll template order; parsed values are identical.
- Hugo writes `lastmod` with the front-matter offset where present; Jekyll normalised to UTC. Same instants.
- `generator` metadata now reports Hugo instead of Jekyll.

## Build / deploy
```powershell
npm ci                # once, to install Tailwind CLI
npm run css:build     # writes static/assets/css/tailwind.css
hugo --minify         # output in public/
```
GitHub Actions workflow `.github/workflows/hugo.yml` installs Hugo 0.172.0, builds CSS, builds with Hugo, and deploys `public/` to GitHub Pages on pushes to `main`. If the repository uses a different Pages source, adjust that setting to "GitHub Actions".

## Files removed (Jekyll)
- `_config.yml`, `Gemfile`, `Gemfile.lock`
- `_data/`, `_includes/`, `_layouts/`, `_posts/`, top-level `topics/`
- Root Jekyll pages/templates: `index.md`, `about.md`, `blog.md`, `contact.md`, `disclaimer.md`, `privacy.md`, `partnerships.md`, `tags.md`, `sitemap.md`, `archive.html`, `404.md`, `405.html`, `llms.txt`, `robots.txt`, `search.json`, `favicon.ico`, and the 9 tool pages.

## Notes for next session
1. Run `git diff --stat` / review `git status` before committing.
2. Optionally confirm GitHub Pages is set to deploy from GitHub Actions.
3. Optional: decide whether to keep `--minify` (current) or drop it for pretty output.
4. Optional: align `sitemap.xml` shape/timezone by overriding Hugo's sitemap template if byte-level parity is ever required.
