---
name: guided-app-tour
description: >
  Design and build beautiful, premium guided app tours for web and mobile interfaces.
  Use this skill whenever the user wants to create an onboarding flow, product tour,
  feature walkthrough, contextual help guide, "what's new" announcement tour, or any
  step-by-step experience that walks a user through an app. Trigger this skill for
  requests like "build a tour for my app," "create an onboarding flow," "walk users
  through this feature," "make a product walkthrough," "help users discover X," or
  "create a guided experience." Also trigger when the user describes an app and wants
  to help new users learn it, or when they want to introduce a new feature elegantly.
  This skill produces structured tour definitions, step-by-step copy, UI targeting
  guidance, interaction patterns, positioning logic, and complete implementation-ready output.
---

# Guided App Tour Skill

Build premium, polished, user-first guided tours that feel like a natural part of a well-designed product — not an intrusive overlay slapped on top of it.

The two most common failure modes in guided tours are: **(1) the callout covering the element it's supposed to explain**, and **(2) the screen not showing what the tour is talking about**. This skill addresses both directly with mandatory positioning rules and scroll-lock requirements for every single step.

---

## What This Skill Does

- Understand an app's structure, screens, and key flows
- Decide what to include in a guided tour and what to leave out
- Sequence steps in the most intuitive, educationally sound order
- Write concise, warm, premium microcopy for each step
- Specify which UI elements to highlight and how
- Define smart callout positioning that **never covers the highlighted element**
- Define scroll and navigation behavior so **the screen always shows what the tour is discussing**
- Output a complete, implementation-ready tour definition

---

## When to Use This Skill

- A user needs to be introduced to an app for the first time (onboarding)
- A new feature has shipped and users need to discover it
- A specific flow is confusing and contextual guidance would help
- A user re-enters a help center and wants a refresher tour
- The product team wants a "what's new" tour after an update
- You are building or designing an interactive walkthrough for any interface

---

## When NOT to Use This Skill

- Static help documentation or FAQ pages
- Tooltip-only designs with no progression or narrative
- Full UI redesigns or UX audits
- Tours of physical spaces or non-digital products

---

## Required Inputs

| Input | Description |
|---|---|
| **App name** | The product name and a brief description of what it does |
| **Target user** | Who the tour is for (new user, returning user, specific role) |
| **Tour type** | Onboarding / feature intro / contextual help / re-entry / what's new |
| **Key screens or flows** | Main areas of the app relevant to the tour |
| **Primary goal** | What the user should be able to do or understand after the tour |

---

## Optional Inputs

| Input | Description |
|---|---|
| **Existing UI structure** | Screenshots, sitemap, or layout description |
| **User's technical level** | Affects copy tone and assumed knowledge |
| **App platform** | Web, iOS, Android, desktop — affects interaction patterns |
| **Brand personality** | Formal, friendly, minimal, expressive |
| **Number of steps** | A preferred length, or leave undefined |
| **Features to exclude** | Anything not to show in the tour |
| **Existing copy or terminology** | Product-specific language to match |

---

## Tour Types

### 1. First-Time Onboarding Tour
Introduces a new user to the entire product. Covers the core value proposition, key navigation, and the single most important action. Prioritizes confidence-building over completeness. Target: 4–7 steps.

### 2. Feature Introduction Tour
Focused on one specific feature. Triggered contextually. Short, sharp, action-oriented. Maximum 4–5 steps.

### 3. Contextual Help Tour
Triggered from within the app (e.g., a "?" icon). Picks up in context — assumes the user knows the basics. Practical and task-focused.

### 4. Settings / Help-Center Re-Entry Tour
Initiated from the help center or settings page. For users wanting a refresher. May offer topic selection. Can run longer.

### 5. "What's New" Tour
Short (1–4 steps). Highlights recent changes only. Never re-teaches known features.

---

## Workflow: How to Build a Tour

Follow these steps in order.

### Step 1 — Understand the App

Build a mental model before designing anything:

- What does this app do and who is it for?
- What are the 3–5 most important actions?
- What is the critical path to first value?
- Which areas are most likely to confuse a new user?
- What terminology is unique to this product?

### Step 2 — Define the Tour's Purpose

Write a single sentence that defines the goal:

> "After this tour, the user will know how to create their first project, invite a teammate, and understand where their files are stored."

Every step decision is made against this sentence. If a step doesn't serve it, cut it.

