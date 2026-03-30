---
name: tour-placement
description: >
  A dedicated placement, sizing, and alignment skill for guided app tours. Use this
  skill whenever building or reviewing a guided tour and you need to ensure: spotlight
  highlights are the correct size and shape for each element type, the highlight is
  pixel-accurately aligned to the target, the callout window never overlaps the
  highlighted element, and the callout never escapes the viewport. Also use when a
  tour callout is covering what it should be explaining, when a highlight feels too
  large or too small, when an arrow is pointing at the wrong thing, when the callout
  is clipping off-screen, or when the screen is showing the wrong content during a
  tour step. This skill is meant to be used alongside the guided-app-tour skill and
  provides the deep technical specification for everything that makes a tour feel
  visually correct and precisely placed.
---

# Tour Placement Skill

This skill owns three responsibilities that are the most common source of tour failures:

1. **Spotlight sizing and alignment** — the highlight bubble is exactly the right size and precisely centered on the target element
2. **Callout positioning** — the tour window never covers the element it is describing
3. **Viewport safety** — no part of the callout ever exits the visible screen

Each is its own system. All three must work together. This skill specifies how.

---

## The Four Non-Negotiable Laws

Before anything else, these four laws govern every tour step. If any law is violated, the step is broken and must be fixed before the tour ships.

**Law 1 — The spotlight must enclose the target element exactly.**
The highlight must contain the entire target element and nothing more than a controlled amount of padding around it. Too tight clips the element. Too loose makes it unclear what is being pointed at.

**Law 2 — The callout must not overlap the target element or its spotlight.**
Zero pixels of the callout card, its shadow, its arrow, or any decorative element may fall within the spotlight boundary or on top of the target element. There are no exceptions.

**Law 3 — No part of the callout may exit the viewport.**
Every pixel of the callout — including its shadow and arrow — must be within the visible viewport area with a minimum margin of 16px from every edge.

**Law 4 — The screen must show what the tour is talking about before the callout appears.**
If the target element requires a scroll, navigation, tab switch, accordion open, or any other DOM change to become visible, that change must complete before the spotlight and callout are rendered.

---

## Part 1: Spotlight Sizing

### How to Measure the Target Element

Every spotlight is computed from the target element's bounding rectangle. Use the browser's `getBoundingClientRect()` method. This returns:

```
rect = {
  top: number,     // px from top of viewport
  left: number,    // px from left of viewport
  bottom: number,  // px from bottom of viewport
  right: number,   // px from right of viewport
  width: number,   // element width including padding and border
  height: number,  // element height including padding and border
  x: number,       // same as left
  y: number        // same as top
}
```

**Important:** `getBoundingClientRect()` values are relative to the viewport, not the document. If the element is inside a scrollable container or the page has been scrolled, these values already account for that. Never add scroll offsets manually unless positioning relative to the document rather than the viewport.

**When to call it:** Always call `getBoundingClientRect()` after the element is fully rendered and any preceding animation or scroll has completed. Calling it during a CSS transition or before a scroll resolves will return incorrect values.

### The Spotlight Rectangle Formula

The spotlight is a rectangle (or rounded rectangle) drawn around the target element with controlled padding on all four sides:

```
spotlight.top    = rect.top    - padding.top
spotlight.left   = rect.left   - padding.left
spotlight.width  = rect.width  + padding.left + padding.right
spotlight.height = rect.height + padding.top  + padding.bottom
```

This rectangle defines the "exclusion zone" — no part of the callout may enter it.

### Spotlight Padding by Element Type

Padding is not one-size-fits-all. Different element types require different padding to look right and communicate clearly. Use these values as your defaults, then adjust if the result looks visually off.

#### Tiny interactive elements (icons, icon buttons, small controls)
- Examples: close button, 16–24px icon, notification dot, breadcrumb separator
- Defined as: width or height less than 32px
- Padding: **12px all sides**
- Border radius: **50%** (circular spotlight) if the element is roughly square; **10px** if it is rectangular
- Rationale: Small elements need generous padding so the spotlight is large enough for the user to notice. A spotlight smaller than ~48×48px is nearly invisible.

#### Small interactive elements (buttons, nav items, tab labels, small chips)
- Examples: a "Save" button, a sidebar navigation link, a tab, a dropdown trigger
- Defined as: 32px–80px in the smaller dimension
- Padding: **8px all sides**
- Border radius: **match the element's own border-radius + 2px**
- Rationale: Enough breathing room to visually separate the spotlight from surrounding elements without making it ambiguous which element is highlighted.

