# Quality baseline
Supplement by Codex for Start-ProJect-Now, 2026-12-19. Preserve the author's main protocol and catalog.

## Before design
Identify primary action, device constraints, data sensitivity, languages, role boundaries and one failure path per task. Record applicable and inapplicable triggers. Define semantic tokens for background, surfaces, focus, ink, status, spacing, typography, radius and motion. Prefer progressive disclosure and reversible controls. Use a subject-specific visual asset where it explains an action. Record provenance and license.

## Build checks
- WCAG 2.2 AA target. Text contrast 4.5:1, large text and essential non-text indicators 3:1. Test focus, keyboard traversal, labels, landmark navigation, skip link, 200% text, 320 CSS px reflow, zoom and high contrast. Aim for 44px touch targets. Supply alternatives for hold, drag, swipe. Trap focus only in modals, support Escape and return focus. Do not communicate status by color alone.
- Thai line height at least 1.6 for body copy. Test long unbroken words, input composition, locale-aware dates, currency, time zones, screen reader names and language changes.
- For each interactive component verify default, focus, hover, active, loading, disabled, validation, offline, empty, error with recovery, success and duplicate submit. Respect reduced motion. Reserve image dimensions. Defer secondary assets. Keep primary actions usable during data failure.
- Distinguish modeled, expired, incomplete and live information. Minimize personal data. Keep private identifiers and exact locations out of URLs, logs, analytics and public assets. Test authorization on the server across users, roles and expired/revoked grants. Keep secrets server-side. Validate structured data at input and service boundaries. Obtain appropriate privacy review before launch.
- Public sites need page metadata, canonical URLs, share previews, accessible navigation, error pages and crawl checks. Keep private pages out of search indexing. Field targets at p75 by device are LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. Distinguish lab and field evidence.

## Final audit
For every P0 and P1 record route, trigger, implementation path, exact test, result and gap. Capture mobile and desktop evidence. Test degraded network and missing data. Run build, automation and manual keyboard review. Report what was skipped and why. Never infer compliance from a successful build.
Sources [WCAG](https://www.w3.org/TR/WCAG22/), [APG](https://www.w3.org/WAI/ARIA/apg/), [Web Vitals](https://web.dev/articles/vitals).
