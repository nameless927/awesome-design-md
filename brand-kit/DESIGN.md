---
version: "0.6-draft"
status: "For review. Nothing has been implemented from this file yet."
name: "Your Name (placeholder)"
description: "A minimalist personal design kit for finance work: white space, thin rules, light headlines, one typeface, navy as the lead colour, and antique gold used only to mark a position."
basedOn:
  - "Navy Elegance palette, Donia Design Studios (colour values, from a picture the owner supplied)"
  - "The owner's own published pages (CV, strategy book, app redesign brief, audit report)"
  - "McKinsey Analysis, analyzedBy getdesign.md, https://getdesign.md/design-md/mckinsey"
referenceLicense: "getdesign.md License, https://getdesign.md/license"
# The reference is a third-party analysis and is not affiliated with McKinsey.
# This kit is independent. It uses no McKinsey name, typeface, brand colour or signature mark.

colors:            # light value, then dark value. Light is the default.
  # Navy Elegance, the seven named colours
  navy:            ["#0F2A44", "#A9BCD2"]   # actions, headlines, chart focus
  slate-blue:      ["#3D5570", "#B7A997"]   # secondary text, pressed button in light
  blue-gray:       ["#7A8CA3", "#7A8CA3"]   # context bars, input line, axis baseline
  warm-cream:      ["#F2EDE5", "#F2EDE5"]   # text on navy; never a page ground
  taupe:           ["#B7A997", "#7A8CA3"]   # table header rule
  antique-gold:    ["#B08A44", "#C9A35C"]   # position marker
  charcoal:        ["#2A2D31", "#F2EDE5"]   # body text
  # support, added for this kit
  canvas:          ["#FFFFFF", "#0A1B2D"]
  heading:         ["#0F2A44", "#F2EDE5"]
  rule:            ["#DFD8D0", "#25384D"]   # light value is taupe at 45% on white
  navy-pressed:    ["#3D5570", "#C9D5E3"]
  on-navy:         ["#FFFFFF", "#0A1B2D"]
  watch:           ["#9A4F00", "#F0A35E"]
  maroon:          ["#98203A", "#E8607A"]   # negative results, breach, real-money bar
  maroon-context:  ["#B96677", "#B04A60"]   # earlier negative bars in a series; never text
  on-maroon:       ["#FFFFFF", "#0A1B2D"]
  title-slide:     ["#0F2A44", "#0F2A44"]
  # only when a chart compares two or three separate series
  series-1:        ["#2F62A3", "#4F86E0"]
  series-2:        ["#AE8330", "#B08A2F"]
  series-3:        ["#A04E8C", "#C766A8"]

typography:
  family: '"IBM Plex Sans", "Helvetica Neue", Arial, sans-serif'
  display: { size: 48px, weight: 300, lineHeight: 1.12, letterSpacing: -0.01em, phone: 34px }
  title:   { size: 32px, weight: 300, lineHeight: 1.18, phone: 26px }   # also large figures
  heading: { size: 20px, weight: 500, lineHeight: 28px }
  body:    { size: 16px, weight: 400, lineHeight: 23px }                # weight 500 on buttons and labels
  small:   { size: 14px, weight: 400, lineHeight: 20px }                # tables, sources, units

rounded: 0px        # circles only for axis markers
shadows: none
spacing: { row: 10px, small: 12px, paragraph: 16px, group: 24px, block: 40px, major: 52px, section: 72px }
borders: { rule: 1px, selected: 2px, focus: 3px }

components:
  button:       { background: navy, text: on-navy, padding: 10px 24px, minHeight: 44px, pressed: navy-pressed }
  link-action:  { text: navy, underline: 1px, minHeight: 44px, pressed: navy-pressed }
  input:        { border: bottom 1px blue-gray, background: none, text: charcoal, minHeight: 44px }
  tab:          { text: slate-blue, selected: charcoal with a 2px navy underline }
  table:        { header: small slate-blue over a 1px taupe line, cell: small, value: weight 500, border: bottom 1px rule, padding: 10px 24px 10px 0 }
  axis:         { line: 1px rule, limit: 1px charcoal, marker: 11px antique-gold, or maroon for a negative result }
  status:       { within: tick in charcoal, watch: triangle in watch, breach: cross in maroon, word: always }
  account-bar:  { paper: 1px dashed blue-gray below, real: solid maroon fill with on-maroon text }
  chart:        { focus: navy, context: blue-gray, label: small, baseline: 1px blue-gray }
  negative:     { figure: maroon, label: maroon, bar: maroon, earlier bar: maroon-context, dot: maroon, sign: always }
  title-slide:  { background: title-slide, text: warm-cream }
  memo:         { maxWidth: 680px }
