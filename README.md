# Agent Skills by Mas Boy

**Try one free right now (no install):** `npx github:masboyalexandria/code-review-lite ./your-repo` · **Live demo page:** [Yield Snapshot landing](https://masboyalexandria.github.io/agensi-demos/yield-snapshot-landing.html)

**Free pre-flight tools for your AI agent — plus paid depth versions for when the work matters. Every skill ships with a deterministic checker script and a worked example run on real data. No vibes, evidence.**

All skills are published on Agensi (one-click install for Claude Code and other AI agents):

**👉 Creator profile: https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria**

Links to Agensi on this page are affiliate links — if you join through them, I earn a commission on purchases for 6 months at no extra cost to you.


Paid skills are one-time purchases. Free skills are free with an Agensi account — and their full source is open on GitHub (links below). Paid skills have GitHub showcases with real sample output so you can judge before buying.

**Prices (verified 13 Dec 2026):** free doors above; paid skills $9.99 one-time (Code Review Pro $14.99). Bundles: DeFi Radar + Yield Scout $15 · Ship With Proof $27.99 · Landing Page + SEO $16.99. Stablecoin Yield Scout deal $8.49 starts 15 Dec for 7 days.

## Proof from real repos (this week)

Not testimonials — each line links to the repo or PR where it happened.

- **GitHub Security Advisory credit (14 Dec 2026)** — credited **Reporter** on published [GHSA-xjg9-p6cc-v775](https://github.com/sapphire-japan/machine-utility-foundry/security/advisories/GHSA-xjg9-p6cc-v775) (medium): identical paid x402 calls reaching one process close together could both be signed. Found by the same free scan: `npx github:masboyalexandria/code-review-lite ./your-repo` — deeper version: [Code Review Lite on Agensi](https://www.agensi.io/r/MASBOY?to=/skills/code-review-lite-catch-the-bug-your-pr-missed).
- **foundry-x402** ([sapphire-japan/machine-utility-foundry](https://github.com/sapphire-japan/machine-utility-foundry)) — a Code Review Lite pass on the v0.4.4 diff found the double-settle guard resting on the first-answering RPC with a 24-hour clock-drift tolerance. The maintainer's v0.4.5 release cut the drift cap to 120 seconds, added stale-RPC failover and automatic reconciliation — and the regression test is literally named `[HIGH-1 / Mas Boy]` (`test/safeFetch.test.ts:2411`).
- **aifuzzer** ([Shura5860/aifuzzer](https://github.com/Shura5860/aifuzzer)) — the review flagged a plugin loader that silently skipped malformed probe plugins. The fix logs the skipped file by name, with a regression test proving the valid plugin still loads; `main.rs` also went from 1,295 to 136 lines in the same cleanup.
- **RagLeap** ([ragleap/ragleap-core PR #1666](https://github.com/ragleap/ragleap-core/pull/1666)) — a free scan flagged silent error-swallowing in three audit-write paths. The fix merged: warnings instead of bare `pass`, 5 new regression tests, 58 tests passing.
- **verilays** ([yinoni/verilays](https://github.com/yinoni/verilays)) — six of my PRs merged upstream ([#97](https://github.com/yinoni/verilays/pull/97), [#105](https://github.com/yinoni/verilays/pull/105), [#107](https://github.com/yinoni/verilays/pull/107), [#138](https://github.com/yinoni/verilays/pull/138), [#198](https://github.com/yinoni/verilays/pull/198), [#204](https://github.com/yinoni/verilays/pull/204)); the maintainer invited the next one ([#206](https://github.com/yinoni/verilays/issues/206)) and PR [#207](https://github.com/yinoni/verilays/pull/207) is open.

Full write-up with every finding and fix linked: [Three maintainers shipped fixes from my free code reviews this week](https://masboyalexandria.hashnode.dev/three-maintainers-shipped-fixes-from-my-free-code-reviews-this-week).

## For developers — start free (open source on GitHub)

Everything above the crypto section is built for one reader: a developer shipping code with an AI agent. The crypto research skills live in their own section at the bottom — a separate line, for a separate reader.

| Skill | What it does | Source |
|---|---|---|
| **Code Review Lite: Catch the Bug Your PR Missed** | Free 60-second pre-flight check: leaked keys, silent failures, runaway files — RED/YELLOW/GREEN verdict with `file:line` for every problem. On a real PR it caught a silent error-swallowing bug the PR itself missed (`core/agent_loop.py:663`) | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/code-review-lite-catch-the-bug-your-pr-missed) · [GitHub source](https://github.com/masboyalexandria/review-lite) |
| **Git Commit Writer: Conventional Commits from Your Diff** | 'fix stuff' is not a commit message: paste your diff, get a proper Conventional Commit — conventional-commit types (feat, fix, docs, build…), scope detection from the files you touched, and a breaking-change flag (!) with a drafted BREAKING CHANGE footer | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/git-commit-writer-conventional-commits-from-your-diff) · [GitHub source](https://github.com/masboyalexandria/commit-craft-lite) |
| **README Generator: A README People Actually Read** | Your repo is good and nobody can tell: reads your project and writes the README it deserves — what it does, how to run it, real usage examples — scored against a 10-point completeness check | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/readme-generator-a-readme-people-actually-read) · [GitHub source](https://github.com/masboyalexandria/readme-lite) |
| **Project Doctor: Debug Why Your App Won't Start** | Your project won't start and the error tells you nothing: debugs it deterministically — runtime versions, missing dependencies, `.env` gaps, port conflicts, stale builds — verdict BLOCKED, DEGRADED or HEALTHY, every blocker with its exact fix command. Secret values never printed | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/project-doctor-debug-why-your-app-won-t-start) · [GitHub source](https://github.com/masboyalexandria/project-doctor) |
| **PR Description Writer: From Diff to Review-Ready** | "Fixes stuff" is not a pull-request description: reads your real branch diff and drafts What, Why, Changes, Testing and Risks — every number counted from git, honest flag when no tests changed, no invented test plans | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/pr-description-writer-from-diff-to-review-ready) · [GitHub source](https://github.com/masboyalexandria/pr-writer) |
| **Stack Trace Doctor: Find the Real Line That Broke** | A wall of stack trace and no idea which line is yours? Parses JS/TS and Python traces deterministically: names the error, finds your innermost frame, separates your code from library noise, ranks likely causes with a concrete next check and fix each — 23 patterns, zero dependencies. Proof: 3 real traces (Node TypeError, Python KeyError, MODULE_NOT_FOUND) diagnosed and fix-verified by re-running to exit 0 | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/stack-trace-doctor-find-the-real-line-that-broke) · [GitHub source](https://github.com/masboyalexandria/stack-trace-doctor) |
| **Dead Dependencies Are Bloating Your Project — Audit Them** | Your dependency tree is rotting quietly: dead packages, risky version specs, license traps. Free offline audit gives a 30-second traffic-light verdict — unused deps (static import scan that understands config files, CSS entry points and framework runtime pairs), install state, duplicates, licenses — with exact fix commands. Proof: on a real 16-package Next.js dApp it flagged exactly one honest question (`react-dom`, keep-don't-remove) in 0.12s; on a zero-dependency tool it correctly said CLEAN instead of inventing findings | [Agensi — free](https://www.agensi.io/r/MASBOY?to=/skills/dead-dependencies-are-bloating-your-project-audit-them) · [GitHub source](https://github.com/masboyalexandria/dependency-auditor) |
| **Env Contract: .env.example Generated from Your Code** | A fresh clone breaks because the code reads a variable `.env.example` never mentions: scans JS/TS/Python source for every env var it reads — `file:line` evidence included — generates the example your code implies, and flags drift both directions plus public-prefixed secrets (`NEXT_PUBLIC_` exposures). Values never read. Proof: clean contract on a real 27-file Solana app; real drift found (`MAKEFUN_OUTPUT_DIR` read, no `.env.example` at all); planted fixture 3 undeclared / 1 unused / 1 public-secret all caught | [Agensi — free, listing landing](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria) · [GitHub source](https://github.com/masboyalexandria/env-contract) |
| **Seed Data Generator: Schema In, Verified Data Out** | Hand-written seeds break on the first duplicate email; unseeded faker breaks reproducibility: turns a JSON schema into JSON + SQL with unique keys, foreign keys and enums enforced, then verifies every declared constraint and prints a sha256. Proof: PredArena schema from real TypeScript DTOs → 200 traders / 50 markets / 1,000 trades / 300 positions, **46 checks, 0 failed**, 0 FK orphans, rerun seed 42 byte-identical, SQL loads into SQLite clean | [Agensi — free, listing in review](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria) · [GitHub source](https://github.com/masboyalexandria/seed-data-generator) |
| **Webhook Signature Tester** | Grades your webhook handler A–F: timing-safe compare, replay window, tamper cases | [github.com/masboyalexandria/webhook-signature-tester](https://github.com/masboyalexandria/webhook-signature-tester) |
| **Config Drift Checker** | Finds config that drifted between environments — secret values never printed | [github.com/masboyalexandria/config-drift-checker](https://github.com/masboyalexandria/config-drift-checker) |
| **Sitemap & Robots Auditor** | 15 checks on your sitemap + robots.txt: blocked URLs, malformed entries, orphans | [github.com/masboyalexandria/sitemap-robots-auditor](https://github.com/masboyalexandria/sitemap-robots-auditor) |
| **Headline Analyzer** | Scores titles 0–100 for clarity, specificity, and click-worthiness — with rewrites | [github.com/masboyalexandria/headline-analyzer](https://github.com/masboyalexandria/headline-analyzer) |
| **Feed Auditor** | Audits your RSS/Atom/JSON feed and podcast feed health — 20 planted defects caught in proof | [github.com/masboyalexandria/feed-auditor](https://github.com/masboyalexandria/feed-auditor) |
| **PWA Installability Auditor** | Verifies live whether your site is truly installable — icons resolved and measured, not just declared | [github.com/masboyalexandria/pwa-installability-auditor](https://github.com/masboyalexandria/pwa-installability-auditor) |

## Ship code

| Skill | Price | What it does |
|---|---|---|
| [**Code Review Lite: Catch the Bug Your PR Missed**](https://www.agensi.io/r/MASBOY?to=/skills/code-review-lite-catch-the-bug-your-pr-missed) | Free | 60-second pre-flight scan before the real review: leaked keys, silent failures, runaway files — RED/YELLOW/GREEN with `file:line`. Proof: on RagLeap PR #1666 it flagged 4 silent error-swallows before the PR; 3 were fixed by the PR, 1 residual at `core/agent_loop.py:663` was caught by Lite — [source](https://github.com/masboyalexandria/review-lite) |
| [**Code Review Pro: Blockers, Risks and Nits, Line by Line**](https://www.agensi.io/r/MASBOY?to=/skills/code-review-pro-blockers-risks-and-nits-line-by-line) | $14.99 | Your AI wrote it fast — who checked it? Deterministic scanner evidence plus line-by-line reading: blockers that must not ship, risks that bite later, nits in their place. Every finding with `file:line` and a regression test |
| [**Test Generator Pro: Tests That Catch Bugs, Proven**](https://www.agensi.io/r/MASBOY?to=/skills/test-generator-pro-tests-that-catch-bugs-proven) | $9.99 | Generated tests with mutation proof: branch-aware scaffolding that actually runs, then breaks your code six ways on purpose — 6/6 mutants killed or it tells you the gap. Proof: on a real scanner it found a genuine misclassification bug (11/12 → 12/12 after the fix) — [showcase](https://github.com/masboyalexandria/test-generator-pro) |
| [**Git Commit Writer: Conventional Commits from Your Diff**](https://www.agensi.io/r/MASBOY?to=/skills/git-commit-writer-conventional-commits-from-your-diff) | Free | 'fix stuff' is not a commit message: conventional-commit types, scope detection from touched files, breaking-change flag (!) with drafted BREAKING CHANGE footer — ready to paste into `git commit` — [source](https://github.com/masboyalexandria/commit-craft-lite) |
| [**PR Description Writer: From Diff to Review-Ready**](https://www.agensi.io/r/MASBOY?to=/skills/pr-description-writer-from-diff-to-review-ready) | Free | "Fixes stuff" is not a PR description: drafts What, Why, Changes, Testing and Risks from your real git range — commits with hashes, files grouped Source/Tests/Docs/Config with counted +/− lines, automatic risk flags including the honest "no test files changed". Proof: on a real 8-commit range (20 files, +1,296/−23,171) it flagged the missing tests, the oversized diff, 5 deleted files and the package.json touch — [source](https://github.com/masboyalexandria/pr-writer) |
| [**Release Pack: Changelog, Version Bump and Notes in One Go**](https://www.agensi.io/r/MASBOY?to=/skills/release-pack-changelog-version-bump-and-notes-in-one-go) | $9.99 | Shipping day shouldn't mean an hour of changelog archaeology: grouped commits, paste-ready PR description, Keep-a-Changelog entry, evidence-backed semver bump and release notes. Real run: on the setpay repo's git history (6 commits) it grouped commits by type and called a MINOR bump with evidence — no breaking signals fired |
| [**README Generator: A README People Actually Read**](https://www.agensi.io/r/MASBOY?to=/skills/readme-generator-a-readme-people-actually-read) | Free | README from real repo facts, scored against a 10-point completeness check — [source](https://github.com/masboyalexandria/readme-lite) |
| [**Project Doctor: Debug Why Your App Won't Start**](https://www.agensi.io/r/MASBOY?to=/skills/project-doctor-debug-why-your-app-won-t-start) | Free | Testing & Debugging: runtime versions, missing dependencies, `.env` gaps, port conflicts, stale builds — BLOCKED/DEGRADED/HEALTHY verdicts, every blocker with its exact fix command — [source](https://github.com/masboyalexandria/project-doctor) |
| [**Stack Trace Doctor: Find the Real Line That Broke**](https://www.agensi.io/r/MASBOY?to=/skills/stack-trace-doctor-find-the-real-line-that-broke) | Free | Testing & Debugging: your app crashed and the trace is mostly runtime noise — deterministic JS/TS + Python parsing names the error, points at your innermost frame (`summarize-board.mjs:19:27`, not the 3 Node-internal frames under it), and ranks causes with a next check and fix each. Proof: 3 real traces on a 177-row dataset, every ranked #1 fix applied and re-run to exit 0 — [source](https://github.com/masboyalexandria/stack-trace-doctor) |
| [**Dead Dependencies Are Bloating Your Project — Audit Them**](https://www.agensi.io/r/MASBOY?to=/skills/dead-dependencies-are-bloating-your-project-audit-them) | Free | DevOps & Cloud: offline traffic-light audit of JS/TS dependencies — declared vs installed, unused-package detection via static import scan (source, CSS, config, scripts; `react-dom`-style runtime pairs classified keep-don't-remove), duplicates, risky specs (`latest`, `file:`), license flags, version-drift proxy — every finding with its exact fix command. Proof: 16-package Next.js dApp → REVIEW with one honest question in 0.12s; zero-dependency tool → CLEAN — [source](https://github.com/masboyalexandria/dependency-auditor) |
| **Env Contract: .env.example Generated from Your Code** | Free | DevOps & Cloud: generates `.env.example` from your code — used-but-undeclared, declared-but-unused, and public-prefixed secret risks, every variable with `file:line` evidence, values never read. Proof: 27-file Solana app clean; real drift caught (`MAKEFUN_OUTPUT_DIR`); planted fixture 3/1/1 all caught — Agensi listing in review, [source](https://github.com/masboyalexandria/env-contract) |
| **Seed Data Generator: Schema In, Verified Data Out** | Free | Testing & Debugging: JSON schema in, verified JSON + SQL out — unique/composite keys, foreign keys, enums, ranges and null rates enforced by construction, then independently verified with a sha256 so reruns are provably byte-identical. Proof: 200/50/1,000/300 rows from PredArena's real DTOs, 46 checks 0 failed, 0 orphans — Agensi listing in review, [source](https://github.com/masboyalexandria/seed-data-generator) |

## Launch & rank

| Skill | Price | What it does |
|---|---|---|
| [**Landing Page Builder: Copy + Design in One File**](https://www.agensi.io/r/MASBOY?to=/skills/landing-page-builder-copy-design-in-one-file) | $9.99 | Your AI's landing pages look AI-made: category research first, then copy + design in one self-contained HTML file — 3 A/B headlines, honest proof slots, contrast-checked palette (15.88:1 body text, 27 KB, zero external requests). No invented testimonials — [GitHub showcase with example page](https://github.com/masboyalexandria/landing-page-forge) |
| [**SEO Fixer: Audit + Ready to Paste Fixes**](https://www.agensi.io/r/MASBOY?to=/skills/seo-fixer-audit-ready-to-paste-fixes) | $9.99 | Most SEO tools hand you a score and leave the fixing to you: 15 weighted checks scored /100, plus the paste-ready fix pack — titles, metas, headings, alt text, valid schema — [GitHub showcase with sample report](https://github.com/masboyalexandria/seo-fixer) |
| [**Competitor UX Teardown: Steal What Works, Skip What Doesn't**](https://www.agensi.io/r/MASBOY?to=/skills/competitor-ux-teardown-steal-what-works-skip-what-doesn-t) | $9.99 | Your competitor's site converts better and you can't see why: competitor analysis of hero, proof, pricing, CTA and funnel friction — ranked Steal / Avoid / Test list, evidence quoted. CRO depth, not screenshots with opinions |
| [**GEO Fixer: Get Cited by ChatGPT, Perplexity and AI Search**](https://www.agensi.io/r/MASBOY?to=/skills/geo-fixer-get-cited-by-chatgpt-perplexity-and-ai-search) | $9.99 | Your site can rank #1 on Google and still be invisible to ChatGPT: audits the 15 signals AI answer engines actually read, scores your page /100, hands you paste-ready fixes ranked by impact |
| [**Landing Page + SEO Bundle**](https://www.agensi.io/r/MASBOY?to=/bundles/landing-page-seo-bundle) | $16.99 | Landing Page Builder + SEO Fixer together (save 15% vs $19.98 separate) |

## Write

| Skill | Price | What it does |
|---|---|---|
| [**Voiceprint: Humanize AI Text in Your Own Voice**](https://www.agensi.io/r/MASBOY?to=/skills/voiceprint-humanize-ai-text-in-your-own-voice) | $9.99 | Every AI draft sounds like the same robot wrote it: humanizes AI text in your measured voice — rhythm, vocabulary and quirks from your own samples. Proof: a robotic draft scored AI-smell 100/100; after the Voiceprint rewrite, 0/100 — sentence-mean divergence closed from ±11.41 words to ±0.02, fingerprint overlap rose from 4% to 32%. Same claims, your rhythm |

## Trade & yield — the crypto line (separate reader)

Pre-token research and stablecoin yield tools, kept apart from the developer tools above on purpose: different buyer, different shelf.

| Skill | Price | What it does |
|---|---|---|
| [**Yield Snapshot: Top 10 Conservative Stablecoin Pools**](https://www.agensi.io/r/MASBOY?to=/skills/yield-snapshot-top-10-conservative-stablecoin-pools) | Free | Board 14 Dec 2026: 15,071 pools scanned; 726 passed the $1M TVL floor, 132 conservative. Top: apyx APXUSD 12.49%. The top 10 with live APY, 30-day mean, TVL and a plain-language reason each pool qualifies — [GitHub source](https://github.com/masboyalexandria/yield-snapshot) |
| [**Stablecoin Yield Scout: APY Ranker with Risk Flags**](https://www.agensi.io/r/MASBOY?to=/skills/stablecoin-yield-scout-apy-ranker-with-risk-flags) | $9.99 | The highest APY on the board is usually the trap: 726 stablecoin pools ranked 132 conservative / 362 balanced / 232 aggressive (board 14 Dec 2026); top raw APY ember USDC 93.33% sits in aggressive — every pool flagged for APY spikes, reward-token dependence and thin TVL — [GitHub showcase with sample output](https://github.com/masboyalexandria/stablecoin-yield-scout) |
| [**Airdrop Radar: Pre Token DeFi Ranked by Implied Value**](https://www.agensi.io/r/MASBOY?to=/skills/airdrop-radar-pre-token-defi-ranked-by-implied-value) | $9.99 | Stop farming airdrops by vibes: 177 pre-token DeFi protocols ranked by implied launch value from live DefiLlama data (board 14 Dec 2026, $1.34B total implied, $16.09B total TVL) — category-specific multiples, launch-readiness scores, and a first farm step for each |
| [**DeFi Radar + Yield Scout Bundle**](https://www.agensi.io/r/MASBOY?to=/bundles/defi-radar-yield-scout-bundle) | $15 | Radar + Scout together (save 25% vs $19.99 separate) |
| [**Trade Journal Auditor: Find the Habits Costing You Money**](https://www.agensi.io/r/MASBOY?to=/skills/trade-journal-auditor-find-the-habits-costing-you-money) | $9.99 | Your strategy isn't the problem — your 11pm revenge trades are: P&L, win rate, profit factor, R-multiples, max drawdown, fee drag — revenge trades, oversizing and loss clusters flagged with the exact trades behind each |

## Learn

| Skill | Price | What it does |
|---|---|---|
| [**Code Coach: Learn to Code by Building, Not Copying**](https://www.agensi.io/r/MASBOY?to=/skills/code-coach-learn-to-code-by-building-not-copying) | $9.99 | Stops your AI from doing your homework: 55 missions across Web, Python, JS/Node and CLI — hint ladders instead of answers, an explain-it-back gate, spaced-repetition drills at 1/3/7/14 days |

## Paid depth — GitHub showcases with real output

These paid skills are landing on Agensi in staggered releases through January; the showcases below show real measured output so you can judge first. Find current listings via the [creator profile](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria).

| Skill | What it proves | Showcase |
|---|---|---|
| **Test Generator Pro** | Generated tests with mutation proof: 22/22 pass, 6/6 planted mutants killed — now live on Agensi ($9.99) | [Agensi](https://www.agensi.io/r/MASBOY?to=/skills/test-generator-pro-tests-that-catch-bugs-proven) · [github.com/masboyalexandria/test-generator-pro](https://github.com/masboyalexandria/test-generator-pro) |
| **API Doc Generator** | API docs generated from real Next.js/Express routes with file:line proof — 5 endpoints, completeness 92/100 on PredArena, full sample output in repo ($9.99) | [github.com/masboyalexandria/api-doc-generator](https://github.com/masboyalexandria/api-doc-generator) · [sample output](https://github.com/masboyalexandria/api-doc-generator/blob/main/sample-output/API.md) |
| **SQL Explainer** | Queries explained clause by clause and scored /100 — 100/51/79 on three real radar queries executed for real (177 protocols); Agensi listing queued ($9.99) | [github.com/masboyalexandria/sql-explainer](https://github.com/masboyalexandria/sql-explainer) · [sample scored queries](https://github.com/masboyalexandria/sql-explainer/blob/main/sample-output/radar-explainer-output.txt) |
| **Accessibility Auditor** | WCAG checks scored /100 — 98 on a clean page, 92 live blog, 28 on a planted-broken fixture, 17/17 caught; now live on Agensi ($9.99) | [Agensi](https://www.agensi.io/r/MASBOY?to=/skills/accessibility-auditor-measured-wcag-score-fix-list) · [github.com/masboyalexandria/accessibility-auditor](https://github.com/masboyalexandria/accessibility-auditor) · [sample scored audits](https://github.com/masboyalexandria/accessibility-auditor/tree/main/sample-output) |
| **Bundle Size Doctor** | Finds what's bloating your bundle — 276.77 MB / 313 packages dissected on a real app | [github.com/masboyalexandria/bundle-size-doctor](https://github.com/masboyalexandria/bundle-size-doctor) |
| **Flake Stability Auditor** | Measures flaky tests with confidence intervals — 72% timing flake caught, real suite 10/10 stable | [github.com/masboyalexandria/flake-stability-auditor](https://github.com/masboyalexandria/flake-stability-auditor) |
| **Image Diet Auditor** | Grades image weight per page — live creator page scored 73 (C) | [github.com/masboyalexandria/image-diet-auditor](https://github.com/masboyalexandria/image-diet-auditor) |
| **JSON Schema Validator Pro** | Schema inferred + validated: 182-row real dataset round-trips with 0 errors, 7 planted variants caught | [github.com/masboyalexandria/json-schema-validator-pro](https://github.com/masboyalexandria/json-schema-validator-pro) |
| **API Rate-Limit Simulator** | Simulates limiter strategies on real traces — per-key bucket 0% rejected vs 67.96% global | [github.com/masboyalexandria/api-rate-limit-simulator](https://github.com/masboyalexandria/api-rate-limit-simulator) |
| **Exchange Fee Auditor** | Audits your exchange fees against your tier — planted overcharges caught to the cent | [github.com/masboyalexandria/exchange-fee-auditor](https://github.com/masboyalexandria/exchange-fee-auditor) |
| **Momentum Signal Scanner** | 30-pair momentum board with honest risk flags — data signals, no return promises | [github.com/masboyalexandria/momentum-signal-scanner](https://github.com/masboyalexandria/momentum-signal-scanner) |
| **SQL Index Prover** | Proves indexes with benchmarks: 718× faster SHIP, a 65.8%-slower index SKIP | [github.com/masboyalexandria/sql-index-prover](https://github.com/masboyalexandria/sql-index-prover) |
| **Structured Data Auditor** | Audits live schema markup + parity to visible text — real blog scored 94/100 with a missing-image find | [github.com/masboyalexandria/structured-data-auditor](https://github.com/masboyalexandria/structured-data-auditor) |

## Coming soon

The skills above with direct Agensi listing links are live now. The next wave lands in staggered releases — one new listing every two days through January, so each gets its own launch window. Meanwhile, find everything current on the [creator profile](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria).

**Landing next (Agensi submission queued):**

- **SQL Explainer** — showcase live at [github.com/masboyalexandria/sql-explainer](https://github.com/masboyalexandria/sql-explainer); Agensi listing queued next in the staggered wave.

## How these skills are built

Every skill follows the same recipe: a deterministic zero-dependency script does the measuring, the agent does the judging, and the listing shows a worked example with real numbers — including the honest limits. Free skills are the pre-flight check; paid skills are the deep pass. If a number appears in a listing, it came from a real run you can reproduce.

## License

MIT — see [LICENSE](LICENSE). The free skills' source repos are MIT-licensed; paid skills are licensed through Agensi.
