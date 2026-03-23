
The DOM (Document Object Model) is the browser's representation of your HTML as a tree of objects. JavaScript can read and modify this tree — changing content, styles, and structure in real time.
 
---
 
## Selecting Elements
 
Before you can change anything, you need a **reference** to the element. Think of it like a variable that points directly to an HTML tag — through that reference you can read and modify everything about it.
 
### `document.getElementById(id)`
 
Returns the single element with the matching `id`. Since IDs must be unique in HTML, this always returns exactly one element (or `null` if not found).
 
```javascript
const successAlert = document.getElementById("successAlert");
const submitBtn = document.getElementById("submitBtn");
```
 
### `document.querySelector(selector)`
 
Returns the **first** element that matches a CSS selector. More flexible than `getElementById` because it accepts any selector you'd also write in CSS.
 
```javascript
const ul = container.querySelector("ul");       // first <ul> inside container
const card = document.querySelector(".card");   // first element with class "card"
```
 
### `document.querySelectorAll(selector)`
 
Returns a **NodeList** of **all** elements matching a CSS selector. Use this when you need multiple elements — for example all buttons, or all elements with a specific attribute.
 
```javascript
document.querySelectorAll(".card")              // all elements with class "card"
document.querySelectorAll("[data-ship-id]")     // all elements with that attribute
document.querySelectorAll("button")             // all <button> tags
```
 
> **NodeList vs Array:** A NodeList looks like an array and you can call `.forEach()` on it — but it is not a real array. `.map()` and `.filter()` won't work directly. If you need those, convert it first:
> ```javascript
> Array.from(document.querySelectorAll("input")).map(input => input.value);
> ```
 
---
 
## Reading & Writing Content
 
### `innerHTML`
 
Gets or sets the **HTML content** of an element. Use this for normal display elements like `<div>`, `<p>`, `<span>`, `<td>` etc. When setting, the string is parsed as HTML — so tags work.
 
```javascript
// Writing
element.innerHTML = `<span class="badge text-bg-success">available</span>`;
 
// Clearing an element
missionTableBody.innerHTML = "";
 
// Building and inserting a list of items from an array
const allCards = ships.map(ship => `<div class="card">${ship.name}</div>`);
shipsContainer.innerHTML = allCards.join("");
```
 
> ⚠️ Never set `innerHTML` with unsanitized user input — injected HTML can execute scripts (XSS attack).
 
### `textContent`
 
Gets or sets the **plain text** content of an element. Unlike `innerHTML`, it does **not** parse HTML — any tags you write are treated as literal text. Use this when you only want to display text and don't need HTML tags.
 
```javascript
element.textContent = "Mission complete";   // safe, no HTML parsing
element.textContent = "<b>bold</b>";        // renders literally as "<b>bold</b>"
```
 
> **Rule of thumb:** If you're only inserting text (no tags needed), prefer `textContent` over `innerHTML` — it's safer and slightly faster.
 
### `value`
 
Used **only on form elements** (`<input>`, `<select>`, `<textarea>`) to get or set their current value. `innerHTML` does not work for reading what a user typed — only `value` does.
 
```javascript
// Reading what the user typed
let name = missionName.value;
let difficulty = missionDifficulty.value;
 
// Pre-filling a form field
document.getElementById("dispatchModalMissionName").value = mission.name;
```
 
---
 
## Working with Classes
 
### `classList.add()` / `classList.remove()`
 
Adds or removes one or more CSS classes **without touching the rest**. This is the safe, targeted way to change classes.
 
```javascript
// Show a hidden element (Bootstrap's d-none sets display: none)
successAlert.classList.remove("d-none");
 
// Swap status badge color
statusElement.classList.remove("text-bg-success", "text-bg-danger");
statusElement.classList.add(ship.status === "available" ? "text-bg-success" : "text-bg-danger");
 
// Add multiple classes at once
li.classList.add("list-group-item", "d-flex", "justify-content-between");
```
 
### `classList.toggle()`
 
Adds the class if it's absent, removes it if it's present. Perfect for on/off states.
 
```javascript
sidebar.classList.toggle("collapsed");       // open/close a sidebar
document.body.classList.toggle("dark-mode"); // light/dark mode switch
btn.classList.toggle("disabled");            // enable/disable a button
```
 
### `className`
 
A string containing **all** classes on the element. Writing to it **replaces everything** — all existing classes are gone.
 
```javascript
// Reading — returns something like "card h-100 border-danger"
console.log(element.className);
 
// Writing — replaces ALL existing classes at once
element.className = "badge text-bg-success";
```
 
