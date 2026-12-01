# Content Pages & Conversion Domain (v1.4) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add release domain 10 "Content & conversion" — a deterministic `pages` script subcommand (key-page inventory, footer taxonomy, placeholder/staging artifacts, 404 quality, external-link health) plus judgment checklists COPY-*/TRUST-*/AFF-*, extending market-triage (§8) with CMP-011/012.

**Architecture:** Follows the proven domain-8 two-lane design: deterministic presence checks (`PAGE-*` in `release_audit.py pages`) + judgment checklists (`COPY-*`/`TRUST-*`/`AFF-*` in domains.md §10). Script reuses fetch/decode/parse/probe infrastructure; footer tracking is added to PageParser via a lightweight tag stack. Affiliate checks activate via detection (PAGE-015) or explicit `.release-check.yml` declaration.

**Tech Stack:** Python 3 stdlib (http.server, urllib, html.parser, re), fixture-driven pytest-style harness (`tests/run_fixture_tests.py`).

**Spec:** docs/research-content-pages.md (research report) + user-approved proposal (2026-12-02, incl. decisions: PAGE-010/011 = P1 with sample-content exemption note; AFF-001 unconditional P1, AFF-005 P1 gated on market triage; affiliate activation = detection + declaration + Not-covered fallback; domain name "Content & conversion").

## Global Constraints

- Script is single source of truth for PAGE-* pass/fail; docs never re-judge script status.
- One finding row per ID per run (fold extras into the message).
- GO/NO-GO semantics unchanged: no new P0 escalations.
- Read-only probing (GET only), robots.txt-gated probes, 404 probe uses a random path.
- Every judgment severity default must appear in domains.md §10 and report-guide.md.
- README says "ten domains" after this change; scorecard gains one row.

---

### Task 1: Fixture pages (red)

**Files:**
- Create: `tests/fixture-site/contact.html`, `tests/fixture-site/affiliate.html`, `tests/fixture-site/lorem.html`
- Modify: `tests/fixture-site/shop.html` (footer gains contact/affiliate links + `© 2024 Acme Shop Ltd`)

Expectations the fixture must produce (documented here so Task 2 assertions are mechanical):
- index.html (bare, no footer): PAGE-001/002/003/005 warn · 004 fail (server naked 404) · 006/007/009/014 info · 008 info (no commerce signal in hrefs/title) · 010/011/013 pass · 012 info (no ©) · 015 info (not detected) · 016 review (no footer, not SPA).
- shop.html (footer + commerce title): 002/016 pass · 008 warn (title contains "Shop") · 015 info detected · 012 info (© 2024 stale vs 2026) · 001/003/005 warn · 006/007/009/014 info · 010/011/013 pass · 004 fail.
- lorem.html (lorem ipsum + "Your text here" + staging link + dead external): 010 fail · 011 fail · 013 warn.

Do NOT touch index.html/spa.html/privacy.html/terms.html (existing assertions depend on them).

- [ ] **Step 1:** Write the three new fixture pages + shop.html footer edits.
- [ ] **Step 2:** `grep` sanity: no "TODO/coming soon/lorem" accidentally in index/post/spa/privacy/terms.

### Task 2: Test expectations (red)

**Files:** Modify `tests/run_fixture_tests.py` (add 3 EXPECTED entries + PAGE_FOR mappings)

- [ ] **Step 1:** Add scenario blocks per Task 1 expectations; assert PAGE-SUM info present.
- [ ] **Step 2:** Run `python3 tests/run_fixture_tests.py` → FAIL with "pages: unknown subcommand" (exit 2). Red confirmed.

### Task 3: Script implementation (green)

**Files:** Modify `scripts/release_audit.py`

