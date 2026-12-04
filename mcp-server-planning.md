## MCP Server Planning: Cat Facts

**A. Underlying API Selection**

**API:** Cat Facts (https://alexwohlbruck.github.io/cat-facts/)

**Purpose:** It is a free public API that returns short cat facts as JSON, with no API key.

**Why it's suitable for an AI model:** The data is small, simple, and harmless. Each fact has an id, text, source, and updated date, and the amount parameter gives the model an easy input. It's public and read-only, so there is no risk to private data.

**Resource identification:** Every fact is its own resource (/facts/{factID}), and every rating in my Flask API is too (/api/ratings/{fact_id}). URLs name things, not actions.

**Statelessness:** Each request carries everything the server needs (query, path, or JSON body). No sessions are stored and no request depends on an earlier one.

**Extended REST API**

| CRUD | Verb       | Endpoint     | Accepts | Returns |
|------|----------------|-------------|----------|------|
| Read | GET  | /api/data |	Query: amount (1-20)	| JSON list of facts, or error |
| Create  | POST| /api/submit	| JSON: fact_id, rating | 201 {status, received}, or 400 |
| Read  | GET | /api/ratings/{fact_id} | Fact ID in path | One rating, or 404 |
| Update  | PUT | /api/ratings/{fact_id}	| Fact ID in path, JSON: rating	| 200 {status, received}, 400, or 404 |
| Delete  | DELETE |  /api/ratings/{fact_id} | Fact ID in path | 200 {status: "deleted", fact_id}, or 404 |
