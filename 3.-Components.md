# Bootstrap Components

Components are **pre-built UI elements** — you combine the right classes and data attributes to get fully functional, styled interface elements without writing custom CSS or JavaScript.

---

## Contents

1. Buttons
2. Cards
3. Navbar
4. Modals
5. Alerts
6. Badges
7. List Groups
8. Tables
9. Forms
10. Spinners
11. Toasts
12. Accordion
13. Carousel

---

## 1. Buttons

Always two classes: `btn` as the base and `btn-{variant}` for the style.

```html
<button class="btn btn-primary">Click me</button>
```

### Variants

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-light">Light</button>
<button class="btn btn-dark">Dark</button>
```

### Outline Variants

Border only, no background — cleaner and more modern look:

```html
<button class="btn btn-outline-primary">Outline</button>
<button class="btn btn-outline-danger">Outline</button>
```

### Sizes

```html
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Normal</button>
<button class="btn btn-primary btn-lg">Large</button>
```

### Full Width

```html
<button class="btn btn-primary w-100">Full Width</button>
```

### States

```html
<!-- Disabled via HTML attribute — only works on native elements like button and input -->
<button class="btn btn-primary" disabled>Disabled</button>

<!-- Disabled via class — works on all elements including <a> tags -->
<!-- Must add pe-none to actually prevent clicks -->
<a href="#" class="btn btn-primary disabled pe-none">Disabled</a>

<!-- Loading state with spinner -->
<button class="btn btn-primary" disabled>
  <span class="spinner-border spinner-border-sm me-2"></span>
  Loading...
</button>
```

### On any element

`btn` works on any HTML element, not just `<button>`:

```html
<a href="#" class="btn btn-primary">Link as Button</a>
<div class="btn btn-secondary">Div as Button</div>
```

---

## 2. Cards

Cards are content containers — one of the most versatile components in Bootstrap.

### Basic structure

```html
<div class="card">
  <div class="card-body">
    <h5 class="card-title">Title</h5>
    <p class="card-text">Text here.</p>
    <a href="#" class="btn btn-primary">Button</a>
  </div>
</div>
```

### With image on top

```html
<div class="card">
  <img src="..." class="card-img-top">
  <div class="card-body">
    <h5 class="card-title">Title</h5>
    <p class="card-text">Text here.</p>
  </div>
</div>
```

### With header and footer

```html
<div class="card">
  <div class="card-header">Header</div>
  <div class="card-body">
    <h5 class="card-title">Title</h5>
    <h6 class="card-subtitle mb-2 text-muted">Subtitle</h6>
    <p class="card-text">Text here.</p>
  </div>
  <div class="card-footer text-muted">Footer</div>
</div>
```

### Controlling card width

Cards take up 100% width by default. Control width via the grid or sizing utilities:

```html
<!-- Via grid -->
<div class="row">
  <div class="col-md-4">
    <div class="card">...</div>
  </div>
</div>

<!-- Via sizing -->
<div class="card w-50">...</div>
```

### Multiple cards in a row — dynamically loaded

For dynamically loaded cards where you don't know how many there will be:

```html
<div class="row row-cols-1 row-cols-md-3 row-cols-lg-4 g-3">
  <div class="col">
    <div class="card h-100">
      <img src="..." class="card-img-top">
      <div class="card-body">
        <h5 class="card-title">Title</h5>
        <p class="card-text">Text here.</p>
      </div>
    </div>
  </div>
</div>
```

`h-100` on the card ensures all cards in a row are **equally tall** — without it, cards with less content would be shorter.

### Card with color

```html
<div class="card text-bg-primary">...</div>
<div class="card text-bg-danger">...</div>
```

---

## 3. Navbar

### Basic structure

```html
<nav class="navbar navbar-expand-md bg-dark navbar-dark">
  <div class="container">

    <!-- Logo / Brand -->
    <a class="navbar-brand" href="#">My App</a>

    <!-- Hamburger button (visible below md) -->
    <button class="navbar-toggler" type="button"
      data-bs-toggle="collapse"
      data-bs-target="#navMenu">
      <span class="navbar-toggler-icon"></span>
    </button>

    <!-- Nav links (collapsed on mobile) -->
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item">
          <a class="nav-link active" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">About</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Contact</a>
        </li>
      </ul>
    </div><!-- /navbar-collapse -->

  </div><!-- /container -->
