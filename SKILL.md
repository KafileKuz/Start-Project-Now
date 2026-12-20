---
name: start-project-now
description: Kickoff, scoping and build protocol for websites and web or mobile app front ends. Use whenever the user asks to build, create, design, scaffold, clone or redesign a website, landing page, web app, dashboard, admin panel, online store, blog, portfolio, booking system or app screen (including Thai requests such as ทำเว็บ, สร้างแอป, ออกแบบหน้าเว็บ), or mentions Start-ProJect-Now. Before writing code it classifies the project, presents a prioritized blueprint of pages, layouts, components, micro-interactions and charts, and asks the user to confirm. It never drops must-have (P0) parts, applies an accessibility, performance and security baseline, researches any case it does not cover, and ends every project with a written report.
---

# Start-ProJect-Now (v3)

Ask first. Fit the product. Never drop a must-have. Architect clearly. Open the result. Ask for review before done.

## v3 Mandatory Gates (added after real-world testing)

1. **Architecture & Tech Stack Disclosure (always before building):**
   Before writing code, present a short **Architecture Block**:
   - Stack & libraries chosen (and 1-line reason why)
   - Folder / file structure
   - State & data flow (where data lives, how UI updates)
   - External dependencies (fonts, icon sets, APIs)

2. **Visual Craft Bar (no sloppy output):**
   - **Never use raw emojis as UI icons or product artwork.** Use a single consistent SVG icon family (e.g., Lucide/Heroicons, uniform stroke width) and real images, CSS-composed visual mockups, or generated illustrations.
   - **Intentional hierarchy & surface depth:** pair a distinctive display font with a clean body font, clear 1.25–1.5× scale jumps, layered warm/elevated surfaces, subtle borders, and generous vertical rhythm.
   - **Rich card anatomy:** media area with aspect ratio, metadata pill, clear primary/secondary action contrast, and cohesive spacing.
   - **No "demo slap-dash" look:** every section must feel balanced on both 360px and 1280px viewports.

3. **Auto-Preview & Live Presentation (never leave files closed):**
   - When the build finishes, **automatically open the result** for the user (e.g., `Start-Process` / `open` / dev server URL) or take and inspect screenshots if a browser tool exists.
   - Present a **Part Mapping Table**: `ID | Component | Exact location on screen | Suggested next upgrade`.

4. **Post-Build Review Gate (always ask before declaring done):**
   - Never unilaterally close the task after generating code.
   - Always finish by asking the user:
     1. Does the visual look & feel match what you expected?
     2. Are any parts missing or placed awkwardly?
     3. What should be adjusted before we lock this version?

5. **Language / Stack Question at Kickoff:**
   - In Round 0, ask which programming language / framework the user wants to start with.
   - If the user is unsure, recommend the simplest fit with a 1-line reason (never leave them guessing).

6. **Code Efficiency & Anti-Bloat (save user credits):**
   - Work thoughtfully, not rushed. Before writing verbose code (e.g., 300 lines where 80 clean lines work), stop and simplify.
   - Check for reusable helpers, native browser features, and shorter data-driven patterns to avoid wasting tokens/credits.
   - Only skip the refactor/simplification review when the user explicitly says the task is urgent.

7. **Two-Phase Delivery Protocol:**
   - **Phase 1 — Draft & Verify:** Build the working draft, check layout/states, open live preview, show the Part Mapping Table, and explain how the system works so the user (or another AI) can continue building it.
   - **Phase 2 — Multi-Role Deep Polish (Engineer + Designer + Bug Hunter):**
     - Return to review the draft critically: *"Is this truly good enough? Are there cheap emojis or sloppy layouts? Any hidden bugs, edge cases, or bloated code?"*
     - Research better patterns/libraries when needed to elevate the result above average.
     - When the environment supports subagents, dispatch parallel specialist reviews (bug/security hunter, UX/visual designer, performance/code-efficiency engineer).
     - Fix every bug, vulnerability, performance bottleneck, and visual weakness found.

8. **Full System Handoff Report:**
   - Explain the entire system clearly (architecture, files, data flow, key functions, bugs fixed, code reduced, and next steps) so the user can maintain it themselves or hand it cleanly to any other AI.

9. **Multi-Domain Architecture Coverage (beyond websites):**
   - When the project is a mobile app, desktop app, game, backend/API, database pipeline, AI/agent system, CLI tool, bot, or IoT project, read `references/domains-and-architectures.md` first and apply that domain's stack, core concerns, failure modes, and must-have gates alongside the UI catalog when a UI exists.