### Step 3 — Identify What to Include

**Include if:**
- Essential to accomplish the primary goal
- Non-obvious and high-value
- Would cause confusion or failure if missed
- The most common action in the product

**Exclude if:**
- Secondary, advanced, or used only occasionally
- Self-explanatory from its label or placement
- Duplicates something already shown
- Can be discovered naturally without guidance

### Step 4 — Sequence the Steps

1. **Orient first** — Start with overall layout. Never start on a detail.
2. **Value before mechanics** — Show what the user can accomplish before explaining how to navigate.
3. **Core flow before edge cases** — Walk the happy path only.
4. **Left to right, top to bottom** — Move through the interface in natural reading order where possible.
5. **Action last** — End on the thing you want the user to do next.
6. **Never loop back** — Each step moves forward. Never revisit a screen.

### Step 5 — Write the Copy

For each step:
- **Title:** 2–5 words. Specific and informative.
- **Body:** 1–3 sentences max. What it is and why it matters.
- **CTA label:** 1–3 words. Action-oriented.

Apply the Copy Rules section below.

### Step 6 — Define Targeting, Positioning, and Scroll Behavior

**This is the most technically critical step.** For every step, specify:

1. **Target element** — The specific UI element highlighted
2. **Scroll / navigation pre-action** — What must happen before the callout appears
3. **Callout placement** — Where the callout sits relative to the element
4. **Fallback placements** — Ordered alternatives if primary overlaps or clips
5. **Clearance check** — Verify the callout does not cover the element or its label
6. **Arrow direction** — What the arrow points at and which side it exits the callout from
7. **Spotlight type** — How the element is visually highlighted
8. **Blocking behavior** — Whether interaction is locked

Apply the full Positioning Rules section before finalizing any step.

### Step 7 — Review Against All Guardrails

Check every guardrail. Fix any violations before outputting.

### Step 8 — Output the Tour Definition

Use the structured output format below.

---

## THE #1 RULE: The Callout Must Never Cover the Element It Explains

This is the single most common failure in guided tours and is treated as a hard constraint, not a suggestion.

**The rule:** The callout (tooltip/popover card) must be fully outside the bounding box of the highlighted element, with at minimum 12px of clear space between them. If the callout overlaps any part of the highlighted element — including its label, border, icon, or interactive area — the placement is wrong and must be changed.

**There is no exception to this rule.**

---

## Positioning Rules

Apply these rules to every step, in this exact order.

---

### Rule 1: Scroll and Navigate Before Showing the Callout

Before placing a callout, verify the target element is fully visible in the viewport. If it is not:

- **Auto-scroll** to bring the element into view before the callout appears. The scroll must complete before the callout entrance animation begins.
- **Auto-open** any collapsed menus, drawers, accordions, or tabs that contain the target element.
- **Navigate to the correct screen or route** if the target is on a different page.

Never show a callout pointing at an element that is not fully in the viewport. If an element is partially off-screen, scroll until it is fully visible with at least 40px of breathing room above and below it.

After auto-scrolling or navigating, wait for the DOM to settle (minimum one render frame — typically 100–200ms) before computing callout position and triggering the entrance animation.

**Sequence must always be:**
1. Scroll / navigate (complete)
2. DOM settles
3. Update spotlight
4. Show callout

Never show the callout during or before the scroll.

---

### Rule 2: Choose the Primary Placement

Pick the placement that puts the most distance between the callout and the highlighted element, using this priority table as a starting point:

| Element location in viewport | Preferred callout placement |
|---|---|
| Left side of screen (nav, sidebar) | Right of element |
| Right side of screen | Left of element |
| Top of screen (header, toolbar) | Below element |
| Bottom of screen (footer, tab bar) | Above element |
| Center of screen | Below element (default) |
| Small button or icon (< 48px) | Right or below, whichever has more room |
| Full-width element (banner, section header) | Below element, left-aligned |

---

### Rule 3: Verify Clearance Before Finalizing

After choosing a placement, verify all of the following are true. If any are false, move to the next fallback placement.

- [ ] The callout bounding box does not overlap the element bounding box at all
- [ ] There is at least 12px of clear space between the callout and the element
- [ ] The element's label or primary text is fully visible and unobstructed
- [ ] The callout is fully within the viewport (no clipping on any edge)
- [ ] The callout does not obscure any other UI element the user needs in this step
- [ ] On mobile: the callout is not positioned where it would be covered by an on-screen keyboard

