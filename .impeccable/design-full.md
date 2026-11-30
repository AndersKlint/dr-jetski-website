---
name: "Dr. Jetski Studios"
description: "A crisp, dark project catalogue for independent apps, audio tools, and developer utilities."
colors:
  charcoal: "#101114"
  charcoal-deep: "#131519"
  charcoal-raised: "#191b1f"
  text-primary: "#f4f4f2"
  text-secondary: "#a9adb5"
  workshop-ember: "#ee7135"
  wake-gray: "#707782"
  line: "#30343b"
typography:
  display:
    fontFamily: '"Bricolage Grotesque Variable", "Georgia", serif'
    fontSize: "clamp(2.25rem, 5vw, 3.5rem)"
    fontWeight: 750
    lineHeight: 1.06
    letterSpacing: "-0.035em"
  title:
    fontFamily: '"Bricolage Grotesque Variable", "Georgia", serif'
    fontSize: "2.1rem"
    fontWeight: 750
    lineHeight: 1.12
    letterSpacing: "-0.01em"
  body:
    fontFamily: '"Inter Variable", system-ui, sans-serif'
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: '"Inter Variable", system-ui, sans-serif'
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.035em"
rounded:
  focus: "4px"
  media: "8px"
  surface: "14px"
  pill: "999px"
spacing:
  xs: "0.5rem"
  sm: "0.75rem"
  md: "1rem"
  lg: "1.25rem"
  xl: "1.5rem"
  section: "2.5rem"
components:
  project-card:
    backgroundColor: "{colors.charcoal-raised}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.surface}"
    padding: "0 1.25rem 1.5rem"
  download-card:
    backgroundColor: "{colors.charcoal-raised}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.surface}"
    padding: "1rem 1.25rem"
  motion-control:
    backgroundColor: "transparent"
    textColor: "{colors.text-secondary}"
    rounded: "{rounded.pill}"
    padding: "0.4rem 0.9rem"
---

# Design System: Dr. Jetski Studios

## Overview

**Creative North Star: "Night Workshop"**

Dr. Jetski Studios feels like a focused independent workshop after dark: crisp, restrained, and slightly industrial, with finished software and real media receiving most of the attention. Neutral charcoal surfaces create a quiet stage; expressive display typography, the studio mark, and sparse wake-like movement carry the personality.

The system is tactile and confident without becoming glossy. Borders, layered media, deliberate focus rings, and small changes in scale provide physical feedback. Reject generic SaaS gloss—especially decorative gradients, glass effects, oversized pills, and dashboard ornament that competes with the projects.

**Key Characteristics:**

- High-contrast neutral surfaces with one warm studio accent.
- Media-first layouts with strong project titles and restrained supporting text.
- Asymmetric desktop composition that collapses into direct mobile reading order.
- Layered depth from tonal surfaces, borders, and selective soft shadows.
- Lightweight interaction that preserves static content and reduced-motion behavior.

**The Night Workshop Rule.** Keep the interface quiet enough that each project remains the brightest object in the room.

Detailed historical decisions and project-specific requirements are preserved in [.impeccable/design-history.md](.impeccable/design-history.md). Operational authoring belongs in [PROJECT-ASSETS.md](PROJECT-ASSETS.md), [DOWNLOADS.md](DOWNLOADS.md), and [PLAN.md](PLAN.md).

## Colors

The palette is a neutral dark workshop with near-white type, cool supporting grays, and a deliberately scarce warm accent.

### Primary

- **Workshop Ember:** Studio identity, links on hover, trial states, focus rings, and other moments requiring immediate attention.

### Secondary

- **Wake Gray:** Restrained linework and atmospheric details that connect the water-and-wake motif without becoming decoration.
- **Project Accent:** Project detail pages may replace the studio accent with an authored project color. Text uses a contrast-safe derivative where required.

### Neutral

- **Workshop Charcoal:** Default page canvas.
- **Deep Charcoal:** Subtle low surface variation.
- **Raised Charcoal:** Cards, inline code, and elevated content regions.
- **Near White:** Primary text and essential controls.
- **Cool Gray:** Secondary text, metadata, and quiet controls.
- **Workshop Line:** Borders and separators.

**The Ember Ration Rule.** Workshop Ember marks identity, action, or state; it is not general decoration.

**The Product Color Rule.** Project colors stay on project-detail pages. The homepage and studio shell remain neutral with Workshop Ember.

## Typography

**Display Font:** Bricolage Grotesque Variable, with Georgia as the character-preserving fallback.
**Body Font:** Inter Variable, with the system sans-serif stack as fallback.

**Character:** Bricolage gives headings compact, expressive authority while Inter keeps metadata, descriptions, and controls direct. The contrast supports a workshop identity without turning utility copy into branding.