</nav>
```

### Key parts explained

**`navbar-expand-{breakpoint}`** — from which screen size the navbar is displayed horizontally. Below that it collapses to a hamburger menu. `navbar-expand-md` = horizontal from tablet, hamburger below.

**`navbar-toggler`** — the hamburger button. `data-bs-target` must match the `id` of the collapse div.

**`collapse navbar-collapse`** — the area that collapses on mobile.

**`navbar-nav ms-auto`** — `ms-auto` pushes the links automatically to the right.

**`nav-link active`** — `active` visually marks the current page link.

### Colors

```html
<nav class="navbar bg-dark navbar-dark">...</nav>
<nav class="navbar bg-light navbar-light">...</nav>
<nav class="navbar bg-primary navbar-dark">...</nav>
```

### Fixed & Sticky

```html
<!-- Always visible at the top when scrolling -->
<nav class="navbar fixed-top bg-dark navbar-dark">...</nav>

<!-- Scrolls normally, then sticks at the top -->
<nav class="navbar sticky-top bg-dark navbar-dark">...</nav>
```

> ⚠️ With `fixed-top` the navbar overlaps the content below it. Add `padding-top` to the `body` or first container so the content is not hidden behind the navbar.

---

## 4. Modals

A modal is a **popup dialog** that appears above the rest of the content. Bootstrap handles everything via classes and `data-` attributes — no custom JavaScript needed for basic usage.

### Basic structure

```html
<!-- Trigger button -->
<button class="btn btn-primary"
  data-bs-toggle="modal"
  data-bs-target="#myModal">
  Open Modal
</button>

<!-- Modal -->
<div class="modal fade" id="myModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">

      <!-- Header -->
      <div class="modal-header">
        <h5 class="modal-title">Title</h5>
        <button class="btn-close" data-bs-dismiss="modal"></button>
      </div><!-- /modal-header -->

      <!-- Body -->
      <div class="modal-body">
        Content here.
      </div><!-- /modal-body -->

      <!-- Footer -->
      <div class="modal-footer">
        <button class="btn btn-secondary" data-bs-dismiss="modal">Cancel</button>
        <button class="btn btn-primary">Save</button>
      </div><!-- /modal-footer -->

    </div><!-- /modal-content -->
  </div><!-- /modal-dialog -->
</div><!-- /modal -->
```

### Key parts explained

**`data-bs-toggle="modal"`** — tells Bootstrap this button opens a modal.

**`data-bs-target="#myModal"`** — which modal to open. Must match the modal's `id`.

**`data-bs-dismiss="modal"`** — closes the modal. Works on any element inside the modal.

**`fade`** — adds a fade animation. Remove if no animation is wanted.

### Sizes

```html
<div class="modal-dialog modal-sm">...</div>
<div class="modal-dialog">...</div>                   <!-- default -->
<div class="modal-dialog modal-lg">...</div>
<div class="modal-dialog modal-xl">...</div>
<div class="modal-dialog modal-fullscreen">...</div>
```

### Centered

```html
<div class="modal-dialog modal-dialog-centered">...</div>
```

Without `modal-dialog-centered` the modal appears at the top — with it the modal is vertically centered.

### Scrollable body

```html
<div class="modal-dialog modal-dialog-scrollable">...</div>
```

The modal body gets a scrollbar, header and footer stay fixed.

### Open via JavaScript

```javascript
const modal = new bootstrap.Modal(document.getElementById('myModal'));
modal.show();
modal.hide();
```

---

## 5. Alerts

Alerts are **notice boxes** for messages, errors, successes, or warnings.

### Basic structure

```html
<div class="alert alert-primary">An info message.</div>
<div class="alert alert-success">Successfully saved!</div>
<div class="alert alert-danger">An error occurred.</div>
<div class="alert alert-warning">Please check this.</div>
```

All Bootstrap colors work: `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`.

### With heading

```html
<div class="alert alert-success">
  <h5 class="alert-heading">Saved!</h5>
  <p>Your changes were saved successfully.</p>