#### Medium interactive elements (form inputs, search bars, toggle switches, medium cards)
- Examples: a text input field, a search box, a toggle, a small card component
- Defined as: 80px–200px in width, up to ~60px tall
- Padding: **6px vertical, 8px horizontal**
- Border radius: **match the element's own border-radius + 2px**
- Rationale: The element is large enough to be clearly visible; padding protects the label from being cut off by the spotlight border.

#### Large UI regions (panels, content areas, section headers, full nav rails)
- Examples: a sidebar rail, a main content panel, a settings section, a data table header
- Defined as: one dimension greater than 200px
- **Do not spotlight the entire region.** See "Spotlighting Large Elements" below.
- If you must spotlight a large region: **4px padding all sides**
- Border radius: **match the region's border-radius or 8px if undefined**
- Rationale: Spotlighting a large region with generous padding creates a spotlight that covers a significant fraction of the screen, which is visually overwhelming and makes it unclear what the spotlight is pointing at.

#### Full-screen or page-level orientation steps
- Examples: the first step of an onboarding tour that orients the user to the overall layout
- Defined as: no specific element — the entire screen is the "target"
- **No spotlight.** Show the callout as a centered card with no backdrop cutout.
- Rationale: A spotlight on the entire screen is meaningless. These steps use a plain centered modal card instead.

### Spotlighting Large Elements: Use an Anchor Sub-Element

When the target element is a panel, section, or other large region, do not spotlight the whole thing. Instead:

1. Identify the most semantically meaningful sub-element within the region:
   - Prefer the primary heading / label of the region
   - Or the most important action button within it
   - Or the first interactive element if no heading exists
2. Spotlight that sub-element using the appropriate padding for its size
3. Write the callout copy to describe the containing region, using the spotlighted sub-element as the visual hook

**Example:** If the tour step is about the sidebar navigation panel, spotlight the "Inbox" nav item (a small interactive element) and write copy that says "Your navigation — Inbox, Projects, and Team are all here."

### Minimum Spotlight Size

Regardless of the element's actual size, the spotlight must never be smaller than **48px × 48px** in total (including padding). If the element plus padding would produce a spotlight smaller than this, increase the padding until the minimum is met.

This minimum exists because users scanning the screen must be able to notice the spotlight. Anything smaller is too subtle.

### Maximum Spotlight Size

No spotlight should exceed **60% of the viewport width or 50% of the viewport height**. If the computed spotlight would exceed these bounds, you are spotlighting too large a region. Switch to an anchor sub-element strategy.

### Border Radius of the Spotlight

The spotlight's border radius should visually echo the target element's own border radius. The rule:

```
spotlight.borderRadius = element.borderRadius + 2px
```

If the element has no visible border radius (i.e., it is a fully square element like a section divider or table row):
- Use `4px` on desktop
- Use `6px` on mobile

If the element is circular (icon button with `border-radius: 50%`):
- Use `50%` on the spotlight as well (circular spotlight)

Never use a border radius on the spotlight that is significantly different from the element's own radius. A pill-shaped spotlight on a square button looks wrong. A square spotlight on a rounded card looks wrong.

### Spotlight Visual Style: Cutout vs. Glow

Two visual techniques are available. Choose based on the context.

**Backdrop cutout (recommended for most steps):**
- A full-screen dark overlay with a transparent hole where the spotlight is
- The hole is exactly the spotlight rectangle
- Overlay opacity: 45%–55% (dark enough to dim the rest of the UI, light enough that context remains visible)
- The element shows through the hole at full opacity
- Use for: any step where a single specific element must be clearly identified

**Soft glow border (alternative for large elements or full-panel steps):**
- No dark overlay
- The target element receives a glowing border or ring
- Glow: 0 0 0 3px rgba(primary-color, 0.4), 0 0 0 1px rgba(primary-color, 0.8)
- Use for: steps where the overlay would hide too much context that the user needs to understand the step

**Never combine both** — do not use a backdrop cutout AND a glow ring simultaneously. Pick one per step.

### Spotlight Alignment Precision

The spotlight must be pixel-accurate relative to the target element. The most common alignment failure is the spotlight being slightly offset from the element it wraps — usually because the position was computed at the wrong time (before a layout shift, during an animation, or before scroll completes).

Rules to prevent misalignment:

