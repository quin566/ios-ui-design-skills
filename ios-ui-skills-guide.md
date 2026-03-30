# iOS UI Skills — Architecture & Usage Guide

## What Was Created

Three specialized, complementary skills distilled from the iOS UI Design Research Deep Dive, supplemented with additional research on iOS 26 Liquid Glass patterns, SwiftUI animation parameters, and design system token architecture.

| Skill | Folder | Purpose |
|---|---|---|
| **iOS UI Critique** | `ios-ui-critique/SKILL.md` | Evaluate and audit any iOS interface against premium quality standards |
| **iOS UI Design System** | `ios-ui-design-system/SKILL.md` | Build the foundational tokens, values, and rules for a premium iOS design system |
| **iOS UI Screen Patterns** | `ios-ui-screen-patterns/SKILL.md` | Per-screen-type design recipes with must-haves, premium patterns, and anti-patterns |

---

## Why Three Skills (Not One, Not Five)

### Why not one master skill?

A single monolithic skill would exceed 3,000+ lines — far too large for an AI agent to load and apply effectively. More importantly, the three use cases these skills serve are **genuinely different tasks with different triggers**:

- "Review my design" (critique) ≠ "How should I set up my colors?" (design system) ≠ "What should my settings screen look like?" (screen patterns)

A user asking for a design critique doesn't need 400 lines of spring animation parameters. A user building a typography scale doesn't need onboarding flow recipes. Separating them means the agent loads only what's relevant.

### Why not more?

The research contained enough material for 5–7 narrow skills (a motion-only skill, a color-only skill, etc.), but fragmenting that far creates a **skill selection problem** — the agent has to figure out which 3 of 7 skills to combine for any given task. Three skills map cleanly to three distinct user intents, and each is self-contained enough to be useful alone.

### The coverage model

```
                    ┌─────────────────────────┐
                    │   ios-ui-critique        │
                    │   "Is this good?"        │
                    │   Evaluation & scoring   │
                    └──────────┬──────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                                  │
   ┌──────────▼──────────┐          ┌───────────▼──────────┐
   │ ios-ui-design-system │          │ ios-ui-screen-patterns│
   │ "How do I build it?" │          │ "What goes on this    │
   │ Tokens, values, code │          │  specific screen?"    │
   └──────────────────────┘          └──────────────────────┘
```

- **Critique** identifies problems → references **Design System** for the correct token/value → references **Screen Patterns** for the correct pattern
- **Design System** provides the atomic building blocks → **Screen Patterns** applies them to specific views
- **Screen Patterns** provides the "what" → **Design System** provides the "how"

---

## What Each Skill Is For

### iOS UI Critique (`ios-ui-critique/SKILL.md`)

**Trigger phrases:** "Review this design," "What's wrong with this UI," "Is this HIG-compliant," "Audit this app," "Why does this feel off," "Compare this to Apple quality"

**What it does:**
- Scores an interface across 5 dimensions (Visual Quality, Native iOS Fit, Interaction & Motion, Clarity & Usability, Accessibility & Edge Cases) on a 0–10 scale
- Identifies anti-patterns by name (Hamburger Burial, Dead Buttons, Affordance Confusion, etc.)
- Categorizes findings into P0/P1/P2 priority tiers
- Produces a structured audit report with specific, actionable fixes

**What it doesn't do:** Generate code, build design systems, or provide screen-level guidance

---

### iOS UI Design System (`ios-ui-design-system/SKILL.md`)

**Trigger phrases:** "Set up my design system," "What font sizes should I use," "How should I define my colors," "What spring parameters for this animation," "How should I do shadows on iOS," "What haptic for this action"

**What it does:**
- Provides the complete SF Pro typography scale with sizes, weights, tracking, and Dynamic Type integration
- Defines a four-layer semantic color token architecture with SwiftUI code
- Specifies the 8pt spacing grid with named tokens
- Lists corner radii standards with the squircle/nesting formula
- Provides multi-layered shadow specifications with SwiftUI code
- Gives spring animation parameters for every common interaction type
- Maps haptic feedback types to event categories
- Includes component decision rules (when to use sheets vs. modals, native pickers vs. custom, etc.)

**What it doesn't do:** Evaluate existing designs or provide screen-level flow guidance

---

### iOS UI Screen Patterns (`ios-ui-screen-patterns/SKILL.md`)

**Trigger phrases:** "How should my onboarding work," "What should I put on the dashboard," "Best practices for iOS forms," "How do I design settings," "What should empty states look like," "How should I handle errors"

