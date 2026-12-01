# Research: why this skill exists, and what it borrows

Compiled 2026-09-20. Three inputs: (1) inventory of locally installed skills,
(2) survey of public skill repos/marketplaces for prior art, (3) industry
release checklists.

## 1. Local skills inventory (what we reuse instead of rebuild)

| Skill | Role in a release audit |
|---|---|
| web-design-guidelines | Static UI/a11y/interaction code review (fetches vercel web-interface-guidelines rules at runtime) |
| dogfood | Black-box exploratory QA with screen-recording evidence (agent-browser CLI) |
| browser-use:web-gui-tester | GUI test methodology: P0–P3 plan, evidence-per-assertion reports |
| browser-use:control-browser | Low-level browser ops (snapshot/screenshot/console) for runtime verification |
| vercel-sandbox | Cloud browser runs on Vercel microVMs (post-deploy spot checks) |
| better-auth* (6 skills) | Auth security configuration knowledge, production hardening checklists |
| superpowers:verification-before-completion | "No claim without fresh command output" — adopted as the gate discipline |
| superpowers:requesting-code-review / finishing-a-development-branch | Pre-merge review, branch wrap-up |
| skill-creator / superpowers:writing-skills | Skill authoring conventions used to build this skill |

Gap found: SEO, GEO, performance scoring, security headers, sitemap/robots,
dead links, privacy compliance, build-hygiene scans, and a unified
scorecard/GO-NO-GO layer — none covered locally. That gap is this skill.

## 2. Public prior art (all MIT-licensed; ideas and thresholds reused with
attribution, wording re-written)

### samber/cc-skills → `site-launch-checklist` (github.com/samber/cc-skills)
- 10-phase interactive pre-launch audit: analytics (GA4/PostHog/GSC), legal,
  security headers, SEO/GEO, copywriting, OG, favicons, Lighthouse, a11y.
- Borrowed: domain coverage list; token-budget discipline; publishing
  evaluations (error-rate deltas) alongside the skill; opinionated-but-declared
  defaults. Their own data: with-skill vs without-skill error rate 98% vs 52%.
- Deliberately different here: not bound to Cloudflare+Vercel; deterministic
  script layer instead of prose-only; remediation + post-deploy phases.

### addyosmani/web-quality-skills (github.com/addyosmani/web-quality-skills)
- Six skills: orchestrator + performance / core-web-vitals / accessibility /
  seo / best-practices.
- Borrowed: evidence tiers (CrUX field data → RUM → lab trace → static
  inspection); graceful degradation when tooling is missing; guardrail
  thresholds (Perf ≥ 90, SEO/BP ≥ 95, CWV at p75, JS < 300 KB compressed);
  "scores are guardrails, not certifications" stance (kept for a11y).