### Hierarchy

- **Display:** Large project-page titles and feature headlines; tight tracking and a dense line height.
- **Title:** Project cards and strong content headings.
- **Body:** Descriptions, legal text, and details; paragraphs generally stay within 62 characters.
- **Label:** Metadata and maturity markers; compact, semibold, and uppercase only where the category benefits from scanning.

**The Two-Voice Rule.** Use Bricolage for identity and hierarchy; use Inter for reading and operation.

## Layout

The content shell is capped at 72rem with 1.25rem side padding. Homepage projects use an alternating two-column trail with generous vertical offsets, preserving editorial order in the DOM. At 46rem and below, the trail becomes one column with a consistent 1.5rem gap and no artificial offsets.

Project pages remain media-first. Gallery media preserves its authored aspect ratio, caps selected height at 60svh, and allows neighboring layers to create context without widening the reading measure. Explanatory content stays near 62ch; card grids use responsive `auto-fit` behavior rather than fixed breakpoint counts.

Spacing follows compact groups and generous section separation. Do not force equal heights onto naturally proportioned media or add containers solely to make the page look busier.

## Elevation & Depth

Depth is layered and subtle. Raised charcoal and neutral borders establish most hierarchy. Soft shadows are reserved for media that genuinely floats above neighboring layers; interactive cards rely on border changes and focus outlines instead of permanent shadow.

### Shadow Vocabulary

- **Selected media:** A soft downward shadow (`0 18px 34px rgb(0 0 0 / 0.4)`) anchors the active gallery item.
- **Neighbor media:** A quieter downward shadow (`0 12px 24px rgb(0 0 0 / 0.34)`) keeps layered previews legible without competing.
- **Paired previews:** A compact soft shadow may separate framed phone media from its neutral background.

**The Layer Before Shadow Rule.** Establish hierarchy with surface tone, overlap, scale, and border before adding shadow.

## Shapes

Surfaces use gently rounded 14px corners. Media inside layered galleries uses a tighter 8px radius and a geometry-neutral hairline edge. Focus treatment and inline code use compact 4px rounding. Fully rounded pills are reserved for small controls and status labels, not general containers.

Borders are thin and cool. The studio’s visual motion comes from staggered composition and layered media, not from arbitrary geometric decoration.

## Components

Components are tactile and confident: their state changes are obvious, but their resting presentation remains quiet.

### Project Cards

- **Shape:** Raised surface with 14px corners and a thin neutral border.
- **Hierarchy:** Media first, then title, optional feature caption, and compact metadata.
- **Hover / Focus:** Border contrast increases on hover; keyboard focus draws a 3px Workshop Ember outline around the entire card.
- **Behavior:** The title provides the semantic link while the whole card remains clickable. Embedded media controls remain independently operable.

### Motion Control

- **Shape:** Compact pill with transparent fill and a neutral border.
- **Default:** Cool-gray text keeps it subordinate to navigation.
- **Hover / Focus:** Workshop Ember colors both text and border; the global focus ring remains visible.
- **Behavior:** Render only when motion exists to control.

### Download Cards

- **Shape:** Raised surface with 14px corners, thin border, and compact padding.
- **Hierarchy:** Platform or format first, supporting metadata second, action aligned to the bottom when cards share a row.
- **Color:** Project accent belongs to actionable links; unavailable destinations remain plain and non-actionable.

### Navigation

- **Style:** Small, direct text links with quiet underlines.
- **Hover / Focus:** Hover strengthens the underline and uses Workshop Ember; focus uses the global 3px ring.
- **Content:** Keep project-page navigation limited to Back, About, and the motion control.

### Layered Gallery

- **Style:** Selected media stays fully opaque above scaled, faded neighbors. Round dots indicate bounded selection.
- **Motion:** Position, scale, and opacity use a short natural ease; reduced motion removes transitions and automatic playback.
- **Focus:** Neighbor controls retain visible keyboard focus without changing their depth order.

**The Media Leads Rule.** Controls explain and expose the project; they never become the primary visual event.

## Do's and Don'ts

### Do:

- **Do** preserve ordinary navigation and useful static content before adding interaction.
- **Do** use authored project colors only where they remain contrast-safe and project-specific.
- **Do** preserve natural media proportions and the editorial reading order at every breakpoint.
- **Do** reserve strong color and motion for meaningful state, identity, and product demonstration.

### Don't:

- **Don't** add generic SaaS gloss, glass effects, decorative gradients, or dashboard ornament.
- **Don't** invent store, source, or download actions without a real destination.
- **Don't** flatten the asymmetrical project catalogue into equal-height cards or forced rows.
- **Don't** duplicate explanations in labels, captions, and surrounding copy when one clear element is enough.
