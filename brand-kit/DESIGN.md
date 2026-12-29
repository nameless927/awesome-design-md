---
version: "0.1-draft"
status: "For review. Nothing has been implemented from this file yet."
name: "Your Name (placeholder)"
description: "A personal brand and design kit for finance work: large light headlines, square flat surfaces, one teal action colour, copper used only as a marker, and a measured axis as the signature device."
basedOn:
  - "The owner's own published pages (CV, strategy book, app redesign brief, audit report)"
  - "McKinsey Analysis, analyzedBy getdesign.md, https://getdesign.md/design-md/mckinsey"
referenceLicense: "getdesign.md License, https://getdesign.md/license"
# The reference is a third-party analysis and is not affiliated with McKinsey.
# This kit is independent. It uses no McKinsey name, typeface, brand colour or signature mark.

colors:            # light value, then dark value
  primary:         ["#0F5551", "#4FBFAB"]
  primary-pressed: ["#0A3F3C", "#7AD3C3"]
  on-primary:      ["#FFFFFF", "#0A2624"]
  primary-tint:    ["#E9F1EF", "#12302D"]
  deep:            ["#0A2624", "#0A2624"]
  on-deep:         ["#FFFFFF", "#FFFFFF"]
  on-deep-muted:   ["#A7B8B3", "#A7B8B3"]
  marker:          ["#C26A2F", "#E08A4E"]
  label:           ["#A85620", "#E08A4E"]
  ink:             ["#20302E", "#E9EDE9"]
  muted:           ["#5F6F6B", "#A7B2AC"]
  canvas:          ["#FFFFFF", "#0E1716"]
  surface:         ["#FFFFFF", "#162221"]
  canvas-soft:     ["#F6F7F6", "#162221"]
  hairline:        ["#DFE5E3", "#2B3A38"]
  control-border:  ["#7F8D89", "#6F7F7A"]
  watch:           ["#8A6410", "#E0AC4B"]
  watch-tint:      ["#FBF1DC", "#2B2614"]
  breach:          ["#A3312A", "#F08A7E"]
  on-breach:       ["#FFFFFF", "#0A2624"]
  chart-1:         ["#00897B", "#1FA694"]
  chart-2:         ["#C26A2F", "#D0763A"]
  chart-3:         ["#3A6BC8", "#4F86E0"]
  chart-4:         ["#A64F8C", "#C766A8"]

typography:
  families:
    sans: '"IBM Plex Sans", "Helvetica Neue", Arial, sans-serif'
    mono: '"IBM Plex Mono", ui-monospace, Consolas, monospace'
  display-xl: { family: sans, size: 72px, weight: 300, lineHeight: 76px, letterSpacing: -0.01em }
  display:    { family: sans, size: 52px, weight: 300, lineHeight: 58px, letterSpacing: -0.01em }
  display-md: { family: sans, size: 36px, weight: 300, lineHeight: 42px, letterSpacing: 0 }
  heading:    { family: sans, size: 22px, weight: 500, lineHeight: 30px, letterSpacing: 0 }
  body-lg:    { family: sans, size: 18px, weight: 400, lineHeight: 28px, letterSpacing: 0 }
  body:       { family: sans, size: 16px, weight: 400, lineHeight: 24px, letterSpacing: 0 }
  body-sm:    { family: sans, size: 14px, weight: 400, lineHeight: 20px, letterSpacing: 0 }
  label:      { family: sans, size: 14px, weight: 600, lineHeight: 20px, letterSpacing: 0 }
  button:     { family: sans, size: 16px, weight: 500, lineHeight: 24px, letterSpacing: 0 }
  figure-lg:  { family: sans, size: 44px, weight: 300, lineHeight: 48px, letterSpacing: -0.01em }
  figure:     { family: mono, size: 14px, weight: 400, lineHeight: 20px, features: tabular-nums }

rounded: { none: 0px, full: 9999px }   # full is for data points and radio buttons only
spacing: { xxs: 4px, xs: 8px, sm: 16px, md: 24px, lg: 32px, xl: 40px, xxl: 48px, section: 64px, section-lg: 80px }
borders: { hairline: 1px, rule: 2px, focus: 3px }

