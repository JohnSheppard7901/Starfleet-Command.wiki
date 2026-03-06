# Bootstrap Grid System

Bootstrap divides every row into **12 columns**. Three building blocks always work together:

```
container → row → col
```

- **`container`** – outer wrapper, centers the content
- **`row`** – starts the 12-column grid
- **`col-X`** – occupies X out of 12 columns

The numbers must **add up to 12**.

## Example

```html
<div class="container">
  <div class="row">
    <div class="col-4">Left</div>
    <div class="col-4">Center</div>
    <div class="col-4">Right</div>
  </div>
</div>
```

## Common Layouts

| Layout | Classes |
|---|---|
| Halves | `col-6` + `col-6` |
| Thirds | `col-4` + `col-4` + `col-4` |
| Sidebar + Content | `col-3` + `col-9` |

---

## Container Variants

| Class | Behavior |
|---|---|
| `container` | Centered with a max-width per breakpoint. On small phones it runs nearly full width — use this in 90% of cases |
| `container-fluid` | Always 100% width. Use for navbars, hero images, or anything that should go edge to edge |
| `container-{breakpoint}` | 100% width below the breakpoint, then centered above it. Rarely used in practice |

---

## Responsive Breakpoints

Breakpoints let you control **how many columns an element occupies depending on screen size**. You stack multiple classes on the same element — Bootstrap reads them from small to large, and each one overrides the previous from that size upward.

| Class | Applies from | Device |
|---|---|---|
| `col-` | always | all |
| `col-sm-` | 576px | large phone |
| `col-md-` | 768px | tablet |
| `col-lg-` | 992px | desktop |
| `col-xl-` | 1200px | large desktop |

### Example — full width on mobile, half width on tablet+

```html
<div class="col-12 col-md-6">Content</div>
```

### Example — stacked on mobile, side by side on tablet+

```html
<div class="row">
  <div class="col-12 col-md-4">Card 1</div>
  <div class="col-12 col-md-4">Card 2</div>
  <div class="col-12 col-md-4">Card 3</div>
</div>
```

To test: drag your browser window narrower and watch the layout switch.

---

## col without a number

Without a number, Bootstrap splits the available space **automatically and equally**:

```html
<div class="row">
  <div class="col">A</div>
  <div class="col">B</div>
  <div class="col">C</div>
</div>
```

All three automatically get `col-4`. You can also mix fixed and auto columns:

```html
<div class="col">auto</div>
<div class="col-6">fixed</div>
<div class="col">auto</div>
```

The middle column takes 6, the other two split the remaining 6 equally.

---

## row-cols-

When you load elements dynamically (e.g. cards from an API), you often don't know how many there will be. `row-cols-X` tells the row directly **how many columns to display per line** — Bootstrap calculates the width automatically. No 12-column math needed.

```html
<div class="row row-cols-1 row-cols-md-3 row-cols-lg-5 g-3">
  <div class="col">
    <div class="card">...</div>
  </div>
  <div class="col">
    <div class="card">...</div>
  </div>
</div>
```

- **Mobile** → 1 per row
- **Tablet** → 3 per row
- **Desktop** → 5 per row

If only one card is loaded, it only takes up one fifth of the width — not 100%. This also solves the problem that 12 is not divisible by 5, which `col-lg-X` cannot handle cleanly.

---

## offset-

`offset-X` skips X columns before the element — like inserting empty columns to the left.

```html
<div class="row">
  <div class="col-4 offset-4">Centered</div>
</div>
```

4 empty + 4 content + 4 remaining = 12 ✓ → the column is centered.

```html
<div class="row">
  <div class="col-3">Left</div>
  <div class="col-3 offset-6">Right</div>
</div>
```

Works with breakpoints too:

```html
<div class="col-12 col-md-4 offset-md-4">...</div>
```

→ Full width on mobile, centered from tablet upward.

### In practice

`offset-` is **not used that often anymore** in Bootstrap 5 — utility classes like `d-flex` and `justify-content-center` solve the same problem more cleanly. You'll still encounter it in older projects (v3/v4). Know how to read it, but in new projects prefer the flex utilities.

---

## order-

By default, columns are displayed in the order they appear in the HTML. `order-` lets you **change the visual order without touching the HTML**.

```html
<div class="row">
  <div class="col order-3">First in HTML</div>
  <div class="col order-1">Second in HTML</div>
  <div class="col order-2">Third in HTML</div>
</div>
```

Displayed as: Second → Third → First.

### Practical example — image above text on mobile

```html
<div class="row">
  <div class="col-12 col-md-8 order-2 order-md-1">Text</div>
  <div class="col-12 col-md-4 order-1 order-md-2">Image</div>
</div>
```

- **Mobile** → image on top, text below
- **Desktop** → text left, image right

---

## Gutters — g-, gx-, gy-

Gutters control the **spacing between columns**. Bootstrap has a default gap, but you can adjust it.

| Class | Effect |
|---|---|
| `g-X` | spacing horizontal & vertical |
| `gx-X` | horizontal only (between columns) |
| `gy-X` | vertical only (between rows) |

The number follows the same scale as spacing utilities: `0–5`.

```html
<div class="row g-3">
  <div class="col-4">Card 1</div>
  <div class="col-4">Card 2</div>
  <div class="col-4">Card 3</div>
</div>
```

Remove all spacing with `g-0` — useful for images that should sit flush next to each other:

```html
<div class="row g-0">...</div>
```

> ⚠️ Gutters go on the `row`, not on the `col` — a common beginner mistake.

---

## align-items- & justify-content-

Both classes go on the `row` and control how columns are aligned inside it.

### align-items- → vertical alignment

```html
<div class="row align-items-start">...</div>   <!-- top -->
<div class="row align-items-center">...</div>  <!-- middle -->
<div class="row align-items-end">...</div>     <!-- bottom -->
```

Useful when columns have different heights and you want to align them vertically.

### justify-content- → horizontal alignment

```html
<div class="row justify-content-start">...</div>    <!-- left -->
<div class="row justify-content-center">...</div>   <!-- center -->
<div class="row justify-content-end">...</div>      <!-- right -->
<div class="row justify-content-between">...</div>  <!-- space between -->
<div class="row justify-content-around">...</div>   <!-- space around -->
```

`justify-content-center` and `justify-content-between` are the most commonly used in practice.

Both work with breakpoints:

```html
<div class="row justify-content-center justify-content-md-between">...</div>
```

---

## align-self-

While `align-items-` aligns **all columns** in a row, `align-self-` controls only **one individual column** — overriding the row's `align-items-` for that element.

```html
<div class="row align-items-start">
  <div class="col">top</div>
  <div class="col align-self-center">I am centered</div>
  <div class="col">top</div>
</div>
```

All variants:

```html
<div class="col align-self-start">...</div>
<div class="col align-self-center">...</div>
<div class="col align-self-end">...</div>
```

> `align-self-` goes on the `col`, not on the `row` — that's the difference to `align-items-`.
