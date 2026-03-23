## Basic Array Operations

Arrays are ordered lists. Elements are accessed by index, starting at 0.
```javascript
const ships = ["Enterprise", "Voyager", "Defiant"];
ships[0];  // "Enterprise"
ships[2];  // "Defiant"
ships.length;  // 3
```

### Adding & Removing Elements
```javascript
const ships = ["Enterprise", "Voyager"];

ships.push("Defiant");       // adds to end   → ["Enterprise", "Voyager", "Defiant"]
ships.pop();                 // removes last  → ["Enterprise", "Voyager"]
ships.unshift("Titan");      // adds to start → ["Titan", "Enterprise", "Voyager"]
ships.shift();               // removes first → ["Enterprise", "Voyager"]
```

**push/pop** are the most common — they operate on the end of the array and are efficient.  
**shift/unshift** operate on the start — less common in practice.

### splice — Add or Remove at Any Position

`splice(startIndex, deleteCount, ...itemsToAdd)`
```javascript
const ships = ["Enterprise", "Voyager", "Defiant"];

ships.splice(1, 0, "Titan");  // at index 1, delete 0, insert "Titan"
// ["Enterprise", "Titan", "Voyager", "Defiant"]

ships.splice(2, 1);           // at index 2, delete 1
// ["Enterprise", "Titan", "Defiant"]
```

**Caveat:** `splice` mutates the original array.

### slice — Copy Part of an Array

`slice(startIndex, endIndex)` — endIndex is exclusive, original is not changed.
```javascript
const ships = ["Enterprise", "Voyager", "Defiant", "Titan"];

ships.slice(1, 3);   // ["Voyager", "Defiant"]
ships.slice(2);      // ["Defiant", "Titan"] — from index 2 to end
```

**In practice:** Pagination, taking the first N items, copying before sorting.
```javascript
const topThree = ships.slice(0, 3);
```

---

## Higher-Order Array Methods


## forEach
 
Iterates over every element. Use when you want to **do something** with each element but don't need a return value.
 
```javascript
const ships = ["Enterprise", "Voyager", "Defiant"];
 
ships.forEach((ship) => {
    console.log(ship);
});
// Enterprise
// Voyager
// Defiant
```
 
**In practice:** DOM manipulation, logging, triggering side effects.  
**Note:** You cannot `break` out of a `forEach`. Use a regular `for` loop if you need early exit.
 
---
 
## map
 
Transforms every element and returns a **new array of the same length**. The original array is not changed.
 
```javascript
const ships = [
    { name: "USS Voyager", crewSize: 141 },
    { name: "USS Defiant", crewSize: 50 }
];
 
const names = ships.map((ship) => ship.name);
// ["USS Voyager", "USS Defiant"]
```
 
**In practice:** Building HTML strings, extracting a specific field from an array of objects, transforming data before rendering.
 
```javascript
// Building HTML — used in Starfleet Command
const allCards = ships.map((ship) => `<div class="card">${ship.name}</div>`);
container.innerHTML = allCards.join("");
```
 
---
 
## filter
 
Returns a **new array** containing only the elements that pass the condition. Does not change the original.
 
```javascript
const ships = [
    { name: "USS Voyager", status: "available" },
    { name: "USS Titan", status: "mission" },
    { name: "USS Defiant", status: "available" }
];
 
const availableShips = ships.filter((ship) => ship.status === "available");
// [{ name: "USS Voyager", ... }, { name: "USS Defiant", ... }]
```
 
**In practice:** Filtering lists before rendering, removing items from a display, counting with `.length`.
 
```javascript
// Counting — used in Starfleet Command
const inProgressCount = missions.filter(m => m.status === "in progress").length;
```
 
---
 
## find
 
Returns the **first element** that matches the condition, or `undefined` if nothing matches. Use when you expect exactly one result.
 
```javascript
const ships = [
    { id: "1", name: "USS Enterprise" },
    { id: "2", name: "USS Voyager" }
];
 
const ship = ships.find((s) => s.id === "2");
// { id: "2", name: "USS Voyager" }
```
 
**vs filter:** `filter` always returns an array. `find` returns a single object. Use `find` when looking up by ID or unique value.
 
**In practice:** Looking up a specific record by ID — e.g. when a button is clicked and you need the matching object.
 