components:
  button-primary:     { background: primary, text: on-primary, type: button, padding: 10px 24px, minHeight: 44px, radius: none, pressed: primary-pressed }
  button-secondary:   { background: surface, text: primary, border: primary, type: button, padding: 10px 24px, minHeight: 44px, radius: none }
  button-on-deep:     { background: on-deep, text: deep, type: button, padding: 10px 24px, minHeight: 44px, radius: none }
  input:              { background: surface, text: ink, border: control-border, type: body, padding: 10px 16px, minHeight: 44px, radius: none }
  datum-axis:         { line: control-border, tick: control-border, marker: marker, value: figure }
  kpi:                { background: surface, border: hairline, padding: 24px, label: body-sm, value: figure-lg, axis: datum-axis }
  data-table:         { header: label, headerText: muted, row: body-sm, number: figure, rowBorder: hairline, cellPadding: 10px 16px 10px 0 }
  status-within:      { background: none, text: ink, icon: check }
  status-watch:       { background: watch-tint, text: watch, border: watch, icon: triangle }
  status-breach:      { background: breach, text: on-breach, icon: cross }
  account-bar-paper:  { background: canvas-soft, text: ink, border: control-border, borderStyle: dashed }
  account-bar-real:   { background: breach, text: on-breach }
  deep-band:          { background: deep, text: on-deep, padding: 32px to 64px }
  slide:              { ratio: 16:9, background: canvas, title: display-md, footer: datum-axis }
  memo:               { background: canvas, maxWidth: 720px, topBorder: rule ink, title: display-md }
---

# Personal design kit

## 1. Summary

| Step | Content |
|---|---|
| Situation | Your pages already share habits: white ground, light theme first, teal and copper on the CV, IBM Plex, ruled tables, colour that carries meaning. |
| Complication | Each page applies them differently. Corner radii run from 0 to 22px, and at least five display typefaces appear across seven pages. The McKinsey reference is disciplined, but it is another firm's identity. |
| Question | How can you gain the reference's authority and still look like yourself? |
| Answer | Take its **structure** (light large type, square corners, flat depth, one action colour, 8px spacing). Keep your **identity** (teal, copper, Plex, meaning-led colour, the measured axis). |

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

## 3. What was merged

| Decision | Your pages | Reference | This kit | Source |
|---|---|---|---|---|
| Headline weight | 500 to 900 | 300 | 300 | Reference |
| Headline typeface | Plex Sans on the CV | McKinsey Sans (proprietary) | Plex Sans | Yours |
| Action colour | Teal #0F5551 | Blue #2251FF | Teal #0F5551 | Yours |
| Dark band | Teal #0F5551 | Navy #051C2C | Deep teal #0A2624 | New |
| Accent | Copper for text and marks | None in page chrome | Copper for marks; darker copper for labels | Yours, corrected |
| Corners | 0 to 22px | 0px, except 2px tags and the round icon button | 0px | Reference |
| Depth | Shadows on some pages | Flat | Flat | Reference |
| Body weight | 400 | 300 | 400 | Yours |
| Small labels | Tracked capitals in mono | Bold 14px, 0.02em tracking | Semibold 14px, sentence case | New |
| Figures | Plex Mono | Not specified | Mono in tables, light sans when large | Both |
| Signature device | Measured axis | Black circular arrow | Measured axis | Yours |
| Dark theme | Yes | Not defined | Yes | Yours |

## 4. Colour

**One rule: each colour has one job.**

| Role | Token | Use | Never |
|---|---|---|---|
| Action | `primary` | Buttons, links, selected state | Decoration, status |
| Marker | `marker` | The axis marker, timeline points. Its light value is shared with `chart-2`. | Text, status |
| Small label | `label` | 14px section labels | Long text |
| Anchor | `deep` | Title slide, contact band, footer | More than two bands a page |
| Neutral | `ink`, `muted`, `hairline`, `control-border` | Text, rules, inputs | |
| Exception | `watch`, `breach` | Status. `breach` also fills the real-money account bar. | Chart series |
| Data | `chart-1` to `chart-4` | Series, in this order. In a signed chart, `chart-1` is positive and `chart-2` negative. | Page chrome |

**Passing is quiet.** A metric within its limit shows ink text and a tick. Only exceptions take colour. This also keeps a green "pass" from being confused with the teal action colour.

Contrast against the stated ground (WCAG 2.1 AA asks for 4.5:1 for small text and 3:1 for controls and large text):