1. PageParser: `VOID_TAGS` set; `_tag_stack`, `_footer_depth`, `footer_seen`, `footer_hrefs`, `_self_closing`; footer detection on container tags {footer,div,section,nav,aside} whose tag/id/class contains "footer"; hrefs appended to footer_hrefs while footer open; lenient stack pop on endtags.
2. Refactor `_find_policy_link` → core `_match_link(hrefs, base_url, tokens, substrings)` (behavior identical).
3. New helpers: `_find_link_by_substring(page, base_url, substrings)`.
4. Constants: `KEY_PAGE_PROBES` (PAGE-001/002/003/005/006/008/009/014/015 with link tokens + path probes), `COOKIE_LINK_SUBSTRINGS`, `PLACEHOLDER_FAIL_PATTERNS` (lorem ipsum, "your headline/text/title/copy here", "[insert …]", "sample company", "placeholder text/heading/copy"), `PLACEHOLDER_WARN_PATTERNS` (coming soon, hello world!, TBD, TODO, "your company name", "insert your …"), `STAGING_HOST_MARKERS` (staging., stg., dev., development., preprod, pre-prod, localhost, 127.0.0.1, 0.0.0.0, .internal, .local).
5. `cmd_pages(args)`:
   - footer taxonomy PAGE-016 (review when footer undetectable/SPA; warn listing missing privacy/terms/contact; pass otherwise; bloat note folded into message when >60 links)
   - copyright PAGE-012 (info missing/stale `© 20XX` vs current UTC year; pass otherwise)
   - key-page loop: link scan → probe fallback → pass / "linked but errors" warn / miss warn-or-info (PAGE-008 misses = warn iff commerce signal: hrefs or title match cart|checkout|shop|store|buy; PAGE-015 both branches info with AFF-activation/not-detected messages; PAGE-015 evidence carries discovered URL)
   - cookie entry PAGE-007 (substring scan footer+page; info when absent)
   - 404 PAGE-004 (random path `/release-audit-404-probe-<ts>`; 404/410 + ≥300 bytes + has links → pass; naked → fail; 200 → warn soft-404; SPA-shell body or robots-blocked or undecodable → review; other → info)
   - placeholder/staging scan over start page + up to `--max-scan` (default 4) robots-allowed same-origin links: PAGE-010 fail/warn/pass single row; PAGE-011 fail/pass
   - external sample PAGE-013 (≤`--max-external` default 10 from start page; 5xx/400/401/404/410/DNS → warn; 403/429 → info bot-block; else pass)
   - PAGE-SUM info summary line
- [ ] **Step 1:** Implement 1–5.
- [ ] **Step 2:** Run fixture tests → green (all prior assertions intact + new ones pass).

### Task 4: CLI wiring check

- [ ] **Step 1:** `python3 scripts/release_audit.py pages --help` shows url/--max-scan/--max-external + common args.

### Task 5: Documentation sync

**Files:** `references/domains.md`, `references/site-types.md`, `references/report-guide.md`, `SKILL.md`, `templates/release-report.md`, `README.md`, `docs/research.md`

- [ ] **Step 1:** domains.md — new "## 10. Content pages & conversion" (script PAGE table w/ standards+sources; judgment tables COPY-001..005, TRUST-001..004, AFF-001..007 w/ defaults; activation rules; sample-content exemption; homepage-vs-campaign note); §8 adds market-triage extension (US signals) + CMP-011 (EU e-commerce withdrawal disclosure missing, P2) + CMP-012 (DE-facing no Impressum, P2); fixed-ID line becomes CMP-001..012; §7 404 bullet now points to PAGE-004.
- [ ] **Step 2:** site-types.md — matrix row 10 + weights (marketing F · docs L · saas-app F public routes · e-commerce F · hybrid F public routes) + affiliate declaration note.
- [ ] **Step 3:** report-guide.md — judgment namespaces COPY-*/TRUST-*/AFF-*; CMP-001..012; downgrade entries (sample-content products; docs-type courtesy); new quick examples (PAGE-010 → P1, AFF-001 → P1).
- [ ] **Step 4:** SKILL.md — description triggers (landing page review / footer / 内容页 / affiliate); Phase 1 script layer `pages` line; browser layer hero/CTA evidence; judgment layer §10; severity summary (PAGE-010/011 + AFF-001 P1; PAGE-001..003/013 P2); Light mode rows (landing page review / footer / affiliate); Inputs yaml `affiliate:` key.
- [ ] **Step 5:** templates/release-report.md — scorecard row "Content & conversion" (last row).
- [ ] **Step 6:** README.md — "nine domains"→"ten domains"; What-it-checks table row.
- [ ] **Step 7:** docs/research.md — §7 sources entry pointing at docs/research-content-pages.md.

### Task 6: Verification & evaluation

- [ ] **Step 1:** Fixture tests green; record assertion count.
- [ ] **Step 2:** Real-site sanity: `pages` against `https://linear.app` (clean product site) — verify no absurd placeholder/staging false positives; note results for EVALUATIONS.
- [ ] **Step 3:** EVALUATIONS.md — Run 6 entry (fixture counts + real-site observations + known limitations).

### Task 7: Commit

- [ ] **Step 1:** `git add` the 13 touched files; commit `feat: v1.4 content & conversion domain (pages subcommand, PAGE-*/COPY-*/TRUST-*/AFF-*, CMP-011/012)`.
