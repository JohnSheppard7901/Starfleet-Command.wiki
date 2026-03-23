## Template Literals
 
Template literals use **backticks** (`` ` ``) instead of quotes. They allow multi-line strings and embedding expressions directly with `${}`.
 
```javascript
const name = "Voyager";
const crew = 141;
 
// Old way
const text = "Ship: " + name + ", Crew: " + crew;
 
// Template literal
const text = `Ship: ${name}, Crew: ${crew}`;
```
 
Any valid JavaScript expression works inside `${}`:
 
```javascript
const label = `Status: ${ship.status === "available" ? "Ready" : "On Mission"}`;
const total = `Total crew: ${ships.length * 100}`;
```
 
**Multi-line strings:**
 
```javascript
const html = `
    <div class="card">
        <h5>${ship.name}</h5>
        <p>${ship.captain}</p>
    </div>
`;
```
 
**In practice:** Building HTML strings for DOM injection, constructing fetch URLs, any string that contains variables.
 
---
 
## Ternary Operator
 
A shorthand for `if/else` that returns a value. Syntax: `condition ? valueIfTrue : valueIfFalse`
 
```javascript
// Long form
let color;
if (ship.status === "available") {
    color = "bg-success";
} else {
    color = "bg-danger";
}
 
// Ternary
const color = ship.status === "available" ? "bg-success" : "bg-danger";
```
 
Especially useful inside template literals:
 
```javascript
`<span class="${ship.status === "available" ? "bg-success" : "bg-danger"}">`
```
 
**In practice:** Setting CSS classes, labels, or values conditionally inline.  
**Caveat:** Don't nest ternaries — if you need more than one condition, use `if/else` for readability.
 
---
 
## Nullish Coalescing Operator (??)
 
Returns the right side if the left side is `null` or `undefined`, otherwise returns the left side.
 
```javascript
const missionId = ship.missionId ?? "—";
// If ship.missionId is null → "—"
// If ship.missionId is 3    → 3
```
 
**vs `||` (OR operator):** `||` also triggers on falsy values like `0`, `""`, `false`. `??` only triggers on `null` and `undefined` — more precise.
 
```javascript
const crew = ship.crewSize || "Unknown";  // Wrong: 0 crew would show "Unknown"
const crew = ship.crewSize ?? "Unknown";  // Correct: only null/undefined shows "Unknown"
```
 
**In practice:** Displaying fallback values for missing or null data fields.
 
---
 
## Arrow Functions
 
A shorter syntax for functions. Two forms:
 
```javascript
// Standard function
function greet(name) {
    return "Hello " + name;
}
 
// Arrow function — with curly braces, needs explicit return
const greet = (name) => {
    return "Hello " + name;
};
 
// Arrow function — without curly braces, returns automatically
const greet = (name) => "Hello " + name;
```
 
**Important:** With curly braces `{}` you must write `return` explicitly. Without them, the expression is returned automatically.
 
```javascript
// Common mistake — no return, map gets undefined for every element
const names = ships.map((ship) => {
    ship.name;  // ❌ missing return
});
 
// Correct
const names = ships.map((ship) => {
    return ship.name;  // ✅
});
 
// Or without braces
const names = ships.map((ship) => ship.name);  // ✅
```
 
Single parameter — parentheses are optional:
 
```javascript
const names = ships.map(ship => ship.name);
```
 
**In practice:** Callbacks for array methods, event listeners, any short function expression.
 
---
 
## Scope & Global Variables
 
**Scope** determines where a variable is accessible. Variables declared with `let` or `const` are scoped to the block `{}` they are declared in.
 
```javascript
function loadShips() {
    const ships = await response.json();  // only accessible inside loadShips
}
 
console.log(ships);  // ❌ ReferenceError — ships doesn't exist here
```
 
To share data across functions, declare variables at the **top level** (global scope):
 
```javascript
let ships = [];      // accessible everywhere in the file
let missions = [];
 
async function loadShips() {
    ships = await response.json();  // assigns to the global variable, no let/const
    renderShips(ships);
}
```
 
**Important:**
- Use `let` for variables that will be reassigned (like `ships = []`)
- Use `const` for values that won't be reassigned
- Never use `var` — it has confusing function-scoped behavior and is considered outdated
 
**Shadowing:** If you declare a variable with the same name inside a function, it creates a local copy and the global is not updated:
 
```javascript
let missions = [];
 
async function loadMissions() {
    const missions = await response.json();  // ❌ shadows the global — global stays []
    missions = await response.json();        // ✅ assigns to the global
}
```
 
---
 
## Type Conversion
 
JavaScript is loosely typed — values have types (`string`, `number`, `boolean`, etc.) and sometimes you need to convert between them explicitly.
 
### String to Number
 
```javascript
parseInt("3");      // 3       — whole number
parseFloat("3.5");  // 3.5     — decimal number
Number("3");        // 3       — any number
```
 
`parseInt` is the most common for IDs and integer values.
 
### Number to String
 
```javascript
String(3);          // "3"
(3).toString();     // "3"
`${3}`;             // "3"  — template literal converts automatically
```
 
### Why this matters
 
`dataset` values (from `data-*` attributes) and `select.value` are always **strings**, even if the underlying data is a number:
 
```javascript
// data-ship-id="3" in HTML
const shipId = e.target.dataset.shipId;  // "3" (string)
 
// db.json has id: 3 (number)
ships.find(s => s.id === shipId);        // ❌ "3" !== 3, always undefined
 
// Fix: convert before comparing
const shipId = parseInt(e.target.dataset.shipId);
ships.find(s => s.id === shipId);        // ✅
```
 
---
 
## Object Shorthand
 
When an object key and the variable name are the same, you can use shorthand:
 
```javascript
const name = "USS Voyager";
const status = "available";
 
// Long form
const ship = { name: name, status: status };
 
// Shorthand
const ship = { name, status };
```
 
Common in `JSON.stringify` for fetch request bodies:
 
```javascript
const shipId = 3;
const missionId = 7;
 
body: JSON.stringify({ shipId, missionId })
// same as: JSON.stringify({ shipId: shipId, missionId: missionId })
```
 
---
 
## Spread Operator (...)
 
Copies all elements of an array or object into a new one. Useful when you want a copy instead of a reference.
 
```javascript
// Copy an array
const original = [1, 2, 3];
const copy = [...original];  // new array, not the same reference
 
// Merge arrays
const combined = [...ships, ...newShips];
```
 
Most relevant use case: copying before sorting (since `sort` mutates the original):
 
```javascript
const sorted = [...ships].sort((a, b) => a.crewSize - b.crewSize);
// original ships array is unchanged
```
 
---
 
## Strict Equality (===)
 
JavaScript has two equality operators:
 
| Operator | Name | Behavior |
|----------|------|----------|
| `==` | Loose equality | Converts types before comparing |
| `===` | Strict equality | No type conversion — type AND value must match |
 
```javascript
1 == "1"   // true  — string "1" gets converted to number
1 === "1"  // false — different types
 
null == undefined   // true
null === undefined  // false
```
 
**Always use `===`** — `==` leads to subtle bugs because of implicit type conversion.
 
---
 
## console Methods
 
Useful for debugging:
 
```javascript
console.log("value:", ship);       // general output
console.warn("something odd");     // yellow warning
console.error("something broke");  // red error
console.table(ships);              // renders array of objects as a table — very useful
```
 
`console.table` is particularly helpful when working with arrays of objects — it displays them in a readable grid instead of collapsed objects.
 