| Pair | Light | Dark |
|---|---|---|
| `ink` on `canvas` | 13.78 | 15.40 |
| `primary` on `canvas` | 8.61 | 8.13 |
| `on-primary` on `primary` | 8.61 | 7.12 |
| `muted` on `canvas` | 5.29 | 8.33 |
| `label` on `canvas` | 5.23 | 6.87 |
| `marker` on `canvas` (graphics only) | 3.89 | 6.87 |
| `watch` on `watch-tint` | 4.79 | 7.32 |
| `on-breach` on `breach` | 6.93 | 6.57 |
| `control-border` on `surface` | 3.46 | 3.89 |

**Correction to your CV:** its small copper labels use #C26A2F on white, which gives 3.89:1 and misses AA. Its faint grey #8A968F gives 3.07:1. This kit replaces them with `label` and `muted`.

The chart series passed a colour-blind separation check in both themes. With two or more series, still add a legend or direct labels.

## 5. Typography

- The larger the text, the lighter it gets: 300 for display, 500 for headings, 600 for small labels.
- Body text is 400, not the reference's 300. Light text at 16px is hard to read in dense finance documents and in print.
- Tables and dates use Plex Mono with aligned figures. A single large figure uses Plex Sans Light.
- Text on screen is never below 13px.
- Both families are free under the SIL Open Font License.

## 6. Layout, shape and depth

- 8px spacing scale. 64px between page sections, 24px inside panels, 10px above and below table text.
- Content width up to 1216px. Long text stays under 70 characters a line.
- All chrome is square. Circles are for data points and radio buttons only.
- No shadows and no gradients. Separate surfaces with a hairline, a soft ground or a deep band.
- Below 768px, everything stacks into one column and `display` drops to 36px.

## 7. Signature device: the measured axis

A thin ruled line with regular ticks and one copper marker. The marker always encodes something real.

| Surface | What the marker shows |
|---|---|
| CV and site | The present, on a career timeline |
| Slides | Position in the deck |
| Dashboard | The metric against its limit |
| Memo | Progress towards the decision date |

It takes the role that the circular arrow plays in the reference. That arrow is described there as McKinsey's signature mark, so this kit leaves it out.

## 8. Surfaces

| Surface | Structure |
|---|---|
| CV and site | Name and proposition in `display`, one action, axis timeline, three proof figures, deep contact band |
| Slides and reports | Title states the finding. One chart per slide. Source line and axis at the foot. SCQA page for complex cases |
| Dashboards | Account bar first, then limits on axes, then one chart, then the dense table |
| Documents | Conclusion first, decision requested, figures table, known and assumed |

**Paper and real-money accounts must never look alike.** Paper uses a dashed neutral bar. Real money uses a solid breach-red bar. Both carry words as well as colour.

## 9. Do and do not

| Do | Do not |
|---|---|
| State the finding in the title | Use a topic as a title ("NII overview") |
| Give every status a word and an icon | Rely on colour alone |
| Use one primary button per view | Fill panels with teal for decoration |
| Name the unit and date of every figure | Print a copper number because it looks good |
| Keep corners square | Mix rounded and square panels |

## 10. Accessibility

- 44px minimum target for buttons and inputs.
- Focus shows a 3px `primary` outline with a 2px offset; on `deep` it is white.
- Respect the reduced-motion setting. The kit needs no animation.
- Charts have a text summary and the values in a table or tooltip.

## 11. Issues found in the reference file

| Issue | Handling here |
|---|---|
| It says the primary button clears 44px. Its own values give 8 + 24 + 8 = 40px. | Padding raised to 10px, minimum height 44px |
| It bans shadows, yet its example modal and toast ask for them. | No shadows anywhere |
| It defines no dark theme or focus state. | Both defined |
| It covers two pages of a website, not slides, dashboards or documents. | Section 8 is new work |

## 12. Known, assumed, and what would change this

| Type | Statement |
|---|---|
| Known | Your four answers: teal and copper, Plex Sans Light, all four uses, name left open |
| Known | Contrast figures are calculated, and the chart colours were tested |
| Assumed | The reference describes McKinsey's site accurately. It was not checked against the live site. |
| Assumed | Square corners suit you, although your CV is rounded |
| Not checked | The full getdesign.md licence terms. Read them before you publish or sell anything that includes the reference file itself. |
| Not checked | Trademark availability of any future brand name |
| Would change it | A preference for a warmer or rounder feel, or an employer template that must take priority |

## 13. After approval

1. Confirm the name and draw the wordmark.
2. Turn the tokens into a shared style file and a design-system page.
3. Build the slide and memo templates.
4. Move the CV first, then the trading tools, comparing each page before and after.