---

### Rule 4: Fallback Placement Order

If the primary placement fails the clearance check, try placements in this order:

1. Primary placement (chosen in Rule 2)
2. Opposite side (if primary was right → try left; if primary was below → try above)
3. Perpendicular (if primary was right → try below or above)
4. Safe center-offset (callout floated to the nearest open area, with arrow pointing at the element)
5. Detached callout (positioned in any open area of the screen, with a visible directional arrow connecting it to the target)

The detached callout with an arrow is always better than covering the element. Never leave a placement that fails the clearance check.

---

### Rule 5: Arrow Direction Must Match Placement

Every callout (except full-screen orientation steps) must have a directional arrow pointing toward the highlighted element.

- The arrow must emerge from the side of the callout **closest to the element**
- The arrow must point at the element itself, not at empty space
- If the callout shifts due to viewport collision, the arrow must update to compensate
- The arrow should point at the center of the element, or at the element's label if the element is large
- If using Floating UI or Popper.js, the arrow component is handled automatically when the reference element is correctly set

---

### Rule 6: Screen Alignment — What You Show Must Match What You're Talking About

Before finalizing each step, answer: **If the user sees this callout, will they also see the element the callout is describing?**

If the answer is no, the step is broken and must be fixed.

Specific rules:
- If a step discusses a sidebar item → the sidebar must be open and visible
- If a step discusses content inside a tab → that tab must be the active tab
- If a step discusses a modal's contents → the modal must be open before the callout renders
- If a step discusses an element below the fold → scroll to that element before the callout appears
- If a step discusses a dropdown option → either the dropdown must be open, or the callout must explain how to open it

---

### Rule 7: Large Elements Need Specific Anchor Points

When the target element is large (a full panel, a content area, a section, a modal), do not spotlight the entire region.

Instead:
- Identify the most specific meaningful part of the large element (its header, its primary action button, its most important field)
- Spotlight that specific sub-element as the anchor point
- Write the callout copy to describe the container, using the anchor as the visual hook

This prevents the callout from appearing to float in the center of a large highlighted area with no clear reference point, which is visually confusing.

---

### Rule 8: Viewport Edge Collision Prevention

Before finalizing callout position:

- If the callout would extend beyond the **right** viewport edge → shift left until it fits; adjust the arrow accordingly
- If the callout would extend beyond the **bottom** → flip to an above placement
- If the callout would extend beyond the **top** → flip to a below placement
- If the callout would extend beyond the **left** edge → shift right until it fits
- Minimum margin from any viewport edge: **16px**

If using a positioning library (Floating UI, Popper.js), configure the `flip()` and `shift()` middleware. These handle edge collision automatically when the reference element is correctly identified.

---

### Rule 9: Mobile-Specific Positioning

On mobile viewports (width < 768px):

- Default to bottom-anchored callouts where possible
- Keep callouts within the lower 60% of the screen (thumb-reachable)
- If the target element is in the bottom 30% of the screen, place the callout above it
- Never position a callout over the system home bar or gesture area
- For full-width elements, use a bottom sheet callout style rather than a floating popover
- Touch targets for all tour controls: minimum 44×44px

---

## Copy Rules

### Voice and Tone

- **Warm, not cheerful.** Friendly but calm. Not excited. Not robotic.
- **Confident, not instructional.** "Your projects live here" not "In this area, you will find your projects."
- **Present tense always.** "You can invite a teammate" not "You will be able to invite a teammate."
- **Active voice always.** "Upload a file" not "Files can be uploaded."
- **Second person always.** "You", "your" — not "users" or "one."

### What to Write

- **Titles:** Name the thing clearly. "Your Dashboard." "Inviting Your Team." Not "Step 3" or "Welcome!"
- **Body:** Answer: *what is this* and *why does it matter* — in that order. Explain how only if it's truly non-obvious.
- **CTA:** Use action verbs. "Got it," "Next," "Try it," "Show me," "Done." Never "OK" or "Continue" as defaults.

### What Never to Write

