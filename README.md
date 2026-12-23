<div align="center">
  <a href="https://nemesisdevx.github.io/"><img src="./assets/nemesis-banner-v14.svg" width="100%" alt="NEMESIS / Engineering — Abdelrahman Darwish — 31 upstream merges: 30 engineering PRs and one directory listing" /></a>

  <h1>Abdelrahman Darwish <sub>· NemesisDevX</sub></h1>
  <p><strong>Flutter / Dart · Developer Tooling · Backend Engineering</strong></p>
  <p>Flutter/Dart developer based in Egypt. I ship Android apps and fix the tools developers use to build and test them. <strong>31 PRs merged upstream</strong>: 30 engineering contributions across Flutter, Dart Code, Flutter DevTools, Dart tooling, and Apple’s Pkl Neovim, plus one directory listing. Creator of the published Android app Tasbehati.</p>
  <p><strong>22 merged PRs in Dart-Code</strong> &nbsp;·&nbsp; 3 merged PRs in Flutter Framework</p>

  <p>
    <a href="https://nemesisdevx.github.io/"><strong>PORTFOLIO ↗</strong></a> &nbsp;·&nbsp;
    <a href="https://nemesisdevx.github.io/work.html"><strong>CASE STUDIES ↗</strong></a> &nbsp;·&nbsp;
    <a href="https://nemesisdevx.github.io/assets/Abdelrahman_Darwish_Engineering_CV_2026.pdf"><strong>RESUME (PDF) ↗</strong></a> &nbsp;·&nbsp;
    <a href="https://play.google.com/store/apps/details?id=com.tasbehati.ai.pr"><strong>ANDROID APP ↗</strong></a> &nbsp;·&nbsp;
    <a href="mailto:contact@nemvyra.com"><strong>EMAIL ↗</strong></a>
  </p>
  <p><sub>Open to paid remote Flutter/Dart roles, mobile engineering, and developer-tooling contracts. Open-source contributions do not imply employment with upstream organizations.</sub></p>
</div>

---

### Featured engineering work · Start here

**Latest — [Flutter #196016 · Sliver accessibility](https://github.com/flutter/flutter/pull/196016)** · Merged 23 December 2026. Prevents fully occluded pinned headers from remaining in the accessibility traversal; 37/37 tests reported passing in the PR.

**01 — [Flutter Web list accessibility](https://github.com/flutter/flutter/pull/195578)** · Fixed clicks activating the wrong row after a scrolled list shrank. An upstream reviewer reproduced the fix in [before/after browser builds](https://github.com/flutter/flutter/pull/195578#pullrequestreview-5758459257).

**02 — [Dart-Code DTD WebSocket reliability](https://github.com/Dart-Code/Dart-Code/pull/6367)** · Settled pending requests on disconnect and disposal; guarded sends to sockets that are not OPEN, with lifecycle regressions.

**03 — [Flutter Web accessibility](https://github.com/flutter/flutter/pull/195564)** · Corrected initial slider value/range semantics when re-enabling a disabled control. Merged into Flutter's web engine after review.

**04 — [Dart-Code Test Explorer and auto invocation](https://github.com/Dart-Code/Dart-Code/pull/6422)** · Removed helper-defined phantom tests while preserving CodeLens and correct test invocation. Reproduced the issue, tested before and after, reviewed with DanTup, and merged.

**05 — [Flutter DevTools responsive Network UI](https://github.com/flutter/devtools/pull/10057)** · Repaired narrow-screen toolbar and footer overflow, keeping search, filters and actions available. Approved by srawlins and merged.

**06 — [Dart Tools unified analytics API](https://github.com/dart-lang/tools/pull/2806)** · Added fallbackRootTool support to environment resolution, tested precedence and contract cases, and incorporated keertip's review.

**07 — [Dart-Code SDK setup coverage](https://github.com/Dart-Code/Dart-Code/pull/6434)** · Tested adding the Flutter SDK to PATH and Dart SDK delegation, including Windows success and failure cases.

**08 — [Dart-Code SDK Language Status](https://github.com/Dart-Code/Dart-Code/pull/6586)** · Improved pinned and flyout SDK labels in VS Code, including Flutter-derived Dart versions and missing-version handling. Approved after maintainer review and visual verification in Dart and Flutter workspaces.

<sub>Featured by engineering impact, reviewer evidence and relevance to developer tooling — not by date or size. Contributions do not imply employment with upstream maintainers.</sub>

---

## Merged upstream · 30 verified engineering PRs

**Verified on 23 December 2026:** 30 upstream engineering PRs merged across five public repositories. A separate curated directory entry brings the total to **31 public upstream merges**. [Verify on GitHub](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3ANemesisDevX+-user%3ANemesisDevX). Links open the actual code, discussion and merge record. Ranked subjectively by technical depth, downstream impact and regression evidence — not merge date.

**Dart-Code milestone:** 22 merged contributions, including [10 PRs in the v3.148.0 release notes](https://dartcode.org/releases/v3-148/) and the [v3.150.0 release notes](https://dartcode.org/releases/v3-150/).

| Rank | Upstream contribution | Problem solved |
| :---: | :--- | :--- |
| **01** | [Flutter #195578 · Web list accessibility](https://github.com/flutter/flutter/pull/195578) | Reset stale scroll offsets so a click activates the visible row after a list shrinks |
| **02** | [Dart-Code #6367 · DTD socket reliability](https://github.com/Dart-Code/Dart-Code/pull/6367) | Reject abandoned requests; handle disconnect/disposal and non-OPEN socket states |
| **03** | [Flutter #195564 · Web accessibility](https://github.com/flutter/flutter/pull/195564) | Correct slider accessibility values and range upon re-enabling |
| **04** | [Dart-Code #6422 · Test Explorer](https://github.com/Dart-Code/Dart-Code/pull/6422) | Eliminate phantom helper tests; preserve CodeLens; correct line/name auto invocation |
| **05** | [Flutter DevTools #10057 · Responsive UI](https://github.com/flutter/devtools/pull/10057) | Fix Network toolbar and shared footer overflow at narrow widths |
| **06** | [Dart-Code #6349 · DTD disposal lifecycle](https://github.com/Dart-Code/Dart-Code/pull/6349) | Prevent async callbacks and subscriptions outliving VS Code extension disposal |
| **07** | [Dart Tools #2806 · Analytics fallback](https://github.com/dart-lang/tools/pull/2806) | Handle missing/invalid DASH__TOOL using fallbackRootTool with precedence tests |
| **08** | [Dart-Code #6301 · Hidden workspaces](https://github.com/Dart-Code/Dart-Code/pull/6301) | Restore test filters and pubspec handling beneath hidden parent directories |
| **09** | [Apple pkl-neovim #75 · LSP configuration](https://github.com/apple/pkl-neovim/pull/75) | Send settings as nested tables expected by Neovim configuration lookup |
| **10** | [Dart-Code #6388 · Dynamic node matching](https://github.com/Dart-Code/Dart-Code/pull/6388) | Match test nodes by kind and full name without absorbing unrelated siblings |
| **11** | [Dart-Code #6373 · Deterministic CI](https://github.com/Dart-Code/Dart-Code/pull/6373) | Stub real tool processes and network in command tests; one local group ~24s → ~3s |
| **12** | [Dart-Code #6337 · SDK search testing](https://github.com/Dart-Code/Dart-Code/pull/6337) | Verify search precedence across Flutter, Fuchsia and PATH SDK candidates |
| **13** | [Dart-Code #6332 · Package command testing](https://github.com/Dart-Code/Dart-Code/pull/6332) | Add package-command and pubspec watcher regression coverage |
| **14** | [Dart-Code #6324 · Project creation tests](https://github.com/Dart-Code/Dart-Code/pull/6324) | Cover template selection, SDK config, cancellation, validation and error paths |
| **15** | [Dart-Code #6434 · SDK PATH tests](https://github.com/Dart-Code/Dart-Code/pull/6434) | Cover Flutter path setup, Dart SDK routing and Windows command outcomes |
| **16** | [Dart Tools #2797 · Version constraints](https://github.com/dart-lang/tools/pull/2797) | Handle empty constraints in `VersionUnion.difference` |
| **17** | [Dart Tools #2763 · Pool timeouts](https://github.com/dart-lang/tools/pull/2763) | Keep timeouts working on subsequent resource requests |
| **18** | [Dart-Code #6568 · Overlapping-ID test spawns](https://github.com/Dart-Code/Dart-Code/pull/6568) | Cut repeated `dart test` launches in the overlapping-IDs test while still asserting the full tree |
| **19** | [Dart-Code #6567 · closeFile test cycles](https://github.com/Dart-Code/Dart-Code/pull/6567) | Reduce open/close cycles in the helpers closeFile test |
| **20** | [Dart-Code #6566 · LSP passthrough tests](https://github.com/Dart-Code/Dart-Code/pull/6566) | Reduce passthrough LSP provider tests to smoke checks |
| **21** | [Dart-Code #6562 · Test discovery suite time](https://github.com/Dart-Code/Dart-Code/pull/6562) | Speed up test discovery integration tests |
| **22** | [Dart-Code #6586 · SDK Language Status](https://github.com/Dart-Code/Dart-Code/pull/6586) | Show descriptive Dart/Flutter SDK version labels and handle version sentinels and missing values |
| **23** | [Dart-Code #6578 · Hover provider](https://github.com/Dart-Code/Dart-Code/pull/6578) | Retain LSP smoke coverage and add real client-side DartDoc middleware coverage |
| **24** | [Dart-Code #6580 · Completion provider](https://github.com/Dart-Code/Dart-Code/pull/6580) | Remove upstream-duplicated tests while preserving middleware, acceptance, and import-insertion coverage |
| **25** | [Dart-Code #6579 · Workspace symbols](https://github.com/Dart-Code/Dart-Code/pull/6579) | Keep integration smoke coverage for the LSP passthrough and remove redundant tests |
| **26** | [Dart-Code #6593 · Flutter test configuration](https://github.com/Dart-Code/Dart-Code/pull/6593) | Verify explicit launch-program precedence without an unnecessary Flutter test process |

| **27** | [Dart-Code #6588 · Duplicate test names](https://github.com/Dart-Code/Dart-Code/pull/6588) | Reduce test launches and add model-level merge coverage |
| **28** | [Dart-Code #6563 · External editors](https://github.com/Dart-Code/Dart-Code/pull/6563) | Add command regression coverage |
| **29** | [Dart-Code #6572 · Flutter project creation](https://github.com/Dart-Code/Dart-Code/pull/6572) | Make platform selection project-scoped |
| **30** | [Flutter #196016 · Sliver accessibility](https://github.com/flutter/flutter/pull/196016) | Exclude fully occluded pinned headers from semantics while preserving explicit semantics contracts |

<sub>Engineering PRs only. An additional merged entry in a curated AI-apps directory is intentionally excluded. Open, approved or pending PRs are also excluded. AI assistance was disclosed to reviewers where applicable; upstream commits and reviews are independently verifiable.</sub>

## Engineering case studies

| Root cause / user impact | Fix and verification | Public evidence |
| :--- | :--- | :--- |
| **Dart-Code Test Explorer:** helper-defined tests appeared as phantom root-level nodes, inflating 6/6 real tests into 6/9 displayed. | Limit static discovery to top-level main(), preserve helper CodeLens and line-mode execution; executable regressions and before/after evidence; merged **12 Nov 2026**. | [#6422](https://github.com/Dart-Code/Dart-Code/pull/6422) |
| **Flutter DevTools Network:** narrow screens could crowd search/filter controls and footer actions. | Responsive layout and overflow menu preserving callbacks, with widget regressions; approved by srawlins and merged **12 Nov 2026**. | [#10057](https://github.com/flutter/devtools/pull/10057) |
| **Dart Tools analytics:** shared components could not cleanly propagate their root tool when DASH__TOOL was absent or invalid. | Add fallbackRootTool to environment resolution with precedence/contract tests; approved by keertip and merged **12 Nov 2026**. | [#2806](https://github.com/dart-lang/tools/pull/2806) |
| **Dart-Code DTD WebSockets:** pending RPCs hung on disconnect and sends could target closed/connecting sockets. | Settle outstanding requests, guard socket state, handle shutdown races; approved and merged **9 Nov 2026**. | [#6367](https://github.com/Dart-Code/Dart-Code/pull/6367) |
| **Flutter Web slider accessibility:** newly enabled slider roles could expose incorrect initial values to screen readers. | Initialize semantics values at role attachment; focused regression and upstream review; merged **4 Nov 2026**. | [#195564](https://github.com/flutter/flutter/pull/195564) |
| **Flutter Web list accessibility:** stale offsets could activate the wrong list row after a list shrank. | Corrected scroll semantics with reviewer-validated [before](https://flutter-demo-93-before.web.app) / [after](https://flutter-demo-93-after.web.app) demos; merged **30 Nov 2026**. | [#195578 · merged](https://github.com/flutter/flutter/pull/195578) |
| **Dart-Code SDK Language Status:** pinned SDK labels lacked context about the SDK kind. | Combined version labels with sentinel handling and tests; maintainer-verified in VS Code and merged **9 Dec 2026**. | [#6586 · merged](https://github.com/Dart-Code/Dart-Code/pull/6586) |
| **Dart pool timeouts:** pending resource requests could stop timing out on repeated attempts. | Restore repeatable timeout behavior and cover it in tests. | [#2763 · merged](https://github.com/dart-lang/tools/pull/2763) |

**My workflow:** reproduce a real failure → add focused regression coverage → fix the smallest safe path → run executable tests and static checks → address maintainer review. This is also how I approach Flutter apps and backend APIs.

[Explore NEMESIS / Engineering →](https://nemesisdevx.github.io/) · [Full case studies](https://nemesisdevx.github.io/work.html#case-studies)

## Shipped software

### [Tasbehati / تسبيحاتي](https://play.google.com/store/apps/details?id=com.tasbehati.ai.pr)

A **published Flutter Android application** for Quran reading, adhkar, tasbih, prayer times, and daily spiritual tools. Built and maintained with practical experience in production debugging, Firebase, mobile release engineering, and monetization.

**Production evidence:** [Open Tasbehati on Google Play](https://play.google.com/store/apps/details?id=com.tasbehati.ai.pr) · Android production release · Source is private.

| Engineering strengths | Real-world scope |
| :--- | :--- |
| **Mobile delivery** | Android app release and ongoing maintenance |
| **Debugging & reliability** | Crash fixes, regression analysis, and UI behavior |
| **Integrations** | Firebase, REST APIs, and mobile ads |
| **Testing** | Focused regressions, release checks, and device validation |

## Work under review

[Browse open upstream PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3ANemesisDevX). Open PRs and approvals are not counted as merges.

## Selected engineering projects

| Project | Evidence and scope |
| :--- | :--- |
| **FamilyMove / family fitness (private client pilot)** | Bilingual Flutter Android + Laravel 13 / Filament 5; family accounts, verified exercise flows, notifications, participant activity history, consent-aware AI and PDF/XLSX reports; staged client review, not a public release | 
| **[VoiceOps Controller](https://github.com/NemesisDevX/VoiceOps-Controller)** | Python / FastAPI infrastructure control, human confirmation for actions and regression testing |
| **[voxguard / PauseSignal](https://github.com/NemesisDevX/voxguard)** | Flutter voice-scam risk prototype with family alerts; **experimental, not a validated detector** · [Demo](https://nemesisdevx.github.io/voxguard/) |
| **[Zero-Day AI Auditor](https://github.com/NemesisDevX/Zero-Day-AI-Auditor)** | Experimental Solidity checks with local Anvil simulations; **no claim of discovered zero-days** |

## Toolkit

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

**Especially interested in:** Flutter internals, accessibility, editor integrations, automated tests, Python APIs, CI reliability, and authorized security research.

## Let's work together

**Available for:** paid remote Flutter / Dart development, Android engineering, developer tooling, testing, Python APIs, Laravel backends, and focused contract projects. Based in **Egypt**.

| Contact | Direct link |
| :--- | :--- |
| **Email** | [contact@nemvyra.com](mailto:contact@nemvyra.com) |
| **Phone** | [+20 10 6747 5499](tel:+201067475499) |
| **WhatsApp** | [Chat on WhatsApp](https://wa.me/201067475499) |
| **Telegram** | [Chat by phone number](https://t.me/+201067475499) |
| **LinkedIn** | [Professional profile](https://www.linkedin.com/in/abdellrhman-darweish-0b6144433/) |

<sub>Telegram's phone-based chat link depends on whether my account allows discovery by phone number. For a reliable first contact, please use email or WhatsApp.</sub>

<div align="center">
  <hr />
  <p><strong>Less noise. More code. More reproducible evidence.</strong></p>
  <p><a href="https://nemesisdevx.github.io/">NEMESIS / Engineering</a> · <a href="https://nemesisdevx.github.io/assets/Abdelrahman_Darwish_Engineering_CV_2026.pdf">Resume (PDF)</a> · <a href="https://nemesisdevx.github.io/work.html#case-studies">Detailed case studies</a> · <a href="mailto:contact@nemvyra.com">Email me</a> · <a href="https://wa.me/201067475499">WhatsApp</a></p>
</div>
