# Website 2.1 Design System

Source: Figma file `ASMRrEchefWyN41K0CBp3y` (Website 2.1)
Generated: 2026-04-21

## Table of Contents

1. [Overview](#overview)
2. [Primitive Color Tokens](#primitive-color-tokens)
3. [Theme Modes (Semantic Colors)](#theme-modes-semantic-colors)
4. [Typography](#typography)
5. [Text Styles](#text-styles)
6. [Spacing and Sizing](#spacing-and-sizing)
7. [Radius and Stroke (UI Styles)](#radius-and-stroke-ui-styles)
8. [Effect Styles (Shadows)](#effect-styles-shadows)
9. [Fonts](#fonts)
10. [UI Components](#ui-components)
11. [Page Structure](#page-structure)

## Overview

| Asset | Count |
|---|---|
| Variable collections | 5 |
| Total variables | 126 |
| Text styles | 42 |
| Effect styles | 7 |
| Paint styles | 0 (colors live as variables) |
| Grid styles | 0 |
| Theme modes | 10 |

Variable collections:

| Collection | Variables | Modes |
|---|---|---|
| Primitives | 37 | Value |
| Theme | 59 | Malibu Light, Malibu Dark, Azure Light, Azure Dark, Azure Vibrant, Neutral Light, Neutral Dark, Neutral Warm, Evergreen Light, Evergreen Dark |
| Typography | 11 | Desktop, Mobile |
| Spacing & Sizing | 14 | Desktop, Mobile |
| UI Styles | 5 | Mode 1 |

## Primitive Color Tokens

Raw color values. All other color tokens alias into these.

### Malibu (teal cyan)

| Token | Hex |
|---|---|
| `malibu/darkest` | `#1f444b` |
| `malibu/darker` | `#2a5b64` |
| `malibu/dark` | `#54b7cb` |
| `malibu/default` | `#60e5fb` |
| `malibu/light` | `#96ecfc` |
| `malibu/lighter` | `#e1f9fe` |
| `malibu/lightest` | `#f0fcfe` |

### Azure (blue)

| Token | Hex |
|---|---|
| `azure/darkest` | `#00244c` |
| `azure/darker` | `#003166` |
| `azure/dark` | `#0062cc` |
| `azure/default` | `#007bff` |
| `azure/light` | `#4ca2ff` |
| `azure/lighter` | `#cce4ff` |
| `azure/lightest` | `#e5f1ff` |

### Neutral (warm grays)

| Token | Hex |
|---|---|
| `neutral/darkest` | `#0b0b0d` |
| `neutral/darker` | `#1e2325` |
| `neutral/dark` | `#5b5455` |
| `neutral/default` | `#e5e4df` |
| `neutral/light` | `#f5f3ef` |
| `neutral/lighter` | `#f6f5f1` |
| `neutral/lightest` | `#fffefa` |

### Evergreen (green)

| Token | Hex |
|---|---|
| `evergreen/darkest` | `#014c32` |
| `evergreen/darker` | `#016e43` |
| `evergreen/dark` | `#03cb86` |
| `evergreen/default` | `#04ffab` |
| `evergreen/light` | `#4effc2` |
| `evergreen/lighter` | `#ccffed` |
| `evergreen/lightest` | `#e5fff6` |

### Danger (red)

| Token | Hex |
|---|---|
| `danger/darkest` | `#44181b` |
| `danger/darker` | `#5a2424` |
| `danger/dark` | `#b54848` |
| `danger/default` | `#e35a5a` |
| `danger/light` | `#eb8b8b` |
| `danger/lighter` | `#f9dede` |
| `danger/lightest` | `#fceeee` |

### Base

| Token | Hex |
|---|---|
| `base/black` | `#000000` |
| `base/white` | `#ffffff` |

## Theme Modes (Semantic Colors)

The `Theme` collection maps semantic names to primitives across 10 modes. Each row shows the primitive alias each theme resolves to.

### Background

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `bg/page` | neutral/lightest | neutral/darkest | neutral/lightest | neutral/darkest | azure/lightest | neutral/lightest | neutral/darkest | neutral/lightest | neutral/lightest | neutral/darkest |
| `bg/card` | base/white | neutral/darker | base/white | neutral/darker | base/white | base/white | neutral/darker | neutral/lighter | base/white | neutral/darker |
| `bg/subtle` | neutral/lighter | neutral/dark | azure/lightest | azure/darkest | azure/lighter | neutral/lighter | neutral/dark | neutral/light | evergreen/lightest | evergreen/darkest |
| `bg/emphasis` | malibu/darkest | malibu/default | azure/darkest | azure/default | azure/dark | neutral/darkest | neutral/lightest | neutral/darker | evergreen/darkest | evergreen/default |

### Foreground

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `fg/primary` | neutral/darkest | neutral/lightest | neutral/darkest | neutral/lightest | azure/darkest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest |
| `fg/secondary` | neutral/darker | neutral/lighter | neutral/darker | neutral/lighter | azure/darker | neutral/darker | neutral/lighter | neutral/darker | neutral/darker | neutral/lighter |
| `fg/tertiary` | neutral/dark | neutral/light | neutral/dark | neutral/light | neutral/dark | neutral/dark | neutral/light | neutral/dark | neutral/dark | neutral/light |
| `fg/on-emphasis` | base/white | neutral/darkest | base/white | neutral/darkest | base/white | base/white | neutral/darkest | neutral/lightest | base/white | neutral/darkest |

### Primary (brand ramp)

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `primary/darkest` | malibu/darkest | malibu/lightest | azure/darkest | azure/lightest | azure/darkest | neutral/darkest | neutral/lightest | neutral/darkest | evergreen/darkest | evergreen/lightest |
| `primary/darker` | malibu/darker | malibu/lighter | azure/darker | azure/lighter | azure/darker | neutral/darker | neutral/lighter | neutral/darker | evergreen/darker | evergreen/lighter |
| `primary/dark` | malibu/dark | malibu/light | azure/dark | azure/light | azure/dark | neutral/dark | neutral/light | neutral/dark | evergreen/dark | evergreen/light |
| `primary/default` | malibu/default | malibu/default | azure/default | azure/default | azure/default | neutral/default | neutral/default | neutral/default | evergreen/default | evergreen/default |
| `primary/light` | malibu/light | malibu/dark | azure/light | azure/dark | azure/light | neutral/light | neutral/dark | neutral/light | evergreen/light | evergreen/dark |
| `primary/lighter` | malibu/lighter | malibu/darker | azure/lighter | azure/darker | azure/lighter | neutral/lighter | neutral/darker | neutral/lighter | evergreen/lighter | evergreen/darker |
| `primary/lightest` | malibu/lightest | malibu/darkest | azure/lightest | azure/darkest | azure/lightest | neutral/lightest | neutral/darkest | neutral/lightest | evergreen/lightest | evergreen/darkest |

### Secondary

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `secondary/default` | evergreen/default | evergreen/default | malibu/default | malibu/default | malibu/default | malibu/default | malibu/default | malibu/dark | malibu/default | malibu/default |
| `secondary/light` | evergreen/light | evergreen/dark | malibu/light | malibu/dark | malibu/light | malibu/light | malibu/dark | malibu/light | malibu/light | malibu/dark |
| `secondary/dark` | evergreen/dark | evergreen/light | malibu/dark | malibu/light | malibu/dark | malibu/dark | malibu/light | malibu/darker | malibu/dark | malibu/light |

### Borders

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `border/default` | neutral/default | neutral/dark | neutral/default | neutral/dark | azure/lighter | neutral/default | neutral/dark | neutral/default | neutral/default | neutral/dark |
| `border/subtle` | neutral/light | neutral/darker | neutral/light | neutral/darker | azure/lightest | neutral/light | neutral/darker | neutral/light | neutral/light | neutral/darker |
| `border/emphasis` | malibu/default | malibu/default | azure/default | azure/light | azure/default | neutral/darkest | neutral/lighter | neutral/dark | evergreen/default | evergreen/default |

### Status

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `status/danger` | danger/default | danger/light | danger/default | danger/light | danger/default | danger/default | danger/light | danger/default | danger/default | danger/light |
| `status/danger-subtle` | danger/lightest | danger/darkest | danger/lightest | danger/darkest | danger/lightest | danger/lightest | danger/darkest | danger/lightest | danger/lightest | danger/darkest |
| `status/info` | azure/default | azure/light | azure/default | azure/light | azure/default | azure/default | azure/light | azure/default | azure/default | azure/light |
| `status/info-subtle` | azure/lightest | azure/darkest | azure/lightest | azure/darkest | azure/lightest | azure/lightest | azure/darkest | azure/lightest | azure/lightest | azure/darkest |
| `status/success` | evergreen/default | evergreen/light | evergreen/default | evergreen/light | evergreen/default | evergreen/default | evergreen/light | evergreen/default | evergreen/default | evergreen/light |
| `status/success-subtle` | evergreen/lightest | evergreen/darkest | evergreen/lightest | evergreen/darkest | evergreen/lightest | evergreen/lightest | evergreen/darkest | evergreen/lightest | evergreen/lightest | evergreen/darkest |

### Buttons, Primary

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `button/primary/bg` | malibu/default | malibu/default | azure/default | azure/default | azure/default | neutral/darkest | neutral/lightest | neutral/darker | evergreen/default | evergreen/default |
| `button/primary/bg-hover` | malibu/dark | malibu/light | azure/dark | azure/light | azure/dark | neutral/darker | neutral/lighter | neutral/darkest | evergreen/dark | evergreen/light |
| `button/primary/bg-active` | malibu/darker | malibu/lighter | azure/darker | azure/lighter | azure/darker | neutral/dark | neutral/light | neutral/dark | evergreen/darker | evergreen/lighter |
| `button/primary/fg` | malibu/darkest | malibu/darkest | base/white | base/white | base/white | base/white | neutral/darkest | neutral/lightest | evergreen/darkest | evergreen/darkest |
| `button/primary/bg-disabled` | neutral/light | neutral/dark | neutral/light | neutral/dark | azure/lighter | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark |
| `button/primary/fg-disabled` | neutral/dark | neutral/default | neutral/dark | neutral/default | azure/dark | neutral/dark | neutral/default | neutral/dark | neutral/dark | neutral/default |

### Buttons, Secondary

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `button/secondary/bg` | base/white (legacy id) | neutral/darker | base/white | neutral/darker | base/white | base/white | neutral/darker | neutral/lighter | base/white | neutral/darker |
| `button/secondary/bg-hover` | malibu/lightest | neutral/dark | azure/lightest | azure/darkest | azure/lightest | neutral/lightest | neutral/dark | neutral/light | evergreen/lightest | evergreen/darkest |
| `button/secondary/bg-active` | malibu/lighter | malibu/darkest | azure/lighter | azure/darker | azure/lighter | neutral/lighter | neutral/default | neutral/default | evergreen/lighter | evergreen/darker |
| `button/secondary/fg` | malibu/darkest | malibu/light | azure/darkest | azure/light | azure/darkest | neutral/darkest | neutral/lightest | neutral/darkest | evergreen/darkest | evergreen/light |
| `button/secondary/border` | neutral/default (legacy id) | malibu/darker | azure/light | azure/darker | azure/lighter | neutral/default | neutral/dark | neutral/default | evergreen/light | evergreen/darker |

### Buttons, Ghost

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `button/ghost/bg` | neutral/lighter | neutral/darker | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker |
| `button/ghost/bg-hover` | neutral/light | neutral/dark | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark |
| `button/ghost/bg-active` | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default | neutral/default |
| `button/ghost/fg` | neutral/darkest | neutral/lightest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest |

### Buttons, Tertiary

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `button/tertiary/bg` | neutral/lighter | neutral/darker | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker |
| `button/tertiary/bg-hover` | neutral/light | neutral/dark | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark |
| `button/tertiary/fg` | neutral/darkest | neutral/lightest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest |
| `button/tertiary/border` | neutral/default | neutral/dark | neutral/default | neutral/dark | neutral/default | neutral/default | neutral/dark | neutral/default | neutral/default | neutral/dark |

### Button, Link

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `button/link/fg` | neutral/darker | neutral/lighter | neutral/darker | neutral/lighter | neutral/darker | neutral/darker | neutral/lighter | neutral/darker | neutral/darker | neutral/lighter |

### Cards

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `card/bg` | base/white | neutral/darker | base/white | neutral/darker | base/white | base/white | neutral/darker | neutral/lighter | base/white | neutral/darker |
| `card/bg-hover` | neutral/lightest | neutral/dark | azure/lightest | azure/darkest | azure/lightest | neutral/lightest | neutral/dark | neutral/light | evergreen/lightest | evergreen/darkest |
| `card/border` | neutral/light | neutral/dark | neutral/light | neutral/dark | azure/lighter | neutral/light | neutral/dark | neutral/default | neutral/light | neutral/dark |
| `card/fg` | neutral/darkest | neutral/lightest | neutral/darkest | neutral/lightest | azure/darkest | neutral/darkest | neutral/lightest | neutral/darkest | neutral/darkest | neutral/lightest |

### Surfaces

| Token | Malibu Light | Malibu Dark | Azure Light | Azure Dark | Azure Vibrant | Neutral Light | Neutral Dark | Neutral Warm | Evergreen Light | Evergreen Dark |
|---|---|---|---|---|---|---|---|---|---|---|
| `surface/default` | neutral/lightest | neutral/darkest | neutral/lightest | neutral/darkest | azure/lightest | neutral/lightest | neutral/darkest | neutral/lightest | neutral/lightest | neutral/darkest |
| `surface/hover` | neutral/lighter | neutral/darker | neutral/lighter | neutral/darker | azure/lighter | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker |
| `surface/active` | neutral/light | neutral/dark | neutral/light | neutral/dark | azure/light | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark |
| `surface/disabled` | neutral/lighter | neutral/darker | neutral/lighter | neutral/darker | azure/lighter | neutral/lighter | neutral/darker | neutral/lighter | neutral/lighter | neutral/darker |
| `surface-2/default` | base/white | neutral/darker | base/white | neutral/darker | base/white | base/white | neutral/darker | neutral/lighter | base/white | neutral/darker |
| `surface-2/hover` | neutral/lightest | neutral/dark | azure/lightest | neutral/dark | azure/lightest | neutral/lightest | neutral/dark | neutral/light | evergreen/lightest | neutral/dark |
| `surface-2/active` | neutral/lighter | malibu/darkest | azure/lighter | azure/darkest | azure/lighter | neutral/lighter | neutral/default | neutral/default | evergreen/lighter | evergreen/darkest |
| `surface-2/disabled` | neutral/light | neutral/dark | neutral/light | neutral/dark | azure/lightest | neutral/light | neutral/dark | neutral/light | neutral/light | neutral/dark |

## Typography

### Font Size Scale (Desktop / Mobile)

| Token | Desktop | Mobile |
|---|---|---|
| `Text Sizes/Heading 1` | 56px | 40px |
| `Text Sizes/Heading 2` | 48px | 36px |
| `Text Sizes/Heading 3` | 40px | 32px |
| `Text Sizes/Heading 4` | 32px | 24px |
| `Text Sizes/Heading 5` | 24px | 20px |
| `Text Sizes/Heading 6` | 20px | 18px |
| `Text Sizes/Text Large` | 20px | 18px |
| `Text Sizes/Text Medium` | 18px | 16px |
| `Text Sizes/Text Regular` | 16px | 16px |
| `Text Sizes/Text Small` | 14px | 14px |
| `Text Sizes/Text Tiny` | 12px | 12px |

## Text Styles

All 42 published text styles. Line height is percent of font size; 150% is body default, 120%/130%/140% are heading defaults.

### Headings

| Style | Font | Weight | Size | Line Height | Letter Spacing | Case |
|---|---|---|---|---|---|---|
| `Heading/H1` | Marjorie | SemiBold | 56 | 120% | 0 | UPPER |
| `Heading/H2` | Marjorie | SemiBold | 48 | 120% | 0 | UPPER |
| `Heading/H3` | Inter | Bold | 40 | 120% | 0 | Original |
| `Heading/H4` | Inter | Bold | 32 | 130% | 0 | Original |
| `Heading/H5` | Inter | Bold | 24 | 140% | 0 | Original |
| `Heading/H6` | Inter | Semi Bold | 20 | 140% | -2% | Original |
| `Heading/Tagline` | Degular Mono | Regular | 16 | 120% | 0 | UPPER |

### Body, Text Large (20px)

All 150% line height.

| Style | Font | Weight | Decoration |
|---|---|---|---|
| `Text/Large/Light` | Marjorie | Regular | None |
| `Text/Large/Normal` | Marjorie | Regular | None |
| `Text/Large/Medium` | Marjorie | SemiBold | None |
| `Text/Large/Semi Bold` | Marjorie | SemiBold | None |
| `Text/Large/Bold` | Marjorie | Bold | None |
| `Text/Large/Extra Bold` | Marjorie | ExtraBold | None |
| `Text/Large/Link` | Marjorie | Regular | Underline |

### Body, Text Medium (18px)

All 150% line height.

| Style | Font | Weight | Decoration |
|---|---|---|---|
| `Text/Medium/Light` | Inter | Light | None |
| `Text/Medium/Normal` | Inter | Regular | None (paragraph spacing 12) |
| `Text/Medium/Medium` | Inter | Medium | None |
| `Text/Medium/Semi Bold` | Inter | Semi Bold | None |
| `Text/Medium/Bold` | Inter | Bold | None |
| `Text/Medium/Extra Bold` | Inter | Bold | None |
| `Text/Medium/Link` | Inter | Regular | Underline |

### Body, Text Regular (16px)

All 150% line height.

| Style | Font | Weight | Decoration |
|---|---|---|---|
| `Text/Regular/Light` | Inter | Light | None |
| `Text/Regular/Normal` | Inter | Regular | None |
| `Text/Regular/Medium` | Inter | Medium | None |
| `Text/Regular/Semi Bold` | Inter | Semi Bold | None |
| `Text/Regular/Bold` | Inter | Bold | None |
| `Text/Regular/Extra Bold` | Inter | Extra Bold | None |
| `Text/Regular/Link` | Inter | Regular | Underline |

### Body, Text Small (14px)

All 150% line height.

| Style | Font | Weight | Decoration |
|---|---|---|---|
| `Text/Small/Light` | Inter | Light | None |
| `Text/Small/Normal` | Inter | Regular | None |
| `Text/Small/Medium` | Inter | Medium | None |
| `Text/Small/Semi Bold` | Inter | Semi Bold | None |
| `Text/Small/Bold` | Inter | Bold | None |
| `Text/Small/Extra Bold` | Inter | Extra Bold | None |
| `Text/Small/Link` | Inter | Regular | Underline |

### Body, Text Tiny (12px)

All 150% line height.

| Style | Font | Weight | Decoration |
|---|---|---|---|
| `Text/Tiny/Light` | Inter | Light | None |
| `Text/Tiny/Normal` | Inter | Regular | None |
| `Text/Tiny/Medium` | Inter | Medium | None |
| `Text/Tiny/Semi Bold` | Inter | Semi Bold | None |
| `Text/Tiny/Bold` | Inter | Bold | None |
| `Text/Tiny/Extra Bold` | Inter | Extra Bold | None |
| `Text/Tiny/Link` | Inter | Regular | Underline |

## Spacing and Sizing

Responsive across Desktop and Mobile modes. Values in px.

### Containers

| Token | Desktop | Mobile |
|---|---|---|
| `Container/container-large` | 1280 | 1280 |
| `Container/container-medium` | 1024 | 1024 |
| `Container/container-small` | 768 | 768 |

### Max Widths

| Token | Desktop | Mobile |
|---|---|---|
| `Max Width/max-width-xxlarge` | 1280 | 1280 |
| `Max Width/max-width-xlarge` | 1024 | 1024 |
| `Max Width/max-width-large` | 768 | 768 |
| `Max Width/max-width-medium` | 560 | 560 |
| `Max Width/max-width-small` | 480 | 480 |
| `Max Width/max-width-xsmall` | 400 | 400 |
| `Max Width/max-width-xxsmall` | 320 | 320 |

### Padding

| Token | Desktop | Mobile |
|---|---|---|
| `Page Padding/padding-global` | 64 | 20 |
| `Section Padding/padding-section-large` | 112 | 64 |
| `Section Padding/padding-section-medium` | 80 | 48 |
| `Section Padding/padding-section-small` | 48 | 32 |

## Radius and Stroke (UI Styles)

| Token | Value |
|---|---|
| `Radius/Small` | 8 |
| `Radius/Medium` | 12 |
| `Radius/Large` | 16 |
| `Stroke/Border Width` | 1 |
| `Stroke/Divider Width` | 1 |

## Effect Styles (Shadows)

All shadows use `DROP_SHADOW`, black (`#000000`) with varying alpha, blend mode `NORMAL`.

| Style | Layer 1 | Layer 2 |
|---|---|---|
| `xxsmall` | x:0 y:1 blur:2 spread:0 alpha:0.05 | (none) |
| `xsmall` | x:0 y:1 blur:2 spread:0 alpha:0.06 | x:0 y:1 blur:3 spread:0 alpha:0.10 |
| `small` | x:0 y:2 blur:4 spread:-2 alpha:0.06 | x:0 y:4 blur:8 spread:-2 alpha:0.10 |
| `medium` | x:0 y:4 blur:6 spread:-2 alpha:0.03 | x:0 y:12 blur:16 spread:-4 alpha:0.08 |
| `large` | x:0 y:8 blur:8 spread:-4 alpha:0.03 | x:0 y:20 blur:24 spread:-4 alpha:0.08 |
| `xlarge` | x:0 y:24 blur:48 spread:-12 alpha:0.18 | (none) |
| `xxlarge` | x:0 y:32 blur:64 spread:-12 alpha:0.14 | (none) |

CSS equivalents:

```css
--shadow-xxsmall: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-xsmall:  0 1px 2px 0 rgba(0, 0, 0, 0.06), 0 1px 3px 0 rgba(0, 0, 0, 0.10);
--shadow-small:   0 2px 4px -2px rgba(0, 0, 0, 0.06), 0 4px 8px -2px rgba(0, 0, 0, 0.10);
--shadow-medium:  0 4px 6px -2px rgba(0, 0, 0, 0.03), 0 12px 16px -4px rgba(0, 0, 0, 0.08);
--shadow-large:   0 8px 8px -4px rgba(0, 0, 0, 0.03), 0 20px 24px -4px rgba(0, 0, 0, 0.08);
--shadow-xlarge:  0 24px 48px -12px rgba(0, 0, 0, 0.18);
--shadow-xxlarge: 0 32px 64px -12px rgba(0, 0, 0, 0.14);
```

## Fonts

Four font families are used across the system.

| Family | Used for | Available weights observed |
|---|---|---|
| Marjorie | Display headings (H1, H2), Text Large body scale | Regular, SemiBold, Bold, ExtraBold |
| Inter | Body copy (H3, H4, H5, H6, Text Medium/Regular/Small/Tiny) | Light, Regular, Medium, Semi Bold, Bold, Extra Bold |
| Degular Mono | Taglines (eyebrow labels) | Regular |
| (no additional fonts) | | |

Note: Inter uses "Semi Bold" and "Extra Bold" with a space; Marjorie uses "SemiBold" and "ExtraBold" without a space.

## UI Components

This section documents the published component specs from the Style Guide page. Colors reference `Theme` tokens so they retheme automatically across all 10 modes.

### Button

Component set with 28 variants. Properties: `Style` (Primary, Secondary, Tertiary, Link), `Small` (False/True), `Icon position` (No icon, Leading, Trailing, Only). Icon is an `INSTANCE_SWAP` slot.

Spec (non-link buttons):

| Property | Default (Small=False) | Small (Small=True) |
|---|---|---|
| Height | 44px | 40px |
| Horizontal padding | 24px | 20px |
| Vertical padding | 10px | 8px |
| Gap (icon to label) | 8px | 8px |
| Corner radius | 8px (`Radius/Small`) | 8px |
| Border width | 1px (`Stroke/Border Width`) | 1px |
| Label style | `Text/Regular/Semi Bold` (16px) | `Text/Small/Semi Bold` (14px) |

Link button: 24px height, 0 padding, uses `Text/Regular/Semi Bold` with `button/link/fg`.

Theme tokens per style:

| Style | Background | Hover | Active | Foreground | Border | Disabled bg / fg |
|---|---|---|---|---|---|---|
| Primary | `button/primary/bg` | `button/primary/bg-hover` | `button/primary/bg-active` | `button/primary/fg` | (none) | `button/primary/bg-disabled` / `button/primary/fg-disabled` |
| Secondary | `button/secondary/bg` | `button/secondary/bg-hover` | `button/secondary/bg-active` | `button/secondary/fg` | `button/secondary/border` | |
| Tertiary | `button/tertiary/bg` | `button/tertiary/bg-hover` | (bg-hover) | `button/tertiary/fg` | `button/tertiary/border` | |
| Ghost | `button/ghost/bg` | `button/ghost/bg-hover` | `button/ghost/bg-active` | `button/ghost/fg` | (none) | |
| Link | transparent | (underline on hover) | | `button/link/fg` | (none) | |

### Text Input

Single variant (`Type=Default`).

| Property | Value |
|---|---|
| Width | 560px (fills parent) |
| Height | 48px |
| Padding | 12px all sides |
| Gap | 8px |
| Corner radius | 8px |
| Border width | 1px (`border/default`) |
| Placeholder | `Text/Regular/Normal`, `fg/tertiary` |
| Value | `Text/Regular/Normal`, `fg/primary` |
| Background | `surface-2/default` |
| Focus border | `border/emphasis` |

### Text Area

| Property | Value |
|---|---|
| Width | 560px |
| Height | 180px |
| Padding | 12px all sides |
| Corner radius | 8px |
| Border width | 1px |
| Typography | `Text/Regular/Normal` |

### Select

| Property | Value |
|---|---|
| Width | 560px |
| Height | 48px |
| Padding | 12px all sides |
| Gap (label to chevron) | 16px |
| Corner radius | 8px |
| Border width | 1px |
| Trailing icon | `keyboard_arrow_down` (24px) |

### Tag / Badge

4 variants. Properties: `Text Only` (False/True), `Icon Position` (Leading, No Icon, Trailing). Icon is an `INSTANCE_SWAP` slot.

| Property | Value |
|---|---|
| Height | 29px |
| Horizontal padding | 8px |
| Vertical padding | 4px |
| Corner radius | 8px |
| Border width | 1px |
| Typography | `Text/Small/Medium` (14px) |
| Background | `bg/subtle` |
| Foreground | `fg/secondary` |

### Checkbox

3 styles (standard, card, pill). Each has `Selected` (True/False).

| Style | Size | Use |
|---|---|---|
| `Checkbox` | 24px box, label right | Inline form fields |
| `Checkbox 2` | 370x124 card with header and description | Rich selection cards (e.g. plan picker) |
| `Checkbox 3` | 116x40 pill with label | Filter chips, tag selection |

Unselected: 1px `border/default` on `surface-2/default`. Selected: filled `primary/default` with check icon in `fg/on-emphasis`.

### Radio

3 styles (standard, card, pill), all with `Selected` (True/False).

| Style | Size | Use |
|---|---|---|
| `Radio` | 24px dot, label right | Inline form fields |
| `Radio 2` | 370x127 card | Rich selection cards |
| `Radio 3` | 188x56 pill | Grouped mutually-exclusive chips |

Unselected: hollow circle, 1px `border/default`. Selected: filled ring, inner dot uses `primary/default`.

### Toggle

2 styles, each with `Selected` (True/False).

| Style | Size | Use |
|---|---|---|
| `Toggle` | 24px high switch, label | Inline settings row |
| `Toggle 2` | 480x72 card with switch | Settings block with title and description |

Off: track `surface/active`, thumb `base/white`. On: track `primary/default`, thumb `base/white`.

### Tooltip

Component set with 8 variants. Properties: `Style` (1, 2), `Direction` (Top, Right, Bottom, Left).

- Style 1: dark tooltip (`bg/emphasis` background, `fg/on-emphasis` text).
- Style 2: light tooltip (`bg/card` background, `fg/primary` text, `border/subtle`).
- All directions include a 6px arrow pointing at the anchor.
- Typography: `Text/Small/Normal`.
- Padding: 8px vertical, 12px horizontal. Corner radius: 8px. Shadow: `medium`.

### Slider Arrow

Component set used for carousels. 44px circular buttons (`Radius/Large` × 2 = pill). Uses `chevron_left` / `chevron_right` icons.

### Tabs

Component. Single tab size: 213 × 48px. Typography `Text/Regular/Semi Bold`. Active state: underline in `primary/default`, fg `fg/primary`. Inactive: `fg/tertiary`.

### Filters

Component. Size 645 × 40px. Horizontal layout of filter chips with gap 8px. Each chip uses the Tag pill pattern.

### Cards (via Theme tokens)

No standalone "Card" component set; cards are built ad-hoc in component pages using:

| Property | Token |
|---|---|
| Background | `card/bg` |
| Hover background | `card/bg-hover` |
| Border | `card/border`, 1px |
| Foreground | `card/fg` |
| Corner radius | `Radius/Medium` (12px) or `Radius/Large` (16px) |
| Shadow (resting) | `xsmall` or `small` |
| Shadow (hover) | `medium` |
| Padding | 24px or 32px typical |

### Surfaces (via Theme tokens)

Two surface layers for nesting (body → surface → surface-2):

| Layer | Default | Hover | Active | Disabled |
|---|---|---|---|---|
| Base page | `bg/page` | | | |
| `surface` | `surface/default` | `surface/hover` | `surface/active` | `surface/disabled` |
| `surface-2` | `surface-2/default` | `surface-2/hover` | `surface-2/active` | `surface-2/disabled` |

Use `surface` for containers sitting on the page, `surface-2` for raised interactive elements (inputs, buttons, modals) nested inside a surface.

### Icons

The kit uses Google Material Symbols (Rounded, 24x24) with a full library of 3000+ glyphs available as components. Common UI icons observed: `close`, `chevron_left`, `chevron_right`, `keyboard_arrow_up`, `keyboard_arrow_down`, `arrow_back`, `arrow_forward`, `arrow_top_left`, `arrow_top_right`, `check`, `search`, `info`, `help`, `tooltip`, `call`, `mail`, `location_on`, `calendar_today`, `schedule`, `person`, `credit_card`. Brand glyph components: `Relume`, `Google`, `Facebook`, `Apple`, `Instagram`, `LinkedIn`, `X`, `Youtube`, `Dribbble`.

All icons render at 24x24 by default; resize via parent constraint. Stroke color inherits from parent fill token (typically `fg/primary` or `fg/secondary`).

## Page Structure

The Figma file is organized into the following sections.

### Workspace

- Welcome, Getting Started
- Changelog
- Client review
- Artboard
- Ali's Room
- Sitemap
- Topographical Wireframes
- Abstract shapes
- Retro grain
- Wireframe
- Style Guide
- Design

### Marketing Components (21 pages)

Navbars, Footers, Hero Headers, Headers, Features, Careers, Gallery, Contact, FAQ, Pricing, Testimonials, Logos, Team, Timelines, CTA, Cookie Consent, Blog Headers, Blog Sections, Blog Post Headers, Banners, Contact Modals, Comparisons, Portfolio Sections, Portfolio Headers, Event Sections, Event Headers, Event Item Headers, Stats Sections, Multi-step Forms, Long Form Content Sections, Loaders, Links pages.

### Ecommerce Components (3 pages)

Product Headers, Product List Sections, Category Filters.

### Application Components (15 pages)

Application Shells, Sidebars, Topbars, Page Headers, Section Headers, Card Headers, Sign Up and Log In Pages, Sign Up and Log In Modals, Onboarding Forms, Tables, Stacked Lists, Grid Lists, Stat Cards, Forms, Description Lists.

### Page Templates (8 pages)

Home Pages, Pricing Pages, About Pages, Contact Pages, Blog Pages, Blog Post Pages, Portfolio Pages, Legal Pages.

## Usage Notes

1. **Theming**: swap the active mode on the `Theme` collection to re-skin everything. Never hardcode a primitive color; always consume a `Theme` token.
2. **Primary brand color** resolves per theme: Malibu (cyan), Azure (blue), Neutral (gray), or Evergreen (green).
3. **Responsive typography and spacing** are built into their collections via Desktop and Mobile modes; switch mode at the breakpoint boundary (no separate mobile classes needed).
4. **Scope hygiene**: radius tokens are scoped to `CORNER_RADIUS`, stroke widths to `STROKE_FLOAT`, font sizes to `FONT_SIZE`, widths to `WIDTH_HEIGHT`, paddings to `GAP`. Color tokens are on `ALL_SCOPES`.
5. **Shadows** stack two `DROP_SHADOW` layers for small/medium/large elevations to give a crisper top edge and softer penumbra.