</div>
```

### Dismissible

```html
<div class="alert alert-warning alert-dismissible fade show">
  Please check this.
  <button class="btn-close" data-bs-dismiss="alert"></button>
</div>
```

`alert-dismissible` — makes room for the close button.
`fade show` — adds an animation when closing.
`data-bs-dismiss="alert"` — closes the alert, no JavaScript needed.

### Show alerts dynamically via JavaScript

In practice, alerts are often not prepared in the HTML but **shown dynamically** — e.g. after an API request:

```html
<div id="myAlert" class="alert alert-success d-none">
  Successfully saved!
</div>
```

```javascript
const alert = document.getElementById('myAlert');
alert.classList.remove('d-none');
```

---

## 6. Badges

Badges are **small labels** that display additional information — e.g. a counter, a status, or a category.

### Basic structure

```html
<span class="badge bg-primary">New</span>
<span class="badge bg-success">Active</span>
<span class="badge bg-danger">Error</span>
```

### As a counter on a button

```html
<button class="btn btn-primary">
  Messages
  <span class="badge bg-danger ms-1">4</span>
</button>
```

### Pill shape

```html
<span class="badge rounded-pill bg-primary">New</span>
```

### Positioned on an element

Combined with `position-absolute` — e.g. a notification badge on an icon:

```html
<div class="position-relative d-inline-block">
  <i class="bi bi-bell fs-4"></i>
  <span class="badge bg-danger position-absolute top-0 end-0">3</span>
</div>
```

### text-bg- for automatic contrast

```html
<span class="badge text-bg-primary">New</span>
<span class="badge text-bg-warning">Warning</span>
```

---

## 7. List Groups

List groups are **structured lists** — often used for menus, settings, search results, or any list of items.

### Basic structure

```html
<ul class="list-group">
  <li class="list-group-item">Item 1</li>
  <li class="list-group-item">Item 2</li>
  <li class="list-group-item">Item 3</li>
</ul>
```

### With active and disabled items

```html
<ul class="list-group">
  <li class="list-group-item active">Active</li>
  <li class="list-group-item">Normal</li>
  <li class="list-group-item disabled">Disabled</li>
</ul>
```

### Clickable items — as links

```html
<div class="list-group">
  <a href="#" class="list-group-item list-group-item-action active">Home</a>
  <a href="#" class="list-group-item list-group-item-action">About</a>
  <a href="#" class="list-group-item list-group-item-action">Contact</a>
</div>
```

`list-group-item-action` adds a hover effect — important when items are clickable.

### With colors

```html
<ul class="list-group">
  <li class="list-group-item list-group-item-success">Success</li>
  <li class="list-group-item list-group-item-danger">Error</li>
  <li class="list-group-item list-group-item-warning">Warning</li>
</ul>
```

### With badge

```html
<ul class="list-group">
  <li class="list-group-item d-flex justify-content-between align-items-center">
    Messages
    <span class="badge bg-primary rounded-pill">4</span>
  </li>
  <li class="list-group-item d-flex justify-content-between align-items-center">
    Notifications
    <span class="badge bg-danger rounded-pill">12</span>
  </li>
</ul>
```

### Without border — flush

```html
<ul class="list-group list-group-flush">...</ul>
```

Useful when the list group is inside a card:

```html
<div class="card">
  <div class="card-header">My List</div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item">Item 1</li>
    <li class="list-group-item">Item 2</li>
  </ul>
</div>
```

---

## 8. Tables

### Basic structure

```html
<table class="table">
  <thead>
    <tr>
      <th>Name</th>
      <th>Status</th>
      <th>Date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>John Doe</td>
      <td>Active</td>
      <td>17.03.2026</td>
    </tr>
  </tbody>
</table>
```

### Variants

```html
<table class="table table-striped">...</table>     <!-- alternating grey rows -->
<table class="table table-hover">...</table>       <!-- hover effect -->
<table class="table table-bordered">...</table>    <!-- borders everywhere -->
<table class="table table-borderless">...</table>  <!-- no borders -->
<table class="table table-sm">...</table>          <!-- more compact -->
```

Variants can be combined:

```html
<table class="table table-striped table-hover">...</table>
```

### Colored rows

```html
<tr class="table-success"><td>Success</td></tr>
<tr class="table-danger"><td>Error</td></tr>
<tr class="table-warning"><td>Warning</td></tr>
```

### Dark table

```html
<table class="table table-dark table-striped table-hover">...</table>
```

### Responsive table

```html
<div class="table-responsive">
  <table class="table">...</table>