```javascript
// Used in Starfleet Command
const ship = ships.find((s) => s.id === shipId);
queryAndSetDetailsModalElements(ship);
```
 
---
 
## some
 
Returns `true` if **at least one** element satisfies the condition, otherwise `false`. Stops as soon as it finds a match.
 
```javascript
const ships = [
    { name: "USS Voyager", status: "available" },
    { name: "USS Titan", status: "mission" }
];
 
const hasAvailable = ships.some((ship) => ship.status === "available");
// true
```
 
**In practice:** Checking before rendering a button (e.g. "only show Dispatch if there are available ships"), validation checks.
 
```javascript
// Example: disable dispatch button if no ships are available
if (!ships.some(s => s.status === "available")) {
    dispatchBtn.disabled = true;
}
```
 
---
 
## every
 
Returns `true` if **all** elements satisfy the condition, otherwise `false`. Stops as soon as it finds one that doesn't match.
 
```javascript
const missions = [
    { status: "completed" },
    { status: "completed" },
    { status: "pending" }
];
 
const allDone = missions.every((m) => m.status === "completed");
// false
```
 
**In practice:** Form validation (are all fields filled?), checking if a fleet is ready, verifying all items meet a condition before proceeding.
 
---
 
## reduce
 
Aggregates an array into a **single value**. That value can be a number, string, object, or even another array.
 
The callback receives two parameters: the **accumulator** (the running result) and the **current element**. The second argument to `reduce` is the initial value of the accumulator.
 
```javascript
const ships = [
    { name: "USS Enterprise", crewSize: 1012 },
    { name: "USS Voyager", crewSize: 141 },
    { name: "USS Defiant", crewSize: 50 }
];
 
const totalCrew = ships.reduce((total, ship) => total + ship.crewSize, 0);
// 1203
```
 
**Step by step:**
- Start: `total = 0`
- After Enterprise: `total = 0 + 1012 = 1012`
- After Voyager: `total = 1012 + 141 = 1153`
- After Defiant: `total = 1153 + 50 = 1203`
 
**In practice:** Summing values, building objects from arrays, grouping data.
 
```javascript
// Group ships by status
const grouped = ships.reduce((acc, ship) => {
    const key = ship.status;
    if (!acc[key]) acc[key] = [];
    acc[key].push(ship);
    return acc;
}, {});
// { available: [...], mission: [...] }
```
 
> `reduce` is the most powerful but also hardest to read. Use simpler methods (`filter`, `map`) where possible — only reach for `reduce` when you genuinely need to aggregate.
 
---
 
## sort
 
Sorts the array **in place** (mutates the original). Returns the same array.
 
```javascript
const ships = ["USS Voyager", "USS Enterprise", "USS Defiant"];
 
ships.sort();
// ["USS Defiant", "USS Enterprise", "USS Voyager"]
```
 
For numbers or objects, always provide a **compare function** — the default sort converts everything to strings which gives wrong results for numbers:
 
```javascript
// Sort by crew size ascending
ships.sort((a, b) => a.crewSize - b.crewSize);
 
// Sort by crew size descending
ships.sort((a, b) => b.crewSize - a.crewSize);
 
// Sort alphabetically by name
ships.sort((a, b) => a.name.localeCompare(b.name));
```
 
**Important:** Because `sort` mutates the original array, sort a copy if you need to preserve order:
 
```javascript
const sorted = [...ships].sort((a, b) => a.crewSize - b.crewSize);
```
 
---
 
## includes
 
Returns `true` if the array contains the given value, otherwise `false`. Simple equality check — no callback needed.
 
```javascript
const statuses = ["available", "mission", "decommissioned"];
 
statuses.includes("available");  // true
statuses.includes("destroyed");  // false
```
 
**In practice:** Checking membership in a list of allowed values, toggling selections, validating inputs.
 
```javascript
const validStatuses = ["available", "mission", "pending"];
if (!validStatuses.includes(ship.status)) {
    console.warn("Unknown status:", ship.status);
}
```
 
---
 
## Chaining
 
Methods can be chained — each returns a new array that the next method operates on:
 
```javascript
// Names of available ships, sorted alphabetically
const result = ships
    .filter(s => s.status === "available")
    .map(s => s.name)
    .sort();
```
 
> Keep chains readable — if it gets hard to follow, break it into named variables.