## Files
| File | Read it when |
|---|---|
| `references/catalog.md` | Before writing the Blueprint and while building each part: tier, use cases, what to ask, build rules for every layout, section, navigation item, component and micro-interaction. |
| `references/charts.md` | The project shows any data, metrics, analytics or dashboards. |
| `references/quality-baseline.md` | Every build (tokens, states, accessibility, performance, SEO, security, privacy, Thai/i18n, UX laws, anti-patterns) and for the final audit. |
| `references/learned.md` | If it exists. Approved lessons from past reports; it is newer than this file and wins on conflicts. |

## Hard rules (never break)
1. **FIT.** Choose only parts that fit this product. Every Blueprint item needs a reason: project type, audience, content, a Trigger, or a user request. No trend-driven extras. If two patterns solve the same need, pick the simpler one.
2. **NEVER DROP A P0.** Anything that is P0 for this project (Trigger Table, Project-type matrix or catalog) must be designed and built with all its states. Never cut, forget, stub or postpone it silently, not for brevity, speed, token limits or "MVP". If the user asks to remove a P0, explain the risk in 1–2 sentences, get explicit confirmation, and log it under Deviations in the report.
3. **UNCOVERED CASE = RESEARCH + REPORT.** If something is not covered here (new project type, unknown component, non-web platform such as native app, kiosk, TV, email or smartwatch, regulated domain such as health, finance, government or children, conflicting requirements, a web feature newer than this skill), research before deciding (protocol below) and always deliver the full report with sources, new knowledge and a proposed update to this skill.

## Working rules
- **Ask before you build.** No code until the user confirms the Blueprint. Only exception: the user explicitly says to skip ("use your defaults", "just build it", "เอาตามที่แนะนำเลย"). Then apply recommended defaults, list assumptions, and still build every P0.
- **One round, pre-filled.** All questions in ONE message with recommendations already selected, so the user can reply "OK" or only the changes. At most one follow-up round.
- **User's language.** This skill is in English; talk to the user in their language. Keep component names in English with a short gloss when helpful.
- **Scope changes re-trigger.** When something is added later ("add login", "add a shop"), re-run the Trigger Table and add its P0s (login → Show password, Forgot password, error messages, loading button).
- **States are part of the component.** Missing loading, empty, error, disabled or focus states = unfinished.
- **Honest content.** Realistic placeholder copy in the user's language, marked for replacement. Never invent testimonials, statistics, awards, prices or legal text as if real.
- **Honest verification.** Say whether checks were actually run (browser, tests, Lighthouse, axe) or only reviewed in code.
- **Platform reality.** Features newer than Baseline "widely available" need a fallback; check caniuse/MDN when you can.

## Priority tiers (lowest → highest)
| Tier | Name | Meaning | May it be dropped? |
|---|---|---|---|
| P3 | OPTIONAL | Polish and delight. Off by default; suggest only if it fits the brand and audience. | Yes |
| P2 | ENHANCE | Clearly improves UX when its trigger exists. Recommend; the user decides. | Yes |
| P1 | CORE | Users expect it in this kind of product; missing it feels broken. On by default. | Only with a stated reason, logged in the report |
| P0 | CRITICAL | Required whenever its trigger applies. Locked. | Never silently (Hard rule 2) |

Tiers are conditional: "P0 if password field" = P0 when a password field exists, N/A otherwise. N/A items are not added. When sources disagree, the highest applicable tier wins.

## Workflow
### Step 1 — Understand and classify
- Extract goal, audience, pages, key features, brand/style references, tech stack, content readiness, devices, languages, deadline.
- Classify one primary type (Project-type matrix) plus modules: auth, payments, user-generated content, real-time, booking, multilingual, Thai audience, data/charts.
- If the type cannot be determined ("make me a website"), first ask up to 5 short discovery questions (purpose, audience, must-have features, style references, tech stack). Otherwise go to Step 2 and state assumptions.
- Anything uncovered → Hard rule 3 (research now, full report at the end).

### Step 2 — Build the Blueprint
1. Start from the matrix row(s) for the type.
2. Apply the Trigger Table; add every resulting P0.
3. Read `references/catalog.md`; for each chosen item add its tier, recommended variant and the question from its "Ask" note.
4. Add the Quality baseline as one locked block.
5. Under "Available on request", list every remaining catalog item by name, grouped by section, so the user sees the full menu without clutter.
6. Number every line so the user can edit by number. Use the Blueprint template below.