1. **Always compute position after layout settles.** After any scroll, navigation, or animation, wait at least one `requestAnimationFrame` before calling `getBoundingClientRect()`.
2. **Recompute on resize.** Attach a `ResizeObserver` on the target element and a `resize` event listener on the window. Whenever either fires, recompute the spotlight rectangle and callout position.
3. **Account for transforms.** If the target element has a CSS `transform` applied, `getBoundingClientRect()` returns the transformed (visual) position, which is correct for spotlight purposes. Do not try to "undo" the transform.
4. **Account for sticky headers.** If the page has a sticky header, the element may be visually obscured behind it even though it is technically "in the viewport." Check that `rect.top > stickyHeaderHeight`. If not, add `stickyHeaderHeight` to the scroll offset.
5. **Use `position: fixed` for the spotlight overlay.** The overlay and the spotlight cutout must be rendered with `position: fixed` and a high `z-index`. This ensures they are positioned relative to the viewport, not a scrolling container. If the overlay is `position: absolute`, it will misalign as the user scrolls.

---

## Part 2: Callout (Tour Window) Positioning

### The Exclusion Zone

Before placing the callout, define the exclusion zone. The exclusion zone is the spotlight rectangle expanded by the gap between the spotlight and the callout:

```
exclusionZone.top    = spotlight.top    - calloutGap
exclusionZone.left   = spotlight.left   - calloutGap
exclusionZone.right  = spotlight.right  + calloutGap
exclusionZone.bottom = spotlight.bottom + calloutGap
```

Where `calloutGap` is the minimum required clear space between the spotlight and the nearest edge of the callout card. The default `calloutGap` is **12px**.

The callout must be placed entirely outside the exclusion zone. No pixel of the callout, its shadow (which extends ~8px beyond the card edge), or its arrow may fall within the exclusion zone.

### Callout Dimensions

Before placing the callout, know its dimensions. Either:
- Measure the rendered callout with `getBoundingClientRect()` after it is in the DOM (render it hidden first, then position)
- Or use fixed dimensions: **width: 300px** (desktop) / **260px** (mobile), **height: estimate based on content**

Account for the callout's drop shadow when checking viewport bounds. A typical drop shadow extends 8–12px beyond the card edge. Add this to the effective callout dimensions for viewport collision purposes.

### Callout Dimensions Reference

| Platform | Width | Min height | Max height |
|---|---|---|---|
| Desktop | 280px–320px | 100px | 260px |
| Tablet (landscape) | 260px–300px | 90px | 220px |
| Mobile | 240px–280px | 80px | 200px |

If the callout content would exceed the max height, truncate or restructure the copy. A callout that is taller than 260px is carrying too much content.

### The Four Candidate Placements

For each step, compute all four candidate positions and select the best one. The four positions are:

**RIGHT:** Callout left edge = exclusionZone.right. Callout is vertically centered on the spotlight.
```
callout.left = exclusionZone.right
callout.top  = spotlight.top + (spotlight.height / 2) - (callout.height / 2)
```

**LEFT:** Callout right edge = exclusionZone.left. Callout is vertically centered on the spotlight.
```
callout.right = exclusionZone.left
callout.top   = spotlight.top + (spotlight.height / 2) - (callout.height / 2)
```

**BELOW:** Callout top edge = exclusionZone.bottom. Callout is horizontally centered on the spotlight.
```
callout.top  = exclusionZone.bottom
callout.left = spotlight.left + (spotlight.width / 2) - (callout.width / 2)
```

**ABOVE:** Callout bottom edge = exclusionZone.top. Callout is horizontally centered on the spotlight.
```
callout.bottom = exclusionZone.top
callout.left   = spotlight.left + (spotlight.width / 2) - (callout.width / 2)
```

### How to Select the Best Placement

Score each of the four candidate positions against these criteria, in priority order:

**1. Does it fit in the viewport?** (Elimination criterion)
A candidate fails if any part of the callout (including shadow) would exit the viewport with less than 16px margin. Eliminate any failing candidates. If all four fail, proceed to the "No Room" resolution below.

**2. Which has the most available space?** (Scoring)
For each surviving candidate, compute the available space in that direction:
- RIGHT: `viewport.width - exclusionZone.right`
- LEFT: `exclusionZone.left`
- BELOW: `viewport.height - exclusionZone.bottom`
- ABOVE: `exclusionZone.top`

The placement with the most available space wins.

**3. Prefer horizontal over vertical when scores are close.**
If two candidates have available space within 40px of each other, prefer RIGHT or LEFT over ABOVE or BELOW. Horizontal callouts are generally easier to read because the eye can move between the callout and element naturally. Exception: for elements at the top of the page, BELOW is strongly preferred.

