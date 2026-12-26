# Your Day at Morpeace — Page Redesign Spec

## Overview

Replace the existing Experience page (`/the-experience`) with a new "Your Day at Morpeace" page. The current page (adventure trail chapters, meditation cave, recipes) is removed entirely. The new page is a structured, professional hospitality-style guide that balances atmosphere with practical information about what guests can do.

## Design Direction

- **Layout:** Structured Experience Guide — organized sections with sticky anchor navigation
- **Visual style:** Lighter and modern — warm canvas backgrounds, white cards, clean spacing. Departure from the site's dark cinematic sections.
- **Copy tone:** Practical and professional. Concise descriptions, not poetic. Informative but warm.
- **Typography:** Fraunces (headings) + Newsreader (body) — consistent with existing site
- **Color palette:** Canvas (#FAF6EF), white (#FFF), teal (#1B6B5A), gold (#C99A2E), text-deep (#1a2e1a), text-mid (#3d5a3d), border (#e8e2d8), section-alt (#F4EFE6)
- **Photography:** Mix of existing photos and placeholders for missing shots

## Route

- **Path:** `/the-experience` (unchanged URL, new content)
- **Nav label:** Update from "The Experience" to "Your Day" in SiteNav and MobileMenu

## Page Sections (14 total, including CTA)

### 1. Hero
- Full-viewport height hero with forest background image
- Dark overlay gradient for text readability
- Title: "Your Day at Morpeace"
- Subtitle: "A quiet place to slow down, explore, and simply be."
- Subtle scroll-triggered fade-in (consistent with site patterns)

### 2. Sticky Anchor Nav
- Appears after scrolling past hero
- White background, 1px bottom border
- Links: Stay · Forest · Land · Recreation · Children · Library · Food · Sustainability · Celebrations · Nearby
- Uppercase, small Fraunces font, teal on hover
- `position: sticky; top: 0` (below the main SiteNav)

### 3. Your Stay
- **Layout:** Split — photo left, text right
- **Tag:** "Your Stay"
- **Heading:** "Simple, Quiet, Intentional"
- **Copy:** Spaces designed around light, air, stillness. Clean rooms, natural materials, open forest views. No schedule — day unfolds at your own pace.
- **Photo:** Placeholder (villa interior / room with natural light)

### 4. The Forest
- **Layout:** Split reversed — text left, photo right
- **Background:** Section-alt (#F4EFE6)
- **Tag:** "The Forest"
- **Heading:** "Walk Without a Destination"
- **Copy:** Forest trails, watchtower, birdwatching. 1,500+ native trees and growing wildlife diversity.
- **Photo:** Use existing `forest-path.jpeg` or `forest-dense-vegetation.jpeg`

### 5. Life on the Land
- **Layout:** Section header + 3-column card grid (6 cards)
- **Tag:** "Life on the Land"
- **Heading:** "The Simple Things"
- **Subtext:** "Farm life at Morpeace is unhurried and unstructured. Join in when you feel like it."
- **Cards:**
  1. Cow Feeding — "Spend time with the cows in the morning. No rush, no audience."
  2. Fish Feeding — "Sit by the water and feed the fish. A surprisingly calming ritual."
  3. Fruit Plucking — "Pick seasonal fruit straight from the trees when it's ready."
  4. Hammock Rest — "Find a spot, lie down, and watch the forest move above you."
  5. Sky Gazing — "Clear skies at night. Stars you won't see from the city."
  6. Forest Walk — "Guided or solo trails through the restored forest."
- **Card style:** White background, subtle border, 12px radius, hover lift + shadow

### 6. Recreation
- **Layout:** Section header + 3-column card grid (3 cards)
- **Background:** Section-alt
- **Tag:** "Recreation"
- **Heading:** "Unwind Your Way"
- **Cards:**
  1. Swimming Pool — "Open-air pool surrounded by greenery. Open all day."
  2. Table Tennis — "Indoor table tennis for friendly competition."
  3. Board Games — "A collection of classics. Great for evenings with family or friends."

### 7. For Children
- **Layout:** Split — text left, photo right
- **Tag:** "For Children"
- **Heading:** "Space to Be Free"
- **Copy:** Swimming under open skies, board games without screens, running freely. No curated distractions — just space to be playful, present, and free.
- **Photo:** Placeholder (kids at pool / playing outdoors)

### 8. The Library
- **Layout:** Split reversed — photo left, text right
- **Background:** Section-alt
- **Tag:** "The Library"
- **Heading:** "A Quiet Corner"
- **Copy:** Thoughtfully curated collection in a warm reading corner. Sit, read, reflect, or pause between pages.
- **Photo:** Placeholder (reading corner / bookshelves)

### 9. Food
- **Layout:** Full-width photo section with left-aligned text overlay
- **This is the one dark section** — gradient overlay on food photography
- **Tag:** "Food"
- **Heading:** "A Return to Memory"
- **Copy:** Forgotten grains, foraged greens, seasonal harvests. Recipes from village kitchens. Some ingredients from the land you're sitting on. Meals cooked slowly.
- **Photo:** Use existing `mangoes-sunlight.jpeg` or placeholder (rustic food / cooking)

### 10. The Work Beneath (Sustainability)
- **Layout:** Section header + 3-column card grid (6 cards)
- **Tag:** "The Work Beneath"
- **Heading:** "Quiet Experiments"
- **Subtext:** "Small experiments across the forest and farm — not as display, but as inquiry into what sustains."
- **Cards:**
  1. Biochar — "Returning life to the soil through carbon-rich amendments."
  2. Shed-Net Greenhouse — "Nurturing delicate growth in controlled environments."
  3. Hydroponics — "Exploring water-led cultivation methods."
  4. Biogas — "Transforming organic waste into energy, quietly."
  5. Zero-Waste Incinerator — "Designed to leave nothing behind."
  6. Open Growing Structures — "Working with the land, not against it."

### 11. Celebrations & Gatherings
- **Layout:** Split — photo left, text right
- **Background:** Section-alt
- **Tag:** "Celebrations & Gatherings"
- **Heading:** "Held Gently by the Land"
- **Copy:** Pre-wedding shoots, pre-natal shoots, birthdays, intimate gatherings. Space adapts to your celebration. Gatherings up to 50 guests.
- **Photo:** Placeholder (gathering / celebration)

### 12. Beyond Morpeace — Satara
- **Layout:** Section header + 2-column list
- **Tag:** "Beyond Morpeace"
- **Heading:** "Explore Satara"
- **Items:**
  1. Kaas Plateau — "Seasonal · UNESCO site"
  2. Thoseghar Waterfalls — "Monsoon season"
  3. Sajjangad — "Historic fort & temple"
  4. Ajinkyatara Fort — "Hilltop panoramic views"
- **Item style:** White card, border, name + meta tag

### 13. Good to Know
- **Background:** Section-alt
- **Tag:** "Good to Know"
- **Heading:** "What Morpeace Is Not"
- **Style:** Gold left-border accent block
- **Items:**
  - No loud music
  - No curated entertainment or packed itineraries
  - No urgency
  - If you seek non-stop activity, this may not be the right fit
  - If you are open to stillness, you may find more than you expected

### 14. CTA — Book Your Stay
- **Layout:** Centered, white background
- **Heading:** "Ready to Slow Down?"
- **Subtext:** "Book your stay at Morpeace and let the day unfold."
- **Button:** Teal background, white text, links to StayVista booking URL
- **Button style:** 16px/48px padding, 8px radius, hover darkens

## Component Architecture

### New Components
- `YourDayPage.tsx` — main page component (replaces `TheExperiencePage.tsx`)
- `SectionHeader.tsx` — reusable: tag + heading + accent line + optional subtext
- `ActivityCard.tsx` — reusable: icon + title + description card
- `SplitSection.tsx` — reusable: photo + text split layout with `reverse` prop
- `AnchorNav.tsx` — sticky section navigation with scroll-aware active state

### Files to Modify
- `router.tsx` — update `/the-experience` route to use `YourDayPage`; remove sub-routes (`trail/:chapterId`, `recipes/:recipeId`)
- `SiteNav.tsx` — rename "The Experience" to "Your Day"
- `MobileMenu.tsx` — rename "The Experience" to "Your Day"
- `index.css` — add any new utility classes if needed

### Files to Remove
- `TheExperiencePage.tsx` — replaced by `YourDayPage.tsx`
- `TrailChapterCard.tsx` — only used by old Experience page
- `TrailChapterPage.tsx` — sub-route page, no longer needed
- `RecipeDetailPage.tsx` — sub-route page, no longer needed
- `RecipeCard.tsx` — only used by old Experience page
- `RecipeGrid.tsx` — only used by old Experience page
- `data/adventureTrail.ts` — trail data, no longer needed

### Files to KEEP (used elsewhere)
- `MeditationCave.tsx` — still used by `MeditationCavePage` and `PhilosophyPage`

## Animations
- **Scroll-triggered fade-in:** Sections fade in on scroll using GSAP ScrollTrigger (consistent with site). Simple opacity + translateY(20px) entrance. No staggered poetry reveals.
- **Hero:** Subtle Ken Burns on background image
- **Cards:** CSS hover lift (translateY(-2px) + box-shadow)
- **Anchor nav:** Smooth scroll to sections via anchor IDs
- **Active anchor highlight:** Intersection Observer tracks which section is in view, highlights corresponding nav link

## Responsive Behavior
- **Desktop:** Split layouts side-by-side, 3-column card grids, 2-column nearby list
- **Tablet:** Split layouts stack, 2-column card grids
- **Mobile:** Everything single-column, anchor nav horizontally scrollable

## Mockup Reference
Full interactive mockup saved at:
`.superpowers/brainstorm/791481-1776093687/content/full-design-mockup.html`

## Verification
1. Run dev server (`npm run dev` in `app/`)
2. Navigate to `/the-experience`
3. Verify all 13 sections render correctly
4. Test sticky anchor nav scrolling and active state
5. Test responsive behavior at mobile/tablet/desktop breakpoints
6. Verify nav label updated in both desktop and mobile menus
7. Verify no broken imports from removed trail/recipe components
8. Run `tsc -b` to confirm no TypeScript errors
