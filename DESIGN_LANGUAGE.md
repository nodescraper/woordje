# Woordje Design Language

This document defines the visual language for Woordje. Use it when designing new screens, refactoring UI, or reviewing visual changes.

## Product personality

Woordje should feel focused, lightweight, and encouraging. The interface keeps vocabulary practice calm and fast: clear hierarchy, generous whitespace, rounded controls, and immediate feedback. Avoid visual noise, dense panels, and decorative elements that compete with the learning task.

Core traits:

- **Focused** — one primary action per state, with secondary actions visually quieter.
- **Friendly** — rounded shapes, soft surfaces, clear progress, and warm feedback states.
- **Fast** — large touch targets, short labels, direct wording, minimal chrome.
- **Study-first** — vocabulary content is always the hero; navigation and metadata are supporting elements.

## Color system

Woordje uses a theme-aware color system with light and dark values. Most UI should use `useAppTheme()` rather than hard-coded colors.

### Semantic theme colors

| Token | Light | Dark | Usage |
|---|---:|---:|---|
| `background` | `#FFFFFF` | `#0B1120` | App background and full-screen views |
| `surface` | `#FFFFFF` | `#111827` | Cards, sheets, input surfaces |
| `surfaceStrong` | `#FFFFFF` | `#0F172A` | Higher-emphasis surfaces |
| `surfaceSoft` | `#F8FAFC` | `#1E293B` | Soft blocks and subtle grouped areas |
| `row` | `#F1F5F9` | `#1E293B` | Progress tracks, low-emphasis rows |
| `border` | `#E2E8F0` | `#334155` | Default borders and separators |
| `borderStrong` | `#CBD5E1` | `#475569` | Stronger borders and disabled outlines |
| `text` | `#0F172A` | `#F8FAFC` | Primary text |
| `muted` | `#64748B` | `#CBD5E1` | Secondary text |
| `softText` | `#94A3B8` | `#94A3B8` | Tertiary text and inactive icons |
| `success` | `#22C55E` | `#4ADE80` | Correct, success, positive deltas |
| `danger` | `#EF4444` | `#F87171` | Wrong, destructive, reset actions |
| `warning` | `#F59E0B` | `#FBBF24` | Warnings, streaks, medium caution |

### Accent themes

The app supports selectable accent themes. Accent color drives primary buttons, active icons, progress fills, selected states, and the brand wordmark.

| Accent | Light primary | Dark primary | Notes |
|---|---:|---:|---|
| Blue | `#0EA5E9` | `#38BDF8` | Default system accent |
| Purple | `#8B5CF6` | `#A78BFA` | Playful / pro feel |
| Red | `#EF4444` | `#F87171` | High-energy accent |
| Orange | `#F97316` | `#FB923C` | Warm Woordje-like accent |
| Green | `#22C55E` | `#4ADE80` | Growth / success accent |
| Black | `#111827` | `#E5E7EB` | Minimal monochrome accent |

Use semantic tokens (`primary`, `primaryDark`, `primarySoft`, `onPrimary`) instead of referencing a specific accent color directly.

## Typography

Text should be clear, compact, and high-contrast. Use the shared `Text` component for color, size, and weight consistency.

| Variant | Size | Line height | Default weight | Usage |
|---|---:|---:|---:|---|
| `display` | `34` | `40` | `600` | Practice prompt word, major hero text |
| `title` | `24` | `30` | `600` | Screen titles, session complete title |
| `subtitle` | `18` | `24` | `600` | Section titles, card headings |
| `body` | `14` | `20` | `400` | Default text, labels, supporting copy |
| `small` | `12` | `16` | `500` | Captions, progress labels, helper copy |
| `tiny` | `11` | `14` | `500`, uppercase, `0.5` spacing | Pills, metadata, category labels |

Use `tone` / `muted` instead of hard-coded color: `default` (primary), `muted` (secondary), `soft` (tertiary/inactive), `primary` (accent), `danger` (error), `success` (positive).

## Spacing

A small spacing scale with generous page margins.

| Token | Value | Usage |
|---|---:|---|
| `xs` | `4` | Micro gaps inside labels and stats |
| `sm` | `8` | Tight component gaps |
| `md` | `12` | Default row gaps |
| `lg` | `16` | Component internal spacing |
| `xl` | `20` | Default section gap |
| `xxl` | `24` | Large vertical separation |
| `page` | `20` | Horizontal screen padding |
| `section` | `24` | Section-level spacing |

Global screens use `20px` horizontal padding. Scroll screens use `paddingTop: 28` and safe-area-aware bottom padding. Practice mode uses a full-screen layout with hidden tabs and larger bottom spacing for action controls.

## Radius and shape

Rounded, but not bubbly.

| Token | Value | Usage |
|---|---:|---|
| `button` | `8` | Primary buttons and standard controls |
| `pill` | `6` | Compact labels and status pills |
| `block` | `10` | Larger rows / blocks |
| `card` | `8` | Cards |
| `modal` | `12` | Sheets / modals |
| `avatar` / `full` | `999` | Circular avatars and fully rounded pills |

Practice answer cards use a larger local radius (`12`) to make quiz options feel touch-friendly and distinct.

## Elevation and depth

Depth should be subtle. Prefer borders and surface contrast over heavy shadows.

- Default card shadow: very soft (`shadowOpacity: 0.02`, radius `4`).
- Press shadow: still light (`shadowOpacity: 0.08`, radius `4`, elevation `1`).
- Most surfaces should use `border` rather than shadow.

## Layout principles

- White/light or navy/dark app background; use the shared `Screen` wrapper for standard tab screens.
- Keep horizontal padding at `20`, and use section spacing rather than dense stacked rows.
- Avoid scrollable blank space at the bottom; bottom padding should only cover the safe area unless a fixed action area requires more.
- The header is minimal: the `woordje` wordmark on the left, subtitle size, accent color, extra-bold weight.