**4. Context-based tie-breaking:**
- Element is in the left 30% of the screen → strongly prefer RIGHT
- Element is in the right 30% of the screen → strongly prefer LEFT
- Element is in the top 20% of the screen → strongly prefer BELOW
- Element is in the bottom 20% of the screen → strongly prefer ABOVE

### Viewport Clamping

After selecting a placement, the callout may still drift partially off-screen due to centering arithmetic (e.g., a centered-below callout on an element near the left edge will compute a negative `callout.left`). Apply clamping:

```
// Horizontal clamp
callout.left = Math.max(16, Math.min(callout.left, viewport.width - callout.width - 16))

// Vertical clamp
callout.top = Math.max(16, Math.min(callout.top, viewport.height - callout.height - 16))
```

**Critical:** After clamping, re-verify that the clamped position does not place the callout back inside the exclusion zone. If it does, the callout has been pushed into the spotlight — this means there is genuinely no room for the callout without overlapping the element, and you must resolve the "No Room" case.

### When There Is No Room: The "No Room" Resolution

If all four candidate positions fail the viewport fit check, or if clamping would push the callout into the exclusion zone:

**Resolution 1 — Scale down the callout.**
Reduce callout width to 220px. Reduce padding to 16px. This shrinks the callout and may open a valid placement. Re-run the placement algorithm with the smaller dimensions.

**Resolution 2 — Center-screen detached callout.**
Place the callout at the center of the viewport (`left: 50%; top: 50%; transform: translate(-50%, -50%)`). Draw a visible arrow line from the callout to the spotlight. This line should be a dashed or dotted stroke, 1–2px wide, in the app's primary color, connecting the callout's nearest edge to the center of the spotlight. This is the fallback of last resort.

**Resolution 3 — Full-screen modal step.**
If even the center-screen placement is problematic (e.g., the spotlight covers the center of the screen), abandon the spotlight entirely for this step and present the step as a full-screen instructional modal card. This is rare and should be treated as a design signal that the element being highlighted is too large or centrally placed to work well in a spotlight tour.

### Arrow Direction and Positioning

Every non-modal callout has an arrow that points from the callout toward the target element. The arrow must:

1. **Exit from the side of the callout that faces the spotlight.** If placement is RIGHT, the arrow exits from the LEFT side of the callout. If placement is BELOW, the arrow exits from the TOP of the callout. And so on.

2. **Point at the spotlight, not at empty space.** The arrow tip must point at the center of the spotlight (or the center of the target element if no spotlight is used).

3. **Be positioned along the edge to point correctly after clamping.** If the callout was clamped horizontally (shifted left or right), the arrow must also shift along its edge to still point at the spotlight. Never leave the arrow statically centered on the callout edge if the callout was clamped.

**Arrow offset calculation after clamping:**
```
// For a BELOW placement callout that was horizontally clamped:
spotlightCenterX = spotlight.left + (spotlight.width / 2)
arrowOffsetX = spotlightCenterX - callout.left
// Clamp the arrow so it stays within the callout edges with 16px margin:
arrowOffsetX = Math.max(16, Math.min(arrowOffsetX, callout.width - 16))
```

4. **Arrow size.** Arrow width: 12–16px. Arrow height: 8–12px. Larger arrows look heavy. Smaller arrows are hard to notice.

5. **Never use an arrow on a full-screen modal step.** If the step has no spotlight, it has no arrow.

6. **If using Floating UI:** Set the reference element as the target DOM node and use the `arrow()` middleware. Floating UI handles arrow positioning automatically when the reference is correctly set, including repositioning after flip/shift operations.

### Using Floating UI (Recommended Implementation)

Floating UI is the recommended library for callout positioning. It handles viewport collision detection, automatic flip, shift, and arrow positioning automatically.

**Minimum recommended configuration:**

```javascript
import {
  computePosition,
  flip,
  shift,
  offset,
  arrow,
} from '@floating-ui/dom';

const arrowEl = document.querySelector('#tour-arrow');

computePosition(targetElement, calloutElement, {
  placement: 'right',        // preferred placement, will auto-flip
  strategy: 'fixed',         // use fixed positioning for correct overlay behavior
  middleware: [
    offset(12),              // calloutGap: 12px between spotlight edge and callout
    flip({
      fallbackPlacements: ['left', 'bottom', 'top'],
      fallbackStrategy: 'bestFit',
    }),
    shift({
      padding: 16,           // minimum 16px from viewport edge
    }),
    arrow({ element: arrowEl }),
  ],
}).then(({ x, y, placement, middlewareData }) => {
  // Apply callout position
  Object.assign(calloutElement.style, {
    left: `${x}px`,
    top: `${y}px`,
  });

  // Apply arrow position
  const { x: arrowX, y: arrowY } = middlewareData.arrow;
  const staticSide = {
    top: 'bottom',
    right: 'left',
    bottom: 'top',
    left: 'right',
  }[placement.split('-')[0]];

  Object.assign(arrowEl.style, {
    left: arrowX != null ? `${arrowX}px` : '',
    top: arrowY != null ? `${arrowY}px` : '',
    [staticSide]: '-4px',   // half the arrow height
  });
});
```

