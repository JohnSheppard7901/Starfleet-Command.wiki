
Events are signals the browser fires when something happens — a click, a form submission, a key press. You register a function to react to them with `addEventListener`.
 
---
 
## `addEventListener(event, handler)`
 
Attaches a function (the **handler** or **callback**) that runs when the specified event fires on that element.
 
```javascript
// Simple click on a button
resetBtn.addEventListener("click", () => {
    createMissionForm.reset();
});
 
// Form submit — note: async handlers work fine here
createMissionForm.addEventListener("submit", async (e) => {
    e.preventDefault(); // stop the browser's default form submission
    // ...
});
```
 
### `e.preventDefault()`
 
Many HTML elements have built-in browser behavior for events — a form submission navigates to a new page, a link follows its `href`. `preventDefault()` cancels that default action, leaving full control to your JavaScript.
 
### Multiple listeners on one element
 
You can attach as many listeners as you want to an element. They all fire independently:
 
```javascript
btn.addEventListener("click", logClick);
btn.addEventListener("click", handleDispatch); // both run on click
```
 
> **Watch out for duplicates.** If the same listener is registered multiple times (e.g. inside a function that runs on every render), each click fires it multiple times. The `cloneNode + replaceWith` pattern (see DOM Manipulation) is a clean solution for this.
 
### Common event types
 
| Event | Fires when... |
|---|---|
| `"click"` | User clicks the element |
| `"submit"` | A `<form>` is submitted |
| `"input"` | Value of an input changes (every keystroke) |
| `"change"` | Value changes and element loses focus |
| `"keydown"` | A key is pressed |
| `"DOMContentLoaded"` | HTML is fully parsed (before images load) |
 
---
 
## `event.target`
 
The **event object** (`e` or `event`) is automatically passed to every handler. `e.target` is the specific element that was actually clicked (or triggered the event).
 
```javascript
document.querySelectorAll("[data-ship-id]").forEach((btn) => {
    btn.addEventListener("click", (e) => {
        console.log(e.target); // the exact button element that was clicked
    });
});
```
 
### `event.target` vs `this` vs `event.currentTarget`
 
| | Points to... |
|---|---|
| `e.target` | The element that was actually clicked (could be a child) |
| `e.currentTarget` | The element the listener is attached to |
 
This distinction matters with **event delegation** — attaching one listener to a parent and letting clicks on children bubble up:
 
```javascript
// One listener on the table, catches clicks on any row's button
missionTableBody.addEventListener("click", (e) => {
    if (e.target.matches("button")) {
        // e.target = the button that was clicked
        // e.currentTarget = missionTableBody
    }
});
```
 
---
 
## `dataset` — Reading `data-*` Attributes
 
HTML allows custom attributes with the `data-` prefix. JavaScript exposes them on any element via the `.dataset` property.
 
```html
<!-- In the HTML template string -->
<button data-ship-id="${ship.id}" data-mission-id="${mission.id}">Details</button>
```
 
```javascript
btn.addEventListener("click", (e) => {
    const shipId = e.target.dataset.shipId;       // reads data-ship-id
    const missionId = e.target.dataset.missionId; // reads data-mission-id
});
```
 
### Naming convention
 
HTML attribute names are **kebab-case** (`data-ship-id`), but JavaScript converts them to **camelCase** automatically (`dataset.shipId`).
 
| HTML attribute | JS access |
|---|---|
| `data-ship-id` | `element.dataset.shipId` |
| `data-mission-id` | `element.dataset.missionId` |
| `data-bs-target` | `element.dataset.bsTarget` |
 
### Why use `data-*` attributes?
 
They let you embed IDs or metadata directly in the HTML, so event handlers can identify what to act on — without maintaining a separate mapping between DOM elements and data.
 
```javascript
// Pattern used throughout the project:
// 1. Render HTML with data-* attribute containing the ID
const html = `<button data-mission-id="${mission.id}">Dispatch</button>`;
 
// 2. After rendering, query those elements and read the ID in the click handler
document.querySelectorAll("[data-mission-id]").forEach((btn) => {
    btn.addEventListener("click", (e) => {
        const missionId = e.target.dataset.missionId;
        const mission = missions.find(m => m.id === missionId);
        queryAndSetDispatchModalElements(mission);
    });
});
```
 
---
 
## Quick Reference
 
| Concept | What it does |
|---|---|
| `el.addEventListener("click", fn)` | Registers `fn` to run on click |
| `e.preventDefault()` | Cancels the browser's default action |
| `e.target` | The element that triggered the event |
| `e.currentTarget` | The element the listener is attached to |
| `element.dataset.someKey` | Reads `data-some-key` attribute |
 