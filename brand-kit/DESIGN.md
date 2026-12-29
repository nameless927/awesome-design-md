---
version: "0.2-draft"
status: "For review. Nothing has been implemented from this file yet."
name: "Your Name (placeholder)"
description: "A minimalist personal design kit for finance work: white space, thin rules, light headlines, one typeface, one teal, and copper used only to mark a position."
basedOn:
  - "The owner's own published pages (CV, strategy book, app redesign brief, audit report)"
  - "McKinsey Analysis, analyzedBy getdesign.md, https://getdesign.md/design-md/mckinsey"
referenceLicense: "getdesign.md License, https://getdesign.md/license"
# The reference is a third-party analysis and is not affiliated with McKinsey.
# This kit is independent. It uses no McKinsey name, typeface, brand colour or signature mark.

colors:            # light value, then dark value
  # everyday six
  ink:             ["#20302E", "#E9EDE9"]
  muted:           ["#5F6F6B", "#A7B2AC"]
  rule:            ["#DFE5E3", "#2B3A38"]
  canvas:          ["#FFFFFF", "#0E1716"]
  teal:            ["#0F5551", "#4FBFAB"]
  copper:          ["#C26A2F", "#E08A4E"]
  # support, used only where named
  teal-pressed:    ["#0A3F3C", "#7AD3C3"]
  on-teal:         ["#FFFFFF", "#0A2624"]
  control:         ["#7F8D89", "#6F7F7A"]   # input line, axis line, context bars
  watch:           ["#8A6410", "#E0AC4B"]
  breach:          ["#A3312A", "#F08A7E"]
  on-breach:       ["#FFFFFF", "#0A2624"]
  deep:            ["#0A2624", "#0A2624"]   # title slide only
  on-deep:         ["#FFFFFF", "#FFFFFF"]
  # extra series, only when a chart compares three or more things
  series-2:        ["#C26A2F", "#D0763A"]
  series-3:        ["#3A6BC8", "#4F86E0"]
  series-4:        ["#A64F8C", "#C766A8"]

typography:
  family: '"IBM Plex Sans", "Helvetica Neue", Arial, sans-serif'
  display: { size: 48px, weight: 300, lineHeight: 1.12, letterSpacing: -0.01em, phone: 34px }
  title:   { size: 32px, weight: 300, lineHeight: 1.22, phone: 26px }   # also large figures
  heading: { size: 20px, weight: 500, lineHeight: 28px }
  body:    { size: 16px, weight: 400, lineHeight: 24px }                # weight 500 on buttons and labels
  small:   { size: 14px, weight: 400, lineHeight: 20px }                # tables, sources, units

rounded: 0px        # circles only for axis markers
shadows: none
spacing: [4px, 8px, 16px, 24px, 32px, 56px, 72px, 96px]
borders: { rule: 1px, selected: 2px, focus: 3px }

components:
  button:       { background: teal, text: on-teal, padding: 10px 24px, minHeight: 44px, pressed: teal-pressed }
  link-action:  { text: teal, underline: 1px, minHeight: 44px, pressed: teal-pressed }
  input:        { border: bottom 1px control, background: none, text: ink, minHeight: 44px }
  tab:          { text: muted, selected: ink with a 2px teal underline }
  table:        { header: small muted, cell: small, value: weight 500, border: bottom 1px rule, padding: 14px 24px 14px 0 }
  axis:         { line: 1px rule, limit: 1px ink, marker: 11px copper }
  status:       { within: tick in ink, watch: triangle in watch, breach: cross in breach, word: always }
  account-bar:  { paper: 1px dashed control below, real: solid breach fill with on-breach text }
  chart:        { focus: teal, context: control, label: small, baseline: 1px control }
  title-slide:  { background: deep, text: on-deep }
  memo:         { maxWidth: 680px }
---

# Personal design kit

Professional, clean, minimalist. **If a mark carries no information, remove it.**

## 1. What changed in 0.2

| Element | 0.1 | 0.2 | Reason |
|---|---|---|---|
| Panels | Bordered boxes on grey | Thin rules on white | White space already separates them |
| Dashboard | Three cards repeated in a table | One table with the axis inside | Each figure appears once, on a shared limit line |
| Copper | Labels, markers, charts | Position markers | One meaning |
| Status | Filled or outlined tags | Icon and word | Clear without colour |
| Charts | Two colours | One, with grey for context | Emphasis follows the headline |
| Measured axis | Every surface, with ticks | Only where position matters | Repetition turns it into decoration |
| Dark band | Title slide and contact band | Title slide | One strong moment |
| Buttons | Filled and outlined | One filled, others are links | The main action is obvious |
| Typeface | Plex Sans and Plex Mono | Plex Sans | Its digits already have equal widths, so columns align |
| Colour tokens | 24 | 17, of which 6 are everyday | |
| Text styles | 11 | 5 | |

## 2. Your preferences, with the evidence

