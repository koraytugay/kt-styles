# kt-styles

A generic, dependency-free CSS design system, plus a live showcase of every element.
All of my websites use it, so they share one look.

**If you are an agent building a website and were told to "use kt-styles", read this whole file.**

## 1. Include it

```html
<link rel="stylesheet" href="https://koraytugay.github.io/kt-styles/dist/kt.min.css">
```

That single file contains the whole library (it is built automatically from `css/` on every push). There is
no JS to include. It works both for a site on GitHub Pages and for a local dev server.

Notes:
- GitHub Pages lets browsers cache it for up to 10 minutes, so right after a kt-styles change a hard refresh
  may be needed.
- `dist/kt.css` is the same bundle unminified, if you need to read it.
- Don't link `css/kt.css` from other projects: it pulls in ~15 files through `@import`, one after another.
  It exists for working on kt-styles itself.

## 2. Rules for consuming projects

1. **Use kt classes and `--kt-*` variables for all styling.** Before writing any CSS, look for an existing
   class (see the catalog below and the showcase pages).
2. **Don't create local look-alikes.** If an element you need is missing or not quite right, don't invent it
   inside the project. Stop and tell the user, so it gets added to kt-styles first, then used.
3. Project-specific layout glue is OK only when it's trivial (a width, a one-off gap), and it must use tokens
   (`var(--kt-space-4)`, `var(--kt-border)`…), never raw colors or pixel font sizes.