### Step 3 — Ask, then STOP
Send the Blueprint and end your turn. No code in the same message.

### Step 4 — Lock the spec
Apply the user's changes, re-run the Trigger Table, warn about any removed P0 (Hard rule 2), then post a short Final Build Spec: pages, components with chosen variants, P0 list, stack, assumptions.

### Step 5 — Build in this order
1. Design tokens and base styles (`quality-baseline.md`).
2. Layout shell: skip link, header/nav, main, footer, breakpoints.
3. Pages and sections: all P0 first, then P1, then P2/P3.
4. Components with every state (default, hover, focus-visible, active, disabled, loading, error, empty, success).
5. Forms: labels, inline validation (reward early, punish late), error messages, loading buttons.
6. Micro-interactions, honoring `prefers-reduced-motion`.
7. Data display and charts (`charts.md`).
8. Accessibility, performance, SEO and security pass.
- Prefer native HTML, then accessible primitives (React Aria, Radix, Headless UI, Ark UI), over hand-rolled ARIA widgets.
- If the work spans several messages, finish every P0 first and state exactly what remains.

### Step 6 — Verify
Check every P0 and P1 in the Final Build Spec (present, wired, all states), then run the Final audit in `quality-baseline.md`. Fix failures before reporting.

### Step 7 — Report (every time)
Every project ends with the Report below. Sections 6–7 are mandatory for uncovered cases and whenever you learned something new. If the user approves a proposed update and you can write files, append it to `references/learned.md` (create it if missing).

