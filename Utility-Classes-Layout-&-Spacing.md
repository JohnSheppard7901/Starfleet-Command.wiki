# Bootstrap Utility Classes — Part 1: Layout & Spacing

Utility classes are **single-purpose CSS classes** you apply directly in HTML — no custom CSS needed. Each class does exactly one thing:

```html
<div class="mt-3 text-center fw-bold">...</div>
```

Instead of writing your own CSS rules, you combine classes directly on the element. This is Bootstrap's approach to fast, consistent styling.

---

## Contents

1. Spacing — `mt-`, `mb-`, `px-`, `mx-auto` etc.
2. Display — `d-flex`, `d-none`, `d-block` etc.
3. Flexbox — `justify-content-`, `align-items-`, `gap-`
4. Sizing — `w-100`, `h-100` etc.
5. Position — `position-relative`, `top-0`, `translate-middle` etc.
6. Overflow — `overflow-hidden`, `overflow-auto`

---

## 1. Spacing

The pattern: `{property}{side}-{size}`

**Property:**
- `m` → margin
- `p` → padding

**Side:**
- `t` → top
- `b` → bottom
- `s` → start (left)
- `e` → end (right)
- `x` → left & right
- `y` → top & bottom
- *(nothing)* → all four sides

**Size:** `0–5` and `auto`

```html
<div class="mt-3">margin top</div>
<div class="px-4">padding left & right</div>
<div class="m-0">remove all margin</div>
<div class="p-5">large padding all sides</div>
```

### mx-auto — horizontal centering

```html
<div class="w-50 mx-auto">centered</div>
```

`mx-auto` sets `margin-left: auto` and `margin-right: auto` — the element centers itself horizontally. Only works when the element has a defined width (e.g. `w-50`).

> ⚠️ Spacing works on all HTML elements. However, `mt-` and `mb-` have no effect on inline elements like `span` or `a`. Fix this by adding `d-inline-block` to the element.

---

## 2. Display

Display classes control how an element is rendered — the equivalent of the CSS `display` property.

### The basics

Every HTML element has a default display type that determines how it behaves in the layout:

- **`block`** — takes up the full width and forces a line break before and after. `div`, `p`, `h1` are block elements by default.
- **`inline`** — only takes up as much space as needed and sits in the same line as other elements. `span`, `a`, `strong` are inline by default.
- **`inline-block`** — sits inline like other elements but respects width, height, and vertical margin.
- **`none`** — completely hidden, takes up no space.
- **`flex`** — activates Flexbox on the element.

```html
<div class="d-block">...</div>        <!-- display: block -->
<div class="d-inline">...</div>       <!-- display: inline -->
<div class="d-inline-block">...</div> <!-- display: inline-block -->
<div class="d-flex">...</div>         <!-- display: flex -->
<div class="d-none">...</div>         <!-- hidden -->
```

### Responsive show / hide

Show or hide elements depending on screen size — very common in practice:

```html
<div class="d-none d-md-block">Visible from tablet upward</div>
<div class="d-md-none">Visible on mobile only</div>
```

The pattern: set the default first, then override at a breakpoint.

### d-flex

`d-flex` is by far the most used display class — it activates Flexbox on the element, which makes all Flexbox utilities like `justify-content-`, `align-items-`, and `gap-` work:

```html
<div class="d-flex justify-content-between align-items-center">
  <span>Left</span>
  <span>Right</span>
</div>
```

---

## 3. Flexbox

Flexbox is a CSS layout system that lets you align and distribute elements in a row or column. You activate it with `d-flex` on the **parent element** — all direct children become flex items.

```html
<div class="d-flex">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

### Direction — flex-row & flex-column

```html
<div class="d-flex flex-row">...</div>     <!-- side by side (default) -->
<div class="d-flex flex-column">...</div>  <!-- stacked -->
```

### Horizontal alignment — justify-content-

```html
<div class="d-flex justify-content-start">...</div>    <!-- left -->
<div class="d-flex justify-content-center">...</div>   <!-- center -->
<div class="d-flex justify-content-end">...</div>      <!-- right -->
<div class="d-flex justify-content-between">...</div>  <!-- space between -->
<div class="d-flex justify-content-around">...</div>   <!-- space around -->
```

### Vertical alignment — align-items-

```html
<div class="d-flex align-items-start">...</div>    <!-- top -->
<div class="d-flex align-items-center">...</div>   <!-- middle -->
<div class="d-flex align-items-end">...</div>      <!-- bottom -->
```

### Spacing between items — gap-

Instead of adding margin to each item individually, `gap-` sets the spacing between all items at once. Scale `0–5`.

```html
<div class="d-flex gap-3">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

### flex-wrap

If there are too many items to fit in one line, `flex-wrap` automatically wraps them to the next line:

```html
<div class="d-flex flex-wrap gap-3">...</div>
```

Without `flex-wrap`, items would simply overflow outside the container.

### Align a single item — align-self-

`align-self-` overrides `align-items-` for one individual item:

```html
<div class="d-flex align-items-start">
  <div>top</div>
  <div class="align-self-center">I am centered</div>
  <div>top</div>
</div>
```

### ms-auto & me-auto

