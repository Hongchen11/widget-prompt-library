# More UI Widgets — 6 Additional Prompts

Six more widget prompts, reverse-engineered from the second half of the same
Threads showcase by felixleezd (GPT-6.3 Astra UI widgets). The original author
did not publish prompts; these are independently written from the visuals,
with credit to the original post. Same design language as
`nine-ui-widgets.md`: one card, one accent color, one gesture, free/open
tech only (vanilla CSS/JS, Web Audio, SVG, Canvas). Every prompt assumes the
shared prefix in `nine-ui-widgets.md` (self-contained HTML, ~360×360px card,
28px radius, inline SVG icons, `prefers-reduced-motion` support).

---

## 10. Quick Note — Capture Card

- **Purpose**: frictionless note capture; good for productivity and journaling products.
- **Visual analysis**: warm paper-like card, one large text area, a date stamp,
  and a single save action. The charm is restraint — it looks like a sticky
  note that grew up.
- **Key tech**: `contenteditable` or auto-growing textarea, localStorage,
  character count, subtle paper texture via CSS gradient noise.

```text
A "Quick note" capture widget: warm off-white paper card, small date label
top-left ("Mon, Dec 28"), a large borderless auto-growing textarea with the
placeholder "Capture a thought…", and one accent save button bottom-right.
Saved notes stack below as small timestamped rows; clicking one reloads it
for editing. Persist in localStorage. Accent: amber (#f59e0b). Keyboard:
Cmd/Ctrl+Enter saves. Empty state shows a single quiet line, no illustration.
```

- **Tunable**: accent color, max rows shown, tags row on/off.
- **Notes**: handle long text with internal scroll, never let the card grow
  past its frame; show a saved indicator instead of a toast.

## 11. Sound Lab — Tone Playground

- **Purpose**: playful audio toy; demonstrates real interactivity, not a mockup.
- **Visual analysis**: dark card, a row of glowing pads or a waveform strip,
  each pad a different pitch; pressing bends the waveform.
- **Key tech**: Web Audio oscillators + gain envelopes (no samples),
  AnalyserNode for the live waveform, pentatonic scale so nothing sounds wrong.

```text
A "Sound lab" widget: near-black card, a live waveform strip across the top
(Canvas, AnalyserNode), and 8 chunky pads below mapped to a C major pentatonic
scale. Each pad plays a soft sine/triangle tone with a short decay envelope
synthesized in Web Audio — no audio files. Pads light up in one accent color
(violet #8b7cf6) while sounding; holding a pad sustains with gentle vibrato.
A small toggle switches waveform view between wave and bars. AudioContext
starts on first interaction.
```

- **Tunable**: scale, waveform type, pad count, accent.
- **Notes**: cap master gain to avoid clipping when pads overlap; respect
  reduced-motion by freezing the waveform to a static line.

## 12. Photo Stack — Swipeable Memories

- **Purpose**: photo browsing with physical feel; portfolios, travel, memories.
- **Visual analysis**: a fanned stack of photos with white borders; the top
  photo can be dragged away to reveal the next, slightly rotated each time.
- **Key tech**: pointer events with drag physics (translate + rotate by drag
  velocity), spring-back below threshold, layered SVG landscapes so it works
  without image files.

```text
A "Photo stack" widget: 5 polaroid-style photos fanned in a stack, each
slightly rotated, white borders, small handwritten-style captions. Drag the
top photo in any direction — it follows the pointer with rotation proportional
to horizontal offset; release past a threshold to fling it away with a spring
and cycle it to the back, release early to spring back. Scenes drawn as
layered SVG (coast, forest, city dusk, desert, snow) so no image files are
needed. Counter "3 / 5" bottom-right. Warm off-white background.
```

- **Tunable**: photo count, captions, fling threshold, border style.
- **Notes**: support keyboard arrows as a non-drag alternative; preload real
  photos if swapped in, and handle portrait crops.

## 13. Step Chart — Activity Bars

- **Purpose**: health/activity summary; the classic "progress as data" card.
- **Visual analysis**: bold step count on top, a week of vertical bars below,
  today highlighted in the accent, goal line dashed across.
- **Key tech**: SVG or div bars with staggered grow animation, count-up
  numeral, goal line positioning from data.

```text
An activity "Steps" widget: huge tabular numeral "8,432" with label "steps
today", below it 7 vertical bars for the week (Mon–Sun) that grow in with a
stagger on load. Today’s bar uses the accent (green #22c55e), other days are
neutral gray; a dashed goal line at 10,000 crosses the chart with a tiny
"goal" label. Hovering/tapping a bar shows that day’s exact count above it.
White card, black text, no chart library — hand-rolled SVG.
```

- **Tunable**: goal value, range (7/14/30 days), accent, unit (steps/km).
- **Notes**: bars need a minimum height so zero days still read as data;
  format numerals with locale separators.

## 14. World Clock — City Rows

- **Purpose**: multi-timezone reference; travel, remote teams, dashboards.
- **Visual analysis**: stacked city rows, each with local time in large type
  and a small day/night indicator; the home city is marked.
- **Key tech**: `Intl.DateTimeFormat` with `timeZone` (no library), one
  interval aligned to the minute boundary, sun/moon SVG by local hour.

```text
A "World clock" widget: four rows — Taipei (home, marked with a dot),
Tokyo, London, New York. Each row shows city name small on the left, local
time in large tabular numerals on the right, and a tiny sun or moon SVG
depending on whether it is day or night there. A thin progress bar under
each row shows how far through the local day it is. Times update every
second using Intl.DateTimeFormat with timeZone — no date library. White
card, black text, one accent (blue #2563eb) for the home row only.
```

- **Tunable**: city list, 12/24h, seconds on/off, home city.
- **Notes**: show "+1 day" / "−1 day" when a city is on a different calendar
  date than home; align updates to avoid drift.

## 15. Sun Path — Daylight Arc

- **Purpose**: sunrise/sunset visualization; weather, outdoors, smart home.
- **Visual analysis**: a semicircular arc across the card, sun dot traveling
  along it, horizon line, sunrise/sunset times at both ends, current time
  called out.
- **Key tech**: SVG arc path, sun position from time-of-day fraction,
  gradient sky strip that shifts with the sun’s height.

```text
A "Sun path" widget: a wide card with a semicircular SVG arc (the sun’s
path), a horizon line, and a sun dot positioned by the current time between
sunrise 06:42 and sunset 17:18. The sky area inside the arc is a gradient
that warms near the horizon and cools at noon; the traveled portion of the
arc is drawn in accent orange (#ff7a1a), the rest in light gray. Labels:
sunrise and sunset times at the arc ends, "Daylight 10h 36m" and current
time in the center. A time slider lets you scrub the day and watch the sun
move; night hours dim the whole card and swap the sun for a moon.
```

- **Tunable**: location label, sunrise/sunset inputs, scrub on/off.
- **Notes**: real sunrise math needs latitude/date — accept times as inputs
  rather than faking astronomy; label demo data as demo.