These are inferred from seven of your published pages, read in part (mainly their style code). An assistant probably wrote much of that code, so a repeated choice is evidence of what you accepted, not proof of what you prefer.

| Preference | Evidence | Confidence |
|---|---|---|
| White page, light theme first | All seven pages use a white light-theme ground. The app brief specified bone paper (#F0EBDC), yet the brief itself and the book both ship on white. | High |
| Teal and copper | Live CV; confirmed by you for this kit | Confirmed |
| IBM Plex Sans headlines | Live CV replaced the serif shown in its mock-up; confirmed by you | Confirmed |
| IBM Plex Mono for figures | Five of the seven pages. The two December pages use Inter instead. | High |
| Colour as classification | App brief, principle 1: "Colour is classification, not mood" | High |
| Position on a measured axis | App brief, principle 2 | High |
| Flat, ruled, square surfaces | Book, app brief and both December pages. The CV and risk desk still use rounded cards and shadows. | Medium |
| Conclusion first, then evidence | December pages and your stated SCQA preference | High |

## 3. Where each decision came from

| From your pages | From the reference | New |
|---|---|---|
| Teal, copper, Plex Sans, white page, colour with meaning, measured axis, dark theme, 400 body weight | Light large headlines, square corners, no shadows, one action colour, 8px-based spacing | Deep teal title slide, shared limit line, quiet status, underlined inputs |

Left out on purpose: electric blue, navy, McKinsey Sans and the black circular arrow, which the reference describes as McKinsey's signature mark.

## 4. Colour

| Colour | Means | Never |
|---|---|---|
| Teal | Action, or the point being made in a chart | Decoration, status |
| Copper | "You are here" on an axis | Text, buttons, status |
| Watch and breach | An exception. Breach also fills the real-money bar. | Chart series |
| Deep | The title slide | Anywhere else |

`series-2` shares copper's light value, so do not put an axis marker inside a chart that uses it.

| Contrast (4.5 needed for small text, 3.0 for graphics) | Light | Dark |
|---|---|---|
| Ink on canvas | 13.78 | 15.40 |
| Muted on canvas | 5.29 | 8.33 |
| Teal on canvas | 8.61 | 8.13 |
| On-teal on teal | 8.61 | 7.12 |
| Watch on canvas | 5.37 | 8.82 |
| Breach on canvas | 6.93 | 7.50 |
| On-breach on breach | 6.93 | 6.57 |
| Copper on canvas, graphics only | 3.89 | 6.87 |
| Control on canvas, graphics only | 3.46 | 4.33 |

**For your CV:** its small copper labels (3.89) and faint grey text (#8A968F, 3.07) miss the 4.5 minimum. Use ink or muted instead.

## 5. Type and layout

- The larger the text, the lighter it is.
- Nothing on screen is smaller than 14px.
- Sentence case everywhere. No tracked capitals.
- Text runs up to 66 characters a line. Content is up to 1072px wide.
- Leave 96px between page sections, less on phones. Add space before you add a line, and a line before you add a box.
- Below 768px, everything stacks into one column.

## 6. The measured axis

One line, one limit, one copper marker. Limits share a scale of 0 to 120% used, so the limit line runs straight down the table. For a minimum ratio such as LCR or NSFR, limit used is the minimum divided by the actual.

| Surface | Use |
|---|---|
| CV and site | Career timeline, once |
| Dashboard | Every limit |
| Slides and memos | Only if the finding is about position |

Set the watch trigger for each metric. The sample NSFR uses 105%.

## 7. Surfaces

| Surface | Structure |
|---|---|
| CV and site | Proposition, one action, timeline, three proof figures |
| Slides | The title states the finding. One chart. Source and page number only. |
| Dashboard | Account bar, headline, limits table, one chart |
| Memo | Conclusion, options, decision requested, known and assumed |

**Paper and real-money accounts must never look alike.** This is the one place where the kit is deliberately loud.

## 8. Before you finish a page

1. Is there one filled button at most?
2. Does the title state a finding?
3. Does every figure have a unit and a date?
4. Does every status have an icon and a word?
5. Does any figure appear twice?
6. Can a box, line or colour go without losing meaning?

## 9. Known, assumed and open

| Type | Statement |
|---|---|
| Known | You chose teal and copper, Plex Sans Light and all four uses |
| Assumed | You accept square corners, since you asked to build on version 0.1 |
| Assumed | The reference describes McKinsey's site accurately. It was not checked against the live site. |
| Open | The brand name, and whether it is available as a trademark |
| Open | Dropping Plex Mono replaces an option you accepted earlier. It can return for table figures alone. |
| Not checked | The full getdesign.md licence terms. Read them before you publish or sell anything that includes the reference file. |

## 10. After approval

1. Choose the name and draw the wordmark.
2. Turn the tokens into a shared style file and a design-system page.
3. Build the slide and memo templates.
4. Restyle the CV, then the trading tools.