**Key configuration notes:**
- Always use `strategy: 'fixed'` for tour callouts. Using `absolute` causes misalignment inside scrolling containers.
- The `offset` value (12px) corresponds to `calloutGap`. This is the distance from the reference element's edge to the callout's edge — not from the spotlight's edge. If you are using a spotlight overlay, the spotlight's padding is already added to the visual gap. Adjust the offset to account for the spotlight padding so the total visual gap (spotlight padding + offset) equals the desired clear space (~16–20px visually).
- `shift({ padding: 16 })` ensures the callout never gets closer than 16px to any viewport edge.
- `flip()` with `fallbackStrategy: 'bestFit'` will try all fallback placements and pick whichever fits best if none fit perfectly.

### The offset() Value When Using a Spotlight

When a spotlight overlay is in use, the `offset` in Floating UI is measured from the **target element's edge**, not the spotlight's edge. This means the spotlight padding is "invisible" to Floating UI's positioning math. To maintain the correct visual gap:

```
floatingUIOffset = spotlightPadding + calloutGap
// e.g., for a button with 8px spotlight padding and 12px callout gap:
floatingUIOffset = 8 + 12 = 20
```

---

## Part 3: Screen Alignment — Showing the Right Content

### The Core Rule

At the moment the callout appears, the target element must be:
1. Fully in the viewport (not partially scrolled off)
2. Not obscured by any overlay, sticky header, or other element
3. Visually distinct — not hidden behind a collapsed panel, closed accordion, inactive tab, or closed modal

If any of these conditions is not met, the step must not render until the condition is satisfied.

### Pre-Step Navigation Sequence

For every tour step, execute this sequence before rendering the spotlight and callout:

```
Step 1: Navigate to the correct route/screen (if the element is on a different page)
Step 2: Open required UI state (tabs, accordions, modals, drawers, menus)
Step 3: Scroll to the target element
Step 4: Wait for DOM and layout to settle (1 requestAnimationFrame)
Step 5: Call getBoundingClientRect() to get element position
Step 6: Compute spotlight and callout positions
Step 7: Render spotlight
Step 8: Render callout (with entrance animation)
```

Never skip or reorder these steps. Never render the spotlight (Step 7) before the scroll is complete (Step 3). Never render the callout (Step 8) before the spotlight (Step 7) is in place.

### How to Scroll to the Target Element

Use `scrollIntoView` for the simplest implementation:

```javascript
element.scrollIntoView({
  behavior: 'smooth',
  block: 'center',   // vertically center the element in the viewport
  inline: 'nearest'
});
```

After calling `scrollIntoView`, do not immediately call `getBoundingClientRect()`. The scroll animation takes time. Wait for the scroll to complete:

```javascript
// Option 1: Use scrollend event (modern browsers)
element.scrollIntoView({ behavior: 'smooth', block: 'center' });
window.addEventListener('scrollend', onScrollComplete, { once: true });

// Option 2: requestAnimationFrame polling (wider browser support)
function waitForScrollEnd(callback) {
  let lastScrollY = window.scrollY;
  function check() {
    if (window.scrollY === lastScrollY) {
      callback();
    } else {
      lastScrollY = window.scrollY;
      requestAnimationFrame(check);
    }
  }
  requestAnimationFrame(check);
}
```

**Sticky header offset:** If the page has a sticky header (a fixed or sticky element at the top), `block: 'center'` may still position the element correctly, but verify. If the element appears behind the sticky header after scrolling, compute the required additional offset:

```javascript
const stickyHeader = document.querySelector('[data-sticky-header]');
const stickyHeight = stickyHeader ? stickyHeader.getBoundingClientRect().height : 0;
const rect = element.getBoundingClientRect();
if (rect.top < stickyHeight + 20) {
  window.scrollBy({ top: rect.top - stickyHeight - 20, behavior: 'smooth' });
}
```

### Detecting That an Element Is Off-Screen

Before running the pre-step navigation sequence, check if the element needs a scroll:

