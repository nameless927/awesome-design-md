---
version: "1.0"
status: "Approved as the default for all of the owner's work."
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

office:              # points, for the slide and memo templates
  slide:   { size: 13.33 x 7.5in, margin: 0.7in, cover: 44pt light, title: 28pt light, body: 16pt, table and chart: 14pt, source: 12pt }
  memo:    { size: A4, margin: 1in, title: 22pt light, heading: 11pt medium, body: 11pt, table and note: 9.5pt }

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

# Design kit

Professional, clean, minimalist. **If a mark carries no information, remove it.**

## 1. Always

1. The page is pure white (#FFFFFF). Never cream. Dark is an option, never the default.
2. Navy leads. One typeface, IBM Plex Sans. Square corners, thin rules, no shadows, no boxes around figures.
3. Titles state the finding, not the topic.
4. Any result below zero is maroon and keeps its minus sign.
5. Every figure has a unit and a date. Every status has an icon and a word.
6. Spacing is snug: use the values in `spacing`, not larger ones.

## 2. Colour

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

## 3. Negative results

| Case | Colour |
|---|---|
| Negative figure, label, bar, point or dot | Maroon |
| Earlier or secondary negative bars | Lighter maroon bar, maroon label |
| Positive result | Charcoal figure, navy bar, gold dot |
| Limit, input or scenario, such as a −60m limit or a −100 bp shock | Neutral. It is a setting, not a result. |
| Breach, and the real-money bar | Maroon |

Colour follows the sign, not a judgement. A negative repricing gap is not always bad, and a ratio can be weak while positive. Status says whether something needs action.

## 4. Type and layout

- The larger the text, the lighter it is.
- Nothing on screen is smaller than 14px.
- Sentence case everywhere. No tracked capitals.
- Text runs up to 66 characters a line. Content is up to 1072px wide.
- Leave 72px between page sections, less on phones. Add space before you add a line, and a line before you add a box.
- Below 768px, everything stacks into one column.


On slides and memos, use the point sizes in `office`. The 14px minimum applies to screens.

## 5. The measured axis

One line, one limit, one marker, gold for a positive result and maroon for a negative one. Limits share a scale of 0 to 120% used, so the limit line runs straight down the table. For a minimum ratio such as LCR or NSFR, limit used is the minimum divided by the actual.

| Surface | Use |
|---|---|
| CV and site | Career timeline, once |
| Dashboard | Every limit |
| Slides and memos | Only if the finding is about position |

Set the watch trigger for each metric. The sample NSFR uses 105%.

## 6. Wordmark

- The name is held outside this repository, because the repository is public.
- On white, the name is medium weight in navy. Letters after it are regular weight in slate blue, at the same size.
- On navy, the name is cream and the letters are taupe.
- The monogram, white initials on a navy square, is for small square spaces.
- Clear space is at least the height of the capitals. The full version is never narrower than 120px.
- No gold, outline, shadow or stretching.

## 7. Surfaces

| Surface | Structure |
|---|---|
| CV and site | Proposition, one action, timeline, three proof figures |
| Slides | Finding as title, one chart or table, source, page number. Navy only on the title slide. |
| Dashboard | Account bar, headline, limits table, one chart |
| Memo | Conclusion, options, reason, decision requested, known and assumed |

**Paper and real-money accounts must never look alike.** This is the one place where the kit is deliberately loud.

## 8. Before you finish

1. Is there one filled button at most?
2. Does the title state a finding?
3. Does every figure have a unit and a date?
4. Is every negative result maroon, with its sign?
5. Does any figure appear twice?
6. Can a box, line or colour go without losing meaning?

## 9. Sources and limits

- **From the owner:** Navy Elegance colours, white page, maroon negatives, snug spacing, IBM Plex Sans.
- **From the reference analysis:** light large headlines, square corners, no shadows, one action colour. Left out on purpose: electric blue, the reference's navy (#051C2C), McKinsey Sans and the circular arrow.
- **Not checked:** the reference against McKinsey's live site, the full getdesign.md licence, trademark availability of the name, and professional-body rules on using their letters in a logo.