## Research protocol (Hard rule 3)
1. Write the exact question ("What must a kiosk check-in UI include?").
2. Search in this order: standards and docs ([WCAG 2.2](https://www.w3.org/TR/WCAG22/), [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/), [MDN](https://developer.mozilla.org/), [web.dev Baseline](https://web.dev/baseline), [caniuse](https://caniuse.com/)) → design systems ([GOV.UK](https://design-system.service.gov.uk/), [Material 3](https://m3.material.io/), [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/)) → research ([Nielsen Norman Group](https://www.nngroup.com/), [Baymard Institute](https://baymard.com/) for e-commerce) → official docs of the chosen libraries.
3. Prefer sources from the last 2–3 years for browser support; record the date checked.
4. Without web access, say so and label findings "from training knowledge, verify".
5. Turn findings into decisions, tiers and catalog-style rows for the report.

## Trigger Table — if this exists, add these (P0 unless marked)
| If the project has… | Then add |
|---|---|
| Any page | Responsive mobile-first layout, landmarks, skip link, focus ring, AA contrast, page title + meta, favicon, 404 page |
| A public website | Navbar (+ hamburger/drawer on mobile), footer with contact and legal links, Open Graph tags |
| Any form | Visible labels, inline validation (reward early, punish late), field error messages, loading button with double-submit guard, success feedback |
| Any password field | Show password, correct `autocomplete`, paste allowed, no composition rules |
| Sign-up, password reset or generated passwords | Password strength meter (P1), minimum length shown upfront, generator uses `crypto.getRandomValues()` |
| Login | Forgot-password flow, generic credential error, rate-limit message |
| Phone/email verification or 2FA | OTP input (`autocomplete="one-time-code"`) with resend timer |
| Async data (API/DB) | Loading state (skeleton for content, spinner or loading button for actions), error state with Retry, empty state |
| Lists, tables, search results, cart, inbox | Empty and no-results states; pagination or Load more beyond ~20–50 items |
| Destructive actions | Confirmation dialog (irreversible) or Undo toast (reversible) |
| Long forms or editors | Unsaved-changes warning; autosave (P1) |
| Multi-step flows | Progress indicator (stepper), Back without data loss, review step |
| Modal, drawer or popover | Focus management, Esc closes, focus returns to trigger, background scroll lock (modal) |
| Sticky header or sticky bars | `scroll-padding-top`; focused elements never hidden |
| Images | Alt text, dimensions or `aspect-ratio`, lazy below the fold, modern formats |
| Video or audio | Captions, controls, no autoplay with sound |
| Drag interactions | Keyboard and single-pointer alternative (WCAG 2.5.7) |
| Gestures (swipe, long press, pull to refresh) | A visible button or menu alternative |
| Icon-only buttons | `aria-label` + tooltip |
| Charts or metrics | The P0 chart rules in `charts.md` |
| Search | Labeled search input with clear button, no-results state, query in URL |
| Payments or checkout | HTTPS, order summary, all fees and taxes before paying, loading button + idempotency, clear payment errors, confirmation page/receipt, guest checkout unless accounts are essential |
| Booking or scheduling | Availability-aware date and time pickers, time-zone clarity, confirmation page + email |
| User-generated content | Sanitized output (XSS), report/flag, moderation path |
| Accounts or personal data | Privacy policy, data export/deletion path |
| Non-essential cookies, analytics or ads | Cookie consent with Reject as easy as Accept (PDPA, GDPR) |
| Several languages | Language switcher (native names, no flags), `lang` + `hreflang`, locale formats |
| Thai audience | Thai-capable font, line-height ≥1.6, `lang="th"`, Thai date and THB formats |
| Notifications or a cart | Badge with accessible count |
| Real-time chat | Message states (sending, sent, failed + retry); typing indicator (P1) |
| Hierarchy of 3+ levels | Breadcrumbs |
| Pages longer than ~4 screens | Back to top or sticky header/TOC (P1) |
| A physical location | Address, map, opening hours, tap-to-call (`tel:`) |

## Project-type matrix
Combine rows when a project spans types; the highest tier wins. Loading, empty and error states always come from the Trigger Table.

| Type | P0 (never drop) | P1 (on by default) | P2 (offer) | Avoid |
|---|---|---|---|---|
| Landing page | Hero with value prop + primary CTA, navbar + mobile menu, final CTA band, footer, SEO + OG, fast LCP | Sticky header, features, testimonials, FAQ, pricing (if paid), contact/lead form | Bento grid, video, logo cloud, stats, back to top, newsletter, scroll reveal | Rotating hero carousel, popup on load, scroll-jacking |
| Business / local service | Navbar + mobile menu, footer, contact (address, tap-to-call, map, hours), 404 | Hero, services card grid, about, testimonials, breadcrumbs (3+ levels), chat link (LINE OA for Thai users) | Mega menu (20+ links), team, timeline, blog, search | Mega menu on small sites |
| Portfolio / agency | Work grid, project pages, contact CTA, optimized images | Hero, filter chips or tabs, lightbox, about | Masonry, full-bleed, bento, page transitions, video | Effects that hurt LCP/INP |
| Blog / news / magazine | Reading layout, article meta, SEO + structured data, navbar, footer, responsive images | Search, tags, pagination or Load more, related posts, copy link/share, breadcrumbs | Table of contents, reading progress, newsletter, comments, dark mode | Infinite scroll hiding the footer, interstitials |
| Docs / knowledge base | Sidebar tree nav, search, heading anchors, code blocks with copy, prev/next | Table of contents, command palette, callouts, tabs per language/OS, breadcrumbs, version switcher | Dark mode, "Was this helpful?", edit link | — |
| E-commerce | Product card grid, product page (gallery, price, variants, quantity stepper, add-to-cart loading button), cart, checkout with inline validation, order confirmation, search, cart badge, policy links | Filters (checkbox, chips, price slider), sort, pagination, breadcrumbs, "Added to cart" toast, ratings and reviews, guest checkout, wishlist, sticky add-to-cart (mobile), mega menu (large catalog) | Zoom/lightbox, quick view, compare, recently viewed, live chat | Forced sign-up, hidden fees, fake urgency |
| SaaS / dashboard / admin | App shell (sidebar layout), auth flows, data table, validated forms, skeletons, confirm or undo for deletes, toast/alert feedback | Stat cards, charts, search, breadcrumbs, row and account menus, modals/drawers, tabs, status badges, date-range picker, settings with switches, notifications | Command palette, kanban, optimistic UI, shortcuts, dark mode, onboarding, drag to reorder, CSV export | Hamburger nav on desktop, charts without context |
| Social / community / chat | Feed, composer (counter if limited), avatars, notification badge, skeletons, retry, report/block | Like animation + optimistic UI, typing indicator, message states, image upload, virtualized feed, swipe/long press with alternatives | Pull to refresh, reactions, read receipts, presence | Feeds that lose scroll position |
| Booking / clinic / restaurant | Availability-aware date + time pickers, booking form, confirmation page + email, contact + map, cancellation policy | Stepper, calendar view, toasts, add-to-calendar | Reviews, gallery lightbox, reminders | Free-text dates without format help |
| Education / LMS | Course grid, lesson page (video + captions), progress indicator, lesson sidebar, auth | Quiz inputs, progress bar, resume where left off, search | Badges/streaks, certificates, discussion | — |
| Marketplace / listings / real estate / jobs | Search + filters, results grid/list, detail page, no-results state, contact/lead form | Map or list+map, sort, save/favorite, pagination | Compare, price slider, saved searches | Map-only results |
| Form-heavy / survey / application | Labels, inline validation, error summary, stepper (multi-step), save & resume or unsaved warning, confirmation page | Character counter, date input, file upload, review step | Autosave, conditional logic | Placeholder-as-label, too many steps |
| Media / gallery / streaming | Responsive media, captions, lazy loading | Lightbox, card grid or masonry, carousel rails | Full-bleed, muted hover previews | Autoplay with sound |
| Mobile-first app / PWA | Bottom navigation, 44px targets, safe-area insets, offline and error states | Pull to refresh, swipe actions with alternatives, bottom sheet, toast, FAB | Long press, haptics, install prompt | Hover-only interactions |

## Edge cases
- **Small request** (one component or page): mini-Blueprint for that scope only, still with its P0s.
- **User already has a spec or design**: map it to the catalog; ask only about gaps and missing P0s.
- **Existing codebase**: inspect first; list what exists vs missing P0s in the area you touch; don't redesign untouched parts.
- **User insists on an anti-pattern**: explain the trade-off once, offer the safer variant, then follow their decision and log it, except where it breaks law or security (pre-ticked consent, secrets in frontend code): refuse that part and explain why.
- **Non-web or unusual platform**: uncovered case → research platform guidelines, adapt the catalog, full report.

## Examples
- "ทำเว็บร้านกาแฟ มีระบบสะสมแต้ม" → Business/local + auth + Thai audience. P0 adds: hero + CTA, contact with map/hours/tap-to-call, Show password, Forgot password, OTP (if phone sign-in), loading buttons, Thai typography. Ask: menu as tabs or card grid; LINE OA link; points as stat card or progress bar.
- "Admin dashboard with login and charts" → SaaS/admin + auth + charts. P0 adds: app shell, Show password, data table with all states, skeletons, confirm/undo deletes, chart P0 rules. Ask: chart type per metric, date-range presets, user roles.

## Blueprint template (Step 2)
```
## Start-ProJect-Now — Blueprint (please confirm)
Project: <one line>
Type: <primary type> + modules: <auth, payments, Thai audience…>
Assumptions: <3–6 short bullets>
Legend: [P0 LOCKED] must-have · [x] P1 on by default · [ ] P2/P3 optional

0. Quick questions (only real unknowns)
   Q1. <question> — (a) … (b) … ← recommended
1. Pages / sitemap
   1.1 [P0 LOCKED] Home
   1.2 [x] About
2. Layout & structure
   2.1 [P0 LOCKED] Responsive, mobile-first shell
   2.2 [x] Sticky header — (a) always visible (b) hide on scroll down ← recommended
3. Navigation
4. Sections & content
5. Forms & inputs
6. Feedback & states
7. Micro-interactions
8. Data display & charts
9. Quality baseline [LOCKED] — WCAG 2.2 AA, Core Web Vitals, SEO, security, privacy (PDPA), Thai typography
10. Style & tech
   10.1 Framework — (a) HTML/CSS/JS (b) Next.js (c) Nuxt (d) other ← recommended …
   10.2 Styling/UI kit — (a) Tailwind + shadcn/ui (b) CSS Modules (c) other
   10.3 Brand — colors, fonts, logo, references, tone, light/dark

Available on request (not recommended here; reply with a name to add):
Layouts: … · Navigation: … · Components: … · Micro-interactions: … · Charts: …

Reply "OK" to accept everything, or edit by number, e.g. "2.2a, remove 7.3, add Bento grid, 10.1b".
```

## Report template (Step 7)
```
## Start-ProJect-Now — Report: <project> · <date>
1. Summary — what was built, stack, how to run, where things live
2. Component manifest — Item · Tier · Status (Done / Partial / Skipped) · Notes
3. P0 audit — every P0: Pass/Fail + file or location
4. Quality checks — accessibility, responsive, performance, SEO, security; run or only reviewed
5. Deviations & decisions — changes, drops, deferrals and why (user-approved P0 removals here)
6. Research & new knowledge — question · sources (title, URL, date) · finding · decision · confidence
7. Proposed skill update — ready-to-paste rows for catalog, Trigger Table or matrix
8. Next steps — suggested P2/P3 additions, content to replace, open risks
```