```javascript
function isFullyVisible(element) {
  const rect = element.getBoundingClientRect();
  return (
    rect.top >= 0 &&
    rect.left >= 0 &&
    rect.bottom <= window.innerHeight &&
    rect.right <= window.innerWidth
  );
}
```

Only trigger a scroll if `isFullyVisible(element)` returns `false`. If it returns `true`, skip the scroll and proceed directly to Step 4.

### Handling Dynamic Content

Some elements appear in the DOM only after user action (e.g., a project name that appears after a project is created) or after an async load. For these:

```javascript
function waitForElement(selector, timeout = 3000) {
  return new Promise((resolve, reject) => {
    const existing = document.querySelector(selector);
    if (existing) return resolve(existing);

    const observer = new MutationObserver(() => {
      const el = document.querySelector(selector);
      if (el) {
        observer.disconnect();
        resolve(el);
      }
    });

    observer.observe(document.body, { childList: true, subtree: true });

    setTimeout(() => {
      observer.disconnect();
      reject(new Error(`Element ${selector} not found within ${timeout}ms`));
    }, timeout);
  });
}
```

If the element does not appear within the timeout, handle gracefully:
- Skip to the next step and log the failure
- Or show a fallback message: "Let's continue — you can always revisit this later."

Never leave the tour frozen waiting for an element indefinitely.

### Handling UI State Changes (Tabs, Accordions, Modals)

If the target element is inside a collapsed or inactive container:

```javascript
// Example: activating a tab before showing the step
async function prepareTabStep(tabSelector, panelSelector) {
  const tab = document.querySelector(tabSelector);
  tab.click(); // or programmatically set active state
  // Wait for panel to render
  await new Promise(r => requestAnimationFrame(r));
  const panel = document.querySelector(panelSelector);
  return panel;
}
```

Always:
- Trigger the state change programmatically (click the tab, open the accordion)
- Wait at least one `requestAnimationFrame` after the state change
- Then call `getBoundingClientRect()` on the target

---

## Part 4: Keeping Position Correct Over Time

### Responding to Window Resize

During a tour, if the user resizes the browser window, all position calculations become stale. Handle this with:

```javascript
const resizeObserver = new ResizeObserver(() => {
  repositionCurrentStep();
});
resizeObserver.observe(document.documentElement);

window.addEventListener('resize', () => {
  repositionCurrentStep();
});
```

`repositionCurrentStep()` should:
1. Re-call `getBoundingClientRect()` on the current step's target element
2. Recompute the spotlight rectangle
3. Recompute the callout position
4. Apply updated styles (without re-running the entrance animation)

### Responding to Page Scroll

If the tour allows users to scroll the page during a step (non-blocking steps), the spotlight and callout must stay anchored to the element:

```javascript
window.addEventListener('scroll', () => {
  repositionCurrentStep();
}, { passive: true });
```

This is why `position: fixed` is critical for the spotlight overlay and callout. With `fixed` positioning, the coordinates from `getBoundingClientRect()` (which are viewport-relative) can be applied directly to the element's `left` and `top` styles.

### Z-Index Stack

The tour must maintain the correct z-index stack. A standard ordering:

| Layer | z-index | Element |
|---|---|---|
| App UI | 0–99 | Normal app content |
| Sticky headers | 100–199 | App's own fixed/sticky elements |
| Tour overlay | 1000 | Dark backdrop overlay |
| Tour spotlight | 1001 | The cutout/glow on the target element |
| Tour callout | 1002 | The callout card |
| Tour arrow | 1002 | Arrow (same layer as callout) |
| Tour controls | 1003 | Exit button, nav buttons |

Never use a z-index below 1000 for any tour element. Many app UI libraries use z-indexes in the hundreds for modals and drawers. The tour must appear above all of them.

If the target element itself has a high z-index (e.g., it is a sticky element with z-index: 200), set `position: relative; z-index: 1001` on it during the tour step to ensure it renders above the overlay. Reset when the step ends.

---

## Part 5: Implementation Reference

### Spotlight Rendering Approaches

**Approach A: SVG clip-path (recommended for complex shapes)**

Render the overlay as a full-screen SVG element. Cut the spotlight hole using a `clipPath` with a rectangle and `clip-rule: evenodd`. This allows the "hole" to show through cleanly.

