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

<!-- impeccable:design-map -->
Name: Dr. Jetski Studios
Colors: primary: workshop-ember #ee7135; secondary: wake-gray #707782; neutral: charcoal #101114; neutral: charcoal-deep #131519; neutral: charcoal-raised #191b1f; neutral: text-primary #f4f4f2 (+2 more in the sidecar)
Fonts: Bricolage Grotesque Variable (display, title); Inter Variable (body, label)
Spacing: xs 0.5rem, sm 0.75rem, md 1rem, lg 1.25rem, xl 1.5rem, section 2.5rem
Radius: focus 4px, media 8px, surface 14px, pill 999px
North Star: "Night Workshop"
Rules:
- The Night Workshop Rule. Keep the interface quiet enough that each project remains the brightest object in the room.
- The Ember Ration Rule. Workshop Ember marks identity, action, or state; it is not general decoration.
- The Product Color Rule. Project colors stay on project-detail pages.
- The Two-Voice Rule. Use Bricolage for identity and hierarchy; use Inter for reading and operation.
- The Layer Before Shadow Rule. Establish hierarchy with surface tone, overlap, scale, and border before adding shadow.
- The Media Leads Rule. Controls explain and expose the project; they never become the primary visual event.
Elevation:
- Selected media: A soft downward shadow (0 18px 34px rgb(0 0 0 / 0.4)) anchors the active gallery item.
- Neighbor media: A quieter downward shadow (0 12px 24px rgb(0 0 0 / 0.34)) keeps layered previews legible without competing.
- Paired previews: A compact soft shadow may separate framed phone media from its neutral background.
Don't:
- Don't add generic SaaS gloss, glass effects, decorative gradients, or dashboard ornament.
- Don't invent store, source, or download actions without a real destination.
- Don't flatten the asymmetrical project catalogue into equal-height cards or forced rows.
- Don't duplicate explanations in labels, captions, and surrounding copy when one clear element is enough.
Do:
- Do preserve ordinary navigation and useful static content before adding interaction.
- Do use authored project colors only where they remain contrast-safe and project-specific.
- Do preserve natural media proportions and the editorial reading order at every breakpoint.
- Do reserve strong color and motion for meaningful state, identity, and product demonstration.
Map: .impeccable/design-history.md
Map: PROJECT-ASSETS.md
Map: DOWNLOADS.md
Map: PLAN.md
Full: .impeccable/design-full.md (read a section when you need its detail)