</div>
```

> ⚠️ `table-responsive` goes on the **surrounding div**, not on the table itself.

---

## 9. Forms

### Basic structure

```html
<div class="mb-3">
  <label class="form-label" for="name">Name</label>
  <input type="text" class="form-control" id="name" placeholder="Your name">
</div>

<div class="mb-3">
  <label class="form-label" for="email">Email</label>
  <input type="email" class="form-control" id="email">
</div>

<button class="btn btn-primary">Submit</button>
```

`form-label` — styles the label.
`form-control` — styles the input — full width, border, focus effect.
`mb-3` — spacing between fields.

### Textarea & Select

```html
<textarea class="form-control" rows="3"></textarea>

<select class="form-select">
  <option>Option 1</option>
  <option>Option 2</option>
</select>
```

### Checkbox & Radio

```html
<div class="form-check">
  <input class="form-check-input" type="checkbox" id="check1">
  <label class="form-check-label" for="check1">I agree</label>
</div>

<div class="form-check">
  <input class="form-check-input" type="radio" name="options" id="radio1">
  <label class="form-check-label" for="radio1">Option 1</label>
</div>
```

### Sizes

```html
<input class="form-control form-control-sm">   <!-- small -->
<input class="form-control">                   <!-- normal -->
<input class="form-control form-control-lg">   <!-- large -->
```

### Disabled & Readonly

```html
<input class="form-control" disabled placeholder="Disabled">
<input class="form-control" readonly value="Read only">
```

### Validation states

```html
<input class="form-control is-valid">
<div class="valid-feedback">Looks good!</div>

<input class="form-control is-invalid">
<div class="invalid-feedback">Please fill in this field.</div>
```

### Inline form

```html
<div class="d-flex gap-2">
  <input class="form-control" placeholder="Search...">
  <button class="btn btn-primary">Search</button>
</div>
```

### Input group — attach text or button to input

```html
<div class="input-group">
  <span class="input-group-text">@</span>
  <input type="text" class="form-control" placeholder="Username">
</div>

<div class="input-group">
  <input type="text" class="form-control" placeholder="Search...">
  <button class="btn btn-primary">Search</button>
</div>
```

---

## 10. Spinners

### Variants

```html
<div class="spinner-border"></div>   <!-- circular -->
<div class="spinner-grow"></div>     <!-- pulsing -->
```

### Colors

```html
<div class="spinner-border text-primary"></div>
<div class="spinner-border text-danger"></div>
<div class="spinner-border text-success"></div>
```

### Sizes

```html
<div class="spinner-border spinner-border-sm"></div>  <!-- small -->
<div class="spinner-border"></div>                    <!-- normal -->

<!-- Larger — use sizing utilities -->
<div class="spinner-border" style="width: 3rem; height: 3rem;"></div>
```

### In a button — very common in practice

```html
<button class="btn btn-primary" disabled>
  <span class="spinner-border spinner-border-sm me-2"></span>
  Loading...
</button>
```

### Centered on the page

```html
<div class="d-flex justify-content-center">
  <div class="spinner-border text-primary"></div>
</div>
```

---

## 11. Toasts

Toasts are **short notifications** that appear briefly and then disappear — similar to push notifications on a phone.

### Basic structure

```html
<div class="toast show">
  <div class="toast-header">
    <strong class="me-auto">Title</strong>
    <small>just now</small>
    <button class="btn-close" data-bs-dismiss="toast"></button>
  </div>
  <div class="toast-body">
    Your changes have been saved.
  </div>
</div>
```

`show` — without this class the toast is invisible. Bootstrap adds it via JavaScript.

### Positioning

Toasts are usually shown in a **fixed position** at the edge of the screen:

```html
<div class="position-fixed bottom-0 end-0 p-3">
  <div class="toast show">...</div>
