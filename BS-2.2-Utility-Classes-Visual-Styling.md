# Bootstrap Utility Classes — Part 2: Visual Styling

This second part covers everything related to the **visual appearance** of elements — colors, typography, borders, and more.

*Example:*

```html
<div class="bg-primary text-white rounded shadow">...</div>
```

---

## Contents

1. Text — `text-center`, `text-muted`, `fw-bold` etc.
2. Colors — `bg-primary`, `text-danger`, `text-bg-primary` etc.
3. Borders — `border`, `rounded`, `rounded-circle` etc.
4. Shadows — `shadow-sm`, `shadow`, `shadow-lg`
5. Opacity — `opacity-25` to `opacity-100`
6. Visibility — `invisible`, `d-none d-md-block`
7. Cursor & Interaction — `pe-none`, `user-select-none`

---

## 1. Text

Text classes control the **alignment, weight, size, color, and style** of text.

### Alignment

```html
<p class="text-start">left (default)</p>
<p class="text-center">centered</p>
<p class="text-end">right</p>
```

### Weight & Style

```html
<p class="fw-bold">bold</p>
<p class="fw-semibold">semibold</p>
<p class="fw-normal">normal</p>
<p class="fw-light">light</p>
<p class="fst-italic">italic</p>
<p class="text-decoration-underline">underlined</p>
<p class="text-decoration-none">no underline (e.g. on links)</p>
```

### Size — fs-

```html
<p class="fs-1">very large</p>
<p class="fs-3">medium</p>
<p class="fs-6">small</p>
```

Scale `1–6` — `1` is largest, `6` is smallest. Roughly equivalent to `h1` through `h6`.

### Line Height — lh-

```html
<p class="lh-1">very tight</p>
<p class="lh-base">normal</p>
<p class="lh-lg">large line spacing</p>
```

Useful for longer text blocks where readability matters.

### Color

```html
<p class="text-primary">blue</p>
<p class="text-secondary">grey</p>
<p class="text-success">green</p>
<p class="text-danger">red</p>
<p class="text-warning">yellow</p>
<p class="text-muted">dimmed grey</p>
<p class="text-white">white</p>
```

### Transform & Truncate

```html
<p class="text-uppercase">ALL CAPS</p>
<p class="text-lowercase">all lowercase</p>
<p class="text-capitalize">First Letter Capitalized</p>
<p class="text-truncate">Long text that gets cut off with an ellipsis...</p>
```

`text-truncate` cuts off text with `...` when it's too long for its container — very useful for card titles or table cells.

---

## 2. Colors

Bootstrap has a fixed color system with **semantic names** — each color has a meaning, not just a visual value.

### The Bootstrap Colors

| Name | Color | Meaning |
|---|---|---|
| `primary` | blue | main action |
| `secondary` | grey | secondary action |
| `success` | green | success |
| `danger` | red | error / danger |
| `warning` | yellow | warning |
| `info` | light blue | information |
| `light` | light grey | background |
| `dark` | dark grey | contrast |

### Background color — bg-

```html
<div class="bg-primary">...</div>
<div class="bg-success">...</div>
<div class="bg-danger">...</div>
<div class="bg-light">...</div>
```

### Text color — text-

```html
<p class="text-primary">...</p>
<p class="text-success">...</p>
<p class="text-danger">...</p>
<p class="text-muted">...</p>
```

### text-bg-{color}

Sets both background and text color automatically with the correct contrast — more practical than combining `bg-primary` and `text-white` manually, because Bootstrap calculates the contrast itself:

```html
<span class="text-bg-primary p-2">automatically readable contrast</span>
<span class="text-bg-danger p-2">automatically readable contrast</span>
```

### Combined — e.g. for badges or alerts

```html
<span class="bg-danger text-white p-1 rounded">Error</span>
<span class="bg-success text-white p-1 rounded">Saved</span>
```

### bg-opacity

Adjust the opacity of a background color. Only affects the background — text stays fully visible. Available values: `10`, `25`, `50`, `75`, `100`.

```html
<div class="bg-primary bg-opacity-10">...</div>
<div class="bg-primary bg-opacity-25">...</div>
<div class="bg-primary bg-opacity-50">...</div>
<div class="bg-primary bg-opacity-75">...</div>
<div class="bg-primary bg-opacity-100">...</div>
```

---

## 3. Borders

### Add a border

```html
<div class="border">...</div>          <!-- all sides -->
<div class="border-top">...</div>      <!-- top only -->
<div class="border-bottom">...</div>   <!-- bottom only -->
<div class="border-start">...</div>    <!-- left only -->
<div class="border-end">...</div>      <!-- right only -->
```

### Remove a border

```html
<div class="border-0">...</div>        <!-- no border -->
<div class="border-top-0">...</div>    <!-- no border on top -->
```

### Border color

