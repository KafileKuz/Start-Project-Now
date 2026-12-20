# Component catalog — Start-ProJect-Now

Tiers: P0 critical · P1 core · P2 enhance · P3 optional (see SKILL.md). N/A = trigger absent, don't add.
"Ask" = what to confirm in the Blueprint. Charts → `charts.md`. Tokens, states, accessibility, performance → `quality-baseline.md`.

Contents: 1 Layouts · 2 Page sections · 3 Navigation · 4 Actions · 5 Form inputs · 6 Feedback & overlays · 7 Data display · 8 Micro-interactions · 9 Inline validation spec

## 1. Layouts & page structure
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Hero section (Hero) | P0 landing/marketing home · P1 business/portfolio home · N/A inside apps | First screen that states the value. Ask: centered / split text+media / full-bleed image or video / product shot; 1 or 2 CTAs; headline | One `h1` = what + for whom + benefit; primary CTA visible without scrolling on mobile and desktop; hero image is usually the LCP (no lazy-load, `fetchpriority="high"`, correct `sizes`); text on media needs an overlay for 4.5:1; use `svh`/`dvh`, not fixed `100vh`; no rotating hero carousel |
| Sticky header | P1 long pages, stores, docs, apps · P2 short sites | Keep nav, search, cart reachable. Ask: always visible / hide on scroll down, show on scroll up; shrink; transparent over hero | `position: sticky; top: 0`; ≤64px desktop, ≤56px mobile; border/shadow once scrolled; `scroll-padding-top` = header height so anchors and focused elements are never hidden (WCAG 2.4.11); contrast checked in transparent and solid states |
| Split screen | P2 | Two equal-weight areas: sign-in + brand image, content + media, list + map, option A vs B. Ask: 50/50 or 60/40; media side | Stacks on mobile with primary content first; DOM order = reading order; avoid two scroll areas unless needed |
| Sidebar layout | P0 dashboards, admin, docs · P2 content sites with filters | Persistent nav or filters. Ask: left/right; collapsible to icon rail | 240–280px open, 64–72px rail; drawer below ~1024px; `aria-current="page"`; remember collapsed state; scrolls independently |
| Holy grail | P2 portals, news, forums | Header, footer, left nav, main, right aside | `grid-template-areas`; main first in DOM; single column on mobile with aside after main |
| Card grid | P1 any collection | Products, posts, projects, services. Ask: columns per breakpoint, card style | `grid-template-columns: repeat(auto-fill, minmax(min(240px, 100%), 1fr))`; same `aspect-ratio` media; equal heights, actions pinned to the bottom |
| Bento grid | P3 · P2 SaaS feature showcases, portfolios | 4–9 highlights of unequal importance. Ask: tile count, hero tile | Grid spans; one dominant tile; little copy per tile; sensible order when stacked; not for data people must compare |
| Masonry | P3 · P2 photo galleries, pin boards, testimonial walls | Mixed-height items | Native CSS = `display: grid-lanes` (lanes from `grid-template-columns`). Status late 2026: stable in Safari 26.4+; Chromium (Chrome, Edge) and Firefox behind flags; re-check caniuse. Ship `display: grid; display: grid-lanes;` or `@supports (display: grid-lanes)`; load JS masonry only if `CSS.supports('display', 'grid-lanes')` is false. CSS `columns` fallback orders items down each column (breaks chronological feeds). Keep DOM order = tab order |
| Full-bleed | P2 | Edge-to-edge images or bands inside a readable column | `grid-template-columns: 1fr min(65ch, 100% - 2rem) 1fr`; content in column 2; `.full-bleed { grid-column: 1 / -1 }`; never `width: 100vw` (horizontal scroll on Windows) |
| Drawer (off-canvas) | P0 mobile nav with more than ~4 items · P1 mobile filters, cart · P2 detail panels | Nav, filters, cart, details without leaving the page. Ask: left (nav), right (cart/details), bottom sheet (mobile) | Modal drawer = `<dialog>` + `showModal()` or APG dialog: focus moves in, Esc and overlay close, focus returns, background scroll locked; 200–300ms slide, none under reduced motion; persistent drawers don't trap focus |
| Reading layout | P0 articles, posts, docs | Long-form text | 60–75ch measure; body 16–20px; line-height 1.5–1.7 (Thai ≥1.6); clear heading hierarchy |
| App shell | P0 SaaS, admin, internal tools | Top bar + sidebar + content | Only content scrolls; title/breadcrumbs in top bar; shell renders instantly, data areas use skeletons |
| Sticky footer | P0 every site with a footer | Footer at the bottom of short pages | `body { min-height: 100dvh; display: grid; grid-template-rows: auto 1fr auto }` |
| Master–detail | P2 mail, chat, CRM, file managers | List + selected item | Side by side on desktop; list → detail with Back on mobile; keep list scroll and selection |
| Bottom navigation / rail | P1 mobile-first apps with 3–5 top destinations · P2 rail on tablet | Primary app nav | 3–5 items, icon + label, clear active state; ≥56px + `env(safe-area-inset-bottom)`; rail (3–7 items) on tablet; navbar/sidebar on desktop |
| Wizard (multi-step) | P0 checkout, onboarding, long applications | Long tasks in steps | Step names + "Step 2 of 4"; Back without data loss; validate per step; review before submit; save progress |
| Feed | P1 social, news | Continuous stream | Virtualize; restore scroll on Back; "New posts" pill instead of shifting content; Load more if the footer matters |
| List + map | P2 real estate, store locator, travel | Location results | Sync hover/selection both ways; List/Map toggle on mobile; locations also as text |

## 2. Page sections (landing & marketing)
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Features | P1 landing | 3–6 key benefits. Ask: icons or images | Benefit-led titles + 1–2 sentences; card grid or alternating rows |
| Social proof (logos, testimonials) | P1 landing, services | Trust. Ask: logos, quotes, ratings | Real, permitted content only; quotes with name, role, photo; `<blockquote>` + `<cite>`; three static cards beat an auto-rotating carousel; moving logo strips need a pause control (WCAG 2.2.2) |
| Pricing table | P1 if paid product | Plan choice. Ask: tiers, billing toggle | 2–4 tiers, recommended highlighted; monthly/yearly segmented control with savings; currency, tax and billing terms clear; CTA per tier; comparison + FAQ below |
| FAQ | P1 landing, stores, services | Answer objections | Accordion; 5–10 real questions; don't promise FAQ rich results (Google restricted them in 2023) |
| CTA band | P0 landing | End of page | Repeat the primary CTA with one value line |
| Contact section | P0 local business, services · P1 others | Get in touch. Ask: form, channels (LINE OA, phone, email, Messenger), map | Address, `tel:`/`mailto:` links, opening hours, lazy map, short form; Thai users: LINE OA link/QR |
| Supporting sections (how it works, stats, team, comparison) | P2 | Explain, prove, humanize | Steps as `<ol>`; only real, sourced numbers; team photos with names; comparison claims must be true |
| Newsletter signup | P2 | Lead capture | One email field, value statement, consent text, double opt-in, success state |
| Announcement / system banner | P3 promos · P2 maintenance, trial ending, offline | Site- or app-wide notice | One line, dismissible and remembered; never stacked with the cookie banner on mobile |

## 3. Navigation & wayfinding
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Navbar | P0 multi-page sites and apps | Primary nav. Ask: logo position, items (≤7), CTA in nav, search/cart/account icons | `<header>` + `<nav aria-label="Main">`; logo links home; `aria-current="page"`; submenus open on click (hover-only fails on touch and keyboard); collapses to hamburger + drawer |
| Hamburger menu | P0 on mobile when nav has more than ~4 items · avoid on desktop with ≤7 items | Collapsed mobile nav | `<button aria-expanded aria-controls aria-label="Menu">` ≥44×44px; opens a drawer/overlay; Esc closes; keep cart, sign-in and main CTA outside it |
| Mega menu | P1 large store catalogs · P2 other sites with 20+ destinations · N/A small sites | Many grouped links | Click to open (or hover with ~150–300ms intent delay plus click); headed columns; Tab, arrows, Esc; closes on outside click; accordions inside the mobile drawer |
| Breadcrumbs | P1 hierarchies of 3+ levels · N/A flat sites | Show location, go up | `<nav aria-label="Breadcrumb"><ol>`; last item = current page, not a link; CSS separators; BreadcrumbList schema; mobile shows "← Parent" |
| Sidebar (nav) | P0 dashboards, docs | Many sections | Grouped headings; icon + label; collapsible groups; active state; rail when collapsed; drawer on mobile |
| Tabs | P2 2–7 parallel views (details/specs/reviews, settings, code per language) | One view at a time | APG tabs (`tablist`, `tab`, `tabpanel`, `aria-selected`, arrow keys); not for sequential steps or content users must compare; scroll or accordion on mobile; sync to URL if shareable |
| Pagination | P1 result sets over ~20–50 items | Lists, search, tables. Ask: pagination / Load more / infinite scroll | `<nav aria-label="Pagination">`; prev/next + numbers with ellipsis; `aria-current="page"`; page in URL; show total; page-size selector for tables |
| Load more / infinite scroll | P2 feeds, galleries | Continuous browsing | Prefer Load more when the footer matters; announce new items; restore position on Back; virtualize |
| Back to Top | P1 pages over ~4 screens without sticky nav · P2 otherwise | Quick return | Appears after ~2 viewports; bottom-right, ≥44px; never covers content, FAB or chat; `aria-label`; moves focus to the top |
| Link | P0 always | Navigation | Links go places, buttons do things; underline in body text (not color alone, WCAG 1.4.1); descriptive text, never "click here"; mark external/new-tab; downloads show type and size |
| Footer | P0 public sites · P2 in apps | Last stop. Ask: simple or fat footer, columns | `<footer>`: contact, key links, Privacy, Terms, Cookie settings, © year, socials; language switcher if multilingual |
| Skip link | P0 any site with repeated nav | Jump to content | First focusable element "Skip to main content" → `#main`; visible on focus |
| Table of contents | P1 docs and articles over ~1,500 words | In-page nav | Sticky aside on desktop, collapsible on mobile; scrollspy with IntersectionObserver; heading anchors |
| Command palette | P2 power-user apps, docs, admin · N/A marketing | Jump or act by typing | Ctrl/⌘+K with a visible hint; combobox with fuzzy search, groups, recents, shortcuts; never the only path to a feature |
| Dropdown menu | P1 row actions, account menu, "More" | Lists of actions | APG menu button (`aria-haspopup`, `aria-expanded`, arrow keys, Esc returns focus); click to open; destructive items separated and confirmed; not for form values |
| Search input | P0 stores with 20+ products, docs, sites with 50+ pages, data apps · P2 small sites | Find things. Ask: suggestions, scope, placement | `<search>` or `role="search"`, `type="search"`; label; clear button; Enter submits; suggestions as combobox (debounce 200–300ms); query in URL; helpful no-results state; full-screen on mobile |
| Language switcher | P0 if multilingual | Change language | Native names ("ไทย", "English"), no flags; stays on the same page; updates `lang` |

## 4. Actions
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Button | P0 always | Ask: filled/outline/ghost, square/rounded/pill, sizes | `<button>` acts, `<a>` navigates; one primary per view, then secondary, tertiary, destructive; all states incl. loading; ≥44px tall on touch; verb labels ("Save changes"); `type="button"` unless submitting; groups have at most one primary; avoid unexplained disabled buttons |
| Icon button | P1 toolbars, close, menus | Compact actions | `aria-label` + tooltip; ≥44×44px hit area; familiar icons only; toggles use `aria-pressed` |
| Segmented control | P2 2–5 exclusive options with instant effect (Monthly/Yearly, List/Grid) | Quick switch | Radio-group semantics (tabs if it swaps panels); selected state not color-only; equal widths; short labels; more than 5 → select |
| FAB | P2 mobile apps with one dominant action | Create/compose | One per screen, 56px, bottom-right; extended with label on desktop; no collisions with Back to Top or chat |

## 5. Form inputs
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Form layout | P0 any form | Structure | Single column; `<fieldset>`/`<legend>` for groups; mark optional fields instead of starring all; full-width submit on mobile; never ask for the same data twice (WCAG 3.3.7) |
| Text input | P0 any form | Short text | Visible `<label>` (placeholder is not a label); right `type` + `autocomplete` (name, email, tel, street-address, postal-code, cc-number, one-time-code); IDs/cards/phones use `type="text" inputmode="numeric"`, not `type="number"`; hint via `aria-describedby`; width fits expected length; ≥16px text on mobile (prevents iOS zoom) |
| Textarea | P1 free text | Messages, comments, descriptions | Label; 3–5 rows; auto-grow (`field-sizing: content` where supported, JS fallback) or `resize: vertical`; counter if limited; Enter = new line (say so if Ctrl/⌘+Enter sends) |
| Select | P1 one of ~6–15 known options | Compact choice | Native `<select>` first; under ~5 options use radios; long/searchable lists use combobox; "Select…" placeholder option; never navigate on change |
| Combobox | P2 long lists (country, city, product, user, tags) or suggestions | Type to filter | APG combobox (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`); ↑↓ Enter Esc; debounce async 200–300ms; loading and no-match states; highlight matches; multi-select shows chips |
| Checkbox | P0 when consent or multi-select exists | Independent choices | Native, styled; whole label clickable; fieldset for groups; indeterminate for "select all"; never pre-tick consent or marketing (PDPA/GDPR); use checkbox, not switch, when changes apply on submit |
| Radio button | P0 when picking exactly one of 2–5 visible options (shipping, plan, payment) | Single choice | Fieldset + legend; arrow keys inside the group; vertical stack; safe default only when appropriate; card-style radios stay real radios |
| Switch | P1 settings that apply instantly | On/off now | `role="switch"` + `aria-checked`; label names the setting, not the action; applies immediately (optimistic + rollback); never inside a form that needs Save |
| Slider | P2 approximate values (price range, volume) | Range | `<input type="range">` or APG slider (`aria-valuenow/min/max/valuetext`); show the value; pair with number inputs for precision; ≥44px thumb; dual thumbs labelled Min/Max; arrows, PageUp/Down, Home/End |
| Quantity stepper | P1 cart, product page, tickets/guests | Small integers | − [input] +; labelled buttons ≥44px ("Decrease quantity"); enforce min/max (remove icon at 1); typing allowed; debounce cart updates; polite announcements; show stock limit |
| Date picker | P0 booking/scheduling · P1 when picking dates is core | Dates near now or in a range | Typing and picking both work; format hint; APG date-picker dialog keys; unavailable dates disabled and explained; locale week start; store ISO 8601. Thai users: offer พ.ศ. display (`Intl.DateTimeFormat('th-TH')` defaults to the Buddhist calendar; `th-TH-u-ca-gregory` for ค.ศ.). Native `type="date"` is fine for simple forms |
| Date range picker | P1 analytics, hotel/rental booking | Start–end | Presets (Today, Last 7 days, This month); two months on desktop; clear start/end states |
| Date input | P1 memorable dates (birth date, ID expiry) | Typed known dates | No calendar for birthdays; Day/Month/Year fields or one masked field with hint; numeric keyboard; validate on blur; specific errors |
| Time picker | P1 appointments | Pick a time | Booking: available slots as chips/buttons; otherwise typed input, 24h for Thai users; 15/30-min steps; show time zone if users span zones |
| File upload | P1 when users submit files | Documents, images, attachments | Real file input/button, drag-and-drop as enhancement; accepted types + max size shown first; client checks + server validation; per-file progress, cancel, retry, remove; previews; per-file errors |
| Rich text editor | P2 CMS, blog editor, formatted comments, email composer | Formatted content | Proven library (Tiptap, Lexical, ProseMirror, Quill, CKEditor), never raw `contenteditable`; accessible toolbar (`aria-pressed`) + shortcuts; sanitize paste and output (DOMPurify + server); autosave + unsaved-changes warning |
| Rating | P1 display on reviewed items · P2 input | Quality signal | Display: stars + number + count ("4.6 · 128 reviews"); input: radio group with a label per value; half stars only for display |
| Chip | P2 filters, tags, choices | Compact tokens | Filter chips toggle with `aria-pressed`; removable chips have a labelled × ("Remove React"); "Clear all"; Backspace removes the last tag; 44px hit area |
| OTP / code input | P0 if verification or 2FA | One-time codes | `autocomplete="one-time-code"`, `inputmode="numeric"`; pasting the full code fills all boxes (one single input is simpler and more accessible); resend countdown; show where the code went |
| Phone input | P1 when collecting phones | Phone numbers | `type="tel"`, `autocomplete="tel"`; accept spaces/dashes; country code if international (Thailand +66) |
| Password field | P0 any auth | Secrets | `autocomplete="current-password"` (login) / `"new-password"` (sign-up, reset); paste and password managers allowed (WCAG 3.3.8); no composition rules; min 15 characters for password-only login, 8 when part of MFA; allow ≥64; server-side breached-password check (NIST SP 800-63B-4); rules shown before typing; Caps Lock hint (P2); always paired with Show password |
| Masked inputs (Thai ID, card, phone) | P2 · P0 checksum validation if Thai national ID is collected | Formatted numbers | Format while typing without breaking the caret (X-XXXX-XXXXX-XX-X); accept pasted raw digits; validate the 13-digit checksum on blur |
| Thai address | P1 Thai shipping/billing | Addresses | Postcode or subdistrict auto-fill (subdistrict → district → province → postcode) from a Thai address dataset; correct `autocomplete` tokens |
| Color picker | P3 · P2 customizers, design tools | Pick a color | Native `type="color"` + hex field + swatches; warn on low contrast if used for text |

## 6. Feedback, status & overlays
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Error message (field) | P0 every input that can fail | Explain a problem | Under the field, icon + text; says how to fix ("Enter an email like name@example.com"); `aria-invalid="true"` + `aria-describedby`; never clear input; no blame. Timing → section 9 |
| Error summary | P0 forms with 6+ fields | After a failed submit | Top box "There is a problem" with links to each field; receives focus; same wording as inline errors |
| Alert | P0 page/system messages (failed submit, card declined, account warning) | Persistent, in-page | Info/success/warning/error with icon + text; `role="alert"` only for urgent dynamic errors, else `role="status"`; next to the related content; says what to do next; dismissible only if non-critical |
| Toast | P1 app action feedback (saved, sent, added to cart) | Brief, non-blocking | ≤2 lines; ≥5s (longer with an action), pauses on hover/focus; `role="status"`; one consistent position; ≤3 stacked; never for critical errors or required actions; never covers nav or CTAs |
| Modal (dialog) | P1 focused tasks or required decisions | Deliberate interruption | `<dialog>` + `showModal()` or APG dialog; `aria-labelledby`; focus first meaningful control; focus trapped; Esc + visible close; no backdrop-close when input is unsaved; focus returns; background scroll locked; no stacked modals; no popups on page load; full-screen sheet on mobile for long content |
| Confirmation dialog | P0 irreversible destructive actions (delete account/project, cancel plan, final payment) | Prevent costly mistakes | Title = action + object ("Delete project Alpha?"); consequence stated; destructive button names the action; Cancel gets initial focus; type-to-confirm for very high risk. Reversible actions → Undo toast instead |
| Popover | P2 rich content on click (filters, mini-forms, details) | Anchored panel | `popover` attribute + anchor positioning where supported (Floating UI fallback); click/tap to open; Esc and outside click close; focus moves in if interactive; flips to stay on screen |
| Tooltip | P1 icon-only buttons, truncated text · P2 otherwise | Short hint | Plain text only (interactive → popover); shows on hover AND focus; ~300–500ms delay; dismissible with Esc, hoverable, persistent (WCAG 1.4.13); `role="tooltip"` + `aria-describedby`; never the only place for essential info |
| Progress bar | P1 determinate tasks over ~2s (upload, processing, profile completion) | How far along | `<progress>` or `role="progressbar"` with values; show % or "3 of 5"; indeterminate if unknown; no fake progress |
| Progress indicator (stepper) | P0 multi-step flows | Where am I | Step names, current + completed states; "Step 2 of 4" for screen readers; completed steps clickable; ≤5–7 steps |
| Spinner | P1 short indeterminate waits | Something is happening | Buttons switch to loading at once; area spinners appear after ~300ms (no flicker); `role="status"` + "Loading…"; beyond ~10s show progress + explanation; never full-page spinners for content |
| Skeleton | P0 async content areas (feeds, lists, cards, tables, dashboards, product grids, profiles) · N/A static content | Content placeholder | Mirrors the final layout (zero CLS); neutral blocks with subtle pulse/shimmer, static under reduced motion; container `aria-busy="true"` + hidden "Loading…"; render the shell immediately, skeleton only data areas; if data usually arrives under ~300ms, delay it (space reserved); replace progressively; actions use loading buttons instead |
| Empty state | P0 every list, table, search, inbox, cart, dashboard that can be empty | Nothing to show | First use (value + primary action "Create your first project"), no results (repeat query, suggestions, Clear filters), cleared (positive "All done"), failed load (error + Retry); never blank or a bare "No data" |
| Error pages | P0 404 + generic error · P1 offline (PWA) | Broken routes, failures | Keep header; plain language; search, home and popular links; no stack traces |
| Success / confirmation page | P0 after orders, bookings, applications, payments | Closure | Reference number, summary, next steps, "we emailed you", link back |
| Badge | P1 statuses (Paid, Pending, Draft) and nav counts | Small metadata | 1–2 words; semantic color + text; counts cap at 99+; dots need text ("New messages"); don't overuse |
| Cookie consent | P0 if non-essential cookies, analytics or ads (PDPA, GDPR) | Legal consent | Accept all, Reject all, Settings with equal weight; nothing pre-ticked; no tracking before consent; choice remembered; reopen from footer |
| Notification center | P2 apps with events | Updates inbox | Bell + badge; unread state; mark all read; links to source; empty state; settings link |

## 7. Data display & content
| Item | Tier | Use when · Ask | Build rules |
|---|---|---|---|
| Card | P1 browsable collections | Item summary. Ask: elevated/outlined/flat, image ratio, fields | Consistent media → title → meta → action; one primary link stretched over the card (no nested competing links); correct heading level; line-clamp; visible focus |
| Stat card | P1 dashboards | Key metric | Label, big value + unit, delta vs previous period with sign + arrow + color, time range; define the good direction (cost down = good); definition in tooltip; optional sparkline; 3–5 per row |
| List | P0 any collection | Sequential items | `<ul>`/`<ol>`; consistent rows (leading icon/avatar, primary + secondary text, trailing meta/action); subtle dividers; virtualize past ~500 items (TanStack Virtual) |
| Data table | P0 admin/CRUD/data apps | Compare records | `<table>`, `<caption>`, `<th scope>`; sort (`aria-sort`), filter, search, pagination or virtualization; sticky header (+ first column when wide); numbers right-aligned with `font-variant-numeric: tabular-nums`; row checkboxes + bulk-action bar; row menu; skeleton rows; empty/no-results; mobile: scroll container with edge shadow or card list; optional CSV export, column chooser, density (TanStack Table, AG Grid) |
| Tree view | P2 file explorers, docs nav, categories, org charts | Nested data | APG tree (`role="tree"`, `treeitem`, `aria-expanded`, → expands, ← collapses); indentation; lazy-load children; ≤~5 levels |
| Accordion | P1 FAQs, long settings, mobile condensing | Show/hide sections | `<details>`/`<summary>` (`name` for one-at-a-time) or heading + button with `aria-expanded`; chevron shows state; multiple open by default; never hide price or primary content; `hidden="until-found"` where supported |
| Carousel | P3 · P2 product galleries, related-item rails | Many items, little space | No auto-rotation for key content (any motion needs pause + pause on hover/focus, WCAG 2.2.2); visible prev/next + "2 of 5"; swipe; CSS scroll-snap; peek the next item; lazy-load off-screen; never for hero messages |
| Lightbox | P2 galleries, product photos, portfolios | Enlarge media | Dialog semantics; Esc closes; arrows prev/next; swipe + pinch-zoom; caption + counter; high-res on open; focus returns to the thumbnail |
| Video | P2 · captions P0 whenever video has speech | Demos, stories | `<video controls playsinline preload="metadata" poster>`; `<track kind="captions">` (Thai + English if bilingual); no autoplay with sound; background video muted, pausable, off under reduced motion; lazy facade for YouTube/Vimeo; transcript for key content |
| Avatar | P1 apps with people | Identity | Alt = name, or initials fallback with a stable color; 24/32/40/64px; status dot with text alternative; groups show "+3" |
| Separator | P2 | Divide content | `<hr>` for thematic breaks, CSS for decoration; prefer whitespace |
| Timeline | P2 history, order tracking, activity log, changelog, roadmap | Events in order | `<ol>`; date + title + text; clear direction; current step highlighted for tracking; vertical on mobile |
| Kanban board | P2 tasks, CRM, hiring pipelines | Work by status | Columns with counts/WIP limits; drag + keyboard + "Move to…" menu (WCAG 2.5.7); optimistic move + rollback; empty-column placeholder; scroll or column switcher on mobile |
| Calendar view | P1 booking, events, scheduling | Time-based items | Month/week/day; today highlighted; keyboard nav; time zone clear; event details in popover or drawer |
| Map | P1 local business, real estate, store locator, delivery | Location | Lazy-load; static fallback; locations also as text; "Get directions" link; cooperative gestures (no scroll trap) |
| Code block | P1 docs, developer products | Show code | Highlighting, language label, copy button, horizontal scroll, AA contrast |
| Image | P0 baseline | Visuals | Meaningful `alt` (empty for decorative); dimensions or `aspect-ratio`; `srcset`/`sizes`; AVIF/WebP; lazy below the fold; LCP image `fetchpriority="high"` |
| Text content (quote, description list) | P2 | Quotes, specs, details | `<blockquote>` + `<cite>`; `<dl>` for key–value; copy buttons for IDs |

## 8. Micro-interactions
| Item | Tier | Use when | Build rules |
|---|---|---|---|
| Hover & press states | P0 all interactive elements | Feedback on contact | Hover only for pointers (`@media (hover: hover)`); pressed = darker or scale 0.97–0.98; 100–200ms transitions |
| Focus ring | P0 always | Keyboard location | `:focus-visible`; never `outline: none` without a replacement; ≥2px, ≥3:1 against neighbors (WCAG 2.4.7, 1.4.11; aim for 2.4.13); `outline-offset: 2px`; two-tone ring for light and dark; never hidden by sticky UI (2.4.11) |
| Toggle | P1 instant on/off (switches, Bold, Follow) | Binary state | Visual change ≤100ms; thumb slide ~150–200ms; `role="switch"` + `aria-checked` or `aria-pressed`; optimistic with rollback; no Save needed |
| Loading button | P0 every submit/async button | Prevent doubt and double submit | Within ~100ms: spinner + "Saving…", same width (no layout shift), repeat clicks blocked, `aria-busy="true"`; payments also use a server idempotency key; success → brief "Saved ✓" or navigate; failure → restore + error message |
| Optimistic UI | P1 social/chat/real-time · P2 other apps | Instant feel for safe actions | Only likely-to-succeed, low-risk, reversible actions (like, follow, toggle, reorder, mark read, send with "sending" state); update instantly, sync in background; on failure roll back + toast with Retry; never for payments, irreversible deletes, stock or server-computed prices |
| Undo toast | P1 reversible destructive actions (delete, archive, remove, complete) | Safety net without nagging | Soft-delete or delay the commit for 5–10s; "Item deleted · Undo"; Undo is a focusable button; timer pauses on hover/focus; `role="status"`; optional Ctrl/⌘+Z; irreversible → confirmation dialog |
| Inline validation | P0 all forms | Help without nagging | Follow section 9 exactly |
| Password strength meter | P1 sign-up, set/reset, generators | Guide strong passwords | Strength from pattern/dictionary analysis (zxcvbn-ts), not character-class rules; 4–5 level bar + text label + one tip ("Add another word"); color + text; minimum length shown upfront; neutral, not red, until minimum length (guidance, not an error); no composition rules (NIST SP 800-63B-4) |
| Show password | P0 every password field (login, sign-up, reset, change, generated) | Let users check what they typed | `<button type="button" aria-pressed="false" aria-label="Show password">` (or visible "Show"/"Hide"); toggles `type` password ↔ text; keeps focus and caret; eye/eye-off icon + label; hidden by default; generated passwords shown by default with a Copy button; switch back to `type="password"` before submit so password managers save correctly; prefer one field + Show over "Confirm password" (if both exist, reveal both); generators use `crypto.getRandomValues()`, never `Math.random()` |
| Copy feedback | P1 wherever copy exists (codes, links, API keys, coupons, account/PromptPay numbers) | Confirm the copy | `navigator.clipboard.writeText()` (HTTPS); icon → ✓ + "Copied" for ~1.5–2s, then revert; announce via `aria-live`; on failure select the text and say "Press Ctrl+C" |
| Pull to refresh | P2 mobile feeds in app-like PWAs · N/A desktop/marketing | Refresh a feed | Only at scroll top; ~60–80px threshold with resistance; spinner then "Updated just now"; `overscroll-behavior-y: contain` to avoid the browser's own pull-to-refresh; always also a refresh button or auto-refresh |
| Swipe actions | P2 mobile lists (mail, chat, tasks) | Fast row actions | Reveal with color + icon + label; full swipe only for reversible actions + Undo toast; always a visible alternative (button, ⋯ menu, long-press menu); no conflict with carousels or the iOS edge back-swipe |
| Floating label | P3 style choice | Compact inputs | Real `<label>` moved above the value (`placeholder=" "` + `:placeholder-shown`); floated text ≥12px, AA contrast; works with autofill (`:autofill`); static top labels are more usable for long forms |
| Character counter | P1 any length-limited input (bio, SMS, post, meta description) | Stay within limits | "120 / 280" or "40 characters left"; warning style near ~90%; allow typing past the limit and show "15 characters too many" instead of silently cutting pasted text; screen-reader updates only at thresholds (debounced, polite); count exactly like the server (graphemes via `Intl.Segmenter` for emoji and Thai marks) |
| Typing indicator | P1 real-time chat · N/A elsewhere | Presence | "Name is typing…" + animated dots; typing events throttled (~every 2–3s); hide after ~5s silence; static text under reduced motion; announce at most once |
| Badge count | P1 notifications, cart | Noticeable change | Subtle scale pop (~150ms) on increment; "99+" cap; clear when seen; accessible name on the parent ("Cart, 3 items"); no permanent marketing badges |
| Long press | P3 · P2 mobile context menus/multi-select | Secondary actions | ~500ms with visual progress; haptics only where supported (no Vibration API on iOS Safari); always a visible alternative (⋯ menu, right-click, Shift+F10) |
| Drag to reorder | P2 user-ordered lists (playlists, priorities, kanban, widgets, form builders) | Manual ordering | Visible handle ≥44px; lifted item + drop placeholder; auto-scroll near edges; keyboard (Space grab, ↑↓ move, Space drop, Esc cancel) and/or Move up/down buttons, required by WCAG 2.5.7; live-region announcements ("Moved to position 3 of 8"); optimistic save + rollback; proven libraries (dnd-kit, Pragmatic drag and drop, SortableJS) |
| Like animation | P3 · P2 social/content apps | Delight on reaction | Toggle button with `aria-pressed`; fill + scale pop ≤300ms (optional particles); optimistic count with rollback; double-tap on media as a shortcut only; instant change under reduced motion; debounce rapid toggles |
| Autosave indicator | P1 editors, long forms | Trust | "Saving… → Saved · 10:42"; error with Retry; never noisy |
| Unsaved-changes warning | P0 wherever typed work can be lost | Prevent data loss | `beforeunload` + in-app route guard; skip when autosaved |
| Search-as-you-type | P1 if search shows suggestions | Fast results | Debounce 200–300ms; cancel stale requests (AbortController); keep results stable while loading; highlight matches |
| Scroll restoration | P1 lists, feeds | Return where you were | Restore position and filters on Back |
| Sticky add-to-cart | P2 mobile product pages | Keep the main action reachable | Appears once the main button scrolls away; never covers content or chat |
| Keyboard shortcuts | P2 power-user apps | Speed | `?` opens a shortcut sheet; shown in tooltips/menus; don't override browser or screen-reader keys; single-key shortcuts can be turned off or remapped (WCAG 2.1.4) |
| Presence & read receipts | P2 chat, collaboration | Social context | Text alternatives for dots; respect privacy settings |
| Motion extras (scroll reveal, page transitions, smooth scroll, error shake, celebration, haptics) | P3 | Polish | Subtle (fade + 8–16px, 200–400ms), once; content visible without JS; View Transitions API as enhancement; `scroll-behavior: smooth` only under `prefers-reduced-motion: no-preference`; shake always paired with text; celebrations rare and short; all off under reduced motion; never scroll-jack |
| Product tour | P3 complex apps | Onboarding | Skippable, 3–5 steps, never blocking; good empty states first |

## 9. Inline validation spec — "reward early, punish late"
1. No red while the user is still typing in a field for the first time. Never an error on the first character.
2. The first check happens on blur (leaving the field), and only if the field has content. "Required" errors appear on submit, not when the user merely tabs past.
3. Once a field shows an error, re-check on every input (debounced ~300ms) so the
