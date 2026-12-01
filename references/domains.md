# Domains, checks and thresholds

What to check per release domain. Rows with a script ID are decided by
`scripts/release_audit.py` — run it, don't re-derive. Rows marked *judgment*
are yours to verify; the "how" column says what counts as evidence.

Threshold sources were last reviewed **2026-09**; re-check before relying on
numbers that may have moved (Core Web Vitals, crawler lists).

## 1. Build hygiene (BUILD)

| Check | Standard / how | Fix |
|---|---|---|
| SEC-M-001..005 | Script `secrets <dist>`: no source maps, no .env, no credential patterns in the bundle | Rotate any leaked credential, rebuild |
| Build passes (judgment) | Run the project's build command; a release audit on a red build stops there | Fix build errors first |
| Dependency vulns (judgment) | `npm audit --omit=dev --json` (attach output as evidence) / `pnpm audit --prod` / `pip-audit` for Python; block on high/critical in prod deps | Bump or patch; document accepted risk |
| Types/lint/tests (judgment) | Project's own checks green | Fix before further audit |

## 2. HTTP & infrastructure (headers script)

| ID | Check | Standard |
|---|---|---|
| HTTP-001/002 | HTTPS everywhere, HTTP→HTTPS 301 | All major checklists; skip on `preview` context (warn) |
| SEC-001 | Content-Security-Policy present | Start `Content-Security-Policy-Report-Only`, tighten, then enforce |
| SEC-002/003/004/005 | XCTO nosniff · X-Frame-Options or CSP frame-ancestors · Referrer-Policy · Permissions-Policy | OWASP Secure Headers project |
| SEC-006 | HSTS once HTTPS enforced (production) | e.g. `max-age=31536000` |
| SEC-007 | Cookies: Secure · HttpOnly · SameSite | Session + auth cookies at minimum |
| COMP-001 / PERF-002 | gzip/brotli/zstd on HTML | Lighthouse "text compression" audit |
| PERF-003 | Cache-Control on documents | HTML `no-cache`; hashed assets `immutable` |
| MIXED-001 | No http:// subresources on HTTPS pages | Browser blocks/mixed-badge risk |
| REDIR-001 | Redirect chains ≤ 3 hops | Each hop adds latency; update links |

## 2b. Security review — exposure, SRI, CSP quality (script `security` + judgment)

Findings scorecard into "HTTP & infrastructure" (SEC-X-*) and "Build hygiene"
(SEC-M-006/007). The gate is a presence/config perimeter scan — it is **not a
penetration test**: no injection payloads, no auth-bypass attempts, no
rate-limit probing. Applies to every site type (domain 2 weight is F).

Script (`security <url>`, homepage + one key route; all GET-only):

| ID | Check | Standard / how |
|---|---|---|
| SEC-X-001 | Sensitive paths exposed (/.env, /.git/HEAD, /.DS_Store, backup/dump files, /actuator/env, /debug/vars, …) | 200 with body ≠ the 404/fallback reference → fail; 401/403 = protected |
| SEC-X-010 | Cross-origin scripts/styles without `integrity` (SRI) | warn; dynamic loaders (tag managers) → info, restrict via CSP instead |
| SEC-X-020 | CSP quality: 'unsafe-inline'/'unsafe-eval' in script context, wildcard or missing script allowlist, Report-Only at launch | warn / info |
| SEC-X-030 | 404 page leaking framework/debug signatures (Traceback, DEBUG=True, …) | warn |
| SEC-X-040 | CORS: wildcard → info; reflecting a probe Origin with credentials → fail | one GET with a canary Origin header |
| SEC-X-050 | TLS verification failure diagnosis (expired/self-signed/hostname) | fail — fix the certificate, not infrastructure |
| SEC-M-006/007 (`secrets` extension) | Dangerous sinks in shipped JS: innerHTML assignment, dangerouslySetInnerHTML, document.write, eval, new Function, v-html; postMessage '*' target | warn with file:line — exploitability is your judgment |

Judgment: CSP policy review against the app's real inline-script needs ·
dependency audit per §1 (evidence attached) · secrets rotation policy.

Questionnaire (ask; record answers as findings — the user's statement is the
evidence): rate limiting on auth endpoints? · MFA available for admin roles? ·
backup restore rehearsed (not just taken)? · CI/CD least-privilege (workflow
permissions, pinned actions)?

Delegation: access-control / IDOR / session flows → `browser-use:web-gui-tester`
with user-approved test credentials only (integrations.md). A periodic
external penetration test stays outside this gate — recommend one before
major launches. For agent-driven deep discovery in that slot, delegate to
`security-audit` (cloudflare/security-audit-skill, on request only — see
integrations.md); it complements but never replaces a human pentest on
high-stakes launches.

Sources: OWASP Top 10 (2021) & ASVS 4.x · CIS HTTP security headers benchmark ·
MDN Subresource Integrity — reviewed 2026-09.

## 3. SEO (meta / discovery / links scripts)

| ID | Check | Standard |
|---|---|---|
| SEO-001/002 | Title present, 10–60 chars | Front-End Checklist (2026): unique per page, ~50–60 chars |
| SEO-003/004 | Meta description present, 50–160 chars | Same source |
| SEO-005 | `rel=canonical` → final URL (no redirect targets) | Front-End Checklist |
| SEO-006/007 | Exactly one descriptive `<h1>` | Same source |
| SEO-008/009 | JSON-LD valid; present on content pages | schema.org; validate in browser for SPAs |
| SEO-010 | No accidental `noindex` on key routes | Homepage noindex = P0 |
| SOC-001..003 | OG title/description; og:image ~1200×630 | Front-End Checklist: 1200×630 recommended |
| DIS-000..008 | robots.txt reachable; sitemap valid; no 4xx/noindex/robots-blocked URLs inside the sitemap | sitemaps.org protocol |
| LNK-001..004 | No broken internal links; chains ≤ 2 hops | Crawl evidence from `links` |
| PWA-001/002 | Favicon set; manifest linked | Front-End Checklist |
| BASE-001/002 · A11Y-001 | charset · viewport · `lang` | HTML spec / WCAG 3.1.1 |
| SPA shells (JS-001) | Never fail static-HTML checks on a client-rendered shell — verify rendered DOM in a browser first | SEO audit lesson: JS-injected tags are invisible to static fetches |

## 4. GEO — AI search readiness (partly script, partly judgment)

Script: `GEO-001/002` (llms.txt), `DIS-007` (AI crawler rules summary).

AI crawler policy (judgment): decide **deliberately**, per business goal, which
of these may crawl. There is no universally correct answer; an unstated default
is the finding. List reviewed 2026-09:

`GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, Claude-SearchBot,
PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended, Bytespider,
CCBot, Amazonbot, Meta-ExternalAgent`

