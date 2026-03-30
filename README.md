# iOS UI Design Skills for AI Agents

Production-ready AI skills for evaluating, building, and designing premium native iOS user interfaces.

## Skills

| Skill | Purpose | When to Use |
|---|---|---|
| **[ios-ui-critique](ios-ui-critique/SKILL.md)** | Evaluate and audit iOS interfaces against premium quality standards | "Review my design," "Is this HIG-compliant," "Why does this feel off" |
| **[ios-ui-design-system](ios-ui-design-system/SKILL.md)** | Concrete tokens, values, and code for iOS design systems | "Set up my colors," "What spring parameters," "How should I do shadows" |
| **[ios-ui-screen-patterns](ios-ui-screen-patterns/SKILL.md)** | Per-screen-type design recipes for 12 iOS screen types | "How should my onboarding work," "What should settings look like" |

## Installation

Copy the skill folders into your AI agent's global skills directory:

```bash
# Antigravity
cp -r ios-ui-critique ios-ui-design-system ios-ui-screen-patterns ~/.gemini/antigravity/skills/

# Claude Code
cp -r ios-ui-critique ios-ui-design-system ios-ui-screen-patterns ~/.claude/skills/

# Codex
cp -r ios-ui-critique ios-ui-design-system ios-ui-screen-patterns ~/.codex/skills/
```

Or copy into a project's local `.agents/skills/` directory for project-scoped use.

## Architecture

See [ios-ui-skills-guide.md](ios-ui-skills-guide.md) for the full architecture rationale, usage workflows, and future improvement roadmap.

## What's Covered

- **Typography:** SF Pro type scale, Dynamic Type, custom font integration
- **Color:** Four-layer semantic token architecture, Dark Mode, contrast requirements
- **Spacing:** 8pt grid system with named tokens
- **Shape:** Continuous curvature (squircles), nested corner radius formulas
- **Depth:** Multi-layered shadows, Liquid Glass materials, translucency
- **Motion:** Spring animation parameters for every interaction type
- **Haptics:** Haptic feedback mapping by event significance
- **Components:** Decision rules for sheets vs. modals, native pickers, tab bars, etc.
- **Screens:** 12 screen-type recipes (onboarding, dashboard, feed, detail, search, forms, settings, checkout, empty states, success/error, permissions, notifications)
- **Evaluation:** 5-dimension scoring rubric, 20+ named anti-patterns, structured audit output