```html
<svg style="position:fixed;top:0;left:0;width:100vw;height:100vh;z-index:1000;pointer-events:none;">
  <defs>
    <clipPath id="spotlight-clip" clipPathUnits="userSpaceOnUse">
      <path fill-rule="evenodd" d="
        M0,0 H{vw} V{vh} H0 Z
        M{spotlight.left},{spotlight.top}
        h{spotlight.width}
        v{spotlight.height}
        h-{spotlight.width}
        Z
      "/>
    </clipPath>
  </defs>
  <rect width="100%" height="100%" fill="rgba(0,0,0,0.5)" clip-path="url(#spotlight-clip)"/>
</svg>
```

Replace `{vw}`, `{vh}`, and `spotlight.*` with computed values. The `evenodd` fill rule creates the transparent hole.

For rounded spotlight corners, use an SVG `rect` with `rx` and `ry` inside the clipPath instead of the path.

**Approach B: box-shadow (simplest implementation)**

Apply a massive box-shadow to a positioned overlay element sized to the spotlight:

```css
.spotlight {
  position: fixed;
  border-radius: {spotlight.borderRadius}px;
  box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.5);
  z-index: 1000;
  pointer-events: none;
}
```

Set the element's `top`, `left`, `width`, and `height` to the spotlight rectangle values. The box-shadow spreads outward and creates the dark overlay. This is the simplest approach but has a limitation: the shadow clips at the viewport edge if the element is near the edge, which can create uneven overlays.

**Approach C: CSS `outline` (for glow-only, no overlay)**

When using the glow style instead of a cutout:

```css
.glow-highlight {
  position: fixed;
  border-radius: {spotlight.borderRadius}px;
  outline: 3px solid rgba({primary-color}, 0.8);
  box-shadow:
    0 0 0 5px rgba({primary-color}, 0.15),
    0 0 16px 2px rgba({primary-color}, 0.3);
  z-index: 1001;
  pointer-events: none;
}
```

Apply to an absolutely positioned element sized to the spotlight rectangle.

### Performance Considerations

- **Avoid reading layout (getBoundingClientRect) and writing styles in the same synchronous block.** This causes layout thrashing. Read first, batch writes second.
- **Use `will-change: transform` on the callout element** to promote it to its own compositor layer, enabling smooth movement during resize or scroll repositioning.
- **Throttle scroll repositioning** using `requestAnimationFrame` to avoid repositioning more than once per frame:

```javascript
let rafId;
window.addEventListener('scroll', () => {
  if (rafId) return;
  rafId = requestAnimationFrame(() => {
    repositionCurrentStep();
    rafId = null;
  });
}, { passive: true });
```

---

## Part 6: Complete Placement Specification Per Step

When defining a tour step using this skill, include all of the following fields in the step specification:

```
### Step [N]: [Title]

TARGET
  Element selector or description: [e.g., '[data-tour="new-project-btn"]']
  Element type: [tiny icon / small interactive / medium interactive / large region / full-screen]
  Element location in viewport: [left / center / right] × [top / middle / bottom]
    (e.g., "left edge, middle vertical")

SPOTLIGHT
  Padding: [Npx all sides, or Npx vertical / Npx horizontal]
  Border radius: [match element + 2px, or specific value]
  Style: [backdrop cutout / soft glow / none]
  Overlay opacity: [45%–55%, or N/A if glow]
  Minimum size check: [spotlight.width × spotlight.height — must be ≥ 48×48px]
  Maximum size check: [must be < 60% viewport width and < 50% viewport height — if not, switch to anchor sub-element]
  Anchor sub-element (if applicable): [description of the sub-element to spotlight instead]

PRE-STEP NAVIGATION
  Scroll required: [yes / no]
  Scroll direction: [up / down / left / right, or N/A]
  UI state changes required: [e.g., "open Settings tab", "expand Projects accordion", or "none"]
  Dynamic content: [yes — wait for MutationObserver / no]

CALLOUT
  Preferred placement: [right / left / below / above]
  Placement justification: [why this placement — e.g., "element is on left edge, most room is to the right"]
  Floating UI offset: [spotlightPadding + calloutGap = total offset value]
  Fallback placements (in order): [e.g., "left → below → above"]
  Clamping applied: [yes / no — if yes, describe]
  After-clamp overlap check: [passed / failed — if failed, apply No Room resolution]

ARROW
  Exits from: [left / right / top / bottom edge of callout]
  Points at: [center of spotlight / element label / specific sub-element]
  Arrow offset: [computed value, or "auto via Floating UI arrow() middleware"]

VIEWPORT SAFETY
  All four edges checked: [yes / no]
  Minimum margin from all edges: [16px confirmed / adjusted to N]
  Shadow accounted for: [yes — effective callout size = width + 16px, height + 16px]
```