- Never open with "Here you can..." — weak and generic.
- Never write "This is the [feature] where you can [do things]." — redundant.
- No exclamation marks in body copy. One per entire tour, maximum, only if the brand warrants it.
- No jargon unless the product requires it. Define it if you must use it.
- Never more than 40 words in the body of a single step.
- Never repeat information from a previous step.
- Never use passive phrases: "can be found," "is located," "will be shown."
- Never use filler: "Great!", "Awesome!", "You're all set!", "Let's get started!"

### Copy Length Targets

| Element | Target | Maximum |
|---|---|---|
| Title | 3 words | 5 words |
| Body | 1–2 sentences | 3 sentences / 40 words |
| CTA | 2 words | 3 words |
| Tour length | 4–7 steps | 10 steps |

---

## UX and Interaction Principles

### What Research Shows About Great Tours

- **3-step tours achieve ~72% completion.** Completion drops sharply after 5 steps. Shorter is almost always better.
- **Interactive tours outperform passive ones.** Users who take an action during a step retain more than users who only read.
- **Contextual, timed triggers outperform "start the tour" modals.** Show the tour when the user is already on the relevant screen.
- **Completion rate is the right success metric.** Design for finishing, not just starting.
- **Users who skip are not failures.** Many users prefer independent exploration. Make re-entry easy and obvious.

### What Makes Tours Bad (Anti-Patterns to Eliminate)

- **Callout covers the highlighted element** — the single most frustrating UX failure. Apply Rule 1–5 above.
- **Screen is out of sync** — the tour advances but the viewport hasn't scrolled or navigated to the relevant element. Apply Rule 1 and Rule 6.
- **Too many steps** — users abandon tours that feel like training manuals. More than 7 steps: split or cut.
- **Modal overload** — full-screen modals that completely hide the app make the interface feel foreign. Prefer overlay-with-spotlight.
- **Generic copy** — "Welcome to the dashboard! Here you can find all your important information." Teaches nothing.
- **No exit** — users who feel trapped abandon the product. Exit must always be visible.
- **Re-showing completed tours** — persisting completion state is non-negotiable.
- **Tour starts before page loads** — callout appears before the element exists in the DOM. Always wait for readiness.
- **Arrow pointing at nothing** — when a callout shifts for collision but the arrow doesn't update. The arrow must always track the element.
- **Loud completion** — confetti and "🎉 You're a pro!" finishes feel cheap. A calm, confident close is more premium.

### Navigation Controls

| Control | Placement | Required |
|---|---|---|
| **Next / primary CTA** | Bottom right of callout | Always |
| **Back** | Bottom left of callout | From step 2 onward |
| **Exit (×)** | Top right of callout | Always |
| **Step indicator** | Below title or above CTA | When tour is 3+ steps |

Step indicators: use dots or a minimal progress bar. Never "Step 3 of 7" text — it feels mechanical.

### Transitions

- Smooth ease-in-out between steps (150–250ms). Never instant. Never slow (> 400ms).
- Always complete scroll/navigation before starting the callout entrance animation.
- When moving between elements, pan or cross-fade the spotlight — never cut.
- **Sequence: scroll/navigate → DOM settle → spotlight update → callout appears.** This order is mandatory.

### Blocking Behavior

- Non-blocking by default.
- Only block for steps where the user must complete a specific action to continue.
- Never block the exit control.

---

## Visual Design Guidance

### Spotlight Design

- One element per step. Never a region or multiple elements.
- Soft backdrop (dark overlay at 40–60% opacity) with target element elevated.
- Gentle glow or border rather than hard cutout for interactive elements.
- Spotlight padding: 8–16px around the element.

### Callout Card

- Max width: 320px desktop, 280px mobile
- Internal padding: 20–24px
- Border radius: match the app's design system
- Drop shadow: single, subtle
- No decorative illustrations unless the brand uses them throughout the product

### Typography

- Use the app's own font family
- Body: app's base size (14–16px)
- Title: one size up, medium or semibold weight (never bold)
- CTA: slightly smaller than body

### Animation

- Entrance: fade in + scale from 0.95 to 1.0, 180ms ease-out
- Exit: fade out, 120ms ease-in
- Spotlight pan: ease-in-out, 220ms
- Never bounce, spring, or elastic animations

---

## Output Format

Produce the following structure for every tour.

