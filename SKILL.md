---
name: ui-design-basics
description: UI/UX fundamentals for building or polishing an interface. Use when designing a page, component, or card, restyling a UI, or reviewing one that "looks off" or "looks like a spreadsheet".
---

# UI design basics

Source: Kole Jain, "Every UI/UX Concept Explained in Under 10 Minutes" (https://youtu.be/EcbgbKtOELY).

## Steps

1. **Rank the content.** List every piece of information on the screen and order it by importance to the user. The ranking drives every later choice.
2. **Build the hierarchy** from that ranking with size, position, and color (see Hierarchy).
3. **Space and type it** (see Layout and Typography).
4. **Color it with purpose** (see Color, plus Dark mode if it applies).
5. **Add depth and controls** (see Depth, Icons and buttons).
6. **Wire the feedback**: every interactive element gets its full state set (see Feedback).
7. **Audit.** Walk every rule below against every component. Done when each rule is either applied or deliberately skipped with a stated reason.

## Signifiers

The UI tells the user what it affords, so no instructions are needed. A shared container says "these are related"; a filled container on one item says "selected, the others are toggleable"; grayed text says "inactive". Use pressed states, active nav highlights, hover states, and tooltips as signifiers.

## Hierarchy

- Hierarchy comes from **contrast**: big next to small, colorful next to neutral. Whatever differs from its surroundings draws the eye.
- Most important item: top, large, bold. Secondary details (time, date, location): below and smaller.
- A distinct value (like price) earns emphasis by being different: top, right-aligned, accent color.
- Use images wherever possible: a pop of color that makes scanning fast.
- Show relationships with visuals instead of words: an icon plus a connecting line for "from A to B".
- It is not an exact science. Several layouts can be right as long as the rules above hold.

## Layout

- Grids are guidelines. Custom landing pages often ignore them. Use them for structured, repeating content (galleries, blogs): 12 columns desktop, 8 tablet, 4 mobile.
- **Whitespace** matters more than grids. Let things breathe: a default gap (e.g. 32px) between items, tighter gaps for elements that belong together (announcement + headline, headline + subtext). Grouping by proximity is hierarchy too.
- Use a **4-point grid**: every spacing value a multiple of 4, so values always halve cleanly and stay consistent.

## Typography

- One sans-serif font per design. Pick it fast and move on.
- Large headings: letter spacing -2% to -3%, line height 110% to 120%. This tightening makes big text look professional instantly.
- Landing pages and websites: at most 6 font sizes, wide range allowed.
- Dashboards: dense information, so the range shrinks; headings rarely exceed 24px.
- Pull inspiration from real shipped designs (curated galleries like Mobbin) when a section is stuck.

## Color

- Start with one primary (brand) color. Lighten it for backgrounds, darken it for text. That is the start of a **color ramp**, which feeds chips, states, and charts.
- Let color find its purpose: announcement bars, input focus states, a "new" chip.
- **Semantic colors** carry meaning: blue = trust, red = danger/urgency, yellow = warning, green = success.
- Every color earns a purpose; decoration alone is not one.

### Dark mode

- Lower border contrast; light borders glare.
- Shadows barely read, so create depth with lighter cards on a darker background.
- Dim chip saturation and brightness; flip chip and text colors to keep hierarchy.
- Backgrounds can be deep purple, red, or green, not only navy or gray.

## Depth

- Light mode shadows: lower opacity, higher blur than feels natural.
- Strength scales with elevation: cards get subtle shadows, popovers and overlapping content get stronger ones.
- Combine inner and outer shadows for tactile, raised buttons.
- Test: the shadow should never be the first thing you notice.

## Icons and buttons

- Size icons to the font's line height (24px line height = 24px icon), then tighten the text beside them.
- Sidebar links are **ghost buttons**: no background until hover. The same component centered becomes a standalone secondary button, often paired with a primary CTA.
- Button padding: horizontal padding double the vertical.

## Feedback

Every user action gets a response.

- Buttons: default, hover, active/pressed, disabled. Add loading (spinner) when the action is async.
- Inputs: focus, error (red border + message), and warning for optional issues.
- System: spinners while fetching, success messages on completion.
- **Micro interactions** confirm the result, not just the click: a copy button that slides up a "Copied" chip. They range from practical to playful.

## Overlays

Text over an image needs a readable background that still shows the image. Use a linear gradient that fades from the image into a solid text area; optionally add a progressive blur over the gradient for a modern look. A flat full-screen overlay works but dulls the image.