---

## Part 7: Guardrails Checklist

Run this checklist on every step before the tour ships. Every item must be checked and passing.

### Spotlight Guardrails

- [ ] `getBoundingClientRect()` is called after layout settles (after scroll, after animation, after DOM mutation)
- [ ] Spotlight is rendered with `position: fixed`
- [ ] Spotlight padding matches the element type (tiny / small / medium / large)
- [ ] Spotlight is at minimum 48×48px
- [ ] Spotlight does not exceed 60% viewport width or 50% viewport height
- [ ] If the target is a large region, an anchor sub-element is used instead
- [ ] Spotlight border radius matches element border radius (+ 2px)
- [ ] Only one spotlight style is used per step (cutout OR glow, not both)
- [ ] Overlay opacity is between 45% and 55% (for cutout style)
- [ ] A ResizeObserver is attached and repositions on resize
- [ ] Spotlight z-index is at least 1000

### Callout Positioning Guardrails

- [ ] Callout is rendered with `position: fixed`
- [ ] The exclusion zone is computed before placement (spotlight bounds + calloutGap)
- [ ] All four candidate placements are evaluated
- [ ] The selected placement has the most available viewport space
- [ ] Clamping is applied to keep callout within 16px of all viewport edges
- [ ] After clamping, the callout does not overlap the exclusion zone
- [ ] If No Room: the resolution protocol is applied (scale-down → center-detached → modal)
- [ ] Callout z-index is at least 1002
- [ ] The drop shadow is accounted for in viewport edge calculations
- [ ] Floating UI `strategy: 'fixed'` is used (not `absolute`)

### Arrow Guardrails

- [ ] Arrow exits from the callout side that faces the spotlight
- [ ] Arrow points at the spotlight center (or element label)
- [ ] Arrow offset is recomputed after clamping (not statically centered)
- [ ] Arrow size is 12–16px wide, 8–12px tall
- [ ] No arrow is used on full-screen modal steps

### Screen Alignment Guardrails

- [ ] Pre-step navigation sequence executes in the correct order (navigate → open → scroll → settle → measure → render)
- [ ] Spotlight does not render during or before scroll animation
- [ ] Callout does not render before spotlight is positioned
- [ ] Sticky header offset is accounted for in scroll targeting
- [ ] Dynamic elements use MutationObserver (not setTimeout) to detect availability
- [ ] Timeout handling exists for dynamic elements that don't appear
- [ ] On non-blocking steps, scroll repositioning is active
- [ ] On window resize, positions are recomputed

### Z-Index and Layer Guardrails

- [ ] Tour overlay z-index ≥ 1000
- [ ] Tour spotlight z-index ≥ 1001
- [ ] Tour callout z-index ≥ 1002
- [ ] If target element has a high z-index, it is temporarily elevated above the overlay during this step
- [ ] Z-index is reset on step exit

---

## Part 8: Common Failure Modes and Fixes

| Symptom | Root Cause | Fix |
|---|---|---|
| Spotlight is offset from the element | `getBoundingClientRect()` called before layout settled | Add `requestAnimationFrame` after scroll/animation before measuring |
| Spotlight too small to see | Element is tiny; padding is insufficient | Use 12px padding minimum; enforce 48×48px minimum size |
| Spotlight too large; unclear what is highlighted | Targeting a large region | Switch to anchor sub-element strategy |
| Callout covers the highlighted element | Placement algorithm not applied; offset too small | Apply the exclusion zone algorithm; verify calloutGap ≥ 12px |
| Callout is clipped off-screen | Clamping not applied | Add viewport clamping to all four edges |
| Arrow points at empty space | Arrow not repositioned after callout was clamped | Recompute arrow offset after clamping |
| Spotlight drifts during page scroll | Overlay uses `position: absolute` | Switch to `position: fixed` |
| Element is not visible when callout appears | Scroll sequence not followed | Implement full pre-step navigation sequence |
| Spotlight behind a modal or drawer | Z-index too low | Set tour overlay z-index ≥ 1000 |
| Element is behind sticky header | Scroll targets element but header covers it | Compute sticky header height; add offset to scroll target |
| Tour freezes waiting for dynamic element | No timeout on MutationObserver | Add 3000ms timeout with fallback behavior |
| Spotlight border radius looks wrong | Mismatched radius | Use `element.borderRadius + 2px`; circular for circular elements |
| Callout cuts off on mobile | Not accounting for smaller viewport | Use mobile-specific callout width (240–260px); retest at 375px |