A very practical trick — `ms-auto` pushes an element **automatically to the right edge**:

```html
<div class="d-flex">
  <div>Logo</div>
  <div class="ms-auto">Login</div>
</div>
```

Logo on the left, login on the right — without needing `justify-content-between`. Very common in navbars. `me-auto` does the opposite — pushes everything after it to the right.

---

## 4. Sizing

Sizing classes control the **width and height** of an element — relative to its parent.

### Width — w-

```html
<div class="w-25">...</div>   <!-- 25% width -->
<div class="w-50">...</div>   <!-- 50% width -->
<div class="w-75">...</div>   <!-- 75% width -->
<div class="w-100">...</div>  <!-- 100% width -->
<div class="w-auto">...</div> <!-- as wide as the content -->
```

### Height — h-

```html
<div class="h-25">...</div>   <!-- 25% height -->
<div class="h-50">...</div>   <!-- 50% height -->
<div class="h-75">...</div>   <!-- 75% height -->
<div class="h-100">...</div>  <!-- 100% height -->
<div class="h-auto">...</div> <!-- as tall as the content -->
```

> ⚠️ `h-100` only works if the **parent element** has a defined height. Otherwise 100% has no reference value.

### Viewport-based — vw & vh

Instead of relative to the parent, you can size relative to the **browser window**:

```html
<div class="vw-100">...</div>  <!-- 100% browser width -->
<div class="vh-100">...</div>  <!-- 100% browser height -->
```

`vh-100` is very useful for fullscreen sections or hero areas that should fill the entire screen.

### max-width & max-height

```html
<div class="mw-100">...</div>  <!-- max-width: 100% -->
<div class="mh-100">...</div>  <!-- max-height: 100% -->
```

Commonly used on images so they never overflow their container:

```html
<img class="mw-100" src="...">
```

---

## 5. Position

Position classes control **how an element is placed** in the document — the equivalent of the CSS `position` property.

### The basics

Think of a webpage as a stack of boxes. Normally all boxes follow each other in order — that is `static`. Position lets you break out of that flow.

**`static`** — the default. Elements follow the normal document flow.

**`relative`** — the element stays in the normal flow, but you can shift it using `top`, `bottom`, `start`, `end`. Also serves as a **reference point** for children with `position-absolute`.

**`absolute`** — the element is **taken out of the normal flow** and positions itself relative to the nearest parent with `position-relative`. Other elements ignore it completely. Classic example — a badge on a card:

```
┌─────────────────┐
│ Card            │ ← position-relative
│                 │
│            [3] ◄──── position-absolute top-0 end-0
└─────────────────┘
```

**`fixed`** — sticks to the **browser window**. A navbar with `position-fixed top-0` always stays visible at the top, even when scrolling.

**`sticky`** — scrolls normally at first, then **sticks** once it reaches the top edge. Typical for table headers that should stay visible while scrolling.

> ⚠️ **`absolute` always needs a parent with `relative`** — otherwise it positions itself relative to the browser window and ends up somewhere unexpected.

### Bootstrap Position Classes

```html
<div class="position-static">...</div>
<div class="position-relative">...</div>
<div class="position-absolute">...</div>
<div class="position-fixed">...</div>
<div class="position-sticky">...</div>
```

### top, bottom, start, end

These only work together with `position-absolute`, `position-fixed`, or `position-sticky`. Available values: `0`, `50`, `100`.

```html
<div class="position-absolute top-0 start-0">top left</div>
<div class="position-absolute top-0 end-0">top right</div>
<div class="position-absolute bottom-0 start-0">bottom left</div>
<div class="position-absolute bottom-0 end-0">bottom right</div>
```

### translate-middle

Perfectly centers an absolutely positioned element:

```html
<div class="position-relative">
  <div class="position-absolute top-50 start-50 translate-middle">
    centered
  </div>
</div>
```

Without `translate-middle`, the **top left corner** of the element would be at the center. `translate-middle` shifts it back by half its own width and height — making it truly centered.

### Practical example — badge on an image

```html
<div class="position-relative">
  <img src="card-image.jpg">
  <span class="position-absolute top-0 end-0 bg-danger text-white p-1">
    NEW
  </span>
</div>
```

The "NEW" badge floats on the top right of the image — regardless of the image size. Without `position-relative` on the parent, the badge would orient itself to the browser window and land somewhere else entirely.

---

## 6. Overflow

Overflow controls what happens when **content is larger than its container**.

Imagine a box with a fixed height. What happens when the text inside is too long and goes beyond the box? That's what overflow handles.

```html
<div class="overflow-hidden">...</div>   <!-- content is clipped -->
<div class="overflow-auto">...</div>     <!-- scrollbar appears when needed -->
<div class="overflow-scroll">...</div>   <!-- scrollbar always visible -->
<div class="overflow-visible">...</div>  <!-- content just sticks out (default) -->
```

### In practice

`overflow-hidden` is by far the most common — for example to prevent an image from sticking out of a card's rounded corners:

```html
<div class="rounded overflow-hidden">
  <img src="...">
</div>
```

Without `overflow-hidden`, the corners of the image would ignore the `rounded` class.

`overflow-auto` is used when you want a scrollable area — for example a chat list or a long table in a dashboard.