4. **Follow the color language.** Every color has one role: text/border greys by default; accent for interaction
   (and `--kt-series-1` aliases `--kt-accent`); `--kt-success`/`--kt-danger` only for gain/loss or good/bad (never for a series or a category); `--kt-series-1..7`
   for series and categories (a chart's single subject is `--kt-series-1`); a dashed `--kt-chart-reference` line for
   benchmarks, averages and targets; `--kt-chart-grid/-axis/-label/-cursor` for chart furniture; `--kt-scale-pos-1..3` /
   `--kt-scale-neg-1..3` for heatmap cells. Don't introduce hues outside the tokens. See `pages/foundations/colors.html`.
5. **Never use colored side borders** (e.g. `border-left: 3px solid …`). Show status with badges.
6. Dark mode: set `<html data-theme="dark">`. Every kt element supports it automatically.
7. **Utility classes are `!important`** (`.kt-text-*`, `.kt-fs-*`, `.kt-fw-*`, `.kt-align-*`, margins). They beat
   inline styles, including ones your JavaScript sets. If a script changes an element's color at runtime
   (e.g. green/red for gains), either toggle the utility classes (`el.classList.toggle('kt-text-danger', v < 0)`)
   or style it only inline — never combine a static utility with `el.style.color = …` on the same element.

## 3. Catalog

The authoritative reference is the **Class reference** table at the bottom of each page in `pages/`.
Each CSS file in `css/components/` also starts with a markup example in its header comment.

| Area | Page | Main classes |
|---|---|---|
| Colors & tokens | `pages/foundations/colors.html` | `--kt-bg`, `--kt-surface*`, `--kt-text*` (colors), `--kt-border*`, `--kt-primary`, `--kt-accent*`, `--kt-scrim`, `--kt-{success,warning,danger,info}[-soft,-text]`, `--kt-series-1..7` (charts), `--kt-chart-{grid,axis,label,cursor,reference}`, `--kt-scale-{pos,neg}-1..3` (heatmaps), `--kt-space-*`, `--kt-radius-*`, `--kt-shadow-*`, `--kt-control-h*` |
| Fonts | `pages/foundations/fonts.html` | `--kt-font-sans`, `--kt-font-mono`, `--kt-fs-*` (sizes), `--kt-weight-*`, `.kt-num`, `.kt-mono` |
| Typography | `pages/foundations/typography.html` | `h1–h6`, `.kt-page-header`, `.kt-section-title`, `.kt-display`, `.kt-lead`, `.kt-eyebrow`, `.kt-caption`, `.kt-list`, `.kt-text-*` (color), `.kt-fs-*` (size: 2xs…3xl), `.kt-fw-*`, `.kt-align-*`, `.kt-truncate`, `.kt-clamp-2`, `.kt-measure` |
| Layout | `pages/foundations/layout.html` | `.kt-container`, `.kt-grid` (+ `--fit`, `--wide`, `--compact`, `--list`, `--2/3/4`), `.kt-stack`, `.kt-cluster`, `.kt-split`, `.kt-ml-auto`, `.kt-gap-1..6`, `.kt-justify-center`, `.kt-items-start`, `.kt-nowrap`, `.kt-grow`, `.kt-mx-auto`, `.kt-w-sm/lg`, `.is-dimmed`, `.kt-mt-*`, `.kt-mb-*`, `.kt-m-0` |
| Badges | `pages/components/badges.html` | `.kt-badge` (+ color / `--success`/`--danger` / `--soft-*` / `--pill`), `.kt-chip` (`__meta`) |
| Buttons | `pages/components/buttons.html` | `.kt-btn` (+ `--primary`, `--accent`, `--ghost`, `--danger`, `--sm`, `--lg`, `--pill`, `--icon`, `--block`) |
| Calendar | `pages/components/calendar.html` | `.kt-calendar` (`__weekday`, `__day` + `.is-outside`/`.is-today`, `__date`) |
| Cards | `pages/components/cards.html` | `.kt-card` (+ `--selectable` with `aria-pressed`, tones `--success`/`--danger`), `.kt-stat` (+ `--inset`), `.kt-stat-row`, `.kt-media-card` (+ `--top`, `--square`, `--horizontal`, `--flow`) |
| Chart furniture | `pages/components/chart.html` | `.kt-chart-layout` (`__plot`), `.kt-readout` (+ `.is-active`, `__header`, `__title`, `__value`, `__sub`, `__section`, `__row`, `__footer`, `__empty`), `.kt-legend` (`__item`, `__swatch` + `--line`/`--dash`) |
| Choices | `pages/components/choices.html` | `.kt-choices` (+ `--row`, `--kt-choices-min`), `.kt-choice` (+ `--stacked`, tones `--success`/`--danger`, `aria-pressed`, `disabled`), `__key`, `__label` |
| Disclosure | `pages/components/disclosure.html` | `.kt-disclosure` on a `<details>` (pointer cursor on `<summary>`) |
| Feedback | `pages/components/feedback.html` | `.kt-alert` (+ tones), `.kt-spinner`, `.kt-loading`, `.kt-empty`, `.kt-toast-stack`, `.kt-toast` (+ `--success`/`--danger`, `.is-visible`) |
| Forms | `pages/components/forms.html` | `.kt-input`, `.kt-select`, `.kt-textarea`, `.kt-range`, `.kt-field`, `.kt-check` (+ `--boxed`, `--sm`), `.kt-checkbox`, `.kt-segmented`, `.kt-toolbar` |
| Key-value list | `pages/components/key-value.html` | `.kt-kv`, `.kt-kv__row` |
| Lanes | `pages/components/lanes.html` | `.kt-lanes` (`__row`, `__label`, `__content`, `__empty`) |
| Modal | `pages/components/modal.html` | `.kt-modal` (+ `.is-open`, `--sm`, `--lg`, `--center`), `__dialog`, `__header`, `__title`, `__close`, `__body`, `__footer` |
| Progress | `pages/components/progress.html` | `.kt-progress` (+ `--sm`, `--lg`, tones), `.kt-progress__bar` (`--kt-progress-color`), `.kt-bar-list` (`__row`, `__label`, `__value`) |
| Navigation | `pages/components/navigation.html` | `.kt-nav`, `.kt-nav__link` (`aria-current="page"`), `.kt-nav__row` |
| Tables | `pages/components/tables.html` | `.kt-table-wrap` (+ `--bare`), `.kt-table` (+ `--hover`, `--compact`, `--sticky`), `.kt-num` cells, `th[aria-sort]`, `tr.kt-table__subtotal`, `<tfoot>` totals |
| Thumbnails | `pages/components/thumbnails.html` | `.kt-thumb` (+ `--sm`/`--md`/`--lg`/`--xl`, `--kt-thumb-size`; `__caption`, `__badge`, `__corner`), `.kt-thumb-grid` |
| Tooltip | `pages/components/tooltip.html` | `.kt-tooltip` + `data-tooltip="…"` (+ `--bottom`) |
| Versus | `pages/components/versus.html` | `.kt-versus` (`__header`, `__label`): two options side by side with a label between |

**State conventions:** use ARIA attributes (`aria-current`, `aria-pressed`, `aria-sort`, `disabled`) or `.is-*`
classes (`.is-active`, `.is-invalid`, `.is-clickable`). The library is CSS only, so your script toggles them.

## 4. Minimal page

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My page</title>
    <link rel="stylesheet" href="https://koraytugay.github.io/kt-styles/dist/kt.min.css">
</head>
<body>
    <div class="kt-container">
        <header class="kt-page-header">
            <h1 class="kt-page-title">My page</h1>
            <p class="kt-page-subtitle">Subtitle</p>
        </header>
        <div class="kt-stat-row">
            <div class="kt-stat"><div class="kt-stat__value">12</div><div class="kt-stat__label">Total</div></div>
        </div>
    </div>
</body>
</html>
```

## Browsing the showcase

Open `index.html` in a browser, or run `python3 -m http.server` in this folder. Contributors (people or agents
working on this repo itself) should read [CLAUDE.md](CLAUDE.md).