---

# Personal design kit

Professional, clean, minimalist. **If a mark carries no information, remove it.**

## 1. What changed in 0.6

- **Wordmark added.** The name is IBM Plex Sans Medium in navy. Letters after the name are Regular in slate blue, at the same size.
- **On navy**, the name is cream and the letters are taupe.
- **Monogram** for small square spaces: white initials on a navy square.
- Clear space on every side is at least the height of the capital letters. The full wordmark is never narrower than 120px.
- No gold, outline, shadow or stretched version.
- **Shared style file added:** `kit.css`. Add `class="kit"` to a page's body to use it.
- The name itself is not in this repository, because the repository is public.

### What changed in 0.5

Spacing only, about a quarter tighter. Text sizes, colours and 44px touch targets are unchanged.

| Gap | 0.4 | 0.5 |
|---|---|---|
| Between sections | 96px | 72px |
| Table row height | 49px | 41px |
| Around each page, top and bottom | Up to 72px | Up to 52px |
| Between blocks | 56 to 72px | 40 to 52px |
| Between paragraphs | 24px | 16px |
| Body line height | 24px | 23px |
| Slide chart height | 200px | 250px, because a slide has a fixed shape |

### What changed in 0.4

**Any result below zero is maroon**, in every form it takes: figure, label, bar, point or dot.

| Case | Colour |
|---|---|
| Negative figure, label, bar, point, dot | Maroon |
| Earlier negative bars, when the latest one is the message | Lighter maroon bar, maroon label |
| Positive result | Charcoal figure, navy bar, gold dot |
| Limit, input or scenario, such as a −60m limit or a −100 bp shock | Neutral. It is a setting, not a result. |
| Breach, and the real-money bar | Maroon. This replaces the brighter red, so the kit has one red. |

- **Always write the minus sign.** Show a loss as −62, not 62, in tables and charts. Colour never works alone.
- **Colour follows the sign, not a judgement.** A negative repricing gap is not always bad, and an NSFR of 103% can be weak while positive. Status, with its icon and word, says whether something needs action.

### What changed in 0.3

Colour only. Layout, type and components stay as refined in 0.2.

| Role | 0.2 | 0.3 | Reason |
|---|---|---|---|
| Actions and charts | Teal #0F5551 | Navy #0F2A44 | Your chosen lead colour, and stronger on white |
| Headlines | Green-black | Navy | Ties titles to the brand colour |
| Body text | Green-black | Charcoal | Neutral for long text |
| Secondary text | Grey-green | Slate blue | Contrast 7.69 against 5.29 |
| Axis marker | Copper | Antique gold | Same job, softer tone |
| Dividers | Cool grey | Lightened taupe | A little warmth on white |
| Title slide | Deep teal | Navy with cream text | |
| Watch status | Amber | Burnt orange | Amber sat too close to gold |