</div>
```

### Trigger via JavaScript

```javascript
const toastEl = document.getElementById('myToast');
const toast = new bootstrap.Toast(toastEl);
toast.show();
```

### Without header

```html
<div class="toast show">
  <div class="toast-body">
    Simple message without header.
  </div>
</div>
```

### With color

```html
<div class="toast show text-bg-success">
  <div class="toast-body">Successfully saved!</div>
</div>
```

> ⚠️ Toasts are more involved than other components in practice because they are almost always controlled via JavaScript. The HTML alone is rarely enough.

---

## 12. Accordion

An accordion is a **collapsible area** — click on a header and the content below expands or collapses. Typical for FAQs or settings.

### Basic structure

```html
<div class="accordion" id="myAccordion">

  <!-- Item 1 -->
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button"
        data-bs-toggle="collapse"
        data-bs-target="#item1">
        Question 1
      </button>
    </h2>
    <div id="item1" class="accordion-collapse collapse show"
      data-bs-parent="#myAccordion">
      <div class="accordion-body">
        Answer 1
      </div>
    </div>
  </div><!-- /accordion-item -->

  <!-- Item 2 -->
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button collapsed"
        data-bs-toggle="collapse"
        data-bs-target="#item2">
        Question 2
      </button>
    </h2>
    <div id="item2" class="accordion-collapse collapse"
      data-bs-parent="#myAccordion">
      <div class="accordion-body">
        Answer 2
      </div>
    </div>
  </div><!-- /accordion-item -->

</div><!-- /accordion -->
```

### Key parts explained

**`data-bs-parent="#myAccordion"`** — ensures only **one item is open at a time**. Remove if multiple items should be open simultaneously.

**`collapse show`** — `show` means this item is open by default.

**`accordion-button collapsed`** — `collapsed` on the button shows the arrow pointing in the right direction when the item is closed.

### Allow multiple open items

```html
<!-- Simply remove data-bs-parent -->
<div id="item1" class="accordion-collapse collapse show">
```

### Flush — without outer border

```html
<div class="accordion accordion-flush" id="myAccordion">
```

Useful when the accordion is inside a card.

---

## 13. Carousel

A carousel is an **image slider** — content is displayed one after another and the user can navigate forward and backward.

### Basic structure

```html
<div id="myCarousel" class="carousel slide">

  <!-- Indicators (dots at the bottom) -->
  <div class="carousel-indicators">
    <button data-bs-target="#myCarousel" data-bs-slide-to="0" class="active"></button>
    <button data-bs-target="#myCarousel" data-bs-slide-to="1"></button>
    <button data-bs-target="#myCarousel" data-bs-slide-to="2"></button>
  </div>

  <!-- Slides -->
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="image1.jpg" class="d-block w-100">
    </div>
    <div class="carousel-item">
      <img src="image2.jpg" class="d-block w-100">
    </div>
    <div class="carousel-item">
      <img src="image3.jpg" class="d-block w-100">
    </div>
  </div>

  <!-- Prev & Next buttons -->
  <button class="carousel-control-prev" data-bs-target="#myCarousel" data-bs-slide="prev">
    <span class="carousel-control-prev-icon"></span>
  </button>
  <button class="carousel-control-next" data-bs-target="#myCarousel" data-bs-slide="next">
    <span class="carousel-control-next-icon"></span>
  </button>

</div><!-- /carousel -->
```

### Key parts explained

**`carousel slide`** — `slide` adds the slide animation. Remove for no animation.

**`carousel-inner`** — the container for all slides.

**`carousel-item active`** — exactly one item must have `active` — this is the first displayed slide.

**`d-block w-100`** — on the image so it takes up the full width.

### With text on the slide

```html
<div class="carousel-item active">
  <img src="image1.jpg" class="d-block w-100">
  <div class="carousel-caption">
    <h5>Title</h5>
    <p>Description here.</p>
  </div>
</div>
```

### Autoplay & interval

```html
<!-- Autoplay with default interval (5 seconds) -->
<div id="myCarousel" class="carousel slide" data-bs-ride="carousel">

<!-- Custom interval per slide (in milliseconds) -->
<div class="carousel-item active" data-bs-interval="2000">
```

### Fade instead of slide

```html
<div id="myCarousel" class="carousel carousel-fade">
```