> Use `classList` for targeted changes. Only use `className` when you intentionally want to replace all classes at once — for example when building a fresh element from scratch.
 
---
 
## Manipulating Styles Directly
 
### `element.style`
 
Sets CSS properties directly on an element via JavaScript. Use it for dynamic values that can't be defined upfront in a CSS class.
 
```javascript
element.style.display = "none";
element.style.backgroundColor = "#ff0000";  // camelCase, not kebab-case!
element.style.width = "200px";              // always include the unit
```
 
> **Prefer `classList` over `style`** whenever possible — keeping styles in CSS classes is cleaner and easier to maintain. Use `element.style` only when the value is truly dynamic (e.g. a width calculated from user input).
 
---
 
## Creating & Inserting Elements
 
### `document.createElement()` + `appendChild()`
 
`createElement` creates a new element **in memory** — it's not in the DOM yet. `appendChild` inserts it as the **last child** of a parent.
 
```javascript
// Build a list item with a button from scratch
let li = document.createElement("li");
li.classList.add("list-group-item", "d-flex", "justify-content-between");
 
let span = document.createElement("span");
span.textContent = mission.name;
 
let deleteBtn = document.createElement("button");
deleteBtn.classList.add("btn", "btn-outline-danger");
deleteBtn.textContent = "Delete";
 
li.appendChild(span);       // span goes inside li
li.appendChild(deleteBtn);  // button goes after span, inside li
ul.appendChild(li);         // li goes into the <ul>
```
 
> The order of `appendChild` calls matters — elements are added in the order you call it.
 
### `insertAdjacentHTML(position, html)`
 
Inserts an HTML string at a specific position relative to an element — **without replacing existing content**. More flexible than setting `innerHTML` when you want to append rather than overwrite.
 
| Position | Where it inserts |
|---|---|
| `"beforebegin"` | Before the element itself |
| `"afterbegin"` | Inside the element, before its first child |
| `"beforeend"` | Inside the element, after its last child ✅ most common |
| `"afterend"` | After the element itself |
 
```javascript
// Append a new row to a table without wiping existing rows
missionTableBody.insertAdjacentHTML("beforeend", `
    <tr>
        <td>${mission.name}</td>
        <td>${mission.status}</td>
    </tr>
`);
```
 
---
 
## Cloning & Replacing Elements
 
### `cloneNode(deep)` + `replaceWith()`
 
`cloneNode(true)` creates a deep copy of an element — same content and attributes, but **no event listeners**. `replaceWith()` swaps the old element in the DOM with the new one.
 
```javascript
const oldBtn = document.getElementById("modalConfirmDispatchBtn");
const newBtn = oldBtn.cloneNode(true);  // deep copy, no listeners attached
oldBtn.replaceWith(newBtn);             // swap in the DOM
newBtn.addEventListener("click", handleDispatch); // attach one clean listener
```
 
**Why is this useful?** Every time a modal opens you might want to register a fresh click handler. If you call `addEventListener` on the same button multiple times, the handlers **stack up** — one click fires the handler 3, 4, 5 times. Cloning gives you a clean slate.
 
### `closest(selector)`
 
Travels **up** the DOM tree from an element and returns the first ancestor that matches the selector. Very useful when you click on a child element but need a reference to its parent.
 
```javascript
// User clicks the <i> icon inside a button — e.target is the <i>, not the button
deleteBtn.addEventListener("click", (e) => {
    const li = e.target.closest("li"); // finds the parent <li> no matter what was clicked
    li.remove();
});
```
 
---
 
## Quick Reference
 
| Method / Property | What it does |
|---|---|
| `getElementById(id)` | Select one element by ID |
| `querySelector(sel)` | Select first match by CSS selector |
| `querySelectorAll(sel)` | Select all matches → NodeList |
| `innerHTML` | Get/set HTML content (parses tags) |
| `textContent` | Get/set plain text content (no HTML parsing) |
| `value` | Get/set value of form inputs |
| `classList.add/remove` | Add or remove specific classes |
| `classList.toggle` | Flip a class on/off |
| `className` | Get/set the full class string (replaces all) |
| `element.style.property` | Set a CSS property directly |
| `createElement(tag)` | Create a new element (not yet in DOM) |
| `appendChild(el)` | Insert element as last child |
| `insertAdjacentHTML(pos, html)` | Insert HTML string without replacing existing content |
| `cloneNode(true)` | Deep copy of an element, without event listeners |
| `replaceWith(el)` | Swap element in the DOM |
| `closest(sel)` | Find nearest matching ancestor |
 