The palette picture uses a cream page. This kit does not: **the ground is always pure white (#FFFFFF)**, and cream is kept for text on navy.

## 2. Your preferences, with the evidence

These are inferred from seven of your published pages, read in part (mainly their style code). An assistant probably wrote much of that code, so a repeated choice is evidence of what you accepted, not proof of what you prefer.

| Preference | Evidence | Confidence |
|---|---|---|
| White page, light theme first | All seven pages use a white light-theme ground. The app brief specified bone paper (#F0EBDC), yet the brief itself and the book both ship on white. | High |
| Navy Elegance palette on white | Your picture and instruction. It replaces the teal and copper of your live CV. | Confirmed |
| IBM Plex Sans headlines | Live CV replaced the serif shown in its mock-up; confirmed by you | Confirmed |
| IBM Plex Mono for figures | Five of the seven pages. The two December pages use Inter instead. | High |
| Colour as classification | App brief, principle 1: "Colour is classification, not mood" | High |
| Position on a measured axis | App brief, principle 2 | High |
| Flat, ruled, square surfaces | Book, app brief and both December pages. The CV and risk desk still use rounded cards and shadows. | Medium |
| Conclusion first, then evidence | December pages and your stated SCQA preference | High |

## 3. Where each decision came from

| From you | From the reference | New |
|---|---|---|
| Navy Elegance colours, white page, Plex Sans, colour with meaning, measured axis, dark theme, 400 body weight | Light large headlines, square corners, no shadows, one action colour, 8px-based spacing | Shared limit line, quiet status, underlined inputs, status colours, lightened taupe rule |

The reference also uses a dark navy (#051C2C). Yours is lighter and is paired with gold, not electric blue, so the two should not be confused.

Left out on purpose: electric blue, the reference's navy, McKinsey Sans and the black circular arrow, which the reference describes as McKinsey's signature mark.

## 4. Colour

| Colour | Means | Never |
|---|---|---|
| Navy | Action, headline, or the point being made in a chart | Large decorative fills, except the title slide |
| Slate blue | Secondary text | |
| Blue gray | Context bars, input lines | Small text |
| Antique gold | "You are here" on an axis, for a positive result | Text, buttons, status |
| Maroon | A negative result, a breach, or the real-money bar | Decoration, positive results |
| Taupe | Dividers | Text |
| Warm cream | Text on navy | A page or panel ground |
| Charcoal | Body text | |
| Watch | A result near its limit | Chart series |

`series-2` is close to gold, so do not put an axis marker inside a chart that uses it.

| Contrast (4.5 needed for small text, 3.0 for graphics) | Light | Dark |
|---|---|---|
| Navy on canvas | 14.63 | 8.95 |
| Charcoal on canvas | 13.83 | 14.92 |
| Slate blue on canvas | 7.69 | 7.57 |
| On-navy on navy | 14.63 | 8.95 |
| Cream on the navy title slide | 12.56 | 12.56 |
| Watch on canvas | 6.01 | 8.37 |
| Maroon on canvas | 8.07 | 5.29 |
| On-maroon on maroon | 8.07 | 5.29 |
| Maroon-context on canvas, graphics only | 4.02 | 3.31 |
| Blue gray on canvas, graphics only | 3.44 | 5.06 |
| Antique gold on canvas, graphics only | 3.20 | 7.35 |

## 5. Type and layout

- The larger the text, the lighter it is.
- Nothing on screen is smaller than 14px.
- Sentence case everywhere. No tracked capitals.
- Text runs up to 66 characters a line. Content is up to 1072px wide.
- Leave 72px between page sections, less on phones. Add space before you add a line, and a line before you add a box.
- Below 768px, everything stacks into one column.

## 6. The measured axis

One line, one limit, one marker, gold for a positive result and maroon for a negative one. Limits share a scale of 0 to 120% used, so the limit line runs straight down the table. For a minimum ratio such as LCR or NSFR, limit used is the minimum divided by the actual.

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
| Known | You chose Navy Elegance on a white ground, Plex Sans Light and all four uses |
| Known | The seven hex values are the ones printed on your picture. The printed colours look slightly different there, which is normal for a photo or screenshot. |
| Assumed | "Reduce teal" means remove it completely |
| Assumed | You accept square corners, since you asked to build on version 0.1 |
| Assumed | The reference describes McKinsey's site accurately. It was not checked against the live site. |
| Open | Whether your live CV should move from teal to navy too |
| Known | The brand name is chosen and held outside this public repository |
| Not checked | Trademark availability, and CFA Institute's current rules for using its letters in a wordmark |
| Open | Dropping Plex Mono replaces an option you accepted earlier. It can return for table figures alone. |
| Not checked | The full getdesign.md licence terms. Read them before you publish or sell anything that includes the reference file. |

## 10. After approval

1. Build the slide and memo templates.
2. Restyle the CV, then the trading tools.