```markdown
## Tour Definition: [Tour Name]

**App:** [App Name]
**Tour Type:** [Type]
**Target User:** [Who this is for]
**Tour Goal:** [Single sentence]
**Estimated Completion Time:** [e.g., "Under 2 minutes"]
**Step Count:** [N]

---

### Step [N]: [Title]

**Target Element:** [Name or description of the UI element]
**Element Location:** [Where it sits on screen — e.g., "top-left sidebar, second nav item"]
**Element Size:** [Approximate — e.g., "32×32px icon" or "full-width 48px header bar"]

**Scroll / Navigation Pre-Action:** [What must happen before the callout appears — e.g., "Scroll to top of page," "Open the Settings tab," "No action needed — element is in default viewport"]

**Callout Placement (Primary):** [above / below / left / right] — [brief justification]
**Callout Placement (Fallback 1):** [next best option if primary clips or overlaps]
**Callout Placement (Fallback 2):** [third option]
**Arrow Direction:** [Which side of the callout the arrow exits from, and what it points at]

**Clearance Verification:**
- [ ] Callout does not overlap element bounding box
- [ ] 12px+ clear space between callout and element
- [ ] Element label fully visible and unobstructed
- [ ] Callout fully within viewport
- [ ] Arrow points correctly at the element

**Spotlight Type:** [soft glow / backdrop cutout / contextual callout / none]
**Blocking:** [blocking / non-blocking]
**Transition to next:** [user click / auto-advance (Ns) / user action required]

**Title:** [2–5 words]
**Body:** [1–3 sentences, max 40 words]
**CTA Label:** [1–3 words]
**Back Label:** [default: "Back" / or "—" for step 1]
**Skip Option:** [yes / no]

**Design Notes:** [Implementation notes, edge cases, or special behaviors for this step]

---
[Repeat for each step]

---

### Exit Behavior

**If user completes tour:** [What happens]
**If user exits early:** [Dismiss, store progress, offer re-entry]
**If user skips:** [What happens]

---

### Re-Entry

**How user re-accesses tour:** [e.g., Help menu → "Take the tour again"]
**Restart behavior:** [From beginning / from last completed step]

---

### Implementation Notes

**Scroll behavior:** [e.g., "Use scrollIntoView({ behavior: 'smooth', block: 'center' }) before callout render. Wait one RAF after scroll before positioning."]
**Positioning library:** [e.g., "Use Floating UI with flip() and shift() middleware for automatic collision handling."]
**DOM timing:** [e.g., "Wait for target element to appear in DOM before rendering callout. Use MutationObserver for dynamically inserted elements."]
**State persistence:** [e.g., "Store completion in localStorage keyed to user ID."]
```

---

## Edge Cases

### The App Is Very Complex
Cover only the critical path. Build a short primary tour (4–7 steps) and plan separate feature tours for secondary areas. Add a final step pointing users to help documentation.

### Conditional UI (elements that appear only after user action)
Design the step to require that action. Make the CTA an action label: "Create your first project." Tour pauses until the user acts. Communicate this in body copy: "Give your project a name to continue."

### Target Element Not Visible
If hidden behind a collapsed menu, tab, modal, or below the fold: auto-open or auto-scroll before showing the callout. If programmatic navigation is impossible, describe the element with text rather than a spotlight. Never spotlight an element that is not visible.

### Page Has Not Finished Loading
Never show a callout until the target element exists in the DOM and is visible. Use a readiness check or MutationObserver. If the element takes longer than 2 seconds to appear, show a loading state or skip to the next step.

### User Has Already Seen This Tour
Store completion state persistently, keyed to user ID. Do not re-show unless the user explicitly requests it or the product version has changed (for "what's new" tours).

### Small Screen / Mobile
Reduce step count to 3–5. Use bottom-positioned callouts. Avoid spotlighting elements smaller than 32×32px — spotlight the containing section instead. Stack controls vertically if needed.

---

## Guardrails

### Positioning Guardrails (Highest Priority — Check These First)

- [ ] **Any callout overlaps the element it is highlighting** → CRITICAL FAILURE. Reposition immediately.
- [ ] **Any step does not specify a scroll/navigation pre-action** → Fix. Every step must define this, even if the answer is "no scroll needed."
- [ ] **Arrow points at empty space or in the wrong direction** → Fix. Arrow must track the actual element.
- [ ] **Callout is clipped by any viewport edge** → Fix. Apply Rule 8.
- [ ] **Tour advances to a new step without scrolling or navigating to the new element first** → Fix. Scroll/navigate must complete before callout appears.
- [ ] **A large element spotlighted as a whole with no anchor sub-element** → Fix. Apply Rule 7.
- [ ] **Callout appears before the target element is in the DOM** → Fix. Add DOM readiness check.
- [ ] **No fallback placements defined** → Fix. Every step needs primary + two fallbacks.
- [ ] **Callout transition starts before scroll is complete** → Fix. Enforce the correct sequence.
- [ ] **Clearance verification not completed for a step** → Fix. Run it for every step.