**What it does:**
- Covers 12 screen types: Onboarding, Dashboard, Feed/List, Detail, Search, Forms, Settings, Checkout, Empty States, Success/Error, Permissions, Notifications
- For each: defines the user's goal, must-have elements, premium patterns, and named anti-patterns with explanations
- Includes cross-cutting patterns: thumb ergonomics, information density, consistency

**What it doesn't do:** Provide token-level specifications or evaluate existing designs

---

## How They Work Together

### Scenario 1: Full Design Review

1. Load `ios-ui-critique` → run the 5-dimension evaluation and anti-pattern scan
2. For each finding, reference `ios-ui-design-system` for the correct implementation value
3. For screen-specific findings, reference `ios-ui-screen-patterns` for the correct pattern

### Scenario 2: Building a New Screen

1. Load `ios-ui-screen-patterns` → find the relevant screen type → follow the recipe
2. Load `ios-ui-design-system` → apply the correct tokens (colors, spacing, type, motion) to the screen

### Scenario 3: Setting Up a New App

1. Load `ios-ui-design-system` → define the complete token system (colors, type scale, spacing, etc.)
2. Load `ios-ui-screen-patterns` → design each screen using the tokens

### Scenario 4: Quick Decision

- "What color should this button be?" → `ios-ui-design-system` → accent color rule
- "Should I use a sheet or a full-screen modal?" → `ios-ui-design-system` → component decision rules
- "Is a hamburger menu okay on iOS?" → `ios-ui-critique` → anti-pattern tables (answer: no)
- "What should my empty state look like?" → `ios-ui-screen-patterns` → Empty States section

---

## Naming Conventions

| Convention | Example | Rationale |
|---|---|---|
| Skills live in their own folders | `ios-ui-critique/SKILL.md` | Clean separation, room for future supporting files |
| Folder names use kebab-case | `ios-ui-design-system` | Filesystem-friendly, readable |
| All skill folders prefixed with `ios-ui-` | `ios-ui-*` | Groups them together in directory listings; makes it clear they're iOS-specific |
| Skill names in frontmatter match folder names | `name: ios-ui-critique` | Consistent identification |

---

## Limitations & Assumptions

### Assumptions
- These skills assume **native iOS development** (SwiftUI/UIKit). Cross-platform frameworks (React Native, Flutter) share many patterns but have different implementation details.
- Code examples use **SwiftUI** syntax. UIKit equivalents exist for everything but aren't included to keep the skills focused.
- The skills reflect iOS standards as of **iOS 17–26** (2024–2026). Apple's design language evolves — Liquid Glass is iOS 26+.

### Limitations
- **No visual examples.** These skills are text-based reference documents. They describe what good design looks like but can't show it. Pair with Apple's HIG visual library and app teardowns (Flighty, Bear, Things) for visual reference.
- **No Figma/Sketch integration.** The skills describe design systems conceptually and with SwiftUI code, but don't include design tool templates or files.
- **Platform-specific.** Not transferable to Android (Material Design has different conventions). Some principles (hierarchy, whitespace, progressive disclosure) are universal, but the specific patterns and values are iOS-only.
- **Not a substitute for physical device testing.** These skills can guide design decisions, but the final judgment must happen on a physical iPhone — thumb ergonomics, translucency rendering, and haptic feel can't be evaluated on a desktop.

---

## Recommended Future Improvements

1. **Add a SwiftUI component library skill** — code templates for common premium components (cards, lists, sheets, buttons) using the design system tokens
2. **Add visual reference images** — screenshots of premium vs. amateur implementations for each anti-pattern
3. **Add an App Store review analysis skill** — connecting UI quality issues to specific negative review patterns
4. **Add iPad/Mac Catalyst guidance** — these skills are iPhone-focused; adaptive layout patterns for larger screens could be a separate skill
5. **Add a "Design System Audit" workflow** — combining critique + design system skills into a structured workflow for evaluating whether an app's design system is complete
6. **Periodic HIG updates** — refresh when Apple releases major design language changes (new iOS versions, new hardware form factors)

---

## Recommended Workflow Integration

These skills work best when integrated into your existing design and development workflows:

- **Before writing any UI code** → load `ios-ui-design-system` to set up tokens
- **When designing a new screen** → load `ios-ui-screen-patterns` for the recipe
- **Before submitting a PR with UI changes** → load `ios-ui-critique` for a pre-merge audit
- **During design reviews** → use the critique skill's 5-dimension rubric as the evaluation framework
- **When an App Store reviewer flags UX issues** → use the critique skill to diagnose and prioritize fixes
- **When onboarding a new designer** → the three skills together serve as a compact iOS design knowledge base