```html
<div class="border border-primary">...</div>
<div class="border border-danger">...</div>
<div class="border border-success">...</div>
```

### Border width

Scale `1–5` only — no free values. For other widths, custom CSS is needed.

```html
<div class="border border-1">...</div>   <!-- thin -->
<div class="border border-3">...</div>   <!-- medium -->
<div class="border border-5">...</div>   <!-- thick -->
```

### Rounded — border radius

```html
<div class="rounded">...</div>           <!-- slightly rounded (default = rounded-2) -->
<div class="rounded-circle">...</div>    <!-- perfect circle -->
<div class="rounded-pill">...</div>      <!-- pill shape -->
<div class="rounded-0">...</div>         <!-- no rounding -->
<div class="rounded-top">...</div>       <!-- top corners only -->
<div class="rounded-bottom">...</div>    <!-- bottom corners only -->
```

### Rounded intensity — scale 0–5

```html
<div class="rounded-1">...</div>   <!-- very slight -->
<div class="rounded-2">...</div>   <!-- slight (default) -->
<div class="rounded-3">...</div>   <!-- medium -->
<div class="rounded-4">...</div>   <!-- strong -->
<div class="rounded-5">...</div>   <!-- very strong -->
```

`rounded-circle` works best when the element is **equally wide and tall** — e.g. for profile pictures:

```html
<img src="profile.jpg" class="rounded-circle" style="width: 60px; height: 60px;">
```

`rounded-pill` is typical for **buttons or badges** that should have a modern pill shape.

---

## 4. Shadows

Only four variants — very straightforward:

```html
<div class="shadow-none">...</div>   <!-- no shadow -->
<div class="shadow-sm">...</div>     <!-- small shadow -->
<div class="shadow">...</div>        <!-- normal shadow -->
<div class="shadow-lg">...</div>     <!-- large shadow -->
```

`shadow-sm` is the most commonly used — for example on cards to subtly lift them off the background:

```html
<div class="card shadow-sm">...</div>
```

---

## 5. Opacity

Controls the **opacity of the entire element** — including its background, text, images, and everything inside it.

Available values: `0`, `25`, `50`, `75`, `100` only. For other values, custom CSS is needed.

```html
<div class="opacity-0">...</div>    <!-- invisible -->
<div class="opacity-25">...</div>   <!-- very transparent -->
<div class="opacity-50">...</div>   <!-- half transparent -->
<div class="opacity-75">...</div>   <!-- almost full -->
<div class="opacity-100">...</div>  <!-- fully visible (default) -->
```

### Difference between opacity and bg-opacity

This is important to understand:

- **`bg-opacity`** → affects only the **background** — text stays fully visible
- **`opacity`** → affects the **entire element** — background, text, images, everything becomes transparent

```html
<!-- Only background transparent, text stays clear -->
<div class="bg-primary bg-opacity-25 text-primary">Text clearly visible</div>

<!-- Everything transparent, including the text -->
<div class="bg-primary opacity-25">Text also transparent</div>
```

In practice, `opacity` is often used for **disabled elements**:

```html
<button class="btn btn-primary opacity-50">Disabled</button>
```

---

## 6. Visibility

Controls whether an element is **visible or invisible** — but unlike `d-none`, the space is preserved.

### The difference to d-none

- **`d-none`** → element is invisible **and** takes up no space
- **`invisible`** → element is invisible **but** still takes up its space

```html
<div class="invisible">...</div>   <!-- invisible, space preserved -->
<div class="visible">...</div>     <!-- visible (default) -->
```

### When to use which?

`d-none` — when the element should be completely gone and the layout should adjust.

`invisible` — when the element should disappear but the **layout should stay the same**. For example a placeholder that gets filled in later, or an element that gets toggled via JavaScript without the layout jumping.

### Responsive visibility — d-none d-md-block

```html
<div class="d-none d-md-block">Visible from tablet upward</div>
<div class="d-md-none">Visible on mobile only</div>
```

---

## 7. Cursor & Interaction

### pe-none & pe-auto

`pe` stands for **pointer events** — whether an element responds to mouse clicks and touch:

```html
<button class="pe-none">not clickable</button>
<button class="pe-auto">clickable (default)</button>
```

`pe-none` is often used when an element should be visually present but not interactive — for example a disabled button that stays visible, or an overlay that lets clicks pass through.

### user-select-none

Prevents the user from **selecting and copying** the text of an element:

```html
<div class="user-select-none">not selectable</div>
<div class="user-select-all">entire text selected on one click</div>
<div class="user-select-auto">normal (default)</div>
```

`user-select-all` is useful for code snippets or IDs that the user should be able to select completely with a single click.

### Combined — disabled element

```html
<button class="pe-none opacity-50 user-select-none">
  Disabled
</button>
```

Not clickable + transparent + not selectable — looks and behaves like a disabled element.