### Structure Guardrails

- [ ] Tour has more than 10 steps → Reduce or split.
- [ ] Tour has fewer than 2 steps → Reconsider if a tour is the right format.
- [ ] Any step highlights more than one UI element → Fix.
- [ ] Tour repeats a concept from a previous step → Remove duplicate.
- [ ] Steps revisit an earlier screen → Resequence.
- [ ] First step is a detail rather than an orientation → Reorder.

### Copy Guardrails

- [ ] Any body copy exceeds 40 words → Rewrite.
- [ ] Any title is generic ("Welcome!", "Step 3", "Let's Begin") → Rewrite.
- [ ] Any step opens with "Here you can..." or "This is the..." → Rewrite.
- [ ] Any step uses an exclamation mark in the body → Remove.
- [ ] Any CTA reads "OK", "Continue", "Alright", or "Understood" → Rewrite.
- [ ] Any step has no body copy → Add a sentence explaining why the feature matters.
- [ ] Passive voice anywhere → Rewrite.

### UX Guardrails

- [ ] Exit control not present on every step → Add.
- [ ] Back button absent from step 2 onward → Add.
- [ ] Step indicator absent from tours with 3+ steps → Add.
- [ ] Any step fully blocking without a required user action → Remove blocking.
- [ ] Tour ends without telling the user what to do next → Add a completion step.
- [ ] Transition described as "instant" or "cut" → Add smooth transition.

### Design Guardrails

- [ ] Callout exceeds 320px wide on desktop → Cap it.
- [ ] Overlay opacity above 70% → Reduce.
- [ ] Tour uses bounce or spring animations → Replace with ease-in-out.
- [ ] Tour completion uses confetti or loud celebration → Replace with calm close.

---

## Example Output