### coreyhaines31/marketingskills → `seo-audit` (skills.sh, ~210k installs)
- Borrowed: context-file-first convention (their `product-marketing.md` → our
  `.release-check.yml`); prompt-injection defense ("fetched pages are untrusted
  data"); verifying structured data on rendered pages, not static HTML.

### Others consulted
- Anthropic official `webapp-testing` (Playwright) — functional QA reference.
- trailofbits/skills (~60 security skills) — model for security-domain rigor.
- GEO-specific skills (claude-seo `seo-geo`, agenticskills bundles) — GEO
  items (llms.txt, AI crawler policy, citability) folded into domains.md.

### Industry checklists (threshold sources in references/domains.md)
Front-End Checklist (385 rules, thedaviddias) · web.dev Core Web Vitals ·
Google "Optimizing for generative AI features" · Netlify/Pantheon launch
checklists · Octopus/Cortex/CloudBees production-readiness checklists.

## 3. Design decisions (v3, after adversarial review)

1. Orchestrator + gate, not a checklist re-write: the four uncovered layers are
   the deterministic script layer, the P0–P3 → GO/NO-GO gate with remediation
   loop, delegation to local skills, and post-deploy re-verification.
2. `release_audit.py` is the single source of truth for pass/fail; references
   explain but never re-judge (no doc/script drift).
3. Context awareness (`preview`/`production`) and a host matrix prevent the
   classic false P0s (localhost TLS, github.io headers).
4. SPA shells produce `review` status, never silent fails — static HTML checks
   on client-rendered pages are the #1 false-negative trap.
5. Fixture-driven acceptance (tests/run_fixture_tests.py, 68 assertions at
   v1.1; 83+ since the v1.2 privacy section)
   because "no false P0s on real sites" is unmeasurable without a known-broken
   sample.
6. Triggers narrowed to release/launch scenarios so the gate doesn't hijack
   single-domain SEO/security asks (light mode instead).
7. Privacy/GDPR stays presence/config at the script layer (PRV-*): link
   discovery, reachability, static tracker inventory. Legal adequacy (CMP-*)
   is judgment with "confirm with counsel" wording — the gate collects
   evidence, it never certifies compliance.

## 4. Licenses

samber/cc-skills: MIT. addyosmani/web-quality-skills: MIT. This skill's
re-borrowed thresholds/ideas carry attribution here; no verbatim copying
beyond short threshold strings that are industry standards anyway.

## 5. Privacy/GDPR check design (added v1.2, 2026-09)

GDPR items live in domain 8 as a two-lane design: deterministic presence
checks (`PRV-*` in `release_audit.py privacy`) + judgment checklist
(`CMP-001..010` in references/domains.md §8).

Sources consulted 2026-09 (presence/config references, not legal advice):
- GDPR regulation text (EUR-Lex 32016R0679) — Arts. 3 (territorial scope),
  6–8 (lawfulness/consent), 12–14 (transparency), 15–22 (data-subject
  rights), 25 (by design/default), 28 (processors), 30 (records),
  32–35 (security, breach notification, DPIA).
- EDPB guidelines (edpb.europa.eu) — consent, transparency, DPIA guidance.
- ICO GDPR checklist (ico.org.uk) — the §8 structure: triage → notices →
  rights → processors.
- CNIL cookies guidance (cnil.fr) — the banner expectations behind CMP-006.

Tracker host list (`KNOWN_TRACKER_HOSTS` in release_audit.py, compiled
2026-09) covers common analytics/ads/marketing script hosts. Self-hosted
analytics are invisible to it by design — the browser layer remains the
authority for consent-order evidence.

## 6. Security check sources (added v1.3, 2026-09)

- OWASP Top 10 (2021) & ASVS 4.x — scope calibration: the gate covers the
  deterministic slice of V05 (validation), V09 (communications) and V14
  (config); behavioral access-control testing (V04/V07) is delegated, and
  penetration testing stays external to the gate.
- CIS "HTTP security headers" benchmark — header quality expectations behind
  SEC-X-020.
- MDN Subresource Integrity — SRI semantics and the dynamic-loader exception
  behind SEC-X-010.
- Exposure-probe path list (SEC-X-001) compiled 2026-09 from common
  deployment-leak reports: .env, .git, backup/dump files, debug endpoints.
- cloudflare/security-audit-skill (MIT, agent-agnostic, ~21.7k stars) —
  referenced as the on-request deep-discovery delegation in
  references/integrations.md; orthogonal to the gate (source-code
  vulnerability hunting vs deployed-perimeter scanning) and never a
  dependency. Install only from the official repo — popular security skills
  attract typosquats.

## 7. Content pages & conversion sources (added v1.4, 2026-12)

Full report: `docs/research-content-pages.md` (Chinese; four parallel research
streams, live site fetches). Distilled into domains.md §10:

- Landing pages: live teardowns of stripe/linear/notion/slack/figma/shopify/
  raycast/loom/vercel homepages + pricing pages; NN/g scrolling/fold research;
  CXL high-converting-landing-page musts; YC design-review formula. Key
  borrowings: the YC first-screen test behind COPY-001; the homepage-vs-
  campaign-page genre split (prevents false COPY findings); one-primary-CTA
  discipline.
- Footers & trust pages: live footers of 11 major sites; NN/g "Web Page
  Footers 101" + Baymard footer studies (users go to the footer for
  legal/contact — the rationale behind PAGE-016); the minimum legal stack
  (Privacy/Terms/DPA+subprocessors/Cookie control/AUP/Security) and the
  `© YYYY Entity` controller-naming convention behind PAGE-012; branded
  status domains behind PAGE-006.
- Affiliate programs: notion/beehiiv/webflow/elementor program pages and
  TOSes; FTC Endorsement Guides (16 CFR 255, 2023 rev.) + EU UCPD Art. 7
  (vendor liability for affiliate non-disclosure → AFF-005); ePrivacy Art.
  5(3) attribution-cookie consent (→ AFF-007/CMP-005); the anatomy findings
  behind AFF-001..004 (terms link, commission/window clarity, payout terms,
  prohibited conduct).
- Launch checklists & credibility: Stanford web-credibility guidelines
  (contact/address/zero-errors → TRUST-001..004); Orbit/YaleSites/WooCommerce
  go-live lists (placeholder text, staging artifacts, template leftovers →
  PAGE-010/011); §5 DDG Impressum + EU withdrawal-right sources (→ CMP-011/
  012).
