## The Problem: Waiting Without Blocking
 
JavaScript in the browser runs on a **single thread**. That means it can only do one thing at a time. If you were to wait for a network request synchronously, the entire page would freeze — no UI updates, no event handling — until the response arrives.
 
Async/Await solves this by allowing a function to **pause and hand control back to the browser** while waiting, without blocking anything else.
 
> **Note for backend developers:** This is different from Java/C# threading. No second thread takes over during the wait. It's cooperative multitasking on one thread — the browser just does other work while the Promise is pending.
 
---
 
## Promises: The Foundation
 
Before Async/Await, there were Promises. A Promise is an object that represents a value that **will be available in the future** — or may fail.
 
```javascript
fetch('/api/ships')           // returns a Promise immediately
  .then(res => res.json())    // called when Promise resolves
  .catch(err => console.error(err));
```
 
Async/Await is **syntactic sugar over Promises** — it doesn't replace them, it just makes them easier to read.
 
---
 
## `async` Functions
 
Adding `async` to a function does two things:
 
1. The function always **returns a Promise** (even if you return a plain value).
2. The `await` keyword is now allowed inside it.
 
```javascript
async function getShip(id) {
  return { id, name: 'Millennium Falcon' }; // automatically wrapped in Promise.resolve(...)
}
 
// Equivalent to:
function getShip(id) {
  return Promise.resolve({ id, name: 'Millennium Falcon' });
}
```
 
---
 
## The `await` Keyword
 
`await` pauses execution **inside the async function** until the Promise resolves. The thread itself is not blocked — the browser stays responsive.
 
```javascript
async function loadMission(id) {
  const mission = await getMissionById(id);   // pauses here until resolved
  const ship = await getShipById(mission.shipId); // then pauses here
  return { mission, ship };
}
```
 
**What happens step by step:**
 
1. `getMissionById(id)` is called → returns a Promise immediately.
2. `await` suspends `loadMission` and gives control back to the browser.
3. When the response arrives, a free execution slot picks up where it left off.
4. `getShipById(...)` is called → same process repeats.
 
### Error Handling
 
Use `try / catch` — it works just like synchronous code:
 
```javascript
async function loadMission(id) {
  try {
    const mission = await getMissionById(id);
    return mission;
  } catch (error) {
    console.error('Failed to load mission:', error);
  }
}
```
 
---
 
## `Promise.all` — Parallel Execution
 
### The Problem with Sequential `await`
 
When requests are **independent of each other**, awaiting them one by one is wasteful:
 
```javascript
// ❌ Sequential — total time = sum of all request times
async function loadAllShips(missions) {
  for (const mission of missions) {
    await getShipById(mission.shipId); // waits before starting the next
  }
}
```
 
If each request takes 200ms and you have 5 missions, this takes **1000ms**.
 
### `Promise.all` runs them in parallel
 
```javascript
// ✅ Parallel — total time ≈ slowest single request
async function loadAllShips(missions) {
  const ships = await Promise.all(
    missions.map(async (mission) => {
      return await getShipById(mission.shipId);
    })
  );
  return ships; // array of results, in the same order as missions
}
```
 
With the same 5 requests at 200ms each, this takes **~200ms** total.
 
### How it works
 
- `missions.map(async ...)` — creates an array of Promises (all started immediately).
- `Promise.all([...])` — takes that array and returns a new Promise.
- That Promise resolves **when every Promise in the array has resolved**.
- The result is an **array of resolved values**, in the same order as the input.
 
### Failure behavior
 
`Promise.all` is **all-or-nothing**: if any single Promise rejects, the whole thing rejects immediately.
 
```javascript
// If getShipById fails for even one mission, the catch fires
try {
  const ships = await Promise.all(missions.map(...));
} catch (error) {
  console.error('At least one request failed:', error);
}
```
 
> If you want all results even when some fail, use `Promise.allSettled()` instead — it returns an array of objects with `{ status: 'fulfilled' | 'rejected', value | reason }`.
 
---
 
## Quick Reference
 
| Concept | What it does |
|---|---|
| `async function` | Returns a Promise; enables use of `await` |
| `await` | Pauses the function until the Promise resolves |
| `Promise.all([...])` | Runs all Promises in parallel; resolves when all are done |
| `Promise.allSettled([...])` | Like `Promise.all`, but never rejects — returns all results |
 