```markdown
## Tour Definition: First-Time Onboarding

**App:** TaskFlow — a project management tool
**Tour Type:** First-Time Onboarding
**Target User:** New user, immediately after account creation
**Tour Goal:** The user will understand the three main areas of the app and create their first project.
**Estimated Completion Time:** Under 90 seconds
**Step Count:** 5

---

### Step 1: Your workspace

**Target Element:** Full app layout (no specific element — this is an orientation step)
**Element Location:** Full viewport
**Element Size:** Full screen

**Scroll / Navigation Pre-Action:** No scroll needed. User has just landed on the default dashboard. Confirm this view is the default before rendering.

**Callout Placement (Primary):** Center screen — orientation steps with no specific anchor use a centered card.
**Callout Placement (Fallback 1):** N/A — center is always valid for full-viewport orientation steps.
**Callout Placement (Fallback 2):** N/A
**Arrow Direction:** None — no spotlight, no arrow on full-viewport orientation steps.

**Clearance Verification:**
- [x] No element to overlap (orientation step)
- [x] Centered card does not block any critical UI
- [x] Arrow not applicable

**Spotlight Type:** None — let the full app be visible behind the centered card.
**Blocking:** Blocking
**Transition to next:** User click

**Title:** Your workspace
**Body:** Everything you need is here — projects on the left, your work in the center, your team a click away.
**CTA Label:** Show me
**Back Label:** —
**Skip Option:** Yes

**Design Notes:** No backdrop, no spotlight. Just a centered card with soft shadow. The app itself is the show at this step — do not obscure it.

---

### Step 2: Your navigation

**Target Element:** Sidebar navigation (full left rail containing Inbox, Projects, Team)
**Element Location:** Left side of screen, full height
**Element Size:** ~240px wide, full viewport height

**Scroll / Navigation Pre-Action:** Sidebar must be visible and expanded. If sidebar is collapsed, expand it programmatically before rendering this step. Scroll position: top of page (default).

**Callout Placement (Primary):** Right — sidebar is on the left side; callout sits immediately to the right of the sidebar's right edge.
**Callout Placement (Fallback 1):** Below the top sidebar item, offset right — if right-placement clips the right viewport edge on narrow screens.
**Callout Placement (Fallback 2):** Detached, positioned in upper-right canvas area — arrow pointing left toward the sidebar.
**Arrow Direction:** Arrow exits from the left side of the callout card, pointing left toward the center of the sidebar.

**Clearance Verification:**
- [x] Callout is fully to the right of sidebar, not overlapping it
- [x] 12px+ gap between sidebar right edge and callout left edge
- [x] All sidebar items (Inbox, Projects, Team labels) are fully readable
- [x] Callout right edge does not exceed viewport width — verify at 1024px minimum
- [x] Arrow points at sidebar center, not at empty space

**Spotlight Type:** Soft glow border around the sidebar rail
**Blocking:** Non-blocking
**Transition to next:** User click

**Title:** Your navigation
**Body:** Inbox catches everything assigned to you. Projects holds your organized work. Team gives you a view across everyone.
**CTA Label:** Next
**Back Label:** Back
**Skip Option:** No

**Design Notes:** Glow the full sidebar rail with a soft border — not a hard cutout (the sidebar is too tall and hard cutouts look aggressive at full height). Dot indicator: 2 of 5.

---

### Step 3: Where work happens

**Target Element:** Main canvas section header (the h1 or primary title at the top of the content area)
**Element Location:** Upper-center of the main content area, immediately to the right of the sidebar
**Element Size:** Full-width within the content area, approximately 48px tall

**Scroll / Navigation Pre-Action:** Scroll to top of page if user has scrolled. This element should be visible at the top of the canvas without scrolling in the default state — verify this assumption.

**Callout Placement (Primary):** Below — element is a top-of-canvas header; callout goes below it, vertically adjacent.
**Callout Placement (Fallback 1):** Right of the header, left-edge aligned — if below placement obscures the first row of content items.
**Callout Placement (Fallback 2):** Above the header (only if the header is at the very top of the scrollable content and below is unavailable).
**Arrow Direction:** Arrow exits from the top of the callout, pointing upward toward the header bar.

**Clearance Verification:**
- [x] Callout is below the header bar, not overlapping it
- [x] Header text is fully readable above the callout
- [x] 12px+ gap between header bottom edge and callout top
- [x] Callout does not cover the first row of content visible in the canvas

**Spotlight Type:** Backdrop cutout on the header bar only — not the entire canvas area
**Blocking:** Non-blocking
**Transition to next:** User click

**Title:** The main canvas
**Body:** This is where your tasks and projects live. The view adapts — list, board, or timeline, depending on how you work.
**CTA Label:** Got it
**Back Label:** Back
**Skip Option:** No

**Design Notes:** Spotlight only the header bar, not the full canvas. Canvas content below the header should be partially visible through the backdrop (45% opacity max at this step). Dot: 3 of 5.

---

### Step 4: Start your first project

**Target Element:** "+ New Project" button in the sidebar (below the "Projects" label)
**Element Location:** Left sidebar, approximately 120px from the top of the sidebar
**Element Size:** ~200px wide, ~32px tall

**Scroll / Navigation Pre-Action:** Sidebar must be visible. Scroll the sidebar to the top if it has been scrolled. Expand the Projects section if it is collapsed so the "+ New Project" button is visible.

**Callout Placement (Primary):** Right — button is in the left sidebar; callout goes to its right.
**Callout Placement (Fallback 1):** Below the button, arrow pointing up — if the sidebar is too narrow for a right-side callout without clipping.
**Callout Placement (Fallback 2):** Detached in upper canvas area, arrow pointing left at the button.
**Arrow Direction:** Arrow exits from the left edge of the callout, pointing left at the center of the button.

**Clearance Verification:**
- [x] Callout does not overlap the "+ New Project" button
- [x] The full button label is readable
- [x] Arrow points at the button, not at adjacent nav items
- [x] 12px+ clearance gap maintained
- [x] Callout right edge within viewport at all supported widths

**Spotlight Type:** Soft glow around the button
**Blocking:** Blocking — user must click the button to advance
**Transition to next:** User action required (clicking the button)

**Title:** Start your first project
**Body:** Projects keep your work organized. Click to create one — it takes seconds.
**CTA Label:** Create project
**Back Label:** Back
**Skip Option:** Yes ("Skip setup")

**Design Notes:** One gentle pulse on the button — fires once, does not loop. Tour pauses here. If user clicks Skip, exit gracefully; do not persist progress past step 3. Dot: 4 of 5.

---

### Step 5: Your project is live

**Target Element:** The newly created project item in the sidebar nav list
**Element Location:** Left sidebar, below the "+ New Project" button — exact vertical position depends on project name and existing project count
**Element Size:** ~200px wide, ~32px tall

**Scroll / Navigation Pre-Action:** After project creation, the sidebar should auto-select and scroll the new item into view. Verify this behavior. If the sidebar does not auto-scroll, programmatically scroll to the new item. Use a MutationObserver to detect when the new project DOM node appears before rendering this callout. Do not use a fixed setTimeout.

**Callout Placement (Primary):** Right — same logic as Step 4; element is in the left sidebar.
**Callout Placement (Fallback 1):** Below the project item, arrow pointing up.
**Callout Placement (Fallback 2):** Detached in the canvas area, arrow pointing at the sidebar item.
**Arrow Direction:** Arrow exits from the left edge of the callout, pointing at the newly created project item specifically — not an adjacent item.

**Clearance Verification:**
- [x] Callout does not overlap the project list item
- [x] Project name text is fully readable
- [x] Arrow points at the correct new item (not an adjacent one)
- [x] If multiple projects exist, the spotlight is on the newly created one only

**Spotlight Type:** Soft glow on the new project item only
**Blocking:** Blocking
**Transition to next:** User click

**Title:** Your project is live
**Body:** Add your first task to get started. Your team can join from the project settings whenever you're ready.
**CTA Label:** Add a task
**Back Label:** —
**Skip Option:** No

**Design Notes:** CTA navigates the user into the project and dismisses the tour. No celebration animation. Calm, confident close. Dot: 5 of 5.

---

### Exit Behavior

**If user completes tour:** Dismiss tour, navigate into the project. No modal, no confetti. Let the product speak.
**If user exits early:** Dismiss without animation or message. Store last completed step. Offer re-entry from Help menu → "Take the tour again."
**If user skips:** Treat as exit. Do not prompt again in the same session.

---

### Re-Entry

**How user re-accesses tour:** Help menu (?) → "Take the tour again"
**Restart behavior:** Always from the beginning

---

### Implementation Notes

**Scroll behavior:** Use `element.scrollIntoView({ behavior: 'smooth', block: 'center' })` before each callout renders. After scroll fires, wait one `requestAnimationFrame` before computing callout position and starting the entrance animation.

**Positioning library:** Use [Floating UI](https://floating-ui.com) with `flip()` and `shift()` middleware. This handles viewport collision detection and automatic repositioning. Pass the target element's DOM node as the reference. `flip()` handles fallback placement logic automatically; `shift()` prevents viewport edge clipping. The arrow component updates automatically when the callout flips.

**DOM timing for Step 5:** After project creation, use a MutationObserver on the sidebar to detect when the new project node is inserted before rendering the Step 5 callout. Do not rely on a fixed setTimeout.

**State persistence:** Store tour completion state in localStorage keyed to the user's account ID. Do not re-show a completed tour unless the user explicitly triggers it.
```

---

## Quality Bar

Before finalizing any tour, ask:

1. Would a thoughtful senior product designer be proud of this?
2. For every step: can the user see the element the callout describes, without the callout blocking it?
3. Does every step earn its place, or is something there "just in case"?
4. Is any copy the first thing that came to mind? If yes, rewrite it.
5. Could a first-time user complete this and know exactly what to do next?

If any answer is "no" or "not sure," iterate before outputting.

---

## Summary Checklist

Before outputting, confirm every item:

- [ ] Tour goal defined in one sentence
- [ ] Every step serves the tour goal
- [ ] Steps sequenced: orientation → core → action
- [ ] No step highlights more than one UI element
- [ ] Every step has a scroll/navigation pre-action defined (even if "no scroll needed")
- [ ] Every step has primary + two fallback placements
- [ ] Clearance verification completed for every step
- [ ] No callout covers the element it describes
- [ ] Arrow direction defined and correct for every step
- [ ] All body copy under 40 words
- [ ] Active voice, present tense, second person throughout
- [ ] No generic CTAs
- [ ] Exit, Back, step indicators present on every step
- [ ] Implementation notes include scroll sequencing and positioning library guidance
- [ ] All guardrails checked and passed
- [ ] Output follows the structured format
