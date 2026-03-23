
## Overview
 
CRUD stands for the four basic operations on data:
 
| Operation | HTTP Method | Example |
|-----------|-------------|---------|
| **C**reate | POST | Add a new mission |
| **R**ead | GET | Load all ships |
| **U**pdate | PUT / PATCH | Update ship status |
| **D**elete | DELETE | Remove a mission |
 
--- 
## Request Structure Summary
 
```javascript
const response = await fetch("URL", {
    method: "POST" | "PATCH" | "PUT" | "DELETE",  // omit for GET
    headers: {
        "Content-Type": "application/json"         // required when sending a body
    },
    body: JSON.stringify({ key: value })           // omit for GET and DELETE
});
 
if (!response.ok) {
    console.error("Request failed:", response.status);
    return;
}

const data = await response.json();  // parse response body
```

`fetch` returns a **Promise** — it doesn't block execution while waiting for the server. Use `async/await` to handle it cleanly.
 
Two `await` calls are needed:
1. `await fetch(...)` — waits for the HTTP response (headers)
2. `await response.json()` — waits for the response body to be parsed as JSON
 
**Always make your function `async` if you use `await` inside it.**

---
 
## Error Handling
 
`fetch` does **not** throw an error for HTTP error responses (like 404 or 500) — it only throws for network failures. Always check `response.ok`:
 
```javascript
const response = await fetch("http://localhost:3001/ships/999");
 
if (!response.ok) {
    console.error("Request failed:", response.status);
    return;
}
 
const ship = await response.json();
```
 
For more robust error handling, wrap in `try/catch`:
 
```javascript
try {
    const response = await fetch("http://localhost:3001/ships");
    const ships = await response.json();
} catch (error) {
    console.error("Network error:", error);
}
```
 
---
 
## Refreshing the UI After Mutations
 
After a POST, PATCH, or DELETE, the server data has changed but the UI hasn't. You need to re-fetch and re-render:
 
```javascript
async function deleteMission(missionId) {
    await fetch(`http://localhost:3001/missions/${missionId}`, {
        method: "DELETE"
    });
 
    // Re-fetch and re-render so the UI reflects the change
    await loadMissions();
}
```
 
**Alternative:** Manipulate the DOM directly without re-fetching — faster, but requires keeping local state in sync manually. Re-fetching is simpler and safer, especially while learning.
 
---
 
## JSON Server Specifics
 
JSON Server is a mock REST API used for development. It behaves like a real API but stores data in `db.json`.
 
- All IDs are auto-generated on POST
- IDs may be returned as strings (`"1"`) even if stored as numbers — always use `parseInt()` when comparing with `===`
- Changes are written directly to `db.json` — reset by restoring the file manually
- Supports filtering via query params: `?status=available`, `?shipId=3`

 
---
 
## GET — Read Data
 
Loads data from the server. GET is the default method — no extra configuration needed.
 
### All records
 
```javascript
const response = await fetch("http://localhost:3001/ships");
const ships = await response.json();
```
 
### Single record by ID
 
```javascript
const response = await fetch("http://localhost:3001/ships/3");
const ship = await response.json();
```
 
### With query parameters (filtering)
 
```javascript
// JSON Server supports filtering via query params
const response = await fetch("http://localhost:3001/ships?status=available");
const availableShips = await response.json();
```
 
**In practice:** Loading page data on startup, fetching a single record for a detail view.
 
---
 
## POST — Create Data
 
Sends a new record to the server. Requires `method`, `headers`, and `body`.
 
```javascript
const response = await fetch("http://localhost:3001/missions", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        name: "Border Patrol",
        status: "pending",
        shipId: null
    })
});
 
const createdMission = await response.json();
// Server returns the created object, including the generated id
```
 
**Key points:**
- `headers` tells the server the body is JSON
- `body` must be a string — use `JSON.stringify()` to convert an object
- The server returns the newly created object (including its auto-generated `id`)
- JSON Server automatically generates the `id`
 
### Preventing default form submission
 
When using an HTML form, always call `e.preventDefault()` to stop the page from reloading:
 
```javascript
form.addEventListener("submit", async (e) => {
    e.preventDefault();  // without this, the page reloads
    // fetch logic here
});
```
 
---
 
## PATCH — Partial Update
 
Updates **only the specified fields** of an existing record. All other fields remain unchanged.
 
```javascript
const response = await fetch("http://localhost:3001/ships/3", {
    method: "PATCH",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        status: "mission",
        missionId: 7
    })
});
 
const updatedShip = await response.json();
```
 
The URL includes the record ID: `/ships/3`  
Only `status` and `missionId` are updated — everything else (name, captain, weapons, etc.) stays as is.
 
**In practice:** Updating a single field like status, assigning a relationship between two records.
 
---
 
## PUT — Full Replace
 
Replaces the **entire record** with the new data. Any fields not included in the body are removed.
 
```javascript
const response = await fetch("http://localhost:3001/ships/3", {
    method: "PUT",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        id: 3,
        name: "USS Voyager",
        status: "available",
        captain: "Kathryn Janeway",
        crewSize: 141,
        // ALL fields must be included
    })
});
 
const replacedShip = await response.json();
```
 
**PATCH vs PUT:**
 
| | PATCH | PUT |
|--|-------|-----|
| Sends | Only changed fields | All fields |
| Missing fields | Kept as-is | Removed |
| Use case | Partial updates | Full replacement |
 
> In practice, **PATCH is almost always the right choice** for updating records. PUT is rarely needed and dangerous if you forget to include a field — you'll silently lose data.
 
---
 
## DELETE — Remove Data
 
Deletes a record by ID. No body needed.
 
```javascript
const response = await fetch("http://localhost:3001/missions/5", {
    method: "DELETE"
});
```
 
DELETE typically returns an empty body or `{}` — there's usually no useful data to parse from the response.
 
**In practice:** Removing items from a list, cleaning up records.
 