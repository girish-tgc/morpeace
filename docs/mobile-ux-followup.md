# Mobile UX — follow-up pass

Founder-round feedback on 2026-04-23 flagged that the landing page, while built with mobile-first Tailwind patterns in code, **reads web-first on a phone**. The first round of changes (see `/home/girish/.claude/plans/here-are-some-comments-deep-candy.md`) fixed the concrete gaps a developer could close: navigation, CTAs, consolidated activities, who-it's-for, inclusions, booking clarity.

What remains is design work that a developer shouldn't drive alone. The next pass should be driven by a designer with the mobile as the primary canvas.

## Checklist for the designer

- [ ] Walk through every section on a 375-wide device (iPhone SE) and a 414-wide device (iPhone 14). Not DevTools — a real phone if possible.
- [ ] Check font sizes: section headings and body copy both.
- [ ] Scroll friction — is the page too long? 16 narrative sections may be the right number on desktop, dense on mobile. Consider:
  - Trimming copy in `A Day`, `Forest`, `Stay`, `Children`, `Food`, `Celebrations` sections.
  - Replacing "Life on the Land" atmospheric cards with a single quieter image carousel (the consolidated Activities grid already covers the functional list).
- [ ] Full-bleed hero images: `Forest` and `Food` use the split-image + text overlay pattern. On mobile it becomes a wall-of-image. Consider shorter image heights or stacking image-above-text cleanly.
- [ ] CTA reachability — can the thumb hit every "Book a room" / "Book the villa" / "WhatsApp" / "Call" button without the hand rotating?
- [ ] Anchor nav — the sticky horizontal strip now has 13 items. That's a lot of horizontal scroll on mobile. Trim to 5–6 essential anchors, or wrap to two rows.
- [ ] Animation budget — GSAP reveals on every section may feel heavy on a mid-tier Android phone. Profile with Chrome DevTools' performance tab on a throttled CPU and see if some reveals can be removed.
- [ ] Whitespace: the peacock-palette dark sections can feel visually loud stacked one after another. Consider interleaving a few very quiet, nearly empty sections for breathing.

## Out of scope (intentionally deferred)

- A full restructure of the 16-section narrative into 6–8 sections. The founder explicitly chose "targeted fixes only" in this round. If the designer's audit concludes a restructure is needed, scope and plan that separately.
- Building a Forest Journal / availability-updates subscribe UI — the CTA is useful but the backend (Resend/Formspree/Firestore) needs to be chosen and wired first. When revisited: simplest is a one-line email input that POSTs to a serverless endpoint that forwards to a Morpeace inbox.

## Why this is a spec, not a fix

The issue isn't a missing Tailwind breakpoint. The code already uses `sm:` / `md:` progressively. The issue is editorial: how dense should the mobile page *feel*, what is the 60-second narrative arc, and which sections earn their place? Those are design decisions, not implementation ones.