Citability checklist (judgment; verify on rendered pages):
- Server-rendered or prerendered HTML — AI fetchers do not run your JS.
- Question-shaped H2s with a direct 40–60 word answer directly under them.
- Facts/numbers in tables or short lists, with sources and a visible date.
- Author + last-updated on content pages; `FAQPage`/`HowTo` schema where honest.
- Stable, descriptive slugs; no content gated behind interaction.
- `llms.txt`: a short markdown map of key pages at `/llms.txt` (emerging
  standard — recommend, don't demand).

Sources: Google "Optimizing for generative AI" guide (developers.google.com,
2026); llms.txt proposal (llmstxt.org).

## 5. Performance (run_lighthouse.sh + judgment)

| Check | Threshold | Source |
|---|---|---|
| Lighthouse Performance | ≥ 90 (mobile, lab) | web.dev/Lighthouse, reviewed 2026-09 |
| LCP / CLS / INP | < 2.5 s / < 0.1 / < 200 ms (75th percentile field data) | web.dev Core Web Vitals |
| Page weight | < 1500 KB total; JS < 300 KB compressed | Front-End Checklist; addyosmani/web-quality-skills budgets |
| Fonts/images | woff2 + preload; WebP/AVIF with fallback | same |

Lab scores from `run_lighthouse.sh` are evidence, not verdicts — pair a failing
score with the trace file it emits before prescribing fixes.

## 6. Accessibility (delegation + judgment)

- Static code review: delegate to `web-design-guidelines` (cheap, high signal).
- Runtime: Lighthouse accessibility category; `npx axe` per key page if available.
- Spot-check in browser: keyboard-only path through the main flow, visible focus,
  contrast ≥ 4.5:1 body text, 400% zoom reflow without horizontal scroll.
- Lighthouse a11y 100 ≠ WCAG conformant — report automated score as coverage,
  never as certification.

## 7. Functional QA (delegation)

- Minimum: smoke the P0 flows (signup, login, core action, purchase if any) via
  `browser-use:web-gui-tester` with a written test plan.
- Console must be clean of errors on key routes (capture evidence per route).
- 404 page styled: script-owned since v1.4 — `pages` subcommand PAGE-004
  probes a random path. Hand-check only LNK-001 targets.
- Full exploratory pass = `dogfood` — only on explicit request (expensive).

## 8. Privacy & compliance — GDPR / terms / privacy policy (script `privacy` + judgment; never legal advice)

Three steps: **triage** whether GDPR applies → deterministic evidence (script
`PRV-*`) plus browser evidence → judgment checklist (`CMP-*`) and the processor
questionnaire. Everything is presence/config with evidence; every finding says
"confirm obligations with counsel". Never state or imply legal compliance.

### Step 0 — GDPR applicability triage (always run; cheap)

Record one of: "GDPR applies" or "does not apply — because …". Signals:
EU locales/hreflang, EUR pricing, `.eu` domain, EU-targeted marketing,
analytics collecting EU visitors. Non-applicability: explicit EU/EEA
geo-blocking or an internal-only tool. **An unstated default is the finding**
(CMP-002). Record the decision in `.release-check.yml` (`compliance.gdpr`) and
echo it in the report under the verdict. Adjacent regimes (UK GDPR,
CCPA/CPRA): one awareness line, not a full pass.

The same triage drives the §10 legal increments — one market read, several
consumers: DE-facing → Impressum (CMP-012), EU-facing e-commerce → withdrawal
disclosure (CMP-011), CA-facing → "Your Privacy Choices" link. US-facing
signals (USD pricing, en-us locale, .com/.us) join the triage for AFF-005.

### Script layer — `release_audit.py privacy <url>` (homepage + one key route)

| ID | Check | Standard / how |
|---|---|---|
| PRV-001/002 | Privacy policy / terms link discoverable | `<a href>` slug keywords + common-path probes (/privacy, /privacy-policy, /datenschutz, /terms, /agb, …) |
| PRV-003/004 | Discovered policy / terms page fetches 200 | 404/error → warn |
| PRV-005 | Policy page contains a keyword floor (personal data, cookie(s), GDPR/DSGVO, privacy, 隐私 …) | floor only — content adequacy is CMP-003 |
| PRV-010 | Known third-party trackers in static HTML (`KNOWN_TRACKER_HOSTS` in the script, compiled 2026-09) | `review` — resolve in the browser layer before assigning severity |
| PRV-011 | No known trackers in static HTML (`review` on an SPA shell — static HTML proves nothing) | pass |

Site-type weighting: where the matrix below gives §8 `—` or `L (if tracking)`,
PRV-001/002 warns are courtesy info (see report-guide downgrades), not findings.

### Browser layer (evidence for CMP-005/006/007)

- For each PRV-010 `review`: watch network activity before any consent
  interaction — a tracker request that fires pre-consent → CMP-005.
- Banner quality: reject as easy to reach as accept? granular categories?
  choice changeable later? (CMP-006)
- Account-holding apps: a delete-account / data-export entry point exists —
  presence only, never submit real data. (CMP-007)

### Judgment checklist (CMP-*; default severities — `severity_overrides` wins)

| ID | Check | Default |
|---|---|---|
| CMP-001 | Collecting personal data with no privacy policy | P0 |
| CMP-002 | GDPR applicability never assessed / decision unrecorded | P2 |
| CMP-003 | Policy missing required disclosures: controller identity & contact, purposes, legal bases, data categories, recipients, third-country transfers + basis, retention periods, data-subject rights, right to lodge a complaint | P1 |
| CMP-004 | No terms of service on an account-holding or purchase app | P2 |
| CMP-005 | Third-party trackers fire before consent (EU-facing) | P1 |
| CMP-006 | Consent banner one-sided (reject harder than accept, no granularity, no withdrawal) | P2 |
| CMP-007 | No data-subject-rights affordances (account deletion / data export) | P1 (saas-app, e-commerce) |
| CMP-008 | Processor questionnaire incomplete: vendors without DPA; transfers without SCC/adequacy basis | P2 |
| CMP-009 | High-risk processing without a DPIA (large-scale profiling, special-category data, children's data) | P2 |
| CMP-010 | Retention schedule / breach-response process unknown | P3 |
| CMP-011 | EU-facing e-commerce without 14-day withdrawal/refund disclosure (omission extends the withdrawal period to 12 months; Directive (EU) 2023/2673 requires a prominent withdrawal button at checkout) | P2 |
| CMP-012 | DE-facing without Impressum (§5 DDG: legal entity, address, fast contact, representative, register court + number, VAT ID; ≤2 clicks from every page; applies to foreign sites targeting German users) | P2 |

CMP-001..012 are fixed IDs; new ones continue from CMP-013.

### Processor & governance questionnaire (ask; record answers as findings — the user's statement is the evidence)

Vendors (hosting, analytics, email, error tracking, payments) × DPA in place? ·
EU→third-country transfers and their basis (SCCs, adequacy) · retention periods
per data store · breach-notification owner + 72-hour path · DPIA status.

| Also in this domain | How |
|---|---|
| Analytics present | Tag/snippet in rendered HTML or confirmed event in the tool |
| Accessibility statement | Recommend for EU-facing products (EAA) |

### Remediation: reference-policy research (only on user request; never legal advice)

When CMP-001/003/004 fires, drafting belongs to a one-time project with
counsel — the gate verifies presence/config only. On explicit request, help
the fix with a **disclosure-coverage diff, never text reuse**: fetch 1–2
reference policies the user names (a large vendor in the same space works
well) and diff them against the CMP-003 disclosure list — which required
items they carry that ours lacks. Two hard lines: (1) never copy wording —
policy text is copyrighted, and a borrowed policy describes *their* vendors,
retention and transfers; a policy that misstates this app's practices is
itself a transparency violation (Arts. 12–14). The §8 questionnaire output is
what the real policy must match. (2) no legal-risk judgement — record open
questions as findings for the user to raise with counsel.

Sources: GDPR (EUR-Lex 32016R0679) Arts. 3, 6–8, 12–14, 15–22, 25, 28, 30,
32–35 · EDPB guidelines (edpb.europa.eu) · ICO GDPR checklist (ico.org.uk) ·
CNIL cookies guidance — reviewed 2026-09. Presence/config checks only — confirm
obligations with counsel.

## 9. Release ops (questionnaire + artifacts; never assume)

Ask the user / check for: environment parity (env vars present in the target),
backward-compatible DB migration + backup taken, documented rollback (one
command or link), health endpoint returning 200, monitoring/alerting receiving a
test event, feature flags defaulting safe. Record answers as findings with the
user's statement as evidence — do not fabricate infrastructure claims.

## 10. Content pages & conversion (script `pages` + judgment; COPY/TRUST/AFF)

Whether the marketing/content surface is complete, trustworthy, and ready to
convert. Two lanes like §8: deterministic presence checks (`PAGE-*`, script
`pages <url>`) plus judgment checklists — `COPY-*` landing quality, `TRUST-*`
credibility, `AFF-*` affiliate-program quality. AFF activates only when
PAGE-015 detects an affiliate/partner page **or** the user declares a program
(`.release-check.yml`: `affiliate: { program: yes, page: <url> }` — subdomain
programs like `affiliates.brand.io` are invisible to same-origin scans). With
neither detection nor declaration, record one "Not covered" line: no affiliate
page detected — declare if you run one.

Sources: live teardowns of stripe/linear/notion/slack/figma/shopify/vercel/
github/atlassian/cloudflare footers and notion/beehiiv/webflow/elementor
affiliate pages; NN/g footer & fold research; Baymard footer studies; Stanford
web-credibility guidelines; YC design review; CXL — details and dates in
`docs/research-content-pages.md` (2026-12).

### Script layer — `release_audit.py pages <url>` (start page + `--max-scan` internal pages)

| ID | Check | Standard / how |
|---|---|---|
| PAGE-001/002/003 | Pricing / contact / about discoverable | Link-scan vocabulary + common-path probes; absent → warn (conversion musts per YC and launch checklists) |
| PAGE-004 | Custom 404 styled | Random-path probe: 404 + ≥300-byte branded body with links = pass; naked → fail; 200 = soft-404 warn; SPA-shell body → review |
| PAGE-005/006 | Security/trust page · status page discoverable | warn / info; branded status domains (githubstatus.com pattern) are the norm |
| PAGE-007 | Cookie policy/preferences entry point | Substring scan; absent → info (feeds CMP-006 browser work) |
| PAGE-008 | Refund/returns/shipping policy | Missing → warn only with a commerce signal (hrefs/title match cart/checkout/shop/store/buy); else courtesy info; EU shops pair with CMP-011 |
| PAGE-009 | Impressum/imprint | Probe; absent → info (legal weight only with DE signals → CMP-012) |
| PAGE-010 | Placeholder/template text on scanned pages | fail-tier regexes (lorem ipsum, "your text here", "[insert …]", sample company); warn-tier (coming soon, TODO, TBD, hello world!) needs adjudication |
| PAGE-011 | Staging/dev host references in rendered pages | Absolute href/src hosts matching staging./dev./localhost/… markers (self-origin exempt) → fail |
| PAGE-012 | Copyright line + year | `© YYYY Entity` names the GDPR controller; missing/stale year → info |
| PAGE-013 | External link health | Sample ≤ `--max-external` from the start page (LNK-001 covers internal only); authoritative 4xx/5xx → warn; fetch errors & 403/429 → info (unverifiable from the auditor — network limits or bot-blocks; never reported as dead without an HTTP status) |
| PAGE-014 | Press/brand page | info |
| PAGE-015 | Affiliate/partner page detected | info both branches; detection activates AFF |
| PAGE-016 | Footer taxonomy | Footer region (tag or id/class) must carry privacy+terms+contact; missing → warn; footer undetectable/SPA → review; >60 links → bloat note in message |

Site-type weighting: `docs` sites grade PAGE-004/010/011 only; on other types,
out-of-scope courtesy items (e.g. PAGE-005 on a pure blog) downgrade per the
site-types matrix. Exemption: products whose content IS samples (template
marketplaces, typography/component demos) may downgrade PAGE-010/011 with a
recorded justification — the regex cannot read intent. Homepage vs campaign
landing page are different genres: CXL's no-nav/single-CTA rules govern
ad-driven pages only — never grade the homepage against campaign rules.

### Judgment checklist (browser evidence; defaults — `severity_overrides` wins)

| ID | Check | Default |
|---|---|---|
| COPY-001 | First screen fails the YC test: no plain-language value proposition, no product visual/demo, or primary CTA missing above the fold | P2 |
| COPY-002 | Two competing primary CTAs, or vague CTA verbs ("Submit"/"Learn more" as the primary action) | P3 |
| COPY-003 | No social proof anywhere on the landing page (no logos/metrics/testimonials) | P3 |
| COPY-004 | Pricing page quality: vague comparison rows without concrete limits, no FAQ, no enterprise path on a tiered product | P3 |
| COPY-005 | Unsourced superlatives/metrics ("fastest", "99.9% uptime") without source or as-of date | P3 |
| TRUST-001 | No way to contact the company anywhere (no email/address/form) | P2 |
| TRUST-002 | About page with no real people or entity signal | P3 |
| TRUST-003 | Footer copyright entity ≠ legal-page entity (controller-consistency check) | P3 |
| TRUST-004 | Typos/broken images in the first two screenfuls of key routes (errors damage credibility disproportionately — Stanford) | P3 |
| AFF-001 | Recruiting affiliate page with no program-terms/agreement link | P1 |
| AFF-002 | Commission rate/duration or cookie window not stated on the page | P2 |
| AFF-003 | Payout terms (method/threshold/schedule) not reachable from the page | P2 |
| AFF-004 | Prohibited conduct (self-referral, brand bidding) not stated | P3 |
| AFF-005 | Page does not require affiliates to disclose the relationship (FTC 16 CFR 255 / EU UCPD Art. 7) — only when US/EU-facing per §8 triage; vendors are liable for affiliates' non-disclosure | P1 |
| AFF-006 | Vendor's own content carries affiliate links without a disclosure line | P2 |
| AFF-007 | Attribution cookies fire before consent (browser layer; CMP-005 evidence may be re-IDed here) | P1 |

COPY/TRUST/AFF have no fixed ranges — invent IDs freely inside the namespaces.

Sources: FTC Endorsement Guides (16 CFR Part 255, 2023 rev.) & Disclosures 101 ·
EU UCPD 2005/29/EC Art. 7 · ePrivacy Art. 5(3) (attribution cookies need
opt-in consent) · §5 DDG (Impressum) · UK Companies Act 2006 · Directive (EU)
2023/2673 (withdrawal button) — reviewed 2026-12. Presence/disclosure checks
only — legal adequacy stays with